# `sgemm_1.cu`：从布局到 mainloop 的逐行讲解

本文讲解 CUTLASS 仓库中的 CuTe 教程 kernel：

- 源码：`sgemm_1.cu`（CUTLASS/CuTe 教程源码，当前知识库未迁入）
- 仓库配套教程：`0x_gemm_tutorial.md`（外部仓库文档，当前知识库未迁入）
- CMake target：`cute_tutorial_sgemm_1`

它很适合用来理解“一个 GEMM kernel 到底是怎么写出来的”，因为这里没有用 CUTLASS 的高层 `GemmUniversalAdapter` 帮我们组装完整 kernel。CTA 切块、线程分工、global memory 到 shared memory 的搬运、K 维 mainloop、线程私有累加器和 epilogue，都直接写在 `gemm_device()` 中。

不过需要先明确：这是一个**教学用的、普通 FP32 CUDA Core GEMM**。它没有使用 Tensor Core，也没有实现高性能 GEMM 常见的多级流水、双缓冲、显式向量化 copy、swizzled shared-memory layout 和边界 predication。

## 1. 先看完整计算过程

kernel 计算：

```text
C(m,n) = alpha * sum_k(A(m,k) * B(n,k)) + beta * C(m,n)
```

数据在 kernel 中的流动如下：

```text
global A ──> CTA tile gA ──> 每线程 tAgA ──copy──> tAsA / shared sA ──┐
                                                                       │
                                                                       ├─ gemm ─> 每线程寄存器 tCrC
                                                                       │
global B ──> CTA tile gB ──> 每线程 tBgB ──copy──> tBsB / shared sB ──┘

global C ──> CTA tile gC ──> 每线程 tCgC <────── axpby(alpha, tCrC, beta, tCgC)
```

当前例子的固定分块是：

| 层级 | 形状 | 含义 |
| --- | --- | --- |
| 整个问题 | `(M,N,K)` | 完整 GEMM |
| 一个 CTA | `(128,128,8)` | 每个线程块算一块 `128 x 128` 的 C，每轮归约 8 个 K |
| 一个 CTA 的线程数 | `16 x 16 = 256` | 由 `tC` 决定 |
| 每线程的 C | `8 x 8 = 64` | 每线程持有 64 个 FP32 累加器 |
| 每线程每轮搬运 A | `4 x 1 = 4` 个 float | 256 个线程正好搬完 `128 x 8` |
| 每线程每轮搬运 B | `4 x 1 = 4` 个 float | 256 个线程正好搬完 `128 x 8` |
| shared memory | `128*8*4*2 = 8192` 字节 | 一块 A 加一块 B；没有 shared C |

## 2. 读 CuTe 代码前必须掌握的四个概念

### 2.1 `Shape`

`Shape` 描述各个逻辑维度的长度。例如：

```cpp
auto shape = make_shape(Int<128>{}, Int<8>{});
```

表示二维形状 `(128,8)`。

源码中既有编译期 shape，也有运行期 shape：

```cpp
auto prob_shape = make_shape(M, N, K);       // 运行期 (M,N,K)
auto cta_tiler  = make_shape(_128{}, _128{}, _8{}); // 概念上的写法：编译期常量
```

实际源码使用 `Int<128>{}`。`Int<N>` 把数值放进 C++ 类型，因此编译器能做静态检查、模板特化和循环展开；普通 `int` 则保留运行期灵活性。

### 2.2 `Stride`

`Stride` 表示逻辑坐标每前进一格，底层指针偏移多少个元素。例如：

```cpp
auto dA = make_stride(Int<1>{}, ldA); // (dM,dK)
```

于是：

```text
offset_A(m,k) = m * 1 + k * ldA
```

所以 M 维连续，这在 CuTe 中称为 **M-major**。

### 2.3 `Layout = Shape + Stride`

可以把 CuTe layout 理解成一个整数函数：

```text
layout(logical_coordinate) -> linear_offset
```

例如 `(128,8):(1,128)` 表示：

```text
(m,k) -> m + 128*k
```

不显式传 stride 时：

```cpp
make_layout(make_shape(Int<128>{}, Int<8>{}))
```

默认采用 `LayoutLeft`，最左边的 mode stride 为 1，结果相当于 `(128,8):(1,128)`。传入 `LayoutRight{}` 后，最右边的 mode stride 为 1，结果相当于 `(128,8):(8,1)`。

