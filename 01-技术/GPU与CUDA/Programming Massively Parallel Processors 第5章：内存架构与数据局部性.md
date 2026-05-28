# Programming Massively Parallel Processors 第5章：内存架构与数据局部性

> 基于 *Programming Massively Parallel Processors: A Hands-on Approach (4th Edition)* 第 5 章内容重写。  
> 目标是把原书第 5 章关于内存层次、数据局部性、tiling、共享内存矩阵乘法和 occupancy 之间关系讲清楚。

## 1. 本章定位

如果说第 2、3 章主要在解决：

> 怎样把问题正确地映射到 CUDA 线程上？

那么第 5 章开始真正进入 CUDA 性能优化的核心：

> 为什么程序已经并行了，却还是不够快？

这章给出的核心答案是：

> 很多时候，瓶颈不在算力，而在数据移动。

也就是说，GPU 跑不快，往往不是因为没有足够多的算术单元，而是因为线程总在等待数据从慢内存里被送到计算单元附近。

本章真正要你建立的能力是：

1. 用“每读一个字节做了多少计算”来判断 kernel 是否容易被内存拖住。
2. 理解 CUDA 中不同内存类型的作用、可见性、速度和容量差异。
3. 学会识别数据重用，并用 tiling + shared memory 把这种重用变成真实的性能收益。
4. 明白寄存器和共享内存虽然快，但它们不是无限资源，使用过量会影响 occupancy。

一句话总结本章：

> 不是“线程多就一定快”，而是“数据是否被高效地搬运和复用”决定了很多 CUDA kernel 的上限。

---

## 2. 5.1 Importance of Memory Access Efficiency：为什么访存效率会直接卡住性能

### 2.1 用朴素矩阵乘法引出问题

书里先拿第 3 章的朴素矩阵乘法 kernel 开刀。  
最重要的执行部分是点积循环：

```c
for (int k = 0; k < Width; ++k) {
    Pvalue += M[row * Width + k] * N[k * Width + col];
}
```

在这个循环里，每次迭代会做：

1. 从 global memory 读一个 `M` 元素
2. 从 global memory 读一个 `N` 元素
3. 做一次浮点乘法
4. 做一次浮点加法

也就是说：

- 2 次浮点操作
- 对应读取 2 个 `float`
- 每个 `float` 4 字节
- 总共 8 字节

于是计算与全局内存访问的比率是：

```text
2 FLOP / 8 B = 0.25 FLOP/B
```

书里把这个量称为：

> compute to global memory access ratio

它在别的资料里也常叫：

- arithmetic intensity
- computational intensity

### 2.2 这个比率为什么这么重要

这个比率告诉你：

> 每从 global memory 取 1 字节数据，程序到底做了多少计算。

如果这个比率很低，说明程序很可能是“数据刚读进来就用一下，然后又继续去等下一批数据”，这类程序很容易成为：

> memory-bound program

也就是性能上限被内存带宽卡住，而不是被计算单元卡住。

### 2.3 书里的 A100 示例

书中用 A100 做了一个很有冲击力的估算。

假设：

- 峰值 global memory 带宽约 `1555 GB/s`
- 朴素矩阵乘法的计算强度是 `0.25 FLOP/B`

那么内存带宽所能支撑的单精度吞吐上限是：

```text
1555 * 0.25 = 388.75 GFLOPS
```

约等于：

```text
389 GFLOPS
```

而 A100 的单精度峰值吞吐远高于这个数字。  
这说明什么？

说明即使算术单元很强，这个 kernel 也根本喂不饱它们。  
它被 global memory 的供数速度限制住了。

### 2.4 memory-bound 的直觉

如果一个线程做一次乘加前，得先花大量时间等内存把数据送来，那么：

- 真正慢的不是乘法和加法
- 真正慢的是取数

所以 CUDA 优化里最常见的一个问题不是：

> 我怎么让线程算得更多？

而是：

> 我怎么让每次从 global memory 取回来的数据被多用几次？

### 2.5 Roofline Model：用图看“算力上限”和“带宽上限”

书里专门提到了 Roofline Model。  
你可以先把它理解成一张“性能上限图”：

```mermaid
flowchart TD
    A["横轴: Arithmetic Intensity (FLOP/B)"] --> B["越往右: 每读 1 字节做的计算越多"]
    C["纵轴: Throughput (GFLOPS)"] --> D["越往上: 实际计算吞吐越高"]
    E["带宽限制斜线"] --> F["低计算强度程序容易贴着它"]
    G["算力上限横线"] --> H["高计算强度程序更可能贴着它"]
```

Roofline 的核心思想是：

- 如果计算强度低，程序更容易 memory-bound
- 如果计算强度高，程序更可能 compute-bound

所以提升性能的一条核心路就是：

> 提高 arithmetic intensity，也就是让每一次 global memory 访问贡献更多计算。

### 2.6 朴素矩阵乘法想跑到计算上限有多难

书里还举了一个反推例子。  
如果想充分利用 A100 的大致单精度峰值吞吐，那么需要的强度会是：

```text
19500 / 1555 ≈ 12.5 FLOP/B
```

这意味着：

- 每读取 4 字节的一个 `float`
- 你大约要做 50 次浮点操作

