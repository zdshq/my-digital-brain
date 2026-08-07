# `00_bmg_gemm.cpp` 的真实 Kernel 实现逐层拆解

本文只分析下面这个文件实际实例化出来的 Intel BMG GEMM，不再用
`examples/cute/tutorial/sgemm_1_sycl.cpp` 代替它：

- 入口示例：`00_bmg_gemm.cpp`（sycl-tla 工程源码，当前知识库未迁入）
- 对照代码：`CUTLASS examples/cute/tutorial/sgemm_1.cu`
- 对照代码的独立详解：[SGEMM_1_CODE_WALKTHROUGH_CN](../../01-技术/GPU与CUDA/SGEMM_1_CODE_WALKTHROUGH_CN.md)

本文对应当前 `sycl-tla` 提交 `083cfd13568362991acae2bbafbc561652bc63b0`。

## 1. 先直接回答：它自己的 kernel 到底在哪里？

`00_bmg_gemm.cpp` 的后半部分负责**指定 kernel 的类型、布局、tile 和策略**，但真正执行的设备代码分布在几层模板偏特化中：

```text
00_bmg_gemm.cpp
  │
  │  定义 CollectiveMainloop、CollectiveEpilogue、GemmKernel
  ▼
GemmUniversalAdapter<GemmKernel>::run()
  │
  │  启动 device_kernel<GemmKernel>
  ▼
cutlass::device_kernel<Operator>()
  │
  │  Operator op; op(params, smem)
  ▼
include/cutlass/gemm/kernel/xe_gemm.hpp
  │  GemmUniversal::operator()               ← 外层 kernel 主体
  │
  ├── include/cutlass/gemm/collective/xe_mma.hpp
  │     CollectiveMma::operator()             ← 真正的 GEMM K 主循环
  │       ├── Xe 2D block load / prefetch
  │       ├── register reorder
  │       └── cute::gemm() → XE_DPAS_TT::fma() ← 真正的 DPAS 指令
  │
  └── include/cutlass/epilogue/collective/xe_epilogue.hpp
        CollectiveEpilogue::operator()        ← alpha/beta 与 D 写回
```

最应该看的源码位置如下。

| 作用 | 实际源码 | 关键行 |
|---|---|---:|
| 选择数据类型、tile、DPAS 和 collective | `00_bmg_gemm.cpp` | 342–433 |
| SYCL 通用 kernel 包装函数 | `device_kernel.h` | 152–182 |
| BMG `GemmUniversal` 外层 kernel | `xe_gemm.hpp` | 200–277 |
| BMG GEMM mainloop | `xe_mma.hpp` | 171–279 |
| DPAS atom 与内联 vISA | `mma_xe.hpp` | 44–136、230–235 |
| DPAS 的 CuTe 布局 | `mma_traits_xe.hpp` | 66–96 |
| Xe 2D load/store 指令 | `copy_xe_2d.hpp` | 74–200 |
| 自动选择 2D copy atom | `copy_traits_xe_2d.hpp` | 790–910、978–1100 |
| BMG epilogue | `xe_epilogue.hpp` | 253–485 |
| Adapter 初始化与启动 | `gemm_universal_adapter.h` | 309–326、372–611 |

所以，这个项目没有一个叫 `bmg_gemm_kernel(...)` 的独立函数。最终的 SYCL kernel 入口是泛型的
`device_kernel<GemmKernel>`，而它调用的、为 Xe 手写的 kernel 函数体就是
`xe_gemm.hpp::GemmUniversal::operator()`；真正的乘加循环则在 `xe_mma.hpp`。

## 2. `00_bmg_gemm.cpp` 具体实例化了什么？

入口文件第 342–433 行给出完整配置。把别名展开后，核心信息是：

```cpp
// 输入、累加、输出
A: bfloat16_t
B: bfloat16_t
Accumulator: float
C: float
D: float

// work-group 每次负责的逻辑 tile
TileShape = Shape<256, 256, 32>

// 单条 DPAS 的逻辑形状为 8 x 16 x 16
MmaAtom = MMA_Atom<XE_DPAS_TT<8, float, bfloat16_t>>

// 8 x 4 = 32 个 subgroup
SubgroupLayout = Layout<Shape<8, 4, 1>, Stride<4, 1, 0>>

// L1 预取距离为两个 K tile
DispatchPolicy = MainloopXeL1Staged<2>

// D = alpha * accumulator + beta * C
Epilogue = LinearCombination<float, float, float, float>
```

最后两层类型是：

```cpp
using GemmKernel = cutlass::gemm::kernel::GemmUniversal<
    Shape<int, int, int, int>,
    CollectiveMainloop,
    CollectiveEpilogue>;

using Gemm = cutlass::gemm::device::GemmUniversalAdapter<GemmKernel>;
```

这里需要特别注意两点。

第一，`GemmUniversal` 并不是“没有 kernel”，它会根据
`CollectiveMainloop::DispatchPolicy::Schedule` 选择具体架构的偏特化。这里
`MainloopXeL1Staged<2>` 的默认 schedule 是 `KernelXe`，所以匹配到
`xe_gemm.hpp` 第 44–55 行的偏特化。

第二，下面的 `void` 并不表示“不加载数据”：

```cpp
using GmemTiledCopyA = void;
using GmemTiledCopyB = void;
```

它表示让 `get_block_2d_copy_A/B()` 根据内存 stride 和 DPAS 寄存器布局自动选择
`XE_LOAD_2D`、`XE_LOAD_2D_VNNI` 或 `XE_LOAD_2D_TRANSPOSE`。入口源码注释把下面两个类型列作可显式指定的简写配置：

```cpp
A: XE_LOAD_2D<16, 32, 32>
B: XE_LOAD_2D_VNNI<16, 32, 32>
```

使用本例完全相同的 `TiledMma` 和 A/B stride 对自动选择器做类型探测后，实际完整 atom 类型是：

```cpp
A: XE_LOAD_2D<16, 32, 32, 16>
B: XE_LOAD_2D_VNNI<16, 32, 32, 16>
//                                  ^ BlockWidth
```

前三个模板参数仍分别是 16-bit、32 行、32 列；自动选择器把第四个
`BlockWidth` 推导成 16。B 使用 VNNI load，是因为 DPAS 对 B 的寄存器布局有 VNNI 打包要求。同一次类型探测得到 `size(TiledMma{}) == 512`，也验证了后文的 work-group 大小推导。

## 3. 先看清矩阵形状：为什么 B 是 `(N,K,L)`？

