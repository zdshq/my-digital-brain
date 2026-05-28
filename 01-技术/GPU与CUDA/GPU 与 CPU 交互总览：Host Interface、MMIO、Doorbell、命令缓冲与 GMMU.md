# GPU 与 CPU 交互总览：Host Interface、MMIO、Doorbell、命令缓冲与 GMMU

本文只回答一个核心问题：

> 当 CPU 侧代码调用 `cudaMalloc`、`cudaMemcpy` 或 `kernel<<<...>>>` 时，GPU 这边到底是谁在接请求，它内部的控制链路长什么样子？

这篇文档的目标不是复刻某一代 NVIDIA 芯片的物理 floorplan，而是建立一套**足够严谨、能解释 CUDA 软件栈和 GPU 控制面的逻辑模型**。

---

## 1. 最短答案

如果只说一句话，那么答案是：

> CPU 直接交互的不是 `SM`，而是 GPU 的**控制入口**，也就是一组面向主机的接口和前端控制逻辑；这些逻辑再把命令分发给内存管理单元、拷贝引擎和计算调度器，最后才轮到 `SM` 真正执行 kernel。

可以先记住下面这张图：

```mermaid
flowchart LR
    CPU["CPU / 用户程序 / 驱动"]
    BUS["PCIe / SoC Interconnect"]
    HI["GPU Host Interface"]
    MMIO["MMIO / BAR Registers"]
    DB["Doorbell"]
    CB["Command Buffer<br/>命令缓冲区"]
    CP["Command Processor / Front-End"]
    GMMU["GMMU / Context / Page Table"]
    CE["Copy Engine"]
    SCH["Compute Scheduler"]
    SM["SM Array"]
    VRAM["VRAM / Device Memory"]

    CPU <-->|读写控制信息| BUS
    BUS --> HI
    CPU -->|写寄存器| MMIO
    CPU -->|提交命令描述符| CB
    CPU -->|写 doorbell| DB
    MMIO --> HI
    DB --> HI
    HI --> CP
    CB --> CP
    CP --> GMMU
    CP --> CE
    CP --> SCH
    GMMU --> VRAM
    CE <--> VRAM
    SCH --> SM
    SM <--> VRAM
```

从软件视角看，这条链可以浓缩为：

```text
CPU 发请求
-> 驱动把请求翻译成硬件命令
-> GPU 前端接收命令
-> GPU 内部控制单元分发任务
-> 对应执行单元完成工作
```

---

## 2. 先把“事实”和“抽象”分开

为了避免把教学模型误认为某一代 GPU 的精确物理实现，先把本文里的两类内容分开。

| 类别 | 内容 | 严谨性说明 |
| --- | --- | --- |
| 官方文档可直接确认的事实 | CUDA Runtime 建立在 Driver API 之上 | NVIDIA 官方 CUDA Programming Guide 明确说明 |
| 官方文档可直接确认的事实 | Runtime 会创建 `primary context`，必要时 JIT 并把 device code 装入 device memory | NVIDIA 官方 CUDA Programming Guide 明确说明 |
| 官方文档可直接确认的事实 | `cuMemAlloc` 在 device 上分配 linear memory，并返回 device pointer | NVIDIA 官方 CUDA Driver API 明确说明 |
| 官方文档可直接确认的事实 | CUDA 暴露了虚拟地址保留、映射、访问权限设置等 VMM 接口 | NVIDIA 官方 CUDA Driver API 明确说明 |
| 教学型逻辑抽象 | `Host Interface`、`Command Processor`、`Doorbell`、`Command Buffer` | 这是现代 GPU 和其他高性能设备的通用控制面模型；不同厂商、不同代际的名字和边界会不同 |
| 教学型逻辑抽象 | “CPU 面对的是 GPU 的门口和调度室，不是 SM” | 这是为了帮助理解控制链路而做的抽象总结 |

所以阅读本文时要有一个意识：

> `cudaMalloc`、`cudaMemcpy`、kernel launch 的软件语义是可以由官方文档确认的；而 Host Interface、doorbell、命令前端这些名字，更接近一套硬件控制面的通用抽象。

---

## 3. GPU 内部谁和 CPU 直接交互

从逻辑上看，CPU 真正面对的是下面几类部件：