而朴素矩阵乘法只有：

```text
0.25 FLOP/B
```

这差距非常大。  
于是就逼着我们去想：

> 是否有办法减少 global memory 访问次数？

第 5 章给出的答案就是：

> 用 tiling 提高数据重用。

---

## 3. 5.2 CUDA Memory Types：CUDA 里到底有哪些内存，它们各自有什么用

### 3.1 总体图景

CUDA 设备里并不只有一种内存。  
不同内存类型在：

- 可见性
- 速度
- 容量
- 生命周期
- 适合存什么数据

这些方面都不同。

可以先粗略记成这样：

```mermaid
flowchart TD
    A["Registers"] --> A1["最快, 每线程私有, 很小"]
    B["Shared Memory"] --> B1["很快, 每 block 共享, 片上"]
    C["Constant Memory"] --> C1["只读, 适合广播式访问"]
    D["Global Memory"] --> D1["大, 全局可见, 但慢"]
    E["Local Memory"] --> E1["线程私有语义, 但常走慢路径"]
```

### 3.2 Global Memory

global memory 是我们最早接触的 CUDA 设备内存。

特点：

- host 可读写
- device 也可读写
- 所有线程都能访问
- 容量大
- 访问延迟高

它的优势是：

- 能装下大数据
- 生命周期足够长
- 适合作为输入输出主存储

它的劣势是：

- 访问慢
- 如果大量重复读取同一份数据，会浪费大量带宽

### 3.3 Constant Memory

constant memory 的关键特征是：

- host 可写
- device 只读
- 对“很多线程读同一个常量地址”的场景很友好

它适合存：

- 小型常量参数
- 固定卷积核
- 在 kernel 执行期间不变的查找表

书里提到目前常量内存总量通常有大小限制，例如 `65536` 字节级别。  
所以它不是拿来放大输入数据的，而是拿来放“小而热”的只读数据。

### 3.4 Local Memory

local memory 是最容易误解的名字之一。

它的“local”指的是：

- 逻辑作用域上属于某个线程私有

而不是：

- 物理上离线程近

书里明确指出：

> local memory 实际上放在 global memory 中，访问延迟与 global memory 类似。

它常用于存放：

- 自动数组变量
- 溢出的寄存器
- 线程调用栈中的某些内容

所以：

> local memory 的私有性不代表高性能。

### 3.5 Registers

寄存器是最接近执行单元的高速存储之一。

特点：

- 每线程私有
- 访问非常快
- 并行带宽极高
- 容量很有限

kernel 中很多自动标量变量，通常会优先落到寄存器，比如：

```c
int tx = threadIdx.x;
int ty = threadIdx.y;
float Pvalue = 0.0f;
```

为什么寄存器这么重要？

1. 寄存器访问通常比 global memory 快很多
2. 算术指令天然就是围绕寄存器操作数设计的
3. 放在寄存器里的值不再消耗 off-chip global memory 带宽

### 3.6 Shared Memory

shared memory 是本章最关键的内存类型。

特点：

- 位于片上
- 比 global memory 快得多
- 一个 block 内所有线程共享
- 由程序员显式管理

你可以把 shared memory 理解成：

> 一个线程块自己的片上工作台。

它特别适合：

- block 内线程协作加载数据
- 存放会被 block 内多个线程反复使用的数据
- 作为 tiling 的承载空间

### 3.7 Registers 和 Shared Memory 的关键差异

两者都在片上，都很快，但用途不同：

| 类型 | 作用域 | 典型用途 |
| --- | --- | --- |
| Registers | 单线程私有 | 标量临时变量、局部中间结果 |
| Shared Memory | 整个 block 共享 | 线程协作、数据复用、tile 缓存 |

简单记忆：

- 寄存器强调“私有且快”
- 共享内存强调“共享且快”

### 3.8 从现代处理器视角理解内存差异

书里还从更底层的角度讲了为什么寄存器和共享内存更快。

#### 寄存器快的原因

算术指令的操作数通常天然来自寄存器。  
比如概念上：

```text
fadd r1, r2, r3
```

这意味着：

- 不需要额外的 load 指令把值搬进 ALU
- 取值和计算路径都很短

#### global memory 慢的原因

如果操作数在 global memory 中，通常需要先做 load：

```text
load r2, [addr]
fadd r1, r2, r3
```

这就多了：

- 一次内存访问
- 更长的等待
- 更多指令吞吐消耗

#### shared memory 的位置

shared memory 虽然也需要显式 load/store，但因为它在片上：

- 延迟远低于 global memory
- 带宽也高得多

所以：

- 它没有寄存器那么“零摩擦”
- 但远比 global memory 友好

### 3.9 变量声明与内存类型的对应

书里给了一个非常实用的表，这里把核心意思提炼出来：

| 声明方式 | 典型内存 | 作用域 | 生命周期 |
| --- | --- | --- | --- |
| 自动标量变量 | Register | 线程 | grid 执行期间 |
| 自动数组变量 | Local Memory | 线程 | grid 执行期间 |
| `__shared__` | Shared Memory | block | grid 执行期间 |
| `__device__` | Global Memory | 全 grid 可见 | 整个应用 |
| `__constant__` | Constant Memory | 全 grid 可见 | 整个应用 |

