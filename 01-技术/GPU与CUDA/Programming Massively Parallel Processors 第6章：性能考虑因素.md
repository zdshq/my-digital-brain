# Programming Massively Parallel Processors 第6章：性能考虑因素

> 基于 *Programming Massively Parallel Processors: A Hands-on Approach (4th Edition)* 第 6 章内容重写。  
> 目标是把原书第 6 章关于 `memory coalescing`、DRAM latency hiding、`thread coarsening`、优化检查表和 bottleneck 判断整理成一份更适合学习与复习的文档。

## 1. 本章定位

第 4 章和第 5 章已经帮你建立了两层关键理解：

- 线程、warp、block、occupancy 是怎样在 GPU 上被调度的
- GPU 的内存层次和数据局部性为什么会成为性能瓶颈

第 6 章的任务，是把这些前面的概念真正收束成一套更系统的性能分析视角：

> 当一个 CUDA 程序不够快时，你应该先怀疑什么？  
> 哪些优化在什么情况下有效？  
> 为什么有时“看起来合理”的优化反而会让程序变慢？

这章真正教你的，不是一个单独的“神奇技巧”，而是一套更接近工程实践的方法：

1. 先识别瓶颈资源是什么
2. 再选针对性的优化手段
3. 同时警惕优化带来的副作用

所以第 6 章不是概念拼盘，而是把前面第一部分的知识真正组织成“性能调优方法论”。

---

## 2. 本章主线

这一章的逻辑非常清楚，可以直接记成一条线：

```mermaid
flowchart LR
    A["6.1 Coalescing"] --> B["6.2 Hiding Memory Latency"]
    B --> C["6.3 Thread Coarsening"]
    C --> D["6.4 Optimization Checklist"]
    D --> E["6.5 Know the Bottleneck"]
    E --> F["6.6 Summary"]
```

翻译成一句更通俗的话就是：

> 先把 global memory 访问做对，再确保有足够并行度隐藏 DRAM 延迟，  
> 然后在必要时用更粗粒度线程减少并行化开销，  
> 最后始终记得：优化必须打在真正的瓶颈上。

---

## 3. 6.1 Memory Coalescing：为什么 global memory 访问模式会直接决定性能

### 3.1 这一节在解决什么问题

global memory 带宽是有限资源。  
即使一个 kernel 算法逻辑完全正确，如果 warp 中线程访问 global memory 的方式很零散，也会浪费大量带宽。

因此本节的核心问题是：

> 如何让同一个 warp 的 global memory 访问更“整齐”，从而减少 DRAM 请求次数？

答案就是：

> memory coalescing

### 3.2 什么叫 coalesced access

当一个 warp 中的线程执行同一条 load 指令时，如果它们访问的是：

- 相邻或足够接近的 global memory 地址
- 对齐情况也合适

那么硬件就有机会把这些访问合并成较少的内存事务。

可以先用最直观的话理解：

> 原本 32 个线程各自去取一小块数据，  
> 现在硬件发现它们要的是一整段连续区域，于是可以打包一起取。

这就是 coalescing。

补充一个容易被忽略但很重要的点：

> 现代 CUDA 设备已经有了多级缓存，  
> 某些不完美的访问模式会被缓存缓和一部分。  
> 但这并不意味着 coalescing 不重要了。

原因是：

- 缓存并不能消除所有不规则访问成本
- global memory 带宽依然是大量 kernel 的主要瓶颈之一
- coalescing 仍然会显著影响 kernel 是否接近性能上限

### 3.3 为什么 DRAM 天然偏爱“连续访问”

书里先从 DRAM 的物理特性解释为什么 coalescing 重要。

DRAM 访问慢的根本原因不是软件问题，而是硬件本身的工作方式决定的：

- 数据存在小电容里
- 读取需要感应微弱电荷
- 这个过程相对处理器时钟来说很慢

但 DRAM 有一个重要特点：

> 每次访问一个位置时，通常不是只取一个单独字节，  
> 而是会取一段连续区域。

这段连续区域叫：

> DRAM burst

因此，如果程序对 burst 中的数据使用得很好，带宽利用率就高；  
如果程序每次都只碰到 burst 中很小一部分有用数据，带宽就会被严重浪费。