数学上的 GEMM 是：

```text
A: M x K
B: K x N
C: M x N
D: M x N

D(m,n) = alpha * Σ_k A(m,k) * B(k,n) + beta * C(m,n)
```

CuTe GEMM 为了让 A、B 都把 K 放在第二个逻辑 mode，内部把 B 表示成 `(N,K,L)`：

```text
A(m,k,l)
B(n,k,l)       // 逻辑视图；它仍对应数学矩阵 B(k,n)
C(m,n,l)
D(m,n,l)
```

本例所有 CUTLASS 2.x layout tag 都是 `RowMajor`，转换到 CuTe stride 后为：

| Tensor | CuTe shape | 实际 packed stride | 地址表达式 |
|---|---|---|---|
| A | `(M,K,L)` | `(K,1,M*K)` | `A[m*K + k]` |
| B | `(N,K,L)` | `(1,N,N*K)` | `B[k*N + n]` |
| C | `(M,N,L)` | `(N,1,M*N)` | `C[m*N + n]` |
| D | `(M,N,L)` | `(N,1,M*N)` | `D[m*N + n]` |

当 `L == 1` 时，batch stride 会被设成 0。相关代码是：

- `layout.hpp` 第 58–88 行：`TagToStrideA/B`
- `packed_stride.hpp` 第 74–110 行：补全动态 stride
- `00_bmg_gemm.cpp` 第 228–242 行：实际创建 stride 和分配内存

这也解释了为什么验证代码把 B 构造成普通 row-major 的 `(K,N)`：底层地址完全一致，只是 CuTe mainloop 使用 `(N,K)` 逻辑坐标。

## 4. DPAS atom：最底层一次到底算什么？

本例选择：

```cpp
XE_DPAS_TT<8, float, bfloat16_t>
```

`mma_xe.hpp` 中定义：

```cpp
K = 256 / max(bit_width(A), bit_width(B));
```

BF16 是 16 bit，因此：

```text
K = 256 / 16 = 16
```

`mma_traits_xe.hpp` 又把 atom 的形状定义为：

```cpp
Shape_MNK = Shape<M, 16, K>
```

代入 `M=8, K=16`，一颗 atom 就是：

```text
DPAS atom shape = 8 x 16 x 16

C[8,16] += A[8,16] * B[16,16]
```

这不是一个 work-item 独立完成的标量循环，而是一个 16-lane subgroup 合作执行的 XMX/DPAS 操作。

每个 atom 的数据分配为：

| 数据 | 整个 subgroup | 每个 work-item |
|---|---:|---:|
| A | `8*16 = 128` 个 BF16 | 8 个 BF16 |
| B | `16*16 = 256` 个 BF16 | 16 个 BF16 |
| C/D | `8*16 = 128` 个 FP32 | 8 个 FP32 |

最底层 `fma()` 使用内联 vISA。对本例类型和 `M=8`，宏展开的核心指令等价于：

```asm
dpas.bf.bf.8.8 ...
```

也就是说，`cute::gemm(...)` 最终不是普通 C++ 标量乘法，而会落到 Intel XMX 的 DPAS 指令。

## 5. 从一个 DPAS atom 扩展到一个 work-group

入口代码使用：

```cpp
TileShape       = Shape<256, 256, 32>
SubgroupLayout  = Layout<Shape<8,4,1>, Stride<4,1,0>>
```

### 5.1 work-group 中有多少线程？

`Shape<8,4,1>` 表示：

```text
M 方向 8 个 subgroup
N 方向 4 个 subgroup
K 方向 1 个 subgroup

subgroup 总数 = 8 * 4 * 1 = 32
```

每个 Intel Xe subgroup 固定 16 个 work-item，所以：

```text
work-group size = 32 * 16 = 512 work-items
```

`Stride<4,1,0>` 对应：

```text
subgroup_id = m_subgroup * 4 + n_subgroup
```

即 N 方向变化最快。

### 5.2 每个 subgroup 负责哪块？

`TiledMMAHelper` 对标准 CuTe tiling 做 permutation，使每个 subgroup 得到连续区域。入口代码的注释已经给出结果：

```text
每个 subgroup 的连续区域 = 32 x 64 x 32
```

用 DPAS atom `8 x 16 x 16` 去覆盖它：

```text
M 方向迭代：32 / 8  = 4
N 方向迭代：64 / 16 = 4
K 方向迭代：32 / 16 = 2
```

因此，每个 subgroup 在一个 work-group K tile 中执行：

```text
4 * 4 * 2 = 32 次逻辑 DPAS atom
```

整个 work-group 的 32 个 subgroup 正好覆盖：

```text
M: 8 * 32 = 256
N: 4 * 64 = 256
K:          32
```

### 5.3 每个 work-item 有多少 accumulator？

每个 subgroup 负责 `32*64 = 2048` 个输出元素，平均分给 16 个 work-item：

```text
每个 work-item 的 FP32 accumulator 数 = 2048 / 16 = 128
```

仅 accumulator 就占：

```text
128 * 4 bytes = 512 bytes / work-item
```

这还没有算 A/B copy fragment、DPAS operand fragment、地址 payload 等寄存器，因此这个 kernel 对 GRF 压力很高。

### 5.4 一个 K tile 的计算量

一个 work-group 的一个 `K=32` tile 执行：

```text
256 * 256 * 32 = 2,097,152 FMA
```

若把一次乘和一次加计为 2 FLOP，则是：

```text
4,194,304 FLOP / work-group / K tile
```

## 6. Host 端怎样把参数送进 kernel？

`ExampleRunner::run()` 第 254–260 行构造：

```cpp
typename Gemm::GemmKernel::Arguments arguments{
  GemmUniversalMode::kGemm,
  problem_size,                                      // M,N,K,L
  {A, stride_A, B, stride_B},                       // mainloop arguments
  {{alpha, beta}, C, stride_C, D, stride_D},        // epilogue arguments
  hw_info
};
```

随后：

```cpp
gemm_op.can_implement(arguments);
gemm_op.initialize(arguments, workspace.get());
gemm_op.run();
```

三步分别做：

1. `can_implement()` 检查 Xe 2D block copy 的 shape/stride 对齐要求。
2. `initialize()` 调用 `GemmKernel::to_underlying_arguments()`，把裸指针、shape、stride 包装成设备端 CuTe tensor 和 scheduler 参数。
3. `run()` 获取 grid、block 和 scratch size，然后用 SYCL compatibility launch 启动 `device_kernel<GemmKernel>`。