### 3.10 自动标量变量和自动数组变量不要混

书里特意区分了两类自动变量：

#### 自动标量变量

例如：

```c
int tx;
float sum;
```

通常进寄存器。

#### 自动数组变量

例如：

```c
float tmp[16];
```

通常不会进寄存器，而会进入 local memory，除非编译器能做一些特殊优化。

这意味着：

> kernel 里随手写一个数组，性能后果可能和你想象的完全不同。

### 3.11 `__shared__`

如果变量声明前加上：

```c
__shared__
```

它就进入 shared memory。

特点是：

- block 内所有线程看到的是同一个版本
- 每个 block 会有自己独立的一份
- kernel 结束后失效

### 3.12 `__constant__`

如果变量声明前加上：

```c
__constant__
```

它进入 constant memory。

特点是：

- 所有 grid / block / thread 看到的是同一份
- 生命周期覆盖整个应用执行
- kernel 内不能修改

### 3.13 `__device__`

单独使用：

```c
__device__
```

通常表示全局设备变量，放在 global memory。

它适合：

- 不同 kernel 调用间共享状态
- host 与 device 之间传递持久设备侧数据

但要注意：

> 跨 block 协作不能只靠“大家都能看见一个 global 变量”就自动成立，  
> 同步和一致性依然是大问题。

### 3.14 一个很实用的总结

你可以先记住这句话：

> Global memory 容量大但慢，register/shared memory 快但小，  
> 优化的本质就是把真正热的数据尽量留在更快的层次里。

---

## 4. 5.3 Tiling for Reduced Memory Traffic：为什么 tiling 能显著减少 global memory 流量

### 4.1 本章最核心的优化思想

tiling 的一句话定义：

> 把原始大数据切成较小子块，让每个 block 在一个阶段里只关注其中一小块，并把这小块放入 shared memory 反复使用。

关键不只是“切块”，而是：

- 这块数据要能放进 shared memory
- 这一阶段里它要被多个线程重复使用

### 4.2 为什么朴素矩阵乘法浪费访存

考虑一个小例子，`P = M x N`，每个线程算一个 `P[row,col]`。

block 中相邻线程会出现大量重叠读取：

- 同一行的多个输出元素会重复读 `M` 的同一行片段
- 同一列的多个输出元素会重复读 `N` 的同一列片段

也就是说：

> 同一 block 内线程需要的数据高度重叠，  
> 但朴素写法让它们各自去 global memory 重新读一遍。

这就是浪费。

### 4.3 小例子：`2 x 2` block 算一块输出

书里用一个很小的矩阵乘法例子来解释：

- 输出块里有 4 个线程
- 4 个线程各算一个输出元素

这些线程在访问 `M` 和 `N` 时，会对同样的输入元素产生重叠需求。

例如：

- `thread(0,0)` 和 `thread(0,1)` 都会访问 `M` 的同一行
- `thread(0,1)` 和 `thread(1,1)` 都会访问 `N` 的同一列

这说明这些输入值天然适合在 block 内共享。

### 4.4 tiling 的基本动作

tiling 的执行流程可以概括成：

```mermaid
flowchart LR
    A["每个 block 确定自己负责的输出 tile"] --> B["所有线程协作把一块 M tile 读到 shared memory"]
    B --> C["所有线程协作把一块 N tile 读到 shared memory"]
    C --> D["在 shared memory 中做这一阶段的部分点积"]
    D --> E["同步"]
    E --> F["进入下一 phase, 加载下一对 tile"]
```

### 4.5 为什么叫 phase

因为完整的点积太长，无法一次把所有输入都搬到 shared memory。

所以我们把计算切成多个阶段：

- 每个阶段只处理一对 tile
- 一个阶段完成一部分乘加累积
- 多个阶段加起来才得到最终输出元素

书里把这种做法解释成：

> 把原来的长循环分成多个 phase，每个 phase 聚焦于一小段输入数据

### 4.6 “局部性”在这里是什么意思

书里强调，tiling 之所以有效，是因为它把程序的访问行为变得更“局部”：

- 一小段时间内反复使用一小块数据
- 于是这块数据值得被放到快速但小的 shared memory 中

这就是数据局部性。

### 4.7 bandwidth 减少比例为什么和 tile 宽度相关

假设 tile 大小是 `T x T`。

那么一块输入数据被搬到 shared memory 后，通常可以被 block 内多个线程重复使用。  
对于矩阵乘法，书里给出的结论是：

> global memory 访问量大约能减少到原来的 `1 / T`

例如：

- `T = 2`，可减少为原来的 `1/2`
- `T = 16`，可减少为原来的 `1/16`
- `T = 32`，可减少为原来的 `1/32`

这正是 tiling 在矩阵乘法里极其有效的原因。

---

## 5. 5.4 A Tiled Matrix Multiplication Kernel：共享内存版矩阵乘法到底怎么写

### 5.1 tiled matmul 的核心数据结构

一个典型的 tiled 矩阵乘法会在 shared memory 中声明两块 tile：

```c
__shared__ float Mds[TILE_WIDTH][TILE_WIDTH];
__shared__ float Nds[TILE_WIDTH][TILE_WIDTH];
```