注意：`LayoutLeft` / `LayoutRight` 描述的是 CuTe mode 的线性化顺序。判断数据到底是 M-major、N-major 还是 K-major，最可靠的方法永远是看“哪个 mode 的 stride 等于 1”。

### 2.4 `Tensor = Engine + Layout`

CuTe Tensor 不等于“分配了一块新内存”。它更像：

```text
Tensor = 数据入口（pointer / storage engine）+ 坐标到地址的 Layout
```

同一块内存可以通过不同的 Tensor view 来观察。`mA`、`gA` 和 `tAgA` 都可以指向同一份 global-memory A，只是逻辑坐标域越来越局部：

```text
mA：整个 A
gA：当前 CTA 看到的 A tiles
tAgA：当前线程负责搬运的 A 元素
```

这正是 CuTe 代码看起来像在不停“造 Tensor”，实际却没有不停分配内存的原因。

## 3. 一个最容易看错的约定：B 是 `(N,K)`

见 `sgemm_1.cu` 第 97–100 行：

```cpp
Tensor mA = make_tensor(make_gmem_ptr(A), select<0,2>(shape_MNK), dA); // (M,K)
Tensor mB = make_tensor(make_gmem_ptr(B), select<1,2>(shape_MNK), dB); // (N,K)
Tensor mC = make_tensor(make_gmem_ptr(C), select<0,1>(shape_MNK), dC); // (M,N)
```

传统数学写法通常是：

```text
A: M x K
B: K x N
C: M x N
```

CuTe GEMM 的逻辑 mode 约定则是：

```text
A: (M,K)
B: (N,K)
C: (M,N)
```

所以内层积写成：

```cpp
C(m,n) += A(m,k) * B(n,k);
```

这里并没有算错，也不是把 B 真正转置了一份。`B(n,k)` 只是 CuTe 对参与计算的 B 数据采用的逻辑坐标视图；具体地址仍由 `dB` 决定。这样 A 和 B 的 K mode 都固定放在第二维，kernel 的分块和归约逻辑会更统一。

## 4. Host 端入口：先把 kernel 的配置拼出来

源码提供两个 host launcher：

- `gemm_nt()`：支持 BLAS 风格的 `A^N * B^T`。
- `gemm_tn()`：支持 BLAS 风格的 `A^T * B^N`。

`gemm()` 只在这两条路径之间分发，其余组合会触发 `assert(false)`。

### 4.1 默认走 `gemm_nt()`

`main()` 的默认参数是：

```cpp
transA = 'N';
transB = 'T';
```

因此默认进入 `gemm_nt()`。

#### 问题 shape

```cpp
auto M = int(m);
auto N = int(n);
auto K = int(k);
auto prob_shape = make_shape(M, N, K);
```

这三个值是运行期参数，因此同一个已编译 kernel 可以运行不同的 M、N、K。

#### global-memory stride

```cpp
auto dA = make_stride(Int<1>{}, ldA); // (M,K):(1,ldA)
auto dB = make_stride(Int<1>{}, ldB); // (N,K):(1,ldB)
auto dC = make_stride(Int<1>{}, ldC); // (M,N):(1,ldC)
```

其地址公式分别是：

```text
A(m,k) -> A[m + k*ldA]
B(n,k) -> B[n + k*ldB]
C(m,n) -> C[m + n*ldC]
```

A 在 M mode 连续，B 在 N mode 连续，C 在 M mode 连续。若按 BLAS 的 column-major 接口理解，这正对应 NT。

#### CTA tile

```cpp
auto bM = Int<128>{};
auto bN = Int<128>{};
auto bK = Int<  8>{};
auto cta_tiler = make_shape(bM, bN, bK);
```

一个 CTA 最终产生 `128 x 128` 个 C 元素。K 不能一次全部放进 shared memory，所以被分成宽度为 8 的 tile，mainloop 一轮处理一个 K tile。

#### shared-memory layout

```cpp
auto sA = make_layout(make_shape(bM, bK)); // (128,8):(1,128)
auto sB = make_layout(make_shape(bN, bK)); // (128,8):(1,128)
auto sC = make_layout(make_shape(bM, bN)); // (128,128):(1,128)
```