`device_kernel` 自己很薄：

```cpp
template <typename Operator>
void device_kernel(typename Operator::Params const& params) {
  char* smem = /* work-group scratch pointer */;
  Operator op;
  op(params, smem);
}
```

对这个实例，`Operator` 就是匹配到 `xe_gemm.hpp` 偏特化的 `GemmUniversal<...>`。

逻辑 launch 形状为：

```text
block/work-group = (512, 1, 1)

grid M tiles = ceil_div(M, 256)
grid N tiles = ceil_div(N, 256)
grid L tiles = L
```

scheduler 可以交换 M/N 的 raster 顺序以改善局部性，但每个 work-group 仍负责一个 `(256,256)` 输出 tile。Adapter 还给 Intel kernel 设置 `sub_group_size<16>` 属性。

## 7. 外层 kernel：`xe_gemm.hpp::operator()`

下面是第 200–277 行的等价精简版本，保留了实际控制流：

```cpp
void operator()(Params const& params, char* smem_buf) {
  auto [M, N, K, L] = append<4>(params.problem_shape, 1);

  int thread_idx = ThreadIdxX();
  int m_tile = /* BlockIdxX/Y，取决于 raster order */;
  int n_tile = /* BlockIdxY/X */;
  int batch  = BlockIdxZ();

  // 注意：这是坐标 tensor，不是第二份 A/B 数据。
  Tensor cA = make_identity_tensor(make_shape(M, K, L));
  Tensor cB = make_identity_tensor(make_shape(N, K, L));

  Tensor gA = local_tile(cA, Shape<256,32>{}, ...);
  Tensor gB = local_tile(cB, Shape<256,32>{}, ...);

  TiledMma tiled_mma;
  Tensor accumulators = partition_fragment_C(tiled_mma, Shape<256,256>{});
  clear(accumulators);

  int k_tile_count = ceil_div(K, 32);

  CollectiveMainloop collective_mma;
  collective_mma(
      accumulators, gA, gB, accumulators,
      k_tile_iter, k_tile_count,
      block_coord, K, thread_idx,
      params.mainloop);

  CollectiveEpilogue{params.epilogue, shared_storage.epilogue}(
      problem_shape, subgroup_shape, block_coord,
      accumulators, tiled_mma, thread_idx);
}
```

### 7.1 为什么 `gA/gB` 是 identity tensor？

这是这段代码最容易看错的地方。

`xe_gemm.hpp` 中的 `gA/gB` 只携带 tile 后的**逻辑坐标**；真正的全局内存 tensor 在
`xe_mma.hpp::Params` 中：

```cpp
mA_mkl = make_tensor(ptr_A, layout((M,K,L), dA));
mB_nkl = make_tensor(ptr_B, layout((N,K,L), dB));
```

mainloop 创建 2D copy 对象时，调用 `.with(mainloop.mA_mkl)` / `.with(mainloop.mB_nkl)`，把基址、width、height 和 pitch 写进硬件 payload。随后 `tAgA/tBgB` 的坐标用来更新 payload 的 x/y offset。

所以数据关系是：

```text
identity tensor / gA / gB 负责“坐标在哪里”
mainloop.mA_mkl / mB_nkl   负责“数据基址和物理 stride 在哪里”
```

### 7.2 为什么 `ceil_div(K,32)` 可以处理尾部 K？

Xe 2D block load 的 payload 带有完整矩阵 width、height 和 pitch。硬件会对越界 load 做边界处理并以 0 填充，因此最后一个不完整 K tile 不会参与有效累加。

但这并不代表所有任意 shape 都能运行；stride 和 batch 起始地址仍必须满足第 12 节的对齐要求。

## 8. 真正的 GEMM 主循环：`xe_mma.hpp`

`CollectiveMma<MainloopXeL1Staged<...>>` 的偏特化从第 47 行开始，设备端
`operator()` 从第 171 行开始。

### 8.1 先把 `CollectiveMainloop{}(...)` 逐字翻译成普通 C++

最先要解决的是 C++ 语法问题。`CollectiveMainloop` 不是函数名，而是入口文件中定义的类型别名：

```cpp
using CollectiveMainloop =
    cutlass::gemm::collective::CollectiveMma<
        GEMMDispatchPolicy,
        TileShape,
        ElementInputA, StrideA,
        ElementInputB, StrideB,
        TiledMma,
        /* copy 与 transform 类型 */ ...>;
```

因此，下面这种写法：

```cpp
CollectiveMainloop{}(
    accumulators, gA, gB, accumulators,
    k_tile_iter, k_tile_count,
    block_coord, K, thread_idx,
    params.mainloop);
```

实际等价于：

```cpp
CollectiveMainloop collective_mma{};

collective_mma.operator()(
    accumulators, gA, gB, accumulators,
    k_tile_iter, k_tile_count,
    block_coord, K, thread_idx,
    params.mainloop);
```

当前仓库的 `xe_gemm.hpp` 第 255–266 行已经使用了后一种更容易阅读的命名对象形式：

```cpp
CollectiveMainloop collective_mma;
collective_mma(/* arguments */);
```

这里没有函数指针、虚函数或运行时多态。模板参数已经在编译期让 `CollectiveMainloop` 匹配到
`xe_mma.hpp` 中 `MainloopXeL1Staged` 对应的偏特化；`operator()` 通常还会被编译器内联进最终 SYCL kernel。

#### 8.1.1 十个实参如何对应 `operator()`

实际被调用的函数签名是：

```cpp
template <class FrgTensorD,
          class TensorA,
          class TensorB,
          class FrgTensorC,
          class KTileIterator,
          class BlkCoord>
CUTLASS_DEVICE void operator()(
    FrgTensorD& accum,
    TensorA gA,
    TensorB gB,
    FrgTensorC const& src_accum,
    KTileIterator k_tile_iter,
    int k_tile_count,
    BlkCoord const& blk_coord,
    int const& K_start,
    int thread_idx,
    Params const& mainloop);
```

调用点和形参逐项对应如下：