它们分别缓存：

- 当前 phase 需要的 `M` 子块
- 当前 phase 需要的 `N` 子块

### 5.2 一个教学版 tiled matmul kernel

下面这个版本与书中主线一致：

```c
#define TILE_WIDTH 16

__global__ void matrixMulKernel(const float *M,
                                const float *N,
                                float *P,
                                int Width) {
    __shared__ float Mds[TILE_WIDTH][TILE_WIDTH];
    __shared__ float Nds[TILE_WIDTH][TILE_WIDTH];

    int tx = threadIdx.x;
    int ty = threadIdx.y;
    int bx = blockIdx.x;
    int by = blockIdx.y;

    int Row = by * TILE_WIDTH + ty;
    int Col = bx * TILE_WIDTH + tx;

    float Pvalue = 0.0f;

    for (int ph = 0; ph < Width / TILE_WIDTH; ++ph) {
        Mds[ty][tx] = M[Row * Width + ph * TILE_WIDTH + tx];
        Nds[ty][tx] = N[(ph * TILE_WIDTH + ty) * Width + Col];

        __syncthreads();

        for (int k = 0; k < TILE_WIDTH; ++k) {
            Pvalue += Mds[ty][k] * Nds[k][tx];
        }

        __syncthreads();
    }

    P[Row * Width + Col] = Pvalue;
}
```

### 5.3 `Row` 和 `Col` 还是老朋友

虽然现在是 tiled 版本，但每个线程仍然对应一个输出元素：

```c
int Row = by * TILE_WIDTH + ty;
int Col = bx * TILE_WIDTH + tx;
```

这和第 3 章的二维映射完全一致。  
新增加的只是：

- 线程不再直接从 global memory 做完整点积
- 而是按 phase 协作加载输入 tile

### 5.4 每个 phase 里线程做了什么

一个 phase 里，每个线程做三件事：

1. 从 global memory 取一个 `M` 元素到 `Mds`
2. 从 global memory 取一个 `N` 元素到 `Nds`
3. 使用这两个 shared memory tile 完成本 phase 的部分乘加

所以：

- block 内所有线程一起把 tile 填满
- 然后每个线程沿 `k` 遍历 shared memory 做部分点积

### 5.5 为什么必须有第一个 `__syncthreads()`

```c
__syncthreads();
```

放在加载 tile 之后，是因为：

> 某个线程要使用的 `Mds` 或 `Nds` 元素，可能是别的线程刚写进去的。

如果没有这个同步：

- 有的线程可能还没写完
- 另一些线程已经开始读

结果就是读到未初始化或旧数据。

书里把这种关系称为：

> read-after-write dependence

也叫：

- true dependence

### 5.6 为什么还必须有第二个 `__syncthreads()`

第二个同步放在本 phase 计算之后：

```c
__syncthreads();
```

原因是：

> 在进入下一 phase 之前，必须确保所有线程都已经读完当前 tile，  
> 否则有线程可能提前把 shared memory 覆盖掉。

书里把这种关系称为：

> write-after-read dependence

也叫：

- false dependence

### 5.7 strip-mining：把长循环拆成多个阶段

书里还点出了一个重要编译与优化概念：

> strip-mining

它的意思是：

- 把原来的长循环拆成多个 phase
- 每个 phase 只处理一小段连续迭代

在 tiled matmul 中：

- 原来对 `k` 的完整遍历太长
- 于是外层 `ph` 把它切成多个 tile-sized phase
- 内层 `k` 只遍历当前 tile 内的部分

### 5.8 一个图示：phase 内数据流

```mermaid
flowchart TD
    A["global M tile"] --> B["shared Mds"]
    C["global N tile"] --> D["shared Nds"]
    B --> E["线程读取 Mds[ty][k]"]
    D --> F["线程读取 Nds[k][tx]"]
    E --> G["Pvalue += ..."]
    F --> G
```

### 5.9 tiled 后的收益有多大

书里给出了明确结论：

> 对矩阵乘法，使用 `TILE_WIDTH = T` 的 tiling，  
> global memory 访问量大致可以减少 `T` 倍。

例如 `TILE_WIDTH = 16` 时：

- 原先的计算强度是 `0.25 FLOP/B`
- 可以提高到：

```text
0.25 * 16 = 4 FLOP/B
```

书里进一步用 A100 估算：

```text
1555 GB/s * 4 FLOP/B = 6220 GFLOPS
```

这比朴素版本的约 `389 GFLOPS` 高很多。

### 5.10 但 tiled 还不是终点

书里也明确指出，即使 tiled 版本已经有很大提升，它仍然可能达不到设备峰值。

原因包括：

- 还有进一步减少 global memory 访问的空间
- 还可以继续优化访存模式
- 还可以利用更高级的库与硬件单元

所以 tiled matmul 是：

> 非常重要的第一步优化

但不是最终形态。

---

## 6. 5.5 Boundary Checks：为什么 tiled kernel 也必须认真做边界处理

### 6.1 tiled 不代表边界问题消失

很多人第一次学 tiled matmul 时会以为：

- 既然用了固定大小的 tile
- 那只要 block 配得整齐就行