前两个 layout 真正决定 shared A/B 的地址。`sC` 只作为 `CSmemLayout` 模板参数参与静态 shape 检查；这个简单 kernel 没有为 C 分配 shared memory。

#### copy 和 compute 的线程布局

```cpp
auto tA = make_layout(make_shape(Int<32>{}, Int< 8>{}));
auto tB = make_layout(make_shape(Int<32>{}, Int< 8>{}));
auto tC = make_layout(make_shape(Int<16>{}, Int<16>{}));
```

这三者的 `size()` 都是 256，因此 launch 使用 256 个线程：

```cpp
dim3 dimBlock(size(tC));
```

它们不是数据 layout，而是**线程 ID 到逻辑坐标的 layout**。

- `tA/tB = (32,8)`：规定 256 个线程如何覆盖一个 A/B tile。
- `tC = (16,16)`：规定 256 个线程如何覆盖一个 C tile。

同一个 `threadIdx.x` 因为套用不同 layout，在 copy 阶段和 compute 阶段承担的逻辑角色不同。

#### grid

```cpp
dim3 dimGrid(size(ceil_div(M, bM)),
             size(ceil_div(N, bN)));
```

因此：

```text
blockIdx.x -> C 的 M tile
blockIdx.y -> C 的 N tile
```

### 4.2 `gemm_tn()` 改了什么

TN 路径没有改 device kernel，只换了传进去的 layout：

```cpp
auto dA = make_stride(ldA, Int<1>{});
auto dB = make_stride(ldB, Int<1>{});

auto sA = make_layout(make_shape(bM,bK), LayoutRight{});
auto sB = make_layout(make_shape(bN,bK), LayoutRight{});

auto tA = make_layout(make_shape(Int<32>{}, Int<8>{}), LayoutRight{});
auto tB = make_layout(make_shape(Int<32>{}, Int<8>{}), LayoutRight{});
```

此时 A、B 都在 K mode 连续。线程 layout 也改为 K-major，让相邻线程优先访问相邻 K 元素，以匹配 global-memory 数据顺序。

这展示了 CuTe 的核心设计：算法结构没有变，数据排列和线程映射通过 layout 参数表达。

## 5. Device kernel 的模板参数

`gemm_device()` 位于第 44–56 行：

```cpp
template <class ProblemShape, class CtaTiler,
          class TA, class AStride, class ASmemLayout, class AThreadLayout,
          class TB, class BStride, class BSmemLayout, class BThreadLayout,
          class TC, class CStride, class CSmemLayout, class CThreadLayout,
          class Alpha, class Beta>
__global__ static
__launch_bounds__(decltype(size(CThreadLayout{}))::value)
void gemm_device(...)
```

模板参数可以分成五组：

| 组 | 参数 | 作用 |
| --- | --- | --- |
| 问题 | `ProblemShape` | `(M,N,K)` |
| CTA | `CtaTiler` | `(BLK_M,BLK_N,BLK_K)` |
| A | `TA, AStride, ASmemLayout, AThreadLayout` | 类型、global stride、shared layout、copy 线程布局 |
| B | `TB, BStride, BSmemLayout, BThreadLayout` | 与 A 对称 |
| C | `TC, CStride, CSmemLayout, CThreadLayout` | 输出类型、stride、shape 校验 layout、compute 线程布局 |
| epilogue | `Alpha, Beta` | 标量类型和值 |

`__launch_bounds__` 告诉 CUDA 编译器：该 kernel 的线程块大小就是 `size(CThreadLayout{})`。这里是 256。它会影响编译器做寄存器分配和 occupancy 相关决策，同时也把 launch 约束与静态线程 layout 绑定起来。

## 6. Preconditions：先在编译期证明布局能拼起来

第 60–91 行主要不是计算，而是在检查模板配置是否合法。

### 6.1 rank 检查

```cpp
CUTE_STATIC_ASSERT_V(rank(shape_MNK) == Int<3>{});
CUTE_STATIC_ASSERT_V(rank(cta_tiler) == Int<3>{});
```

问题和 CTA tiler 都必须有 M、N、K 三个顶层 mode。

### 6.2 三种 thread layout 必须静态且线程数一致

```cpp
static_assert(is_static<AThreadLayout>::value);
static_assert(is_static<BThreadLayout>::value);
static_assert(is_static<CThreadLayout>::value);

CUTE_STATIC_ASSERT_V(size(tA) == size(tB));
CUTE_STATIC_ASSERT_V(size(tC) == size(tA));
```