| 调用点的实参 | `operator()` 形参 | 在本实现中的实际含义 |
|---|---|---|
| 第一个 `accumulators` | `accum` | 当前 work-item 持有的 FP32 输出累加寄存器，会被更新 |
| `gA` | `gA` | 当前 work-group A tile 的坐标 Tensor，不是另一份 BF16 数据 |
| `gB` | `gB` | 当前 work-group B tile 的坐标 Tensor |
| 第二个 `accumulators` | `src_accum` | 通用 `D=A*B+C` 接口里的源累加器；这个 Xe 实现只检查其位于寄存器中，并不读取它 |
| `k_tile_iter` | `k_tile_iter` | K 方向起始坐标；本例从 0 开始 |
| `k_tile_count` | `k_tile_count` | `ceil_div(K,32)`，需要处理多少个 work-group K tile |
| `block_coord` | `blk_coord` | `(m_tile,n_tile,_,batch)`；当前实现主要从中取 batch |
| `K` | `K_start` | 用来把起始 K 坐标转成线性索引；形参名容易让人误以为它本身是起点 |
| `thread_idx` | `thread_idx` | work-item 在线程组内的线性编号，范围为 0–511 |
| `params.mainloop` | `mainloop` | 真正的 A/B 全局地址、shape 和 stride |

调用前执行过：

```cpp
Tensor accumulators = partition_fragment_C(...);
clear(accumulators);
```

所以本 mainloop 的有效语义是：

```cpp
accumulators = 0;
for (每一个 K tile) {
  accumulators += A_tile * B_tile;
}
```

第二次传入同一个 `accumulators` 是为了符合 collective 的通用接口。当前 `xe_mma.hpp` 只对
`src_accum` 执行下面的编译期检查，后续没有读取它：

```cpp
static_assert(is_rmem<FrgTensorC>::value,
              "C tensor must be rmem resident.");
```

#### 8.1.2 `gA/gB` 与 `params.mainloop` 为什么必须同时存在？

`gA/gB` 由 identity tensor 切分而来。identity tensor 的“元素”是坐标，不是矩阵数据：

```text
cA(m,k,l) = 坐标 (m,k,l)
cB(n,k,l) = 坐标 (n,k,l)
```

假设当前 work-group 的 M tile 编号是 1、N tile 编号是 0，那么可以把它们近似理解为：

```cpp
gA(local_m, local_k, k_tile)
  -> 全局 A 坐标 (256 + local_m, 32*k_tile + local_k, batch)

gB(local_n, local_k, k_tile)
  -> 全局 B 坐标 (local_n, 32*k_tile + local_k, batch)
```

而真实数据指针保存在 mainloop 参数中：

```cpp
struct Params {
  TensorType<ElementA, StrideA> mA_mkl;
  TensorType<ElementB, StrideB> mB_nkl;
};
```

它们由 host 传来的 `ptr_A/ptr_B` 构造：

```cpp
auto mA_mkl = make_tensor(
    make_gmem_ptr(args.ptr_A),
    make_layout(make_shape(M,K,L), args.dA));

auto mB_nkl = make_tensor(
    make_gmem_ptr(args.ptr_B),
    make_layout(make_shape(N,K,L), args.dB));
```

因此一次真实加载由两部分共同决定：

```text
params.mainloop.mA_mkl：A 的基地址、矩阵范围和 stride
gA/tAgA：               这一次要加载的逻辑坐标
                         │
                         ▼
                 Xe 2D Block Load
```

CuTe 把“数据在哪里”和“这次取哪个坐标”拆开表达，是阅读这段代码时最重要的心智模型。

#### 8.1.3 `_`、切片和 `partition` 分别表示什么？

CuTe 表达式中的 `_` 表示保留整个 mode，或者暂时不固定这个 mode：

```cpp
make_coord(m_coord, _, l_coord)
// 固定 M tile 和 batch，保留 K tile 维

gA(_, _, 0)
// 取全部局部 M、全部局部 K，并选择第 0 个 K tile

tAgA(_, _, _, k_tile)
// 保留 thread/value 等内部 mode，选择当前 K tile
```

`partition_*()` 也不是在运行时分配内存或复制 Tensor。它主要根据静态 layout 返回一个视图，描述：

```text
这个 work-item / subgroup 应该看到哪些坐标；
这些值应该落到它的哪些寄存器位置。
```

大量 `auto` 对象本质上是指针、坐标和编译期 layout 的轻量组合；layout 计算通常会在优化后消失。

### 8.2 创建自动 2D copy 对象

```cpp
auto batch_idx = get<3>(blk_coord);

auto copy_a = get_block_2d_copy_A<GmemTiledCopyA>(
    TiledMma{}, mainloop.mA_mkl(_,_,batch_idx));

auto copy_b = get_block_2d_copy_B<GmemTiledCopyB>(
    TiledMma{}, mainloop.mB_nkl(_,_,batch_idx));
```

由于 `GmemTiledCopyA/B` 都是 `void`，工厂函数会走自动选择分支。copy 对象内部包含：

```text
global base pointer
matrix width
matrix height
pitch
当前 block x/y offset
block width/height/count
```

### 8.3 为 copy 和 DPAS 分别准备寄存器 fragment

```cpp
auto thr_copy_a = copy_a.get_slice(thread_idx);
auto thr_copy_b = copy_b.get_slice(thread_idx);

auto thr_mma = tiled_mma.get_slice(thread_idx);

// DPAS 希望看到的寄存器布局
auto tCrA = thr_mma.partition_sg_fragment_A(gA(_,_,0));
auto tCrB = thr_mma.partition_sg_fragment_B(gB(_,_,0));

// Xe 2D load 直接产生的寄存器布局
auto tArA = thr_copy_a.partition_sg_fragment_D(gA(_,_,0));
auto tBrB = thr_copy_b.partition_sg_fragment_D(gB(_,_,0));

// 每个 copy 对应的全局坐标
auto tAgA = thr_copy_a.partition_S(gA);
auto tBgB = thr_copy_b.partition_S(gB);
```

为什么同时需要 `tArA` 和 `tCrA`？因为硬件 block load 的返回布局不一定就是 DPAS operand 的最终布局，中间用 `reorder()` 做 subgroup 内寄存器重排。

这些变量可以先用下面的简化含义来记忆：

| 变量 | 内存位置 | 简化含义 |
|---|---|---|
| `tAgA` / `tBgB` | 坐标代理 | 当前 subgroup 的 A/B 源坐标 |
| `tArA` / `tBrB` | GRF | 2D load 原始返回布局中的 A/B 数据 |
| `tCrA` / `tCrB` | GRF | 已经转换成 DPAS operand 布局的 A/B 数据 |
| `accum` | GRF | 当前 work-item 持有的 FP32 结果 fragment |

对本配置，一个 subgroup 负责 `32x64x32`：

```text
A fragment：32*32 / 16 lanes = 每个 work-item 64 个 BF16
B fragment：64*32 / 16 lanes = 每个 work-item 128 个 BF16
accumulator：32*64 / 16 lanes = 每个 work-item 128 个 FP32
```