其实不是。  
如果矩阵尺寸不是 tile 宽度的整数倍，最后几个 tile 一定会碰到边界问题。

### 6.2 书里的 `3 x 3` 矩阵 + `2 x 2` tile 例子

书里把原来小例子改成：

- `M`、`N`、`P` 都是 `3 x 3`
- `TILE_WIDTH = 2`

这时就会出现：

- 某些线程在加载 `M` tile 时访问到不存在的元素
- 某些线程在加载 `N` tile 时访问到不存在的元素

### 6.3 为什么“越界访问”不只是崩溃那么简单

书里很严谨地解释了两种坏情况：

#### 情况 1：越过行末，但仍落在数组已分配区域内

例如你逻辑上想访问 `M[0,3]`，但 `3 x 3` 矩阵这一行根本没有第 3 列。  
在线性内存里，这个地址可能其实对应的是：

```text
M[1,0]
```

也就是说：

- 程序没崩
- 但取到了错误数据

这种情况非常危险，因为结果会静默出错。

#### 情况 2：真正跑出数组分配区域

这种情况下：

- 有时会读到垃圾值
- 有时会触发非法访问
- 有时程序直接 abort

无论哪种都不可接受。

### 6.4 为什么不能只屏蔽“不产生有效 P 元素”的线程

这是本节非常关键的一点。

直觉上你可能会想：

> 只让负责有效输出元素的线程工作，不就行了吗？

但书里指出这不够，因为：

1. 有些“不产生有效输出”的线程，仍可能需要参与加载有效输入 tile，供其他线程使用
2. 有些“产生有效输出”的线程，在某些 phase 里也可能尝试访问无效输入元素

所以：

> 对 `M` 的加载、对 `N` 的加载、对 `P` 的写回，  
> 都需要各自独立的边界检查。

### 6.5 一条非常实用的规则

书里给了一条非常值得背下来的经验：

> Every memory access needs to have a corresponding check  
> that ensures the indices are within bounds.

也就是：

> 每一次内存访问，都应该有与之匹配的边界合法性判断。

### 6.6 越界输入 tile 应该放什么到 shared memory

答案是：

```text
0.0
```

原因很直接：

- 矩阵乘法里的点积是乘加累积
- 如果某项超界，本来就应该对结果没有贡献
- 放 `0.0` 进去，就不会破坏最终求和

### 6.7 带边界检查的 tiled matmul

下面这个版本与书中思路一致：

```c
#define TILE_WIDTH 16

__global__ void matrixMulKernel(const float *M,
                                const float *N,
                                float *P,
                                int Width) {
    __shared__ float Mds[TILE_WIDTH][TILE_WIDTH];
    __shared__ float Nds[TILE_WIDTH][TILE_WIDTH];

    int tx = threadIdx.x;
    int ty = threadIdx.y;
    int bx = blockIdx.x;
    int by = blockIdx.y;

    int Row = by * TILE_WIDTH + ty;
    int Col = bx * TILE_WIDTH + tx;

    float Pvalue = 0.0f;

    int numPhases = (Width + TILE_WIDTH - 1) / TILE_WIDTH;

    for (int ph = 0; ph < numPhases; ++ph) {
        int mCol = ph * TILE_WIDTH + tx;
        int nRow = ph * TILE_WIDTH + ty;

        if (Row < Width && mCol < Width) {
            Mds[ty][tx] = M[Row * Width + mCol];
        } else {
            Mds[ty][tx] = 0.0f;
        }

        if (nRow < Width && Col < Width) {
            Nds[ty][tx] = N[nRow * Width + Col];
        } else {
            Nds[ty][tx] = 0.0f;
        }

        __syncthreads();

        for (int k = 0; k < TILE_WIDTH; ++k) {
            Pvalue += Mds[ty][k] * Nds[k][tx];
        }

        __syncthreads();
    }

    if (Row < Width && Col < Width) {
        P[Row * Width + Col] = Pvalue;
    }
}
```

### 6.8 从方阵扩展到一般矩阵乘法

书里最后还指出，这个版本离一般矩阵乘法只差一步：

- `M` 是 `j x k`
- `N` 是 `k x l`
- `P` 是 `j x l`

做法就是把单一的 `Width` 拆成：

- `j`
- `k`
- `l`

然后相应修改：

- 行边界
- 列边界
- 相乘循环长度

本章没有把完整一般矩阵乘法代码全部展开，但思路已经清楚了。

---

## 7. 5.6 Impact of Memory Usage on Occupancy：快内存不是白来的，它会反过来限制并发

### 7.1 这一节为什么特别重要

前面几节很容易让人形成一个过度简化印象：

> 多用寄存器和 shared memory 就一定更快

但这一节专门告诉你：

> 这些快内存资源是有限的，  
> 用太多会减少一个 SM 上能同时驻留的线程数，从而影响 occupancy。

### 7.2 基本逻辑

对于一个给定 kernel：

- 每线程使用一定数量寄存器
- 每 block 使用一定数量 shared memory

而每个 SM 的：

- 总寄存器数有限
- 总 shared memory 容量有限
- 总线程数上限有限

所以：