因为同一个 CUDA block 只有一组线程，copy A、copy B 和 compute C 三套映射虽然形状可以不同，但总线程数必须一致。

### 6.3 tile 必须能被线程布局整除

例如：

```cpp
CUTE_STATIC_ASSERT_V(size<0>(cta_tiler) % size<0>(tA) == Int<0>{});
```

当前配置是 `128 % 32 == 0`，所以每个 copy 线程在 M 方向得到 4 个位置。对 C 而言，`128 % 16 == 0`，所以每个线程得到 `8 x 8` 个输出。

### 6.4 shared layout 必须匹配 CTA tile

A shared tile 必须是 `(BLK_M,BLK_K)`，B 必须是 `(BLK_N,BLK_K)`，用于描述 C 的 layout 必须是 `(BLK_M,BLK_N)`。

这些检查只比较逻辑 shape，不要求 stride 相同。因此可以在不改 mainloop 的情况下尝试 padding、swizzle 或其他 shared-memory 映射。

### 6.5 `congruent()` 检查 shape 与 stride 结构兼容

```cpp
CUTE_STATIC_ASSERT_V(congruent(select<0,2>(shape_MNK), dA));
CUTE_STATIC_ASSERT_V(congruent(select<1,2>(shape_MNK), dB));
CUTE_STATIC_ASSERT_V(congruent(select<0,1>(shape_MNK), dC));
```

它关注的是层级结构是否匹配。例如 A 的 shape 是 `(M,K)`，那 dA 也应该提供 `(dM,dK)` 两个对应 mode，而不是只传一个 stride 或传入不兼容的嵌套结构。

## 7. 从完整矩阵切出当前 CTA 的 tile

### 7.1 构造完整 Tensor view

```cpp
Tensor mA = make_tensor(make_gmem_ptr(A), ...); // (M,K)
Tensor mB = make_tensor(make_gmem_ptr(B), ...); // (N,K)
Tensor mC = make_tensor(make_gmem_ptr(C), ...); // (M,N)
```

`make_gmem_ptr()` 给指针加上 global-memory 地址空间信息；`make_tensor()` 把指针、shape 和 stride 组合成 Tensor view。

### 7.2 CTA 坐标

```cpp
auto cta_coord = make_coord(blockIdx.x, blockIdx.y, _); // (m,n,k)
```

前两维已经由 block index 确定，K 维用 `_` 保留，因为一个 CTA 必须遍历全部 K tiles 才能完成自己的 C tile。

### 7.3 `local_tile()`

```cpp
Tensor gA = local_tile(mA, cta_tiler, cta_coord, Step<_1, X,_1>{});
Tensor gB = local_tile(mB, cta_tiler, cta_coord, Step< X,_1,_1>{});
Tensor gC = local_tile(mC, cta_tiler, cta_coord, Step<_1,_1, X>{});
```

可以把 `Step` 理解为“把三维 GEMM tiler 投影到当前矩阵真正拥有的 mode 上”：

| Tensor | GEMM mode | `Step` | 结果 |
| --- | --- | --- | --- |
| A | M、K | `Step<_1,X,_1>` | 保留 M/K，忽略 N |
| B | N、K | `Step<X,_1,_1>` | 忽略 M，保留 N/K |
| C | M、N | `Step<_1,_1,X>` | 保留 M/N，忽略 K |

结果 shape 是：

```text
gA: (128, 8, K_TILE_COUNT)
gB: (128, 8, K_TILE_COUNT)
gC: (128, 128)
```

`gA` 和 `gB` 的第三个 mode 就是 mainloop 中的 `k_tile`。

## 8. Shared memory：只缓存当前一轮的 A/B

```cpp
__shared__ TA smemA[cosize_v<ASmemLayout>];
__shared__ TB smemB[cosize_v<BSmemLayout>];

Tensor sA = make_tensor(make_smem_ptr(smemA), sA_layout);
Tensor sB = make_tensor(make_smem_ptr(smemB), sB_layout);
```

`size(layout)` 是 layout 逻辑定义域中的元素数量；`cosize(layout)` 是为了容纳该 layout 所有地址偏移所需的存储大小。对这里紧密排列、没有 padding 的 layout，两者相同，都是 1024 个元素；但对有 padding 或特殊映射的 layout，不能想当然地用 `size()` 代替 `cosize()`。