### 8.4 创建只预取、不返回寄存器数据的 copy

```cpp
auto prefetch_a = make_block_2d_prefetch(copy_a);
auto prefetch_b = make_block_2d_prefetch(copy_b);
```

`prefetch()` 没有 destination fragment。它只是发出 Xe 2D prefetch 提示，把未来 K tile 提前送入 cache。

### 8.5 原始 K 循环

核心代码就在 `xe_mma.hpp` 第 251–278 行：

```cpp
int prefetch_k = 0;

// PipelineStages == 2：先预取最前面的两个 K tile
for (; prefetch_k < DispatchPolicy::Stages; ++prefetch_k) {
  prefetch(prefetch_a, pAgA(_,_,_,prefetch_k));
  prefetch(prefetch_b, pBgB(_,_,_,prefetch_k));
}

for (int k_tile = 0;
     k_tile < k_tile_count;
     ++k_tile, ++prefetch_k) {

  barrier_arrive(ScopeWorkgroup);

  // Global memory / L1 → GRF copy fragment
  copy(copy_a, tAgA(_,_,_,k_tile), tArA);
  copy(copy_b, tBgB(_,_,_,k_tile), tBrB);

  // 继续把更远的 tile 预取进 L1
  if (prefetch_k < k_tile_count) {
    prefetch(prefetch_a, pAgA(_,_,_,prefetch_k));
    prefetch(prefetch_b, pBgB(_,_,_,prefetch_k));
  }

  // 2D load layout → DPAS operand layout
  reorder(tArA, tCrA);
  reorder(tBrB, tCrB);

  // 展开 4 x 4 x 2 个 DPAS atom，并累加到寄存器
  cute::gemm(tiled_mma, tCrA, tCrB, accum);

  barrier_wait(ScopeWorkgroup);
}
```

每次循环的完整数据路径为：

```text
Global A/B
   │
   ├── prefetch() ───────────────────────▶ L1 cache
   │
   └── Xe 2D block load ────────────────▶ copy fragment (GRF)
                                             │
                                          reorder()
                                             │
                                             ▼
                                       DPAS fragment (GRF)
                                             │
                                      cute::gemm / DPAS
                                             │
                                             ▼
                                      accumulator (GRF)
```

### 8.6 `copy(...)` 怎样发出一次真实的全局内存加载？

以 A 为例：

```cpp
copy(copy_a, tAgA(_,_,_,k_tile), tArA);
```

三个参数分别是：

```text
copy_a：硬件 2D load 描述，包含真实 base pointer、width、height 和 pitch
tAgA：  当前 K tile 的坐标
tArA：  接收 BF16 数据的寄存器 fragment
```

`copy_traits_xe_2d.hpp` 第 208–230 行的核心实现是：

```cpp
static_assert(is_counting_layout_v<SLayout>,
              "Source tensor must be a coordinate tensor.");
static_assert(is_rmem_v<DEngine>,
              "Destination tensor must be in registers.");

traits.template update_payload<DBits>(src.data().coord_);
Op::copy(traits.payload, &*dst.data());
```

可以直接翻译成：

```cpp
// 用 tAgA 中的坐标更新硬件消息的 x/y offset
update_2d_load_offset(current_A_coordinate);

// 使用 copy_a 中已有的 A 基地址、宽高和 pitch 发出加载
xe_2d_block_load(payload, tArA_registers);
```

本例自动选出的 A/B copy atom 分别落到底层的普通 2D load 与 VNNI 2D load；对应
`copy_xe_2d.hpp` 中的 `lsc_load_block2d` 内联 vISA。

### 8.7 `reorder(...)` 为什么不只是普通数组拷贝？

```cpp
reorder(tArA, tCrA);
reorder(tBrB, tCrB);
```

2D load 和 DPAS 分别规定了自己的 subgroup TV layout：

```text
(thread, value) -> matrix coordinate
```

`reorder()` 比较源、目标 TV layout，并回答两个问题：

```text
某个矩阵元素当前位于哪个 lane 的哪个寄存器？
DPAS 要求它位于哪个 lane 的哪个寄存器？
```

随后由 `reorder.hpp` 中的
`choose_xe_reorder_impl()` 选择 Xe subgroup 寄存器重排实现：

```cpp
auto impl = choose_xe_reorder_impl<SType, DType>(slayout, dlayout);
reorder_impl(impl, src, dst, slayout, dlayout);
```

这一步在 subgroup 的寄存器之间移动数据，不会把 A/B tile 写到 global memory，也没有经过 SLM。

### 8.8 `cute::gemm(...)` 怎样继续展开成 DPAS？

mainloop 中这一行：

```cpp
cute::gemm(tiled_mma, tCrA, tCrB, accum);
```

不是启动另一个 kernel，而是在当前 kernel、当前 subgroup 中计算已经位于 GRF 的 fragment。

`gemm.hpp` 首先把三 Tensor 形式转换成四 Tensor 形式：

```cpp
gemm(tiled_mma, tCrA, tCrB, accum);

// 等价于 D = A*B + C，其中 D 和 C 都是 accum
gemm(tiled_mma, accum, tCrA, tCrB, accum);
```

本例一个 subgroup tile 和一个 DPAS atom 的形状分别是：

```text
subgroup tile：32 x 64 x 32
DPAS atom：     8 x 16 x 16
```

所以一轮 work-group K tile 中，每个 subgroup 需要展开：

```text
M 方向：32 / 8  = 4
N 方向：64 / 16 = 4
K 方向：32 / 16 = 2

4 * 4 * 2 = 32 个 DPAS atom
```

概念循环如下：

```cpp
for (int kk = 0; kk < 2; ++kk) {
  for (int mm = 0; mm < 4; ++mm) {
    for (int nn = 0; nn < 4; ++nn) {
      dpas_8x16x16(
          accum[mm][nn],
          A_fragment[mm][kk],
          B_fragment[nn][kk],
          accum[mm][nn]);
    }
  }
}
```

真实代码会使用蛇形的 M/N 遍历来改善寄存器复用，而且循环由 `CUTE_UNROLL` 在编译期展开。
最终的 atom 调用进入 `mma_xe.hpp` 中
`XE_DPAS_TT<8,float,bfloat16_t>::fma()`，发出 `dpas.bf.bf.8.8` 内联 vISA。

一条 DPAS 由整个 16-lane subgroup 协作执行，不是每个 work-item 各自计算完整的
`8x16x16` 矩阵乘法。