> 单线程或单 block 吃资源越多，SM 同时能容纳的 block / thread 就越少。

### 7.3 共享内存如何限制 occupancy

书里给了一个很直观的例子。  
以 A100 为例，假设：

- 每个 SM 最高可配置 `164 KB` shared memory
- 每个 SM 最多支持 `2048` 线程

如果想让 `2048` 个线程都驻留，那么平均每线程可用共享内存大致是：

```text
164 KB / 2048 ≈ 82 B/thread
```

这意味着：

如果你的 kernel 平均每线程消耗的 shared memory 超过这个量，那么就不可能达到满 occupancy。

### 7.4 为什么 tiled matmul 的 shared memory 消耗通常不算太夸张

对 tiled matmul：

- 一个 block 有 `TILE_WIDTH^2` 个线程
- `Mds` 占 `TILE_WIDTH^2 * 4B`
- `Nds` 占 `TILE_WIDTH^2 * 4B`

总 shared memory 是：

```text
2 * TILE_WIDTH^2 * 4B
```

平均每线程：

```text
(2 * TILE_WIDTH^2 * 4B) / TILE_WIDTH^2 = 8 B/thread
```

这个数字并不大，所以书里指出：

> tiled matmul 这个例子通常不会被 shared memory 用量卡住 occupancy。

### 7.5 一个会被 shared memory 卡住 occupancy 的例子

书里又给了一个反例：

- 每个 block 使用 `32 KB` shared memory
- 每个 block 有 `256` 个线程

平均每线程 shared memory 占用是：

```text
32 KB / 256 = 128 B/thread
```

书中的计算近似写成 `132 B/thread` 量级，核心意思不变：  
这个数字明显高于前面那种能满 occupancy 的预算。

于是每个 SM 能放下的线程数会减少，occupancy 就上不去。

### 7.6 一张直觉图：资源与 occupancy 的拉扯

```mermaid
flowchart TD
    A["更多寄存器/共享内存"] --> B["单线程或单 block 更高效"]
    B --> C["但每个 SM 可容纳的线程/块更少"]
    C --> D["occupancy 下降"]
    D --> E["隐藏延迟能力可能下降"]
```

这就是第 5 章最现实的工程权衡之一：

> 你在减少 global memory 访问的同时，也可能在减少并发驻留线程数。

### 7.7 动态查询设备 shared memory 容量

书里提到，如果想让 kernel 根据设备能力调整共享内存用量，可以在 host 端查询设备属性，例如：

```c
cudaGetDeviceProperties(...)
```

然后读取类似：

```text
sharedMemPerBlock
```

这样的字段，判断当前设备每个 block 能用多少 shared memory。

### 7.8 为什么固定大小 shared memory 不够灵活

如果你这样写：

```c
__shared__ float Mds[TILE_WIDTH][TILE_WIDTH];
```

那么：

- 数组大小在编译期就定死了
- 想改 tile 尺寸，通常要改宏并重新编译

这对跨设备适配不够灵活。

### 7.9 动态 shared memory 的基本写法

书里给出了另一种风格：

```c
extern __shared__ float sharedMem[];
```

这表示：

- shared memory 的总大小在运行时由 kernel 启动配置决定
- 你需要手动把这块一维缓冲区切成不同逻辑区域

例如：

```c
float *Mds = sharedMem;
float *Nds = &sharedMem[TILE_WIDTH * TILE_WIDTH];
```

### 7.10 kernel 启动时传入第三个配置参数

动态 shared memory 的大小由 kernel 启动时提供：

```c
matrixMulKernel<<<gridDim, blockDim, sharedMemBytes>>>(...);
```

其中第三个参数 `sharedMemBytes` 就是每个 block 需要的动态共享内存字节数。

### 7.11 动态 shared memory 版本的一个示意

```c
__global__ void matrixMulKernelDynamic(const float *M,
                                       const float *N,
                                       float *P,
                                       int Width) {
    extern __shared__ float shared[];

    float *Mds = shared;
    float *Nds = &shared[TILE_WIDTH * TILE_WIDTH];

    int tx = threadIdx.x;
    int ty = threadIdx.y;
    int bx = blockIdx.x;
    int by = blockIdx.y;

    int Row = by * TILE_WIDTH + ty;
    int Col = bx * TILE_WIDTH + tx;

    float Pvalue = 0.0f;

    int numPhases = (Width + TILE_WIDTH - 1) / TILE_WIDTH;

    for (int ph = 0; ph < numPhases; ++ph) {
        int mCol = ph * TILE_WIDTH + tx;
        int nRow = ph * TILE_WIDTH + ty;

        Mds[ty * TILE_WIDTH + tx] =
            (Row < Width && mCol < Width) ? M[Row * Width + mCol] : 0.0f;

        Nds[ty * TILE_WIDTH + tx] =
            (nRow < Width && Col < Width) ? N[nRow * Width + Col] : 0.0f;

        __syncthreads();

        for (int k = 0; k < TILE_WIDTH; ++k) {
            Pvalue += Mds[ty * TILE_WIDTH + k] * Nds[k * TILE_WIDTH + tx];
        }

        __syncthreads();
    }

    if (Row < Width && Col < Width) {
        P[Row * Width + Col] = Pvalue;
    }
}
```