### 3.4 一个最理想的 coalesced 模式

假设 warp 中线程访问：

```text
A[i], A[i+1], A[i+2], ..., A[i+31]
```

那么：

- 从程序视角看，是 32 个线程分别取各自的数据
- 从硬件视角看，这是一段连续地址区间

这通常就是最典型的 coalesced 访问模式。

### 3.5 为什么 row-major 会直接影响 coalescing

书里专门把第 3 章的 `row-major` 布局又拿出来重新解释，因为它直接关系到 coalescing。

在 C/CUDA 中，多维数组通常采用行优先布局：

```c
index = row * width + col;
```

这意味着：

- 固定 `row`
- 让 `col` 连续增长

就会得到连续的线性地址。

所以如果 warp 中的连续线程，正好对应同一行中的连续列，那么它们天然更容易形成 coalesced 访问。

### 3.6 一个“天然 coalesced”的例子

假设连续线程负责同一行的连续列元素：

```c
M[k * Width + col]
```

其中：

- `k` 和 `Width` 在一个 warp 中相同
- `col` 随线程连续增长

那么：

- 线程 0 取 `... + 0`
- 线程 1 取 `... + 1`
- 线程 2 取 `... + 2`

这些地址就是连续的。

### 3.7 一个“天然不 coalesced”的例子

如果数组采用 row-major 存储，但线程去访问一列：

```c
M[col * Width + k]
```

那么 warp 中连续线程的地址会变成：

```text
k
Width + k
2*Width + k
...
```

也就是：

- 逻辑上线程相邻
- 物理地址却跨着 `Width` 的大步长跳

这通常很不利于 coalescing。

### 3.8 一个图示：好访问 vs 坏访问

```mermaid
flowchart TD
    A["Warp 中连续线程"] --> B["访问同一行连续列"]
    B --> C["地址连续"]
    C --> D["更容易 coalesced"]

    A --> E["访问同一列不同 row"]
    E --> F["地址跨大步长"]
    F --> G["更容易 uncoalesced"]
```

### 3.9 为什么前几章很多例子“自然就 coalesced”

书里提醒了一点：

> 到目前为止，本书前面写过的大多数 kernel，其 global memory 访问其实都天然比较容易 coalesced。

例如：

- 向量加法
- 灰度图转换
- 许多逐点式二维访问

因为这些例子里，线程和数据的映射方式本身就比较规整。

真正困难的是：

- 数据布局不规则
- 算法需要按列或按跨步访问
- 线程和数据的自然映射并不利于连续地址访问

这时候才需要更主动地做访存模式设计。

### 3.10 Corner Turning：把“坏的 global access”变成“好的 global load + 灵活 shared access”

这节里书中最值得记住的一个技巧就是：

> corner turning

它解决的问题是：

- 某个算法逻辑上需要以不利于 coalescing 的方式使用数据
- 但 global memory 又非常希望线程按连续地址访问

解决思路是两步：

1. 先让线程以 coalesced 的方式把数据从 global memory 搬进 shared memory
2. 再在 shared memory 中按算法真正需要的方式重排或访问

### 3.11 为什么 shared memory 适合做这个“转运站”

因为 shared memory：

- 位于片上
- 访问延迟低
- 不需要像 DRAM 那样依赖 burst/coalescing 来发挥效果
- 非常适合 block 内线程协作搬运和重排数据

所以它可以充当：

> global memory 和算法真实访问模式之间的中间缓冲层。

### 3.12 书里的矩阵乘法 corner turning 例子

书中假设：

- `A` 采用 row-major
- `B` 采用 column-major
- 输出 `C` 采用 row-major

在 tiled 矩阵乘法里，如果还按原来的方式让相邻线程去加载 `B` tile 的同一行元素，那么：

- 逻辑上它们在处理相邻列
- 但由于 `B` 是 column-major，地址在 global memory 中并不相邻

这样就会 uncoalesced。

更好的方法是：

- 让相邻线程去加载 `B` tile 的同一列元素
- 因为在 column-major 布局下，同一列元素在线性地址中相邻