| 组件                            | 是否是 CPU 的直接接触面      | 主要职责                             | 你可以怎样理解          |
| ----------------------------- | ------------------- | -------------------------------- | ---------------- |
| Host Interface                | 是                   | 接收来自 CPU/总线的访问，处理寄存器读写、中断、DMA 协调 | GPU 的“门口”        |
| MMIO / BAR Registers          | 是                   | 给 CPU 暴露可读写的控制寄存器                | GPU 的“控制面板”      |
| Doorbell                      | 是                   | 让 CPU 低成本通知 GPU“有新命令来了”          | GPU 的“门铃”        |
| Command Buffer                | 间接                  | 存放命令描述符，供 GPU 前端读取               | GPU 要执行的“任务清单”   |
| Command Processor / Front-End | 否，但它是 CPU 提交命令后的第一站 | 取命令、解码、分发到后端单元                   | GPU 的“调度室”       |
| GMMU / Context / Page Table   | 否                   | 负责 GPU 虚拟地址翻译和进程隔离               | GPU 的“地址翻译和权限系统” |
| Copy Engine                   | 否                   | 执行主机到设备、设备到设备等数据搬运               | GPU 的“搬运工”       |
| Compute Scheduler             | 否                   | 把计算任务派发给 SM                      | GPU 的“计算排班器”     |
| SM                            | 否                   | 真正执行 CUDA kernel 指令流             | GPU 的“计算工人”      |

这里最重要的结论是：

> `SM` 负责算，**不负责接主机命令**。  
> CPU 先接触的是 GPU 的寄存器、命令队列和前端控制逻辑。

---

## 4. 从最本质出发：什么叫“驱动 GPU”

硬件并不理解 `cudaMalloc` 或 `kernel<<<...>>>` 这样的高级接口。

硬件真正理解的是：

- 某个寄存器被写成了什么值
- 某段内存里放了怎样的命令描述符
- 某个上下文和页表是否已经建立
- 某个 doorbell 是否被触发
- 某个 DMA 或 compute 队列是否可以开工

所以，“驱动 GPU”在本质上就是：

> 用有权限的软件，把 GPU 的硬件状态从 A 改到 B，让它开始按协议工作。

换句话说，驱动的工作不是“替 GPU 做运算”，而是：

1. 配置资源
2. 建立地址映射
3. 提交命令
4. 通知 GPU 开始执行
5. 处理完成、中断和错误

可以用下面这张时序图来理解：

```mermaid
sequenceDiagram
    participant App as 用户程序 / CUDA Runtime
    participant KDrv as 内核驱动
    participant HI as Host Interface
    participant CP as Command Processor
    participant GMMU as GMMU
    participant CE as Copy Engine
    participant SCH as Compute Scheduler
    participant SM as SM

    App->>KDrv: 通过 runtime/driver API 发起请求
    KDrv->>KDrv: 准备命令缓冲区、上下文、参数
    KDrv->>HI: 写 MMIO 寄存器
    KDrv->>HI: 写 doorbell，通知“有新命令”
    HI->>CP: 命令到达前端
    CP->>GMMU: 检查上下文、地址空间、页表
    alt 数据搬运
        CP->>CE: 分发 memcpy / DMA 任务
        CE-->>KDrv: 完成状态 / 中断
    else 计算任务
        CP->>SCH: 分发 kernel launch
        SCH->>SM: 派发线程块到 SM
        SM-->>KDrv: 完成状态 / 中断
    end
    KDrv-->>App: 返回结果或唤醒等待线程
```

---

## 5. Host Interface、MMIO、Doorbell、Command Buffer 到底是什么

这一节把最容易混淆的四个词拆开。

### 5.1 Host Interface

`Host Interface` 是 GPU 面向主机侧总线的接口层。

对离散 GPU 来说，通常接在：

- `PCIe`
- 某些平台上的高速片间互联

对 SoC 或一体化系统来说，可能接在片上互联上。

它做的事通常包括：

- 接收 CPU 发来的寄存器访问
- 处理主机到设备的命令入口
- 协助 DMA 读写
- 处理中断

你可以把它理解成：

> GPU 对外的“门口”和“收发室”。

### 5.2 MMIO / BAR Registers