这里最重要的变化不是语法，而是：

> shared memory 的大小可以在运行时由 host 端根据设备情况配置。

---

## 8. 5.7 Summary：本章真正需要记住的知识清单

### 8.1 计算强度决定你更像 memory-bound 还是 compute-bound

最基础的判断量就是：

```text
FLOP / Byte
```

如果这个值低，程序更容易被 global memory 带宽卡住。

### 8.2 CUDA 里不同内存类型各司其职

- `register`：线程私有，最快
- `shared memory`：block 共享，片上，很快
- `constant memory`：只读，适合广播
- `global memory`：大但慢
- `local memory`：线程私有语义，但常走慢路径

### 8.3 tiling 的本质不是“切块”本身，而是“让同一块数据被多次复用”

只有当一个 tile 中的数据会被多个线程多次使用时，shared memory 才真正值回票价。

### 8.4 tiled matmul 的三个最重要组件

1. shared memory tile：`Mds`、`Nds`
2. phase 循环：`ph`
3. 两个 `__syncthreads()`

### 8.5 边界检查必须跟着每次内存访问走

尤其在 tiled kernel 里，不能只对输出写回做边界检查。  
输入 tile 的加载也必须单独检查。

### 8.6 快内存不是免费资源

寄存器和 shared memory 虽然快，但容量有限。  
它们的使用量会反过来影响 occupancy。

---

## 9. 严谨理解本章时最容易混淆的 12 个点

### 9.1 global memory 带宽高，不代表访问“便宜”

相对于片上寄存器和 shared memory，global memory 依然慢很多。

### 9.2 local memory 不是“更靠近线程的快内存”

它只是线程私有语义，物理上常常还是慢路径。

### 9.3 自动标量和自动数组后果完全不同

- 标量变量通常进寄存器
- 自动数组常常进 local memory

### 9.4 arithmetic intensity 低，不代表程序写错了

它只是说明这个程序天然更吃带宽，可能需要通过重构来提升重用。

### 9.5 tiling 不是所有问题都能直接套

只有数据存在局部重用，而且能分阶段装进 shared memory，tiling 才特别有效。

### 9.6 两个 `__syncthreads()` 不是重复的

一个防止“还没写完就被读”  
一个防止“还没读完就被覆盖”

### 9.7 边界线程可能仍然需要参与 tile 加载

即使它最终不写有效输出，也可能为别的线程提供有效输入。

### 9.8 越界访问不一定会立刻崩

有时更危险，因为它会悄悄读到错误但“看起来合法”的线性地址。

### 9.9 shared memory 快，但访问它仍然是显式 load/store

它不像寄存器那样天然是 ALU 操作数。

### 9.10 共享内存越多，不一定越快

如果它明显压低 occupancy，最终收益可能被抵消。

### 9.11 动态 shared memory 带来灵活性，但也带来手工切片复杂度

你要自己管理：

- 哪一段给 `Mds`
- 哪一段给 `Nds`
- 如何线性化访问

### 9.12 本章的 tiled matmul 已经是性能思维的起点，但仍不是终点

后续还会有：

- 更高级的矩阵乘法优化
- 更复杂的访存模式优化
- 更强的库级实现

---

## 10. 三个最小模板

### 10.1 模板一：计算强度估算

```text
compute_intensity = FLOPs / bytes_from_global_memory
```

如果一次循环：

- 2 次 FLOP
- 读 8 字节

那么：

```text
0.25 FLOP/B
```

### 10.2 模板二：固定大小 shared memory tile

```c
__shared__ float tileA[TILE_WIDTH][TILE_WIDTH];
__shared__ float tileB[TILE_WIDTH][TILE_WIDTH];
```

适用：

- tile 尺寸固定
- 编译时已经确定

### 10.3 模板三：动态 shared memory

```c
extern __shared__ float shared[];
float *tileA = shared;
float *tileB = &shared[TILE_WIDTH * TILE_WIDTH];
```

适用：

- 想在运行时调节 shared memory 大小
- 需要根据设备能力适配

---

## 11. 本章学习后的最小记忆卡片

如果把整章压缩成最小记忆单元，建议记住下面 8 条：

1. kernel 的性能常被 global memory 限制，而不是被算术单元限制。
2. 计算强度 `FLOP/B` 越低，越容易 memory-bound。
3. register 和 shared memory 都比 global memory 快得多，但容量很有限。
4. local memory 虽然线程私有，但通常不快。
5. tiling 的目标是减少 global memory 访问并提高数据重用。
6. tiled matmul 的核心是：加载 tile -> 同步 -> 局部乘加 -> 同步 -> 下一 phase。
7. 每一次内存访问都应该有对应的边界合法性检查。
8. 用更多 shared memory / register 可能降低 occupancy，需要平衡。

---

## 12. 对应任务

下面这组任务按“公式理解 -> 代码实现 -> 资源权衡”组织。  
做完以后，第 5 章的核心内容就真正落地了。

### 12.1 基础任务：计算强度手算

任务：

某个 kernel 的热点循环中，每次迭代：

- 读取两个 `float`
- 做一次浮点乘法
- 做一次浮点加法