这样从 global memory 到 shared memory 的加载就变得 coalesced 了。  
之后在线程块内部，再按需要从 shared memory 读。

### 3.13 Corner turning 的本质总结

你可以把它记成一句非常实用的话：

> 在 global memory 中按硬件喜欢的方式搬，  
> 在 shared memory 中按算法喜欢的方式用。

### 3.14 coalescing 像“拼车”

书里给了一个很有趣也很形象的类比：

- 数据访问请求像上路的车
- DRAM 带宽像有限的道路容量
- coalescing 就像拼车

如果很多线程在同一时刻要的是邻近地址，它们就像“上班时间、路线一致的人”，可以拼成一趟更高效的请求。  
而 warp 正好天生满足一个重要条件：

> 同一个 warp 的线程本来就在同一时刻执行同一条 load 指令。

所以 warp 是最自然的“拼车候选人”。

---

## 4. 6.2 Hiding Memory Latency：为什么光有 coalescing 还不够

### 4.1 这一节在解决什么问题

即使访问已经 coalesced，DRAM 依然很慢。  
所以本节要解决的是另一个层面的问题：

> 如何让线程数量和内存系统并行度足够大，从而把 DRAM 的长延迟隐藏起来？

答案是：

- 利用 DRAM 的 channel / bank 并行性
- 让足够多线程同时发起访问
- 让 occupancy 足够高，从而持续提供访问请求

### 4.2 DRAM 不只是“一个大仓库”，它内部也在并行

书里介绍了 DRAM 系统常见的三层并行结构：

1. burst
2. banks
3. channels

简单理解：

- `burst`：一次读一段连续数据
- `bank`：多个 bank 可以交错工作
- `channel`：多个 channel 各自有独立控制器与数据通路

### 4.3 channel 和 bank 的直觉图

```mermaid
flowchart TD
    P["Processor / GPU Memory Controller"] --> C0["Channel 0"]
    P --> C1["Channel 1"]
    P --> C2["Channel 2"]
    P --> C3["Channel 3"]
    C0 --> B00["Bank 0"]
    C0 --> B01["Bank 1"]
    C1 --> B10["Bank 0"]
    C1 --> B11["Bank 1"]
    C2 --> B20["Bank 0"]
    C2 --> B21["Bank 1"]
    C3 --> B30["Bank 0"]
    C3 --> B31["Bank 1"]
```

### 4.4 为什么需要很多 bank

书里解释得很清楚：

- 单个 DRAM bank 的一次访问，感应和准备过程很慢
- 如果只有一个 bank，数据总线会大量空闲，利用率极差

引入多个 bank 的意义在于：

> 当一个 bank 还在为访问做准备时，另一个 bank 可以开始服务，  
> 从而把长延迟交叠起来。

这就是 bank 并行性的价值。

### 4.5 为什么需要多个 channel

一个 channel 的总线带宽有限。  
如果一个现代 GPU 只靠一个 channel，很难提供足够高的总带宽。

所以系统需要多个 channel 并行工作。  
这意味着如果访问请求能均匀分布到多个 channel 上，带宽利用率就会更高。

### 4.6 interleaved data distribution：把数据交错分布到 channel 和 bank

书里给了一个小例子，说明数组元素如何被硬件交错分布到不同 channel 和 bank。

核心思想是：

> 不要让一个连续数组全都堆在同一个 bank 或同一个 channel 上，  
> 而是把连续 burst 轮流分发出去。

这样即使只是访问一个线性数组，访问请求也更容易自然地覆盖多个 channel / bank。

### 4.7 latency hiding 和 occupancy 的关系

这节最关键的结论之一是：

> 最大化 occupancy 不只是为了隐藏计算流水线延迟，  
> 也是为了隐藏 DRAM 访问延迟。

为什么？

因为如果在 SM 上同时驻留很多线程：

- 它们会不断产生新的内存访问请求
- 这些请求可以并行地利用不同 channel / bank
- 当某些线程在等 DRAM 时，别的线程还能继续推进

所以 occupancy 和内存系统利用率并不是两件独立的事，而是高度相关。

### 4.8 一个关键判断

如果同时执行的线程太少，那么即使单次访问是 coalesced 的，你也仍然可能：