当前只有一份 A buffer 和一份 B buffer，所以这是 single-stage mainloop：必须完成“搬入—同步—计算—同步”后，才能复用 buffer 处理下一个 K tile。

## 9. Copy partition：256 个线程怎么搬完 128×8

```cpp
Tensor tAgA = local_partition(gA, tA, threadIdx.x);
Tensor tAsA = local_partition(sA, tA, threadIdx.x);
Tensor tBgB = local_partition(gB, tB, threadIdx.x);
Tensor tBsB = local_partition(sB, tB, threadIdx.x);
```

命名可以按下面的方法读：

| 名字 | 读法 | 地址空间/作用 |
| --- | --- | --- |
| `mA` | matrix A | 完整 global tensor |
| `gA` | global tile A | 当前 CTA 的 global tile |
| `sA` | shared A | shared-memory tile |
| `tAgA` | 用 tA 分割 gA | 当前线程负责读取的 global A |
| `tAsA` | 用 tA 分割 sA | 当前线程负责写入的 shared A |
| `tCsA` | 用 tC 的行投影分割 sA | 当前线程计算时读取的 shared A |
| `tCgC` | 用 tC 分割 gC | 当前线程负责的 global C |
| `tCrC` | tC 对应的 register C | 当前线程的累加器 |

在 NT 路径中，`tA` 是 `(32,8):(1,32)`。线程 ID 对应：

```text
copy_m_lane = threadIdx.x % 32
copy_k_lane = threadIdx.x / 32
```

用这个 32×8 的线程 tile 覆盖 128×8 的数据 tile：

```text
128 / 32 = 4
8 / 8 = 1
```

所以每个线程负责 4 个 A 元素和 4 个 B 元素。以 A 为例，它们的 CTA 内坐标近似表示为：

```text
(copy_m_lane + 32*0, copy_k_lane)
(copy_m_lane + 32*1, copy_k_lane)
(copy_m_lane + 32*2, copy_k_lane)
(copy_m_lane + 32*3, copy_k_lane)
```

“近似”是因为这里是在把当前普通 layout 展开成人类熟悉的坐标公式；真正代码应以 CuTe layout algebra 的结果为准。

同一个 tA 同时作用在 gA 和 sA 上，所以 source 与 destination 的每个逻辑元素一一对应。底层物理 stride 即使不同，`copy()` 仍按逻辑坐标完成正确搬运。

## 10. Math partition：每线程为什么是 8×8 个输出

```cpp
Tensor tCsA = local_partition(sA, tC, threadIdx.x, Step<_1, X>{});
Tensor tCsB = local_partition(sB, tC, threadIdx.x, Step< X,_1>{});
Tensor tCgC = local_partition(gC, tC, threadIdx.x, Step<_1,_1>{});
Tensor tCrC = make_tensor_like(tCgC);
clear(tCrC);
```

`tC` 是 `(16,16):(1,16)`。因此线程坐标是：

```text
compute_m_lane = threadIdx.x % 16
compute_n_lane = threadIdx.x / 16
```

一个 16×16 的线程布局覆盖 128×128 的 C tile，所以：

```text
128 / 16 = 8
128 / 16 = 8
```

每个线程拥有一个逻辑 `8 x 8` 的 `tCgC`，并创建同 shape/layout 的 `tCrC` 累加器。对当前普通 layout，线程负责的 CTA 内输出坐标可理解为：

```text
m_local = compute_m_lane + 16 * i,  i = 0..7
n_local = compute_n_lane + 16 * j,  j = 0..7
```

两者组合产生 64 个 `(m_local,n_local)`。

为什么对 sA 和 sB 还要使用 `Step`？

- A 只有 `(M,K)`，只需要把 tC 的 M 方向映射投影过去，N 方向用 `X` 忽略。
- B 只有 `(N,K)`，只需要把 tC 的 N 方向映射投影过去，M 方向用 `X` 忽略。
- C 同时拥有 `(M,N)`，所以完整使用 tC 两个方向。

这样每个线程会看到：

```text
tCsA: (8,8)  // 8 个 M × 当前 8 个 K
tCsB: (8,8)  // 8 个 N × 当前 8 个 K
tCrC: (8,8)  // 8 个 M × 8 个 N
```