请计算它的 `compute to global memory access ratio`。

完成标准：

- 明确写出 `FLOP` 数
- 明确写出读取字节数
- 得到 `0.25 FLOP/B`

### 12.2 基础任务：判断 memory-bound 还是 compute-bound

任务：

一个 kernel 每线程执行：

- `36` 次浮点运算
- `7` 次 32-bit global memory 访问

分别判断在以下设备条件下它更可能是 compute-bound 还是 memory-bound：

1. 峰值算力 `200 GFLOPS`，峰值带宽 `100 GB/s`
2. 峰值算力 `300 GFLOPS`，峰值带宽 `250 GB/s`

完成标准：

- 先计算该 kernel 的 arithmetic intensity
- 再和设备的“峰值算力/峰值带宽”做比较

### 12.3 基础任务：变量和内存类型匹配

任务：

判断下面变量更可能落在哪类 CUDA 内存中，并说明理由：

1. `float sum = 0.0f;`
2. `float tmp[16];`
3. `__shared__ float tile[16][16];`
4. `__constant__ float kernel[9];`
5. `__device__ int counter;`

完成标准：

- 不只写名字，还要说明作用域和访问特点

### 12.4 进阶任务：分析朴素矩阵乘法的重叠访问

任务：

以“一个线程计算一个输出元素”的朴素矩阵乘法为例，分析：

1. 为什么 block 内不同线程会重复读取相同的 `M` 元素
2. 为什么 block 内不同线程会重复读取相同的 `N` 元素
3. 为什么这为 tiling 创造了优化机会

完成标准：

- 能明确指出“重用发生在 block 内”
- 能把“重用”与“shared memory 值得使用”联系起来

### 12.5 进阶任务：手写固定大小 tiled matmul

任务：

自己实现一个固定 `TILE_WIDTH = 16` 的 tiled 矩阵乘法 kernel。

要求：

1. 使用两个 shared memory tile
2. 使用 `ph` 外层循环
3. 使用两个 `__syncthreads()`
4. 使用一个局部 `Pvalue`
5. 输出与 CPU 版一致

完成标准：

- 你能解释两个 `__syncthreads()` 分别在防什么
- 你能解释为什么 `Pvalue` 应该放在线程私有变量中

### 12.6 进阶任务：加入边界检查

任务：

把上面的 tiled matmul 扩展为支持任意 `Width`，包括 `Width` 不是 `TILE_WIDTH` 整数倍的情况。

要求：

1. 加载 `M` tile 时单独判断边界
2. 加载 `N` tile 时单独判断边界
3. 非法输入位置填 `0.0f`
4. 写回 `P` 时单独判断 `(Row, Col)` 是否有效

完成标准：

- `Width = 3, TILE_WIDTH = 2` 能正确工作
- 不发生越界访问

### 12.7 进阶任务：解释两类同步依赖

任务：

用你自己的话解释 tiled matmul 中：

1. 哪些地方是 read-after-write dependence
2. 哪些地方是 write-after-read dependence
3. 为什么两者都需要同步

完成标准：

- 不能只写概念名词
- 必须能对应到 tiled matmul 代码里的具体位置

### 12.8 挑战任务：算共享内存对 occupancy 的影响

任务：

假设某 GPU：

- 每个 SM 有 `164 KB` shared memory
- 每个 SM 最多支持 `2048` 线程

现在有一个 kernel：

- 每 block `256` 线程
- 每 block 使用 `32 KB` shared memory

请估算：

1. 平均每线程消耗多少 shared memory
2. 理想情况下每个 SM 最多能容纳多少线程
3. occupancy 大约是多少

完成标准：

- 写出中间过程
- 能解释为什么 shared memory 会卡 occupancy

### 12.9 挑战任务：改写为动态 shared memory 版本

任务：

把固定大小的 tiled matmul 改成动态 shared memory 版本。

要求：

1. 使用 `extern __shared__`
2. 把共享内存手动切成两段
3. kernel 启动时传入第三个配置参数
4. 用线性化下标访问这两段共享内存

完成标准：

- 能清楚解释 host 端第三个启动参数是什么意思
- 能清楚解释为什么动态版本更灵活

### 12.10 挑战任务：写一段总结

任务：

完成下面这个问题的书面回答：

> 为什么第 5 章的重点不是“背各种内存名字”，而是“理解数据重用、数据局部性与资源约束之间的平衡”？

完成标准：

- 至少提到 arithmetic intensity
- 至少提到 tiling / shared memory
- 至少提到 occupancy 或资源限制

---

## 13. 下一步怎么学最顺

如果第 5 章让你理解了：

- 为什么访存效率会卡住性能
- 为什么要把数据搬到 shared memory
- 为什么快内存的使用又会反过来限制 occupancy

那么第 6 章会继续推进另一个关键方向：

> 不只是“内存层次上快慢不同”，  
> 还要进一步理解全局内存访问模式、coalescing、latency hiding 和线程粗化等性能问题。

也就是说，学习顺序上非常自然：

1. 第 4 章：线程如何在硬件上被调度
2. 第 5 章：数据如何在不同内存层次间移动与复用
3. 第 6 章：进一步系统化性能考虑，特别是 global memory 访问行为
