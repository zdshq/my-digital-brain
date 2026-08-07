# NVIDIA GPU 架构与数据链路示意

  

本文给出一版更专业、适合放入技术文档或 PPT 的 NVIDIA GPU 架构图说明，重点突出两件事：

1. GPU 的主要硬件层次。

2. 数据在 HBM、L2、SM 本地存储、寄存器和计算单元之间的流动路径。

  

说明：

- 这是一张“教学/理解型”架构图，不追求完全复刻某一代芯片 floorplan。

- 图中以现代 NVIDIA GPU 的共性为主，补充了 Hopper 架构中的 `TMA`。

- 不同代际在 `L1 / Shared Memory` 的组织方式、容量和实现细节上会有差异，但整体数据通路可以按本文理解。

  

---

  

## 1. 架构视图：从板级显存到 SM 内执行单元

  

```mermaid

graph TD

classDef memory fill:#e1f5fe,stroke:#01579b,stroke-width:2px;

classDef cache fill:#fff9c4,stroke:#fbc02d,stroke-width:2px;

classDef compute fill:#ffccbc,stroke:#bf360c,stroke-width:2px;

classDef control fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px;

  

subgraph Board["GPU Board / Package"]

direction TB

HBM["HBM / Global Memory<br/>容量大，带宽高<br/>相对片上存储延迟更高"]:::memory

end

  

subgraph Chip["GPU Chip"]

direction TB

  

L2["L2 Cache<br/>全芯片共享<br/>连接所有 SM"]:::cache

  

subgraph SM["SM（Streaming Multiprocessor）"]

direction TB

  

Warp["Warp Scheduler / Dispatch<br/>以 Warp 为基本调度单位"]:::control

L1["L1 Cache<br/>硬件自动管理"]:::cache

Shared["Shared Memory<br/>SM 本地高速存储<br/>程序员显式管理"]:::cache

LSU["Load / Store Unit"]:::control

Regs["Registers<br/>线程私有<br/>最快、最小"]:::memory

  

subgraph Cores["Execution Units"]

direction LR

CUDA["CUDA Cores<br/>FP32 / INT32 等通用计算"]:::compute

Tensor["Tensor Cores<br/>MMA / GEMM 等矩阵乘加"]:::compute

end

  

Warp --> CUDA

Warp --> Tensor

L1 <--> LSU

Shared <--> LSU

LSU <--> Regs

Regs <--> CUDA

Regs <--> Tensor

end

  

TMA["TMA（Hopper）<br/>异步张量搬运引擎<br/>优化 Global/L2 -> Shared 路径"]:::control

end

  

HBM <--> |全局访存| L2

L2 <--> |分发数据/缓存回写| L1

L2 <--> |块级工作集供给| Shared

L2 -.-> TMA

TMA -.-> Shared

```

  

### 1.1 图中各组件的职责

  

#### HBM / Global Memory

- 位于板级封装侧，是 GPU 的主显存。

- 特点是容量大、总带宽高，但访问延迟显著高于片上存储。

- 大张量、模型参数、激活值、输出结果通常驻留在这一层。

  

#### L2 Cache

- 位于芯片上，由所有 SM 共享。

- 作用是在 HBM 和各个 SM 之间做统一缓存与数据中转。

- 它是全芯片的数据汇聚层，也是很多全局访存优化能否生效的关键节点。

  

#### SM

- SM 是 GPU 的核心执行单元，线程块会被调度到 SM 上执行。

- 一个 SM 内部既有计算单元，也有本地高速存储和调度逻辑。

- 从软件视角看，很多 CUDA kernel 优化，本质上是在优化“SM 内如何组织数据与并行执行”。

  

#### Warp Scheduler / Dispatch

- NVIDIA GPU 的基本执行粒度不是单个线程，而是 `warp`。

- 一个 warp 通常由 32 个线程组成，由调度器统一发射指令。

- 所以从架构理解上，真正驱动执行单元工作的是 warp 级指令流，而不是“某个核心单独拉数据开算”。

  

#### L1 Cache

- 位于 SM 本地，由硬件自动管理。

- 主要用于缓存近期访问的全局数据，降低反复访问下层存储的成本。