- 无法充分打满 memory system
- 无法隐藏 DRAM latency

所以：

> coalescing 解决的是“单次访存请求质量”  
> occupancy / 并行访问量解决的是“系统整体吞吐能否打满”

### 4.9 bank conflict 为什么也重要

即使有很多 bank，如果很多访问恰好撞在同一个 bank 上，也会出问题。  
书里把这叫：

> bank conflict

因为：

- 一个 bank 同一时刻只能服务有限访问
- 多个请求撞车时，就会排队

因此最理想的情况是：

- 有足够多线程在访问
- 这些访问 coalesced
- 同时又能分布到多个 channel / bank

### 4.10 这一节的核心总结

可以压缩成一句话：

> 高性能 global memory 访问，靠的不是单一技巧，  
> 而是“coalesced + 足够多并发请求 + 良好的 channel/bank 分布”三者一起成立。

---

## 5. 6.3 Thread Coarsening：为什么有时候“每线程做更多事”反而更快

### 5.1 先理解为什么“最细粒度并行”不是永远最优

到目前为止，本书大多数 kernel 都采用：

> 一个线程处理最小单位工作

例如：

- 向量加法：一个线程一个输出元素
- 图像处理：一个线程一个像素
- 矩阵乘法：一个线程一个输出元素

这种设计的最大优点是：

- 并行度暴露得最充分
- 硬件可以自由地并行执行或串行调度
- 透明可扩展性最好

但它也有代价。  
书里把这个代价概括成：

> the price of parallelism

### 5.2 并行化的代价可能是什么

书里列出的典型代价包括：

- 不同 block 重复加载同样的数据
- 冗余工作
- 同步开销
- 控制分歧开销

如果硬件真的能把这些工作高度并行地跑起来，这些代价往往值得。  
但如果硬件最终还是把很多 block 串行地跑，那这些代价就有一部分白付了。

### 5.3 thread coarsening 的定义

thread coarsening 的核心思想是：

> 让每个线程负责多个原本由多个线程分别处理的工作单元。

换句话说，就是：

- 减少线程数量
- 提高每线程工作粒度
- 用较少的线程完成同样的总工作量

### 5.4 为什么 coarsening 在 tiled matmul 上有意义

书里继续用 tiled 矩阵乘法举例。

假设两个相邻输出 tile：

- 需要不同的 `N` tile
- 却需要相同的 `M` tile

如果让两个不同的 block 分别处理这两个输出 tile，那么：

- 这两个 block 都得从 global memory 重新加载同一块 `M`

这是冗余加载。

如果硬件最终把这两个 block 串行执行，那么：

- 这份 `M` tile 明明可以复用
- 却被重复搬了两次

这就是 coarsening 的切入点。

### 5.5 coarsening 后发生了什么

书里的做法是：

- 让一个 block 不只算一个输出 tile
- 而是算多个相邻输出 tile
- 于是每个线程也要负责多个输出元素

这样做的收益是：

- 同一块 `M` tile 可以在一个 block 内复用到多个输出 tile
- 减少了重复 global memory 加载

### 5.6 coarsening factor

书里定义了：

> coarsening factor

也就是：

> 一个 coarsened thread 负责多少个原始工作单元

如果 `COARSE_FACTOR = 4`，就表示：

- 一个线程不只算一个输出元素
- 而是算 4 个相关输出元素

### 5.7 coarsening 在代码层面通常怎么表现

它最常见的代码痕迹有两个：

1. block 负责的数据范围变宽
2. thread 内部多出一个“coarsening loop”

例如概念上：

```c
for (int c = 0; c < COARSE_FACTOR; ++c) {
    // 处理这个线程负责的第 c 个输出元素
}
```

### 5.8 一个直观图示

```mermaid
flowchart TD
    A["原始方案: 一个 block 算一个输出 tile"] --> B["相邻 block 重复加载同一块输入"]
    C["Coarsened 方案: 一个 block 算多个输出 tile"] --> D["同一块输入在 block 内复用更多次"]
    B --> E["更多冗余 global memory traffic"]
    D --> F["更少冗余 traffic"]
```

### 5.9 thread coarsening 什么时候不值得做