`MMIO` 是 Memory-Mapped I/O，意思是：

> CPU 通过“像访问内存一样的方式”访问设备寄存器。

对 PCIe 设备来说，常见做法是设备暴露一段 `BAR`（Base Address Register）空间，CPU 访问这片地址，实际上是在访问设备寄存器。

这些寄存器可能用来：

- 设置当前上下文
- 设置命令缓冲区地址
- 读取状态位
- 清中断
- 触发 doorbell

可以把它理解成：

> 给 CPU 提供的一排旋钮和开关。

### 5.3 Doorbell

`Doorbell` 不是 CUDA API 术语，而是设备驱动和高性能队列模型里的常见概念。

它的本质是：

> CPU 在把命令写好之后，再额外写一个很小的通知点，告诉设备“你可以去取新命令了”。

为什么不让 GPU 一直轮询命令队列？

因为那样会浪费带宽和功耗。  
更常见的做法是：

1. CPU 先把命令描述符写到命令缓冲区
2. CPU 再写一个 doorbell 寄存器或门铃位置
3. GPU 前端看到 doorbell 变化后，开始取命令

所以 doorbell 的角色就是：

> 它不是“命令本身”，而是“命令到了”的通知。

### 5.4 Command Buffer

`Command Buffer` 是一块 GPU 可见内存，里面放的是：

- launch descriptor
- copy descriptor
- 同步命令
- 上下文切换相关命令

命令缓冲区的位置可能在：

- 主机内存中，但 GPU 可以通过 DMA 读取
- GPU 本地可见内存中

这取决于具体实现。

它的作用是：

> 让 CPU 不需要每做一步都去写很多寄存器，而是把一批任务写成命令列表，再统一交给 GPU 前端处理。

### 5.5 这四者之间的关系

```mermaid
flowchart LR
    CPU["CPU / 驱动"]
    CB["Command Buffer<br/>任务清单"]
    MMIO["MMIO Registers<br/>控制面板"]
    DB["Doorbell<br/>新命令通知"]
    HI["Host Interface"]
    CP["Command Processor"]

    CPU -->|写任务描述符| CB
    CPU -->|配置寄存器| MMIO
    CPU -->|写门铃| DB
    MMIO --> HI
    DB --> HI
    CB --> CP
    HI --> CP
```

用一句话总结：

> `Command Buffer` 放“要做什么”，`MMIO` 放“配置项”，`Doorbell` 说“开始看”，`Host Interface` 负责把这些信息送进 GPU。

---

## 6. GMMU 是什么，为什么它很关键

`GMMU` 可以粗略理解成 `GPU Memory Management Unit`，也就是 GPU 侧的地址翻译单元。

它对应于 CPU 世界里的：

- `MMU`
- 页表
- TLB
- 地址空间隔离

GPU 访问显存时，并不是拿着程序里的虚拟地址直接去撞物理 VRAM；它也需要做地址翻译和权限检查。

所以在现代 GPU 里，控制面一定离不开：

- context
- page table
- virtual address
- access permission

这也是为什么 `cudaMalloc` 不是“GPU 上跑了一个普通 malloc”，而是牵涉到：

1. 驱动选择/保留设备内存
2. 建立或更新 GPU 地址映射
3. 返回 device pointer

CUDA Driver API 暴露的这些接口，正是这个过程的直接证据：

- `cuMemAddressReserve`
- `cuMemCreate`
- `cuMemMap`
- `cuMemSetAccess`

所以从系统视角看，`cudaMalloc` 背后不是简单分配数组，而是：

> “为当前进程建立一段 GPU 可访问、具备合法权限的地址空间映射”。

---

## 7. 三条最重要的执行路径

下面把你最关心的三个 CUDA 操作拆开看。

### 7.1 `cudaMalloc` 的路径

```mermaid
flowchart LR
    A["主机代码<br/>cudaMalloc(&d_ptr, size)"]
    B["CUDA Runtime"]
    C["CUDA Driver / 内核驱动"]
    D["Context / GMMU / 页表管理"]
    E["VRAM 分配"]
    F["返回 device pointer"]

    A --> B --> C --> D --> E --> F
```

这里真正发生的事是：