### 8.9 用普通循环重写这次 mainloop 调用

去掉 CuTe 的类型和 layout 表达后，可以用下面的伪代码建立整体心智模型：

```cpp
// 每个 work-item 实际只持有整个输出 tile 的一部分。
float accum[128] = {0};

// PipelineStages == 2：先把最前面的 K tile 提示到 L1。
prefetch_A_B_tile(0);
prefetch_A_B_tile(1);

for (int k_tile = 0; k_tile < ceil_div(K, 32); ++k_tile) {
  // 每个 16-lane subgroup 协作加载自己的 A[32,32]、B[64,32]。
  xe_block2d_load_A_to_registers(
      A_base_pointer,
      coordinates_from_gA(k_tile),
      copy_layout_A_registers);

  xe_block2d_vnni_load_B_to_registers(
      B_base_pointer,
      coordinates_from_gB(k_tile),
      copy_layout_B_registers);

  prefetch_A_B_tile(k_tile + 2);

  // Load 返回布局 -> DPAS 要求的布局。
  subgroup_reorder(copy_layout_A_registers,
                   dpas_layout_A_registers);
  subgroup_reorder(copy_layout_B_registers,
                   dpas_layout_B_registers);

  // 计算当前 32-wide K tile，并继续累加到同一组 FP32 寄存器。
  for (int kk = 0; kk < 2; ++kk) {
    for (int mm = 0; mm < 4; ++mm) {
      for (int nn = 0; nn < 4; ++nn) {
        dpas_8x16x16(accum,
                     dpas_layout_A_registers,
                     dpas_layout_B_registers);
      }
    }
  }
}
```

因此整次调用的数据流可以固定记成：

```text
gA/gB（当前 tile 的坐标）
             +
params.mainloop（真实指针、shape、stride）
             │
             ▼
Xe 2D Block Load
             │
             ▼
tArA / tBrB（load layout，GRF）
             │
             ▼
subgroup reorder
             │
             ▼
tCrA / tCrB（DPAS layout，GRF）
             │
             ▼
cute::gemm → 4x4x2 个 DPAS atom
             │
             ▼
accumulators（每个 work-item 128 个 FP32）
             │
             ▼
后续 epilogue 执行 alpha*acc + beta*C 并写回 D
```

### 8.10 `PipelineStages=2` 不是什么？

这里的 stage 不是 CUDA CUTLASS 中常见的“两份 shared-memory buffer”。从源码可以直接看出：

- A 只有一份 `tArA` copy fragment 和一份 `tCrA` DPAS fragment。
- B 也只有一份。
- `Stages` 只控制提前多少个 K block 发出 L1 prefetch。
- 当前 tile 的 load、reorder、DPAS 仍在同一轮循环中完成。

因此更准确的名字是“L1 prefetch distance = 2”，不是“2-stage SLM double buffering”。

### 8.11 为什么有 barrier，但没有 shared local memory？

这里使用 split work-group barrier：

```cpp
barrier_arrive(ScopeWorkgroup);
// load + prefetch + reorder + DPAS
barrier_wait(ScopeWorkgroup);
```

它用于让 32 个 subgroup 在每轮计算阶段保持松散同步；它不是在保护 SLM 中的 A/B tile，因为本 mainloop 根本没有把 A/B 放入 SLM。

## 9. 这个 kernel 明确不使用 SLM/shared memory

证据有三处：

1. `xe_gemm.hpp` 第 101 行：

   ```cpp
   static constexpr int SharedStorageSize = 0;
   ```

2. `xe_mma.hpp` 中没有 A/B shared-memory tensor，也没有 global-to-SLM copy。

3. 数据直接由 Xe 2D block load 从 global/L1 进入 GRF。

它和 CUDA `sgemm_1.cu` 的核心差异可以先浓缩成：

```text
CUDA sgemm_1:
Global → Shared Memory → registers → scalar FMA

BMG 00_bmg_gemm:
Global → L1 → 2D block load → GRF → reorder → DPAS
```

这里的 `smem_buf` 参数仍由通用启动包装器传进来，是因为所有 CUTLASS kernel 共用接口；对本实例动态 scratch size 为 0。

## 10. 硬件 load、DPAS 和 store 分别是什么代码？

### 10.1 A/B load

`copy_xe_2d.hpp` 中：

```cpp
XE_LOAD_2D::copy(...)
  → lsc_load_block2d ... nn

XE_LOAD_2D_VNNI::copy(...)
  → lsc_load_block2d ... nt
```

它们是 subgroup cooperative 指令：16 个 work-item 合作接收一个二维 block，而不是每个 work-item 各写一个标量 global load 循环。

### 10.2 DPAS

`mma_xe.hpp` 中：

```cpp
XE_DPAS_TT<8,float,bfloat16_t>::fma(...)
  → dpas.bf.bf.8.8
```

`cute::gemm(tiled_mma, ...)` 根据 TiledMMA 的 layout 展开 atom 迭代，并最终调用这个 `fma()`。

### 10.3 D store

默认 FP32 epilogue tile 是 `(8,16)`，row-major D 自动选择的 store atom 为：

```cpp
XE_STORE_2D<32, 8, 16>
```

底层对应：

```asm
lsc_store_block2d.ugm ...
```

每个 subgroup 对自己的 `32x64` 输出区域执行 `4x4` 个 `(8x16)` store tile。

## 11. Epilogue 到底做了什么？

外层 kernel 完成 K 循环后，调用
`xe_epilogue.hpp` 的
`CollectiveEpilogue::operator()`。

本例语义是：

```text
D = alpha * accumulator + beta * C
```

### 11.1 默认参数走 identity fast path

命令行默认：

```text
alpha = 1
beta  = 0
```

`xe_callbacks.hpp::is_identity()` 检查到这个组合后，`xe_epilogue.hpp` 第 354–394 行走快速路径：

```cpp
if (fusion_callbacks.is_identity()) {
  // accumulator float → D float，并调整为 store layout
  reorder(accumulator_fragment, d_store_fragment);
  copy(copy_d, d_store_fragment, global_D_tile);
  return;
}
```

因此默认运行时：

- 不加载 C。
- 不执行通用 visitor tree。
- accumulator 重排后直接用 Xe 2D store 写 D。

### 11.2 非默认 alpha/beta 走完整路径

当 `alpha != 1` 或 `beta != 0` 时，第 397–484 行会：