书里明确提醒：

> 不是所有 kernel 都值得 coarsen。

例如：

- 向量加法
- RGB 转灰度图

这些例子中，不同线程处理不同元素时几乎没有额外“并行化代价”。  
因此 coarsening 往往不会带来显著收益。

### 5.10 coarsening 的三个主要坑

书里总结得很准确，这里直接拆开讲。

#### 坑 1：没有真正的“并行化代价”可减

如果问题本身没有：

- 重复加载
- 冗余工作
- 显著同步开销

那 coarsening 很可能只是让线程更笨重，却没有带来真实收益。

#### 坑 2：并行度暴露太少，硬件反而吃不饱

coarsening 会减少总线程数量。  
如果 coarsening 因子过大，就可能出现：

- 硬件可用资源很多
- 但暴露给硬件的并行工作不够

这会降低透明可扩展性。

#### 坑 3：资源消耗上升，occupancy 被拖低

coarsening 常常意味着：

- 更多寄存器
- 更复杂的中间状态
- 有时更高 shared memory 使用

如果这些资源开销增长太多，最终可能让 occupancy 下降。  
这样反而会抵消 coarsening 本来想获得的收益。

### 5.11 对 coarsening 的一个务实理解

你可以把它记成一句话：

> 当硬件本来就要把很多细粒度工作串起来跑时，  
> 不如程序员主动把一部分串行性收进线程内部，以减少冗余成本。

但前提是：

> 真的有冗余成本可减，而且不会把并行度和 occupancy 伤得太重。

---

## 6. 6.4 A Checklist of Optimizations：一张非常值得反复看的优化清单

这一节是全章的“方法论中心”。  
书里把第一部分出现过、以及后面会继续用到的通用优化，整理成了一张 checklist。

下面把它重新整理成更适合记忆的形式。

### 6.1 优化清单总览

| 优化 | 主要解决什么 | 常见策略 |
| --- | --- | --- |
| Maximizing occupancy | 隐藏流水线和内存延迟 | 控制 threads/block、registers/thread、shared memory/block |
| Enabling coalesced global memory accesses | 提高 global memory 带宽利用率 | 线程重映射、数据重布局、corner turning |
| Minimizing control divergence | 提高 warp SIMD 效率 | 让同一 warp 中线程走相似控制路径 |
| Tiling reused data | 减少重复 global memory 流量 | 把重用数据放进 shared memory / registers |
| Privatization | 降低原子更新与共享更新冲突 | 先更新私有副本，再合并回全局结果 |
| Thread coarsening | 减少并行化开销 | 一个线程处理多个工作单元 |

### 6.2 Maximizing Occupancy

这一条来自第 4、5 章。

作用：

- 让 SM 上有足够多线程
- 隐藏计算流水线延迟
- 也隐藏内存访问延迟

策略：

- 调整 block 大小
- 控制寄存器使用
- 控制 shared memory 使用

### 6.3 Enabling Coalesced Global Memory Accesses

这一条来自本章。

作用：

- 减少 global memory traffic
- 提高 burst / cache line 利用率

常见策略：

1. 在线程到数据的映射上做调整
2. 在数据布局上做调整
3. 先 coalesced 地搬到 shared memory，再在 shared memory 中做不规则访问

这第三种策略，书里已经用 `corner turning` 做了示范。

### 6.4 Minimizing Control Divergence

这一条来自第 4 章。

作用：

- 提高 SIMD 执行效率
- 减少 warp 内空闲线程

常见策略：

- 调整工作划分，使一个 warp 中线程工作更接近
- 调整数据布局，使相邻线程遇到更相似的数据分布

### 6.5 Tiling of Reused Data

这一条来自第 5 章。

作用：

- 减少 global memory 重复读取
- 提高数据局部性

策略：

- 把 block 内会重复使用的数据搬到 shared memory
- 或者进一步放进寄存器

### 6.6 Privatization

这一条在第 6 章只是预告，还没真正展开。

核心思想是：

> 先更新私有副本，最后再合并回全局共享对象。

它特别适用于：

- 原子操作冲突很多
- 多线程争用同一输出位置

后面在 histogram、graph traversal 等模式里会反复见到。