- 在不同代际中，L1 与 Shared Memory 的实现关系可能不同，但语义上不应简单等同。

  

#### Shared Memory

- 位于 SM 本地，是程序员可显式管理的高速 scratchpad。

- 常用于 tile/block 级数据复用，是高性能 GEMM、卷积、Attention kernel 的关键资源。

- 与 L1 最大的区别在于：L1 是硬件管理，Shared Memory 是程序员管理。

  

#### Registers

- 寄存器是线程私有的最快速存储。

- 计算单元执行时，操作数通常先进入寄存器，再参与算术或矩阵运算。

- 寄存器容量极小，但吞吐极高；寄存器压力过大会影响 occupancy。

  

#### CUDA Cores

- 负责执行通用标量/向量化线程指令，如 `FP32`、`INT32` 等。

- 许多常规 elementwise、地址计算、控制逻辑最终都会落到这类执行通路上。

  

#### Tensor Cores

- 专门面向矩阵乘加类运算，如 `MMA`、`GEMM` 等。

- 对深度学习训练和推理中的大规模矩阵计算非常关键。

- 高性能 Tensor Core kernel 往往依赖“分块搬运 + Shared Memory 暂存 + 寄存器喂数”的完整链路。

  

#### TMA（Tensor Memory Accelerator, Hopper）

- Hopper 架构引入的专用异步搬运机制。

- 主要价值是高效地把多维张量块从 Global/L2 侧搬到 Shared Memory。

- 它的意义不是“完全绕开存储层级”，而是优化了传统由线程逐元素搬运数据的过程。

  

---

  

## 2. 数据链路视图：一次高性能 kernel 的典型数据流

  

```mermaid

graph LR

classDef memory fill:#e1f5fe,stroke:#01579b,stroke-width:2px;

classDef cache fill:#fff9c4,stroke:#fbc02d,stroke-width:2px;

classDef compute fill:#ffccbc,stroke:#bf360c,stroke-width:2px;

classDef control fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px;

  

HBM["HBM / Global Memory"]:::memory

L2["L2 Cache"]:::cache

L1["L1 Cache"]:::cache

Shared["Shared Memory"]:::cache

Regs["Registers"]:::memory

CUDA["CUDA Cores"]:::compute

Tensor["Tensor Cores"]:::compute

TMA["TMA / cp.async 路径"]:::control

  

HBM -->|大规模张量读入| L2

L2 -->|常规全局 load| L1

L1 -->|Load 指令| Regs

Regs -->|标量/向量计算| CUDA

CUDA -->|结果写回| Regs

Regs -->|Store 指令| L1

L1 -->|回写/逐级下沉| L2

L2 -->|最终写回| HBM

  

L2 -->|分块数据| TMA

TMA -->|异步搬运| Shared

Shared -->|按 tile 读入| Regs

Regs -->|MMA 输入操作数| Tensor

Tensor -->|累加结果| Regs

Regs -->|必要时暂存| Shared

```

  

### 2.1 常规路径

  

常规的 elementwise 或一般算子，通常更接近这条路径：

  

`HBM -> L2 -> L1 -> Registers -> CUDA Cores -> Registers -> L1/L2/HBM`

  

特点：

- 以普通 `load/store` 为主。

- 更依赖访存合并、L1/L2 命中率和访存延迟隐藏能力。

- 如果每次只做很少的算术，性能通常更容易受内存带宽限制。

  

### 2.2 Tensor Core 高性能路径

  

面向 GEMM、Attention、卷积等高强度计算时，通常更接近这条路径：

  

`HBM -> L2 -> TMA/cp.async -> Shared Memory -> Registers -> Tensor Cores -> Registers -> Shared/L2/HBM`

  

特点：

- 数据先按 tile/block 形式搬入 Shared Memory。

- 再由线程/warp 从 Shared Memory 取小块到寄存器。

- Tensor Cores 从寄存器读取操作数执行矩阵乘加。

- 通过数据复用提升算术强度，减少对 HBM 的重复访问。

  

---

  

## 3. 画图时最容易混淆的几点

  

### 3.1 不要把 `L1 Cache` 和 `Shared Memory` 画成完全同义

更准确的表达是：