`make_tensor_like(tCgC)` 为当前线程创建拥有同样逻辑布局的存储，编译器通常把这些静态小数组放进寄存器；`clear()` 把 64 个累加器清零。

## 11. Mainloop：真正做 GEMM 的地方

第 189–229 行就是这个 kernel 的 mainloop。

### 11.1 K tile 数量

```cpp
auto K_TILE_MAX = size<2>(tAgA);
```

`tAgA` 的前两维是当前线程在单个 tile 内负责的数据，第三维是所有 K tiles，因此 `size<2>` 就是 `K / 8`（在本教程的整除前提下）。

### 11.2 global memory 到 shared memory

```cpp
copy(tAgA(_,_,k_tile), tAsA);
copy(tBgB(_,_,k_tile), tBsB);
```

`_` 表示保留前两个 mode，`k_tile` 把第三个 mode 固定在当前轮次。每个线程复制自己的 4 个 A 和 4 个 B 元素。

源码紧接着给出了 `copy()` 的等价循环：

```cpp
for (int i = 0; i < size(tAsA); ++i) {
  tAsA(i) = tAgAk(i);
}
```

这里使用的是最泛化的 `cute::copy` 接口。CuTe 可以根据 copy atom、地址空间和 layout 选择不同实现，但这个例子没有显式构造 `TiledCopy` 或 `cp.async` copy atom，因此不要把这两行自动理解成“已经写了高性能异步向量搬运”。

### 11.3 为什么有三层同步

```cpp
cp_async_fence();
cp_async_wait<0>();
__syncthreads();
```

- `cp_async_fence()` 标记潜在异步 copy 指令组的结束。
- `cp_async_wait<0>()` 等待所有潜在异步 copy 完成。
- `__syncthreads()` 保证整个 CTA 的所有线程都已把自己的数据写进 shared memory。

这里的 `copy()` 即使最终退化为普通同步 load/store，这套写法仍让 mainloop 对潜在的异步 copy 实现保持兼容。真正判断生成了什么指令，应查看编译后的 SASS，而不能只根据 API 名字推断。

### 11.4 `cute::gemm()` 到底做了什么

```cpp
gemm(tCsA, tCsB, tCrC);
```

这一行不是调用 cuBLAS，也不是启动另一个 kernel，更不是使用一个预先组装好的 CUTLASS device GEMM。它在**当前线程内部**对三个静态 Tensor 做乘加。

源码已经写出等价代码：

```cpp
for (int k = 0; k < size<1>(tCsA); ++k) {
  for (int m = 0; m < size<0>(tCrC); ++m) {
    for (int n = 0; n < size<1>(tCrC); ++n) {
      tCrC(m,n) += tCsA(m,k) * tCsB(n,k);
    }
  }
}
```

代入当前 shape：

```text
k: 0..7
m: 0..7
n: 0..7
```

所以每线程每个 K tile 执行：

```text
8 * 8 * 8 = 512 次 FP32 FMA
```

整个 CTA 执行：

```text
256 * 512 = 131072 次 FMA
128 * 128 * 8 = 131072 次 FMA
```

两种计算完全吻合，这也从数量上验证了线程 partition 没有漏算或重复算 C 元素。

由于输入和累加器都是 `float`，这里通常生成普通 FP32 CUDA Core 的乘加指令，而不是 Tensor Core MMA 指令。若要看 Tensor Core mainloop，应继续阅读 `sgemm_sm80.cu`。

### 11.5 循环尾部的第二次 `__syncthreads()`

```cpp
__syncthreads(); // Wait for all threads to read from smem
```

第一次 barrier 防止“有人还没写完，别人已经开始读”；第二次 barrier 防止“有人还没读完，别的线程已经开始用下一轮 K tile 覆盖 shared buffer”。

这第二个 barrier 对 single-buffer 实现非常重要。删除它会引入跨线程的 shared-memory 读写竞争。

完整一轮因此是：

```text
copy A/B -> 等待 copy -> CTA barrier -> 计算 -> CTA barrier -> 下一轮
```

搬运和计算没有重叠，这也是它容易理解但性能不高的主要原因之一。

## 12. Epilogue：把累加器写回 C

```cpp
axpby(alpha, tCrC, beta, tCgC);
```

等价于：