### 6.7 Thread Coarsening

这一条是本章刚讲的。

作用：

- 减少冗余加载
- 减少冗余工作
- 降低同步与控制流开销

但注意它的副作用：

- 可能降低并行度
- 可能增加寄存器或 shared memory 使用
- 可能伤 occupancy

### 6.8 为什么这张清单很重要

因为以后你看任何新的并行模式时，都可以先拿它来问一遍：

1. occupancy 满了吗？
2. global memory 访问 coalesced 吗？
3. warp 有明显 divergence 吗？
4. 有没有重用数据值得 tile 到 shared memory？
5. 输出竞争严重吗，是否该 privatize？
6. 并行化代价是不是高到值得做 coarsening？

这就是 CUDA 工程里非常实用的一种“第一轮体检”方法。

---

## 7. 6.5 Knowing Your Computation’s Bottleneck：为什么优化前必须先知道卡在哪

### 7.1 这一节是全章的落点

到这一步，书里终于把最重要的工程原则说透了：

> 任何优化，本质上都是“多用一种资源，少压另一种资源”。  
> 如果你没打中真正的瓶颈，优化可能没效果，甚至会更差。

这就是：

> know your bottleneck

### 7.2 什么叫 bottleneck

一个计算真正被哪种资源限制住，这种限制资源就叫：

> performance bottleneck

可能的瓶颈包括：

- global memory bandwidth
- memory latency
- occupancy
- control divergence
- atomic contention
- 算术吞吐

### 7.3 为什么优化常常是“资源交换”

书里举了一个很典型的例子：

> shared memory tiling 用更多 shared memory，来减少 global memory 带宽压力。

这个优化在什么情况下好？

- 当 global memory bandwidth 是瓶颈
- 当数据确实有重用

这个优化在什么情况下可能更差？

- 当 occupancy 已经被 shared memory 使用量限制住
- 再继续加 shared memory，只会把 occupancy 压得更低

这说明：

> 一个优化不可能脱离 bottleneck 判断单独评价。

### 7.4 profiling 为什么不可替代

书里明确指出：

> GPU 平台通常提供 profiling 工具，帮助你识别 bottleneck。

这件事很重要，因为：

- 同一个 kernel 在不同 GPU 上可能瓶颈不同
- 不同设备的带宽、缓存、SM 资源都不同
- 靠直觉猜性能，很容易错

所以真正工程化的优化流程通常是：

1. 先 profile
2. 找瓶颈
3. 对准瓶颈做优化
4. 再 profile 验证效果

### 7.5 这一节最值得背的一句话

可以直接记成：

> 不要优化你最熟悉的那一部分，  
> 要优化真正限制性能的那一部分。

---

## 8. 6.6 Summary：本章真正需要记住的核心结论

### 8.1 coalescing 解决的是 global memory 请求质量问题

如果 warp 中线程访问地址连续规整，硬件就更容易把访问合并成较少事务，提高带宽利用率。

### 8.2 latency hiding 解决的是“请求还不够多”问题

即使单次请求质量很好，仍然需要：

- 足够多线程
- 足够多并发访问
- 良好的 channel / bank 分布

才能真正把内存系统利用起来。

### 8.3 thread coarsening 是“减少并行化代价”的工具，不是万金油

当并行化本身带来冗余加载、冗余工作或同步开销时，coarsening 可能很有效。  
但如果用得过头，会伤害并行度和 occupancy。

### 8.4 checklist 的意义是把优化变成系统流程

不是想到什么技巧就试什么，而是：

- occupancy
- coalescing
- divergence
- tiling
- privatization
- coarsening

按这个顺序或类似顺序系统检查。

### 8.5 bottleneck 判断永远先于优化选择

没有 bottleneck 判断的优化，就是猜。

---

## 9. 严谨理解本章时最容易混淆的 12 个点

### 9.1 coalescing 不是“线程一起访问”就够了

关键在于：

- 地址是否相邻
- 布局是否合适
- 是否有利于硬件把请求合并

### 9.2 row-major 下“按行访问”通常更自然地 coalesced

而“按列访问”很容易变成 stride 很大的访问模式。