- 二者都位于 SM 本地。

- 二者在某些代际中存在资源耦合或实现关联。

- 但语义不同：

- `L1 Cache` 是硬件自动管理。

- `Shared Memory` 是程序员显式管理。

  

所以在强调架构时，最好拆成两个框，而不是只写成一个 `L1/Shared` 混合节点。

  

### 3.2 不要把 `Registers` 理解成“下一层 cache”

寄存器不是 cache，而是线程私有的操作数存放位置。更准确的关系是：

- 数据通过 `load/store` 指令在 `Global / Shared / Registers` 间搬运。

- 计算单元执行时，从寄存器读取源操作数，再把结果写回寄存器。

  

### 3.3 不要把 `Tensor Core` 理解成“直接从 HBM 吃数据”

真正高效的 Tensor Core kernel，一般都依赖多级存储层次：

- 先从 HBM/Global 拉到 L2。

- 再搬到 Shared Memory。

- 再进入寄存器。

- 最后才喂给 Tensor Cores。

  

因此 Tensor Core 的高性能，离不开前面的数据供给链路。

  

### 3.4 `HBM` 不能简单理解成“慢”

更准确的说法是：

- HBM 的总带宽非常高。

- 但相对寄存器、Shared Memory、片上 cache，它的访问延迟更高。

- GPU 优化的核心目标之一，不是“完全不访问 HBM”，而是“让 HBM 访问更规整、更高效，并尽量提高片上复用”。

  

---

  

## 4. 真正决定数据链路效率的因素

  

如果要在图中强调“瓶颈与优化点”，建议把 `HBM <-> L2` 这段说明成下面这些因素，而不是只写 `layout`：

  

- `Coalescing`：同一个 warp 的访存是否能合并成更少的内存事务。

- `Alignment`：地址是否对齐，是否匹配高效 transaction。

- `Locality`：空间/时间局部性是否足够好，能否提升 L2/L1 命中率。

- `Tiling`：是否把大问题切成适合 SM 本地复用的小块。

- `Occupancy`：是否有足够多的 warp 用于隐藏访存延迟。

- `Register Pressure`：寄存器占用是否过高，影响并发度。

- `Shared Memory Reuse`：共享内存里的 tile 是否被充分复用。

  

如果只强调一个结论，可以写成：

  

> GPU 的性能不仅取决于“算得快不快”，更取决于“数据能否按高吞吐路径稳定送到计算单元”。

  

---

  

## 5. 适合放到图旁边的简短结论

  

可以直接配一段摘要说明：

  

- NVIDIA GPU 的主存储链路是：`HBM -> L2 -> SM 本地存储 -> Registers -> Compute Units`。

- `L2` 是全芯片共享的数据中转层，`Shared Memory` 是 SM 内可编程高速工作区，`Registers` 是线程私有的最终操作数位置。

- 普通算子通常走 `load/store + CUDA Cores` 路径；矩阵密集型算子通常走 `tile搬运 + Shared Memory + Tensor Cores` 路径。

- Hopper 的 `TMA` 强化了 `Global/L2 -> Shared Memory` 的异步张量搬运能力，本质上是在优化供数链路。

  

---

  

## 6. 推荐的图示优化建议

  

如果后续你还要继续打磨这张图，建议优先做下面几项：

  

1. 把“架构层次”和“数据路径”拆成两张图。

- 第一张图讲硬件组成。

- 第二张图讲数据如何在一次 kernel 中流动。

  

2. 用不同颜色区分三类对象。

- 存储：HBM、Registers。

- 缓存/本地工作区：L2、L1、Shared。

- 计算/控制：Warp Scheduler、LSU、CUDA Cores、Tensor Cores、TMA。

  

3. 把箭头文案从“喂入数据”改成“Load/Store / MMA / 异步搬运”。

- 这样更接近真实执行模型。

  

4. 在 `HBM <-> L2` 之间显式写出瓶颈关键词。

- 推荐：`Coalescing / Alignment / Locality / Bandwidth Efficiency`。

  

5. 如果面向 CUDA 性能优化主题，可以再补一个 `Occupancy / Latency Hiding` 小框。

- 这样更能把“硬件结构”和“性能调优”连接起来。