```cpp
for (int i = 0; i < size(tCrC); ++i) {
  tCgC(i) = alpha * tCrC(i) + beta * tCgC(i);
}
```

也就是每个线程把自己 64 个累加结果写回 global C：

```text
C = alpha * accumulator + beta * old_C
```

默认 `alpha=1`、`beta=0`。注意，泛型实现仍可能读取 `tCgC` 来计算 `beta * C`；是否针对编译期/运行期的零 beta 消掉读取，要以编译器生成代码为准。

## 13. 用一个小例子完整走一遍

假设运行：

```text
M=256, N=256, K=16
```

那么：

```text
grid  = (ceil(256/128), ceil(256/128)) = (2,2)
block = 256 threads
K_TILE_MAX = 16/8 = 2
```

以 `blockIdx=(1,0)` 为例：

- 它负责 C 的全局行 `128..255`、列 `0..127`。
- 第 0 轮加载 A 的 K `0..7` 和 B 的 K `0..7`。
- 256 个线程共同完成这一轮 `128 x 128 x 8` 的乘加。
- 第 1 轮复用同一块 shared memory，加载 K `8..15` 并继续累加。
- 两轮结束后，每个线程用 `axpby` 写回自己的 64 个 C 元素。

以线程 0 为例，在默认 NT layout 下：

- copy 角色是 `(copy_m_lane,copy_k_lane)=(0,0)`，每轮搬 A/B tile 中第一条 K lane 上、M/N 间隔 32 的四个元素。
- compute 角色是 `(compute_m_lane,compute_n_lane)=(0,0)`，负责 CTA 内 M 坐标 `{0,16,...,112}` 与 N 坐标 `{0,16,...,112}` 的笛卡尔积，共 64 个输出。

线程的 copy 坐标和 compute 坐标不是一回事；shared memory 正是两套线程分工之间的数据交换层。

## 14. `main()` 做了什么、没做什么

`main()`：

1. 读取 `M N K transA transB`，默认 `5120 5120 4096 N T`。
2. 创建 float 类型的 A、B、C。
3. 用随机数初始化 A/B，把 C 初始化为 -1。
4. 把数据复制到 GPU。
5. warm-up 运行一次。
6. 连续计时运行 100 次并打印 GFLOP/s。

GFLOP 数按：

```cpp
2.0 * M * N * K
```

计算，因为一次乘加按 1 次乘法加 1 次加法，共 2 FLOP。

需要注意，源码虽然把 warm-up 结果复制回了 `cute_result`：

```cpp
thrust::host_vector<TC> cute_result = d_C;
```

但它**没有**计算 CPU/cuBLAS reference，也没有比较误差。因此程序正常退出只说明 launch 没报 CUDA 错误，并不能单独证明数值正确。

## 15. 这个教学 kernel 的限制

### 15.1 尺寸必须整除 tile

配套教程明确说明，这些例子假设 CTA tile 能整除问题尺寸，global load 不做 predication。对 `sgemm_1`，安全前提是：

```text
M % 128 == 0
N % 128 == 0
K % 8   == 0
```

虽然 grid 使用了 `ceil_div()`，kernel 本身没有给边缘 tile 加有效性判断。传入非整除尺寸可能发生越界访问，不能把 `ceil_div()` 误认为已经自动处理边界。

### 15.2 没有 Tensor Core

`gemm(tCsA,tCsB,tCrC)` 在本例中展开为标量/普通向量化的 FP32 FMA 循环，不是 `mma.sync`。

### 15.3 寄存器压力很大

每线程至少需要维护 64 个 float accumulator，再加上地址、A/B 临时值等资源。它直观，但这类 8×8 thread tile 会带来明显寄存器压力，可能限制 occupancy。

### 15.4 single-stage，没有 load/compute overlap

每个 K tile 都要经历完整 barrier 链，global-memory copy 与计算串行执行。

### 15.5 shared layout 很朴素

没有 swizzle，也没有围绕 bank conflict 和向量化做系统设计。TN 路径注释提到 padded，但当前代码中的 `LayoutRight{}` 本身并没有显式额外 padding；应以实际 layout 为准。

### 15.6 copy 没有显式的优化描述

没有 `Copy_Atom` / `TiledCopy` 来明确规定访问宽度、线程映射和具体 copy 指令。