### 9.3 shared memory 不需要像 DRAM 那样依赖 burst 才高效

所以它非常适合作为 corner turning 的中转层。

### 9.4 coalescing 解决不了 DRAM 本身长延迟的问题

它只能减少和优化事务；  
真正隐藏延迟仍需要足够多线程和 memory-level parallelism。

### 9.5 occupancy 高不是唯一目标，但经常是前提

很多优化都默认你至少有足够线程去隐藏延迟。

### 9.6 channel 和 bank 并行性利用不好，也会掉带宽

即使访问是 coalesced 的，如果所有请求都撞在同一 channel / bank 上，吞吐仍会差。

### 9.7 thread coarsening 不是“让每个线程多算一点”这么简单

真正有意义的是：

- 它是否减少了并行化代价
- 是否保住了足够并行度

### 9.8 向量加法、灰度图这种问题通常不太需要 coarsening

因为它们几乎没有显著的冗余加载或同步成本。

### 9.9 coarsening 因子往往设备相关、数据相关

并没有一个永远最优的固定值。

### 9.10 checklist 不是“必须全部做”，而是“必须全部考虑”

不同问题的瓶颈不同，实际命中的优化项也不同。

### 9.11 共享内存 tiling 很强，但不一定总是该上

如果你的瓶颈不是 global memory bandwidth，或者 shared memory 已经在压 occupancy，继续加 tiling 可能变差。

### 9.12 profiling 不是补充步骤，而是核心步骤

没有 profile，就很难知道自己是不是在对真正的瓶颈下手。

---

## 10. 三个最小模板

### 10.1 模板一：判断访问是否天然 coalesced

思考问题：

1. warp 中连续线程访问的地址是否连续
2. 这些地址是否来自同一行的相邻元素
3. 是否存在大 stride

如果更接近：

```text
base + threadIdx.x
```

通常就更健康。

### 10.2 模板二：corner turning 思维模板

```text
global memory:
    先按有利于 coalescing 的方式加载

shared memory:
    再按算法真正需要的方式访问或重排
```

### 10.3 模板三：优化前的 bottleneck 检查

```text
1. 先 profile
2. 找瓶颈资源
3. 选匹配优化
4. 再 profile 验证
```

---

## 11. 本章学习后的最小记忆卡片

如果把整章压缩成最小记忆单元，建议记住下面 8 条：

1. 同一个 warp 中连续线程访问连续地址，通常更容易 coalesced。
2. row-major 下按行访问天然更有利于 coalescing。
3. DRAM 慢不仅因为单次访问慢，还因为需要 burst / bank / channel 级并行才能打满吞吐。
4. occupancy 高有助于隐藏计算延迟，也有助于隐藏内存延迟。
5. corner turning 的本质是：global memory 按硬件喜欢的方式搬，shared memory 按算法喜欢的方式用。
6. thread coarsening 用来减少并行化代价，但会减少并行度并可能伤 occupancy。
7. 优化清单比单个技巧更重要，因为它提供了系统排查思路。
8. 不知道 bottleneck 就开始优化，基本是在猜。

---

## 12. 对应任务

下面这组任务按“访存模式判断 -> latency hiding 理解 -> coarsening 权衡 -> bottleneck 分析”组织。  
做完以后，第 6 章的核心内容就真正落地了。

### 12.1 基础任务：判断 coalesced 还是 uncoalesced

任务：

假设 `Width = 1024`，一个 warp 中连续线程的 `threadIdx.x` 依次为 `0..31`。  
判断下面两种访问模式更可能是 coalesced 还是 uncoalesced，并说明理由：

1. `M[k * Width + col]`
2. `M[col * Width + k]`

完成标准：

- 能指出第一种更接近“同一行连续列”
- 能指出第二种是大步长 stride 访问

### 12.2 基础任务：row-major 手算地址

任务：

有一个 `height = 8`、`width = 16` 的二维数组，采用 row-major 布局。  
求：

1. `(row=2, col=3)` 的线性地址偏移
2. `(row=2, col=4)` 的线性地址偏移
3. `(row=3, col=3)` 的线性地址偏移

然后说明：

- 哪两个元素在内存中相邻
- 哪种线程映射更有利于 coalescing