1. 主机线程调用 `cudaMalloc`
2. Runtime 进入 Driver
3. Driver 确保当前设备上下文有效
4. Driver 申请设备内存，并建立/更新 GPU 地址映射
5. 返回一个 device pointer 给 CPU 侧变量

关键结论：

- 这条路径主要是**控制面和内存管理在工作**
- 一般**不是 SM 在工作**

### 7.2 `cudaMemcpy` 的路径

```mermaid
flowchart LR
    A["主机代码<br/>cudaMemcpy(...)"]
    B["CUDA Runtime / Driver"]
    C["Command Processor"]
    D["Copy Engine / DMA"]
    E["Host Memory"]
    F["VRAM"]

    A --> B --> C --> D
    D <--> E
    D <--> F
```

这里的重点是：

- 主机和设备之间的数据搬运，通常更接近于“专门的搬运路径”
- 常见承载者是 `DMA / Copy Engine`
- 计算用的 `SM` 不一定参与这个搬运动作

关键结论：

- `cudaMemcpy` 的典型执行载体是**拷贝引擎**
- 它和“跑 kernel 的 SM”是两条不同路径

### 7.3 `kernel<<<...>>>` 的路径

```mermaid
flowchart LR
    A["主机代码<br/>kernel<<<grid, block>>>()"]
    B["CUDA Runtime / Driver"]
    C["Command Buffer + Doorbell"]
    D["Command Processor"]
    E["Compute Scheduler"]
    F["SM Array"]

    A --> B --> C --> D --> E --> F
```

这里的重点是：

1. CPU 侧不是“直接调用 SM”
2. 而是先把 kernel launch 封装成命令
3. 前端和调度器再把线程块派发给 SM

关键结论：

- 这里 `SM` 才是真正的用户 device code 执行载体
- 但 `SM` 是链路的最后一段，不是 CPU 的直接接口

---

## 8. 谁在“执行软件”

这个问题最容易混淆，所以单独列一张表。

| 软件或动作 | 主要执行载体 | 说明 |
| --- | --- | --- |
| 你的主机 C/C++ 代码 | CPU | 普通进程代码 |
| CUDA Runtime 的主体逻辑 | CPU | 主机库函数 |
| CUDA Driver 的主体逻辑 | CPU + 内核态驱动 | 负责资源管理和设备控制 |
| 设备控制固件的一部分 | GPU 内部微控制器 / 固件处理器 | 用于辅助管理和控制，不是主力计算载体 |
| `cudaMemcpy` 对应的数据搬运 | Copy Engine / DMA | 典型情况下不是 SM |
| CUDA kernel | SM | 真正执行大规模并行计算 |

因此，严格地说：

> GPU 里并不存在一个“完全等价于 CPU 的单一总执行核”。  
> GPU 是**控制微处理器/前端逻辑 + 地址翻译/内存系统 + 专用引擎 + SM 阵列**共同组成的系统。

---

## 9. 为什么 CPU 不能直接去碰 SM

因为 `SM` 不是设计给 CPU 用寄存器逐条手工驱动的。

`SM` 更像一个被调度器喂任务的并行计算后端。  
CPU 之所以不直接控制 `SM`，本质上是因为现代 GPU 采用的是：

> `命令提交模型（command submission model）`

也就是说：

- CPU 提交命令
- 前端取命令
- 调度器决定如何分发
- 后端单元执行

这样做的好处是：

1. CPU 不需要理解每个 SM 的微观时序
2. GPU 可以统一调度 copy、compute、sync 等不同类型任务
3. 便于做多进程、多上下文隔离
4. 便于维护显存、页表和权限模型

---

## 10. 用一个完整例子把链路串起来

假设有这样一段代码：

```cpp
float *d;
float h[4] = {1, 2, 3, 4};

cudaMalloc(&d, sizeof(h));
cudaMemcpy(d, h, sizeof(h), cudaMemcpyHostToDevice);
myKernel<<<1, 4>>>(d);
cudaMemcpy(h, d, sizeof(h), cudaMemcpyDeviceToHost);
cudaFree(d);
```

可以把它拆成四个不同的“谁在干活”：