因此，这份代码的价值是展示 kernel 骨架和 CuTe layout/partition 思维，不应被当成 4070 SUPER 上的最终性能实现。

## 16. 在 RTX 4070 SUPER 上构建和运行

RTX 4070 SUPER 是 Ada 架构，目标 compute capability 为 SM89。建议单独创建构建目录，避免污染已有配置：

```bash
cmake -S . -B build-sgemm1 \
  -DCMAKE_BUILD_TYPE=Release \
  -DCUTLASS_NVCC_ARCHS=89 \
  -DCUTLASS_ENABLE_EXAMPLES=ON \
  -DCUTLASS_ENABLE_TESTS=OFF \
  -DCUTLASS_ENABLE_PROFILER=OFF \
  -DCUTLASS_ENABLE_TOOLS=ON

cmake --build build-sgemm1 --target cute_tutorial_sgemm_1 -j
```

先用较小且能整除 tile 的尺寸运行：

```bash
./build-sgemm1/examples/cute/tutorial/cute_tutorial_sgemm_1 \
  1024 1024 1024 N T
```

参数顺序是：

```text
M N K transA transB
```

也可以运行 TN：

```bash
./build-sgemm1/examples/cute/tutorial/cute_tutorial_sgemm_1 \
  1024 1024 1024 T N
```

本文编写时已在当前机器的 `NVIDIA GeForce RTX 4070 SUPER (SM89, 56 SMs)` 上，用 SM89 Release 构建实际验证这两条路径：

```text
NT: CUTE_GEMM: [6004.8] GFlop/s  (0.3576 ms)
TN: CUTE_GEMM: [6070.4] GFlop/s  (0.3538 ms)
```

这些只是当前环境、当前频率状态下的一次运行结果，会随温度、功耗、后台负载和工具链变化。它们用于证明构建和 launch 命令可复现，不代表这张卡的 GEMM 性能上限；而且原程序没有 reference comparison，不能用这两行性能输出替代数值正确性测试。

调试时可以把源码第 156–185 行附近的 `#if 0` 临时改为 `#if 1`。其中 `thread0()` 只让一个线程打印 `mA/gA/sA/tAgA/...` 的 shape 和 layout，适合验证前面的推导。不要在大尺寸和计时循环中长期保留 device-side 打印。

## 17. 建议的源码阅读顺序

理解这份文件后，可以按下列顺序继续：

1. `sgemm_2.cu`：开始使用更结构化的 tiled copy / tiled MMA 抽象。
2. `sgemm_sm80.cu`：观察 Ampere 及更新架构上的异步 shared-memory pipeline 和 Tensor Core MMA。
3. `0y_predication.md`：学习如何给不整除 tile 的边界加 predication。
4. `01_layout.md`：系统理解 shape、stride、layout 和坐标映射。
5. `03_tensor.md`：理解 Tensor engine、地址空间和 Tensor view。

## 18. 最后把 kernel 压缩成伪代码

去掉模板和 CuTe 语法，这个 kernel 的本质就是：

```cpp
// 每个 CTA 负责 C 的 128x128 tile
float accum[8][8] = {0}; // 每线程私有

for (int k_tile = 0; k_tile < K / 8; ++k_tile) {
  // 256 个线程合作：每线程各搬 4 个 A 和 4 个 B
  copy_global_A_tile_to_shared();
  copy_global_B_tile_to_shared();
  __syncthreads();

  // 每线程算自己 8x8 的 C 子块，本轮归约 8 个 K
  for (int kk = 0; kk < 8; ++kk)
    for (int i = 0; i < 8; ++i)
      for (int j = 0; j < 8; ++j)
        accum[i][j] += shared_A[i][kk] * shared_B[j][kk];

  __syncthreads(); // 下一轮覆盖 shared memory 前，等所有人读完
}

// 每线程写回自己的 8x8 子块
C_thread_tile = alpha * accum + beta * C_thread_tile;
```

CuTe 在这里真正提供的能力，是用 `Shape + Stride + Layout + Tensor + local_tile/local_partition` 精确表达“哪一级处理哪块数据、哪个线程负责哪些元素”，再让 `copy()` 和 `gemm()` 对这些静态 Tensor 执行可展开的操作。理解这一层后，再看 CUTLASS 更复杂的 mainloop，本质上仍是同一条数据路径，只是 tile、copy、MMA 和 pipeline 都被优化得更深。