完成标准：

- 正确使用 `row * width + col`
- 能把地址连续性和 warp 访问模式联系起来

### 12.3 基础任务：解释 corner turning

任务：

用你自己的话解释：

1. corner turning 解决的是什么问题
2. 为什么 shared memory 适合做这个中转
3. 为什么它常出现在矩阵和卷积类问题中

完成标准：

- 不能只写定义
- 必须明确提到“global memory 中先按 coalesced 方式搬运”

### 12.4 进阶任务：分析 DRAM latency hiding

任务：

解释下面三个概念在隐藏内存延迟中的作用：

1. burst
2. bank
3. channel

然后说明它们和“有很多线程同时发起访问”之间的关系。

完成标准：

- 不只是定义名词
- 必须说清楚为什么 occupancy 会帮助利用 DRAM 并行性

### 12.5 进阶任务：比较细粒度并行与 thread coarsening

任务：

对比下面两种方案：

1. 一个线程处理一个输出元素
2. 一个线程处理 4 个相邻输出元素

请分析：

- 哪种方案暴露的并行度更高
- 哪种方案可能减少冗余加载
- 哪种方案更容易增加寄存器压力
- 哪种方案更可能影响 occupancy

完成标准：

- 不能只说“第二种更快”或“第一种更好”
- 必须指出它们各自的收益和代价

### 12.6 进阶任务：手写一个 coarsened matmul 思路

任务：

以 tiled matmul 为基础，设计一个“每线程负责两个相邻输出列元素”的版本。

要求：

1. 给出新的 `colStart` 公式
2. 说明 `Pvalue` 需要几个实例
3. 说明为什么同一个 `M` tile 可以被更多输出复用

完成标准：

- 逻辑自洽
- 能说清楚 coarsening loop 的作用

### 12.7 进阶任务：根据 checklist 分析一个 kernel

任务：

选你自己写过的一个 CUDA kernel，或者用第 3 章/第 5 章的例子，按下面顺序做一次分析：

1. occupancy 可能高吗
2. global memory 访问是 coalesced 吗
3. 有没有明显 control divergence
4. 有没有数据重用值得 tiling
5. 有没有必要 privatization
6. 有没有必要 thread coarsening

完成标准：

- 不要求每一项都优化
- 但必须能给出“为什么需要/为什么不需要”的理由

### 12.8 挑战任务：分析一个“错误优化”

任务：

假设某 kernel 当前瓶颈是 occupancy，而且 occupancy 已经被 shared memory 使用量卡住。  
这时程序员又引入一个更重的 shared memory tiling 优化。

请分析：

1. 为什么这个优化可能没收益
2. 为什么它甚至可能让性能更差
3. 这体现了哪条本章核心原则

完成标准：

- 必须明确指出“没有命中真正 bottleneck”
- 必须明确指出“资源交换可能朝错误方向发生”

### 12.9 挑战任务：设计一个 profile 驱动的优化流程

任务：

写一段你自己的 CUDA 优化流程，要求至少包含：

1. 如何确定当前 bottleneck
2. 如果瓶颈是 global memory bandwidth，你优先考虑什么
3. 如果瓶颈是 occupancy，你优先考虑什么
4. 优化后你如何验证优化是否真的有效

完成标准：

- 不是泛泛而谈
- 必须体现“先测量，后优化，再验证”的闭环

---

## 13. 下一步怎么学最顺

如果第 6 章你已经吃透了，那么你现在已经具备了第一部分里最重要的性能分析框架：

- 第 4 章：线程如何在硬件上调度
- 第 5 章：数据如何在内存层次中移动与复用
- 第 6 章：如何系统判断并应用常见优化

接下来再进入第 7 章开始的并行模式时，你就不再只是“看代码”，而是能带着下面这些问题去读：

1. 这个模式的主要数据重用在哪里？
2. 哪里的访问会不 coalesced？
3. 哪里的边界处理会造成 divergence？
4. 这里应该 tile 吗？应该 privatize 吗？应该 coarsen 吗？

也就是说，第 6 章结束后，你开始真正拥有“性能工程视角”，这会让后面所有 pattern 章节都更容易看懂。