| 调用 | 主要工作内容 | 主要执行载体 |
| --- | --- | --- |
| `cudaMalloc` | 分配显存，建立设备地址映射 | CPU 上的驱动逻辑 + GPU 内存管理路径 |
| `cudaMemcpy(...HostToDevice)` | 搬运数据到显存 | Copy Engine / DMA |
| `myKernel<<<1,4>>>(d)` | 真正对数据做计算 | SM |
| `cudaMemcpy(...DeviceToHost)` | 把结果搬回主机 | Copy Engine / DMA |

所以这段程序里：

- 不是所有事都由 `SM` 完成
- 也不是所有事都由 CPU 完成
- 而是不同路径各自承担不同角色

---

## 11. 最终心智模型

把全文收束成一句最值得记住的话：

> CPU 面对的 GPU，不是“算数的那部分”，而是“接命令、管上下文、管地址映射、再把工作派给后端单元的控制面”。

你可以把 GPU 逻辑上看成两大面：

```mermaid
flowchart TB
    subgraph Control["控制面 Control Plane"]
        HI["Host Interface"]
        MMIO["MMIO / BAR"]
        DB["Doorbell"]
        CP["Command Processor"]
        CTX["Context / GMMU / Page Table"]
        CE["Copy Engine"]
        SCH["Compute Scheduler"]
    end

    subgraph Data["执行面 Data / Compute Plane"]
        SM["SM Array"]
        VRAM["VRAM"]
    end

    HI --> CP
    MMIO --> HI
    DB --> HI
    CP --> CTX
    CP --> CE
    CP --> SCH
    SCH --> SM
    CE <--> VRAM
    SM <--> VRAM
```

这张图里：

- `Control Plane` 负责接主机命令、管状态、管资源、管分发
- `Compute Plane` 负责真正搬数据和做计算

而 `SM` 属于后者，不属于前者。

---

## 12. 与 CUDA 官方文档能对应上的几点

下面这些点，可以和 CUDA 官方文档直接对上：

| 结论 | 对应的官方信息 |
| --- | --- |
| Runtime 建立在 Driver API 之上 | CUDA Programming Guide 明确说明 runtime is built on top of the CUDA driver API |
| Runtime 会创建 `primary context` | CUDA Programming Guide `Initialization` 章节 |
| 必要时 device code 会被 JIT 并加载到 device memory | CUDA Programming Guide `Initialization` 章节 |
| `cuMemAlloc` 在 device 上分配 linear memory 并返回 device pointer | CUDA Driver API `cuMemAlloc` |
| CUDA 暴露虚拟地址保留、映射、访问控制接口 | CUDA Driver API Virtual Memory Management |

这些官方事实支持我们建立这样一条理解链：

```text
主机代码
-> Runtime
-> Driver
-> 上下文 / 地址空间 / 设备内存
-> 命令提交
-> 后端执行单元
```

---

## 13. 参考资料

下面这些资料是本文的主要依据：

1. NVIDIA CUDA C Programming Guide  
   https://docs.nvidia.com/cuda/cuda-c-programming-guide/index.html

2. NVIDIA CUDA C Programming Guide - Initialization  
   https://docs.nvidia.com/cuda/cuda-c-programming-guide/index.html#initialization

3. NVIDIA CUDA C Programming Guide - Unified Virtual Address Space  
   https://docs.nvidia.com/cuda/cuda-c-programming-guide/index.html#unified-virtual-address-space

4. NVIDIA CUDA Runtime API - Memory Management  
   https://docs.nvidia.com/cuda/cuda-runtime-api/group__CUDART__MEMORY.html

5. NVIDIA CUDA Driver API - `cuMemAlloc`  
   https://docs.nvidia.com/cuda/cuda-driver-api/group__CUDA__MEM.html

6. NVIDIA CUDA Driver API - Virtual Memory Management  
   https://docs.nvidia.com/cuda/cuda-driver-api/group__CUDA__VA.html

---

## 14. 一句话总结

如果后面你只想保留一个极简结论，那就是：

> CPU 并不直接和 `SM` 打交道；CPU 交互的是 GPU 的 `Host Interface + MMIO/doorbell + Command Processor` 这一整套控制入口，后者再通过 `GMMU`、`Copy Engine` 和 `Compute Scheduler` 把工作交给真正执行 kernel 的 `SM`。