1. 如果 beta 需要 C，则用 Xe 2D load 读取 C。
2. 把 C 的 copy layout reorder 成计算 layout。
3. callback 对 accumulator vector 执行 `alpha*acc + beta*C`。
4. 把结果 reorder 成 D store layout。
5. 用 Xe 2D block store 写回。

## 12. 边界支持和对齐限制

这个 kernel 的 `M/N/K` **不要求**分别是 `256/256/32` 的整数倍。Xe 2D block message 会：

- 对越界 load 返回 0。
- 抑制越界 store。
- 因此支持 M/N 边缘 tile 和最后一个不完整的 K tile。

仓库 CMake 甚至测试了：

```text
M=4, N=8, K=8, L=2
```

但是 `can_implement()` 仍要求 2D message 的行宽、pitch 和 batch base 满足对齐。

### 12.1 本例 row-major layout 的实际要求

mainloop 对 A/B 要求至少 128-bit 对齐粒度。BF16 每个元素 16 bit，因此是 8 个元素：

```text
A 的连续 K 维：K % 8 == 0
B 的连续 N 维：N % 8 == 0
```

C/D 是 FP32，128 bit 对应 4 个元素：

```text
C/D 的连续 N 维：N % 4 == 0
```

因为 B 已要求 `N % 8 == 0`，它会覆盖 C/D 的 N 对齐要求。

当 `L > 1` 时，每个 batch 起点还要求 512-bit 对齐：

```text
A: (M*K) % 32 == 0      // 32 个 BF16 = 64 bytes
B: (N*K) % 32 == 0
C: (M*N) % 16 == 0      // 16 个 FP32 = 64 bytes
D: (M*N) % 16 == 0
```

硬件 block-2D payload 对基址、width 和 pitch 也有要求；`DeviceAllocation` 提供合适的基址对齐，而 stride 检查保证 packed row 的必要对齐。

如果 shape 不满足这些条件，应看同目录的
`00_bmg_gemm_padded.cpp`。它会给行和 batch 间距补 padding，而不是改变 GEMM 数学尺寸。

## 13. 用一个具体问题走完整流程

假设：

```text
M = 512
N = 512
K = 96
L = 1
alpha = 1
beta  = 0
```

### 13.1 Grid

```text
M tiles = ceil_div(512,256) = 2
N tiles = ceil_div(512,256) = 2
L tiles = 1

总 work-group 数 = 2 * 2 * 1 = 4
```

每个 work-group 512 个 work-item，也就是 32 个 16-lane subgroup。

### 13.2 Mainloop

```text
K tiles = ceil_div(96,32) = 3
```

每个 work-group：

1. 先预取 K tile 0 和 1。
2. 第 0 轮 load tile 0，同时预取 tile 2，然后 DPAS。
3. 第 1 轮 load tile 1，然后 DPAS。
4. 第 2 轮 load tile 2，然后 DPAS。
5. accumulator 交给 epilogue。

### 13.3 Epilogue

因为 `alpha=1,beta=0`，直接走 identity fast path，把 FP32 accumulator 通过 2D store 写到 D，不读取 C。

## 14. 与 CUDA/CuTe `sgemm_1.cu` 的逐项比较

这里比较的是两份代码的实现方式，不应直接比较峰值性能：一份是教学用 FP32 CUDA-core SGEMM，另一份是 Intel BMG 上面向 BF16 XMX/DPAS 的 kernel。

| 项目 | CUDA/CuTe `sgemm_1.cu` | SYCL-TLA `00_bmg_gemm.cpp` 实例 |
|---|---|---|
| 目标硬件 | NVIDIA CUDA GPU | Intel Xe2/BMG（如 Arc B580） |
| 本机 4070 SUPER | 可以编译运行 | 不能执行 |
| 输入类型 | FP32 A/B | BF16 A/B |
| 累加/输出 | FP32/FP32 | FP32/FP32 |
| 计算单元 | CUDA core 标量 FMA | XMX DPAS |
| 最底层计算 atom | 普通 `a*b+c` | `XE_DPAS_TT<8,...>`，`8x16x16` |
| work-group/CTA tile | `128x128x8` | `256x256x32` |
| 线程数 | 256 CUDA threads | 512 work-items |
| 子组 | 8 个 32-lane warp | 32 个 16-lane subgroup |
| 每线程 accumulator | `8x8 = 64` FP32 | 128 FP32 |
| A/B 数据路径 | Global → shared → registers | Global → L1 → 2D load → GRF |
| Shared/SLM | A/B 共约 8 KiB（NT 配置） | 0 bytes |
| 数据复用 | CTA 经 shared memory 共享 A/B | subgroup 寄存器持有；重复请求主要由 cache 服务 |
| Pipeline | 单缓冲；load、同步、算、同步 | 提前 2 个 K tile 做 L1 prefetch |
| 同步 | 每个 K tile 两次 `__syncthreads()` | split work-group barrier arrive/wait |
| 全局加载 | CuTe 普通 thread-partitioned copy | subgroup cooperative Xe 2D message |
| B 的计算布局 | shared-memory layout | 2D VNNI load + register reorder |
| 边缘 tile | 没有 predication，调用者需满足 tile 整除 | 2D message 处理 OOB，但仍有 stride 对齐要求 |
| Epilogue | `axpby(alpha,acc,beta,C)` | Xe collective epilogue；默认 identity fast path |
| Kernel 组织 | 一个 `__global__ gemm_device()` 中直接写完 | adapter + `xe_gemm` + `xe_mma` + `xe_epilogue` |
| 主要用途 | 教学：理解 tiling/shared-memory GEMM | 展示 CUTLASS 3 collective 在 Intel BMG 上的实际实现 |

### 14.1 CUDA `sgemm_1` 的 mainloop

它的核心是：

```cpp
for (int k_tile = 0; k_tile < K_TILE_MAX; ++k_tile) {
  copy(gA_tile, sA);             // global → shared
  copy(gB_tile, sB);

  cp_async_fence();
  cp_async_wait<0>();
  __syncthreads();

  gemm(tCsA, tCsB, tCrC);       // shared → registers → scalar FMA

  __syncthreads();
}
```

数据复用依赖 shared memory：一个 CTA 的线程先共同装入 A/B tile，再从 shared memory 反复读取。

### 14.2 BMG kernel 的 mainloop

它的核心是：

```cpp
prefetch(future_A_B_tiles_to_L1);

for (int k_tile = 0; k_tile < k_tile_count; ++k_tile) {
  copy(block2d_A_B_to_GRF);
  prefetch(next_A_B_tile_to_L1);
  reorder(copy_fragment, dpas_fragment);
  cute::gemm(dpas, A_fragment, B_fragment, accumulator);
}
```

这里绕开 SLM，利用 Xe 的二维消息和大 GRF，让每个 subgroup 直接获取适合 DPAS 的连续数据块。

### 14.3 两者“最底层代码”也不同

CUDA 版本中，`gemm(tCsA,tCsB,tCrC)` 可理解为展开后的：

```cpp
for (k)
  for (m)
    for (n)
      accum(m,n) += a(m,k) * b(n,k);
```

BMG 版本中的 `cute::gemm(tiled_mma,...)` 则展开为多个 `8x16x16` DPAS atom，最后进入内联 vISA `dpas.bf.bf.8.8`。所以二者不仅 launch API 不同，真正执行乘加的硬件路径也不同。

## 15. 本机编译与运行验证

### 15.1 当前机器的设备事实

当前机器是 RTX 4070 SUPER。执行 oneAPI 的：

```bash
/opt/intel/oneapi/compiler/2026.0/bin/sycl-ls
```

结果为：

```text
No platforms found - run with '--verbose' to get more details.
```

也就是说，本机没有可供 oneAPI 使用的 Intel BMG/Xe 设备。

更重要的是，这颗 kernel 本身包含：

- `SYCL_INTEL_TARGET` 条件下才启用的 Xe 2D copy。
- Intel `lsc_load_block2d` / `lsc_store_block2d` 内联 vISA。
- Intel `dpas` 内联 vISA。
- 固定 16-lane subgroup 的布局假设。

因此它不是能直接落到 NVIDIA 后端的通用 SYCL GEMM。即使 SYCL-TLA 仓库还有 NVIDIA SYCL 验证代码，也不能把这一个 BMG 偏特化直接拿到 4070 上执行。

### 15.2 实际执行过的 AOT 配置

使用 oneAPI 2026.0 和 B580 AOT target：

```bash
cmake -S sycl-tla \
  -B /tmp/codex-sycl-tla-bmg-build-20260807 \
  -G Ninja \
  -DCMAKE_C_COMPILER=/opt/intel/oneapi/compiler/2026.0/bin/icx \
  -DCMAKE_CXX_COMPILER=/opt/intel/oneapi/compiler/2026.0/bin/icpx \
  -DCUTLASS_ENABLE_SYCL=ON \
  -DDPCPP_SYCL_TARGET=intel_gpu_bmg_g21 \
  -DCUTLASS_ENABLE_TESTS=OFF \
  -DCUTLASS_ENABLE_PROFILER=OFF \
  -DCUTLASS_ENABLE_TOOLS=OFF \
  -DCUTLASS_ENABLE_BENCHMARKS=OFF \
  -DCUTLASS_ENABLE_EXAMPLES=ON

cmake --build /tmp/codex-sycl-tla-bmg-build-20260807 \
  --target 00_bmg_gemm -j8
```

结果分成两部分：

```text
[8/9] Building CXX object .../00_bmg_gemm.cpp.o       成功
[9/9] Linking CXX executable .../00_bmg_gemm          失败
```

`00_bmg_gemm.cpp.o` 已生成，说明这份 translation unit 及其模板实例化通过了 DPC++ 前端编译。最终 BMG device image 的 AOT link 失败，原因是本机 oneAPI 安装缺少/找不到设备工具：

```text
ocloc tool could not be found and is required for AOT compilation
llvm-foreach: No such file or directory
```

其中仓库源码本身没有产生 C++ 或模板编译错误；但由于 AOT device link 没有完成，也不能把它描述成“完整可执行文件构建成功”。

### 15.3 在真正的 Intel Arc B580 上运行

安装完整 oneAPI compiler、Intel Compute Runtime 和 `ocloc` 后：

```bash
source /opt/intel/oneapi/setvars.sh

export SYCL_PROGRAM_COMPILE_OPTIONS="-ze-opt-large-register-file"
export IGC_VISAOptions="-perfmodel"
export IGC_VectorAliasBBThreshold=10000
export IGC_ExtraOCLOptions="-cl-intel-256-GRF-per-thread"

cmake -S sycl-tla -B build-bmg -G Ninja \
  -DCUTLASS_ENABLE_SYCL=ON \
  -DDPCPP_SYCL_TARGET=intel_gpu_bmg_g21 \
  -DCUTLASS_ENABLE_BENCHMARKS=OFF

cmake --build build-bmg --target 00_bmg_gemm -j
```

先用较小问题验证：

```bash
./build-bmg/examples/00_bmg_gemm/00_bmg_gemm \
  --m=256 --n=256 --k=256 --l=1 \
  --iterations=10 --verify=1
```

再运行源码默认规模：

```bash
./build-bmg/examples/00_bmg_gemm/00_bmg_gemm \
  --m=5120 --n=4096 --k=4096 --l=1 \
  --iterations=100 --verify=1
```

## 16. 建议的源码阅读顺序

如果目标是学习“kernel 是怎么写的”，建议按下面顺序，而不是从所有模板定义同时看：

1. `00_bmg_gemm.cpp` 第 342–433 行：记住本实例的具体类型和 tile。
2. `xe_gemm.hpp` 第 200–277 行：看一个 work-group 怎样建立坐标、accumulator，并调用 mainloop/epilogue。
3. `xe_mma.hpp` 第 171–279 行：重点看 fragment、prefetch 和 K 循环。
4. `mma_traits_xe.hpp` 第 66–96 行：看一个 DPAS atom 怎样把 A/B/C 分到 16 lanes。
5. `mma_xe.hpp` 第 89–136 行：看最终 `dpas` 内联指令。
6. `copy_xe_2d.hpp` 第 74–200 行：看最终 block load/store 内联指令。
7. `xe_epilogue.hpp` 第 354–484 行：看默认快速路径和完整 alpha/beta 路径。
8. 最后再回头看 `gemm_universal_adapter.h`，理解 host launch 包装。

## 17. 一句话总结这颗 kernel

这颗 kernel 让一个 512-work-item 的 work-group 负责 `256x256` 输出 tile；32 个 16-lane subgroup 各自通过 Xe 2D message 把 `32x64x32` 所需的 BF16 A/B 数据从 global/L1 拉进 GRF，重排成 DPAS 布局，用 `4x4x2` 个 `8x16x16` DPAS atom 完成一轮 K 计算，最后通过 Xe collective epilogue 把 FP32 accumulator 写回 D，全程不使用 SLM。
