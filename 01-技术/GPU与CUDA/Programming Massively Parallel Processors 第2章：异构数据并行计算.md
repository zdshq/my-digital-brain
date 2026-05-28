# Programming Massively Parallel Processors 第2章：异构数据并行计算

> 基于 *Programming Massively Parallel Processors: A Hands-on Approach (4th Edition)* 第 2 章内容重写。  
> 目标不是机械翻译，而是把本章真正要建立的 CUDA 心智模型讲清楚。

## 1. 本章定位

第 2 章是整本书里第一个真正把你带入 CUDA 编程模型的章节。它解决的不是“如何做高级优化”，而是更基础也更关键的问题：

1. 什么样的问题天然适合 GPU。
2. CPU 和 GPU 在一个 CUDA 程序里如何分工。
3. 串行 `for` 循环怎样改写成“一个线程负责一次迭代”的并行形式。
4. 一个最小 CUDA 程序如何完成：
   `分配设备内存 -> 拷贝输入 -> 启动 kernel -> 取回结果 -> 释放内存`

如果这一章吃透，后面学习 block 协作、shared memory、memory coalescing、occupancy 时，你就不会只是背 API，而是能理解这些设计为什么存在。

---

## 2. 2.1 Data Parallelism：本章真正的起点

### 2.1 什么是数据并行

数据并行的核心含义是：

> 针对数据集中不同部分的计算彼此独立，因此可以并行执行。

现代程序变慢，很多时候不是因为某一步运算特别复杂，而是因为待处理的数据量太大：

- 图像和视频应用要处理海量像素
- 科学计算要处理大量网格点
- 分子动力学要处理大量粒子或原子相互作用
- 调度类问题要处理大量实体与约束

如果这些数据元素之间的计算依赖很弱，或者局部独立，那么就可以把它们拆开，让大量线程同时处理。

### 2.2 灰度图转换为什么是典型例子

本章先用彩色图像转灰度图来说明数据并行。

对于每个像素，书中使用的亮度公式是：

```text
L = r * 0.21 + g * 0.72 + b * 0.07
```

这里最重要的不是具体系数，而是：

- 第 `p` 个像素的输出只依赖第 `p` 个像素自己的输入
- 不需要等待其他像素算完
- 所以可以把“每个像素的灰度计算”交给不同线程独立完成

```mermaid
flowchart LR
    I0["像素 0: (r0,g0,b0)"] --> O0["L0"]
    I1["像素 1: (r1,g1,b1)"] --> O1["L1"]
    I2["像素 2: (r2,g2,b2)"] --> O2["L2"]
    I3["像素 3: (r3,g3,b3)"] --> O3["L3"]
```

这就是最经典的数据并行模式：

- 同一段计算逻辑
- 作用在大量彼此独立的数据元素上

### 2.3 即使“看起来全局”的操作也可能可并行

书里专门提醒了一点：即使像“求整张图像平均亮度”这种看起来是全局操作，也可以先拆成很多局部独立的小计算，再逐步汇总。

这其实是在为后面的 `reduction` 做铺垫。  
也就是说：

- 不是只有“完全独立”的问题才有并行性
- 很多全局问题也可以通过重新组织计算过程获得并行性

### 2.4 数据并行 vs 任务并行

这两个概念很容易混淆，但本章重点明确偏向数据并行。

| 维度 | 数据并行 | 任务并行 |
| --- | --- | --- |
| 核心思想 | 不同执行单元做相同的事 | 不同执行单元做不同的事 |
| 差异来源 | 数据切分不同 | 任务类型不同 |
| 常见场景 | 图像处理、向量运算、矩阵运算 | I/O、数据传输、不同模块并发 |
| 扩展性来源 | 数据规模越大，可生成的并行工作越多 | 独立任务数量决定上限 |

这一章最关键的观点是：

> 对于大规模应用，数据并行往往是可扩展性的主要来源。

任务并行也重要，但本章暂时只把它作为背景概念。

---

## 3. 2.2 CUDA C Program Structure：Host 和 Device 的协作模型

### 3.1 CUDA 程序不是“只在 GPU 上跑”

CUDA C 程序的结构直接反映了异构计算系统的现实：

- `Host`：CPU + 主机内存
- `Device`：GPU + 设备全局内存

一个 CUDA 源文件里可以同时包含：

- 普通的主机代码
- 带 CUDA 关键字标记的设备代码

默认情况下，普通 C/C++ 代码仍然是 host code。  
只有显式标记的部分才会成为 device code。

### 3.2 执行流程的最小模型

书中给出的执行模型可以概括为：

```mermaid
flowchart TD
    A["Host 串行代码开始执行"] --> B["Host 调用 kernel"]
    B --> C["CUDA 运行时在 GPU 上启动一个 grid"]
    C --> D["grid 中大量线程并行执行同一份 kernel 代码"]
    D --> E["grid 完成"]
    E --> F["控制流回到 Host 继续执行"]
```

注意两点：

1. 这是一个简化模型，用于入门。
2. 真实程序里，CPU 和 GPU 的执行可以重叠，但本章先不展开。

### 3.3 grid 是什么

当 host 调用一个 kernel 时，运行时会在 device 上启动大量线程。  
这些由一次 kernel 调用产生的全部线程，统称为一个 `grid`。

本章里你只需要先记住：

- 一次 kernel 调用 = 启动一个 grid
- 一个 grid 里包含大量线程
- 这些线程执行相同的 kernel 代码

---

## 4. 2.3 A Vector Addition Kernel：从串行循环到并行线程

### 4.1 为什么用向量加法

向量加法是 CUDA 世界里的“并行版 Hello World”：

```text
C[i] = A[i] + B[i]
```

它足够简单，能把最核心的并行映射关系暴露出来，而不会被复杂业务逻辑干扰。

### 4.2 串行版本在做什么

串行版本通常是：

```c
void vecAdd(float* A_h, float* B_h, float* C_h, int n) {
    for (int i = 0; i < n; ++i) {
        C_h[i] = A_h[i] + B_h[i];
    }
}
```

它的特点是：

- 只有一个控制流
- `i` 从 `0` 一直迭代到 `n-1`
- 每次循环负责一个输出元素

### 4.3 CUDA 版本最重要的思想转变

CUDA 不是让一个线程继续跑完整个循环，而是把循环的每次迭代交给不同线程。

也就是把：

```text
for (i = 0; i < n; i++)
```

改造成：

```text
线程 0 处理 i = 0
线程 1 处理 i = 1
线程 2 处理 i = 2
...
```

这一章最值得记住的一句话是：

> 在最基本的数据并行 kernel 里，原来的顺序循环，通常会被“一个 grid 的全部线程”替代。

### 4.4 kernel 版本长什么样

```c
__global__ void vecAddKernel(float* A, float* B, float* C, int n) {
    int i = blockIdx.x * blockDim.x + threadIdx.x;
    if (i < n) {
        C[i] = A[i] + B[i];
    }
}
```

这个 kernel 只做两件事：

1. 算出当前线程负责哪个元素
2. 如果索引合法，就完成那一次加法

这就是 CUDA 入门阶段几乎所有基础 kernel 的共同骨架。

---

## 5. 2.4 Device Global Memory and Data Transfer：先把数据送到 GPU

### 5.1 为什么必须单独讲内存

GPU 要处理数据，前提是数据必须在 GPU 能访问到的内存里。  
在本章的简化模型中，这块内存就是 `device global memory`。

对初学者来说最重要的事实是：

> Host 指针和 Device 指针不是同一块地址空间里的对象。

所以如果输入数据最初在 CPU 内存中，就必须：

1. 先在 GPU 上申请空间
2. 再把数据拷贝过去
3. kernel 执行后把结果拷回

### 5.2 vecAdd 在 Host 侧扮演什么角色

书里把 host 侧这个包装函数描述成一种“代理”或“外包中介”非常贴切。  
它本质上不负责实际计算，而是负责：

1. 分配设备内存
2. 传输输入数据
3. 启动 kernel
4. 传回结果
5. 释放资源

```mermaid
flowchart TD
    A["Host 数组 A_h / B_h / C_h"] --> B["cudaMalloc: 申请 A_d / B_d / C_d"]
    B --> C["cudaMemcpy: A_h,B_h -> A_d,B_d"]
    C --> D["vecAddKernel<<<...>>>"]
    D --> E["cudaMemcpy: C_d -> C_h"]
    E --> F["cudaFree: 释放 A_d/B_d/C_d"]
```

### 5.3 三个必须掌握的 API

| API | 作用 | 关键点 |
| --- | --- | --- |
| `cudaMalloc` | 在设备全局内存中分配空间 | 第二个参数是字节数，不是元素数 |
| `cudaFree` | 释放设备内存 | 参数是设备指针本身 |
| `cudaMemcpy` | 在 host/device 之间拷贝数据 | 要写对方向枚举 |

#### `cudaMalloc`

```c
float *A_d;
int size = n * sizeof(float);
cudaMalloc((void **)&A_d, size);
```

要点：

- `A_d` 是设备指针
- `size` 必须是字节数
- `cudaMalloc` 和 `malloc` 形式相似，但不完全一样

这里和 `malloc` 的差异很重要：

- `malloc` 直接返回指针
- `cudaMalloc` 通过第一个参数写回指针，并用返回值报告错误状态

#### `cudaFree`

```c
cudaFree(A_d);
```

它不需要修改 `A_d` 变量本身，只需要用 `A_d` 指向的地址把那块设备内存还回去。

#### `cudaMemcpy`

```c
cudaMemcpy(A_d, A_h, size, cudaMemcpyHostToDevice);
cudaMemcpy(C_h, C_d, size, cudaMemcpyDeviceToHost);
```

四个参数分别是：

1. 目标地址
2. 源地址
3. 字节数
4. 拷贝方向

常见方向包括：

- `cudaMemcpyHostToDevice`
- `cudaMemcpyDeviceToHost`
- `cudaMemcpyDeviceToDevice`
- `cudaMemcpyHostToHost`

### 5.4 一个特别容易出错的点

设备指针不能在 host 代码里直接解引用。

也就是说，下面这种做法是错误的：

```c
float x = A_d[0];
```

除非你处在支持统一寻址且语义明确的特定场景，否则本章语境下应当把 `A_d` 视为：

- 可以传给 CUDA API
- 可以传给 kernel
- 但不能在普通 host 代码里当普通数组直接访问

### 5.5 为什么书里说这个“透明外包模型”并不高效

这也是本章非常严谨的一点：  
作者明确提醒，像向量加法这种计算量很小、数据搬运开销相对很大的例子，真实运行时很可能比 CPU 版本更慢。

原因是：

- 做的计算只有一次加法
- 却要付出内存分配、数据传输、内核启动、结果传回等成本

因此，向量加法在本章里是一个**教学示例**，不是一个性能示例。

---

## 6. 2.5 Kernel Functions and Threading：线程如何知道“我是谁”

### 6.1 CUDA kernel 遵循的是 SPMD 风格

本章明确指出，CUDA C 是一种 `SPMD` 风格：

- `Single Program`
- `Multiple Data`

也就是：

- 所有线程执行同一份程序
- 但处理的数据不同

这和 `SIMD` 不完全相同。  
SPMD 只要求“同一程序”，并不要求所有处理单元在同一时刻执行完全相同的一条指令。

### 6.2 grid / block / thread 的两级层次

一次 kernel 启动的线程不是平铺成一大堆，而是两级组织：

- `grid` 由多个 `block` 组成
- `block` 由多个 `thread` 组成

```mermaid
flowchart TD
    G["Grid"] --> B0["Block 0"]
    G --> B1["Block 1"]
    G --> B2["Block 2"]
    B0 --> T00["Thread 0"]
    B0 --> T01["Thread 1"]
    B0 --> T0n["..."]
    B1 --> T10["Thread 0"]
    B1 --> T11["Thread 1"]
    B1 --> T1n["..."]
```

书里给出的重要事实：

- 同一个 grid 中的所有 block 尺寸相同
- 当前 CUDA 系统中，一个 block 最多通常支持 1024 个线程
- 实际编程时，block 每个维度常选 32 的倍数以更贴近硬件执行粒度

### 6.3 三个最核心的内置变量

#### `threadIdx`

线程在当前 block 内的坐标。  
一维情况下最常用 `threadIdx.x`。

#### `blockIdx`

当前 block 在整个 grid 中的坐标。  
一维情况下最常用 `blockIdx.x`。

#### `blockDim`

当前 block 的尺寸。  
一维情况下最常用 `blockDim.x`。

这三个变量都是内置的、只读的、由运行时/硬件提供。

### 6.4 一维全局索引公式必须背熟

对一维向量问题，最经典的线程到数据映射公式是：

```c
int i = blockIdx.x * blockDim.x + threadIdx.x;
```

它的意义是：

- `blockIdx.x * blockDim.x`：跳过前面所有 block 的线程数
- `threadIdx.x`：定位到本 block 内的第几个线程

二者相加，就是当前线程在整个 grid 中的全局编号。

### 6.5 用一个具体例子算清楚

假设：

- `blockDim.x = 256`
- 当前线程位于 `blockIdx.x = 3`
- 它在本 block 中的编号是 `threadIdx.x = 10`

那么：

```text
i = 3 * 256 + 10 = 778
```

所以它应该处理：

- `A[778]`
- `B[778]`
- `C[778]`

### 6.6 电话系统类比为什么好用

书里用了一个很经典的类比：

- `blockIdx.x` 像“区号”
- `threadIdx.x` 像“本地号码”

二者组合起来，才能唯一定位整张网里的某个线程。  
这个类比很适合理解“局部编号 + 上层编号 = 全局编号”的结构。

### 6.7 为什么 kernel 里没有原来的 for 循环

因为循环已经被线程网格替代了。

串行代码里：

```c
for (int i = 0; i < n; ++i) { ... }
```

在 kernel 里变成：

```c
int i = blockIdx.x * blockDim.x + threadIdx.x;
if (i < n) { ... }
```

这里的“循环体”不再由一个线程反复执行，而是由大量线程各执行一次。

### 6.8 `if (i < n)` 为什么不能省

因为线程总数通常是按 block 大小向上取整得到的。

例如：

- `n = 100`
- `blockDim.x = 32`

则至少需要 4 个 block，共 128 个线程。  
多出来的 28 个线程如果不做边界检查，就会越界访问。

所以这句：

```c
if (i < n)
```

不是可选装饰，而是基础正确性要求。

### 6.9 kernel 中的局部变量是线程私有的

本章还强调了一个很容易忽略的事实：

```c
int i = ...
```

这种自动变量在 kernel 中是“每线程一份”的。  
如果 grid 启动了 10000 个线程，就会有 10000 份 `i`。

这也是为什么不同线程能独立保存自己的索引与中间状态。

---

## 7. 2.6 Calling Kernel Functions：`<<<gridDim, blockDim>>>` 到底在指定什么

### 7.1 kernel 调用语法

本章示例是：

```c
vecAddKernel<<<ceil(n / 256.0), 256>>>(A_d, B_d, C_d, n);
```

这比普通 C 函数多出来的部分是：

```text
<<<gridDim, blockDim>>>
```

其中：

- 第一个参数是 grid 中 block 的数量
- 第二个参数是每个 block 中线程的数量

### 7.2 为什么 block 数要向上取整

因为我们需要：

> 线程总数 >= 待处理元素总数

书里用的是：

```c
ceil(n / 256.0)
```

工程中更常见的等价整数写法是：

```c
int blockSize = 256;
int gridSize = (n + blockSize - 1) / blockSize;
```

例如：

- `n = 1000`
- `blockSize = 256`

则：

```text
gridSize = (1000 + 255) / 256 = 4
```

总线程数是：

```text
4 * 256 = 1024
```

其中前 1000 个线程做有效计算，最后 24 个线程被边界检查挡住。

### 7.3 一个完整的 Host 端 `vecAdd`

```c
void vecAdd(float* A_h, float* B_h, float* C_h, int n) {
    float *A_d, *B_d, *C_d;
    int size = n * sizeof(float);

    cudaMalloc((void **) &A_d, size);
    cudaMalloc((void **) &B_d, size);
    cudaMalloc((void **) &C_d, size);

    cudaMemcpy(A_d, A_h, size, cudaMemcpyHostToDevice);
    cudaMemcpy(B_d, B_h, size, cudaMemcpyHostToDevice);

    vecAddKernel<<<ceil(n / 256.0), 256>>>(A_d, B_d, C_d, n);

    cudaMemcpy(C_h, C_d, size, cudaMemcpyDeviceToHost);

    cudaFree(A_d);
    cudaFree(B_d);
    cudaFree(C_d);
}
```

这是本章真正希望你建立起来的最小模板。

### 7.4 block 的执行顺序不能假设

书里非常明确地提醒：

- 不同 block 处理向量的不同部分
- 它们的执行顺序可以是任意的
- 程序员不能假设 block 0 一定先于 block 1 执行

这点非常关键，因为 GPU 硬件规模不同：

- 小 GPU 可能一次只能并行执行少量 block
- 大 GPU 可以同时容纳更多 block

也正因为 block 之间没有被你写死顺序，**同一份代码才能在不同规模 GPU 上自动扩展**。

---

## 8. 2.7 Compilation：CUDA 代码到底怎样被编译

### 8.1 为什么普通 C 编译器不够

一旦程序中出现：

- `__global__`
- `__device__`
- `<<<...>>>`
- `threadIdx` / `blockIdx` / `blockDim`

它就不再是普通 ANSI C 代码了。  
这时需要能理解 CUDA 扩展的编译器，例如 `nvcc`。

### 8.2 编译流程的简化理解

```mermaid
flowchart LR
    A["CUDA 源文件"] --> B["nvcc 识别 CUDA 扩展"]
    B --> C["Host 代码交给本机 C/C++ 编译器"]
    B --> D["Device 代码编译为 PTX"]
    D --> E["运行时进一步生成 GPU 可执行代码"]
    E --> F["在 CUDA GPU 上执行"]
```

你现在只需要抓住主线：

- `nvcc` 会把 host 与 device 代码区分开
- host 部分仍走传统编译流程
- device 部分要经过 CUDA 特有的编译链路

---

## 9. 2.8 Summary：本章真正需要记住的知识清单

### 9.1 函数声明关键字

| 关键字 | 执行位置 | 调用来源 | 含义 |
| --- | --- | --- | --- |
| `__global__` | Device | Host，部分场景下也可由 Device | kernel，调用时会启动新 grid |
| `__device__` | Device | Device | 普通设备函数，不启动新线程 |
| `__host__` | Host | Host | 普通主机函数 |

补充一个重要点：

```c
__host__ __device__
```

同时出现时，编译器会生成两个版本：

- 一个给 host 用
- 一个给 device 用

### 9.2 kernel 启动配置

```c
kernel<<<gridDim, blockDim>>>(args...);
```

这是 CUDA 对函数调用语法做的扩展。  
本章主要用它指定：

- grid 维度
- block 维度

### 9.3 内置变量

本章最重要的三个：

- `threadIdx`
- `blockIdx`
- `blockDim`

一维问题的标准映射公式：

```c
int i = blockIdx.x * blockDim.x + threadIdx.x;
```

### 9.4 Runtime API

本章最重要的三个：

- `cudaMalloc`
- `cudaFree`
- `cudaMemcpy`

它们负责：

- 设备内存分配
- 设备内存释放
- Host / Device 数据传输

---

## 10. 严谨理解本章时最容易忽略的 8 个点

### 10.1 向量加法是“教学例子”，不是“性能范例”

如果只做一次向量加法，GPU 版本很可能更慢。  
因为数据传输和启动开销可能比计算本身还重。

### 10.2 block 数量通常依赖输入规模，block 大小通常先固定

本章代码里：

- `blockDim` 先固定为 256
- `gridDim` 根据 `n` 动态计算

这体现了 CUDA 编程里非常常见的配置方式。

### 10.3 线程总数常常会“多于”数据总数

这是正常现象。  
关键不是“线程数刚好等于元素数”，而是：

- 线程数足够覆盖全部元素
- 越界线程通过边界判断退出

### 10.4 不要把设备地址当成普通 C 指针乱用

`A_d` 从语义上不是“我随手就能在 host 里读写的数组”，而是“传给 GPU 和 CUDA API 使用的设备地址”。

### 10.5 `cudaMalloc` 的第二个参数是字节数

这个错误极常见。  
例如分配 `n` 个 `float` 时，应写：

```c
n * sizeof(float)
```

而不是只写 `n`。

### 10.6 所有线程执行同一份 kernel，但看到的内置变量值不同

这正是同一份代码能够处理不同数据的原因。

### 10.7 同一个 grid 的 block 之间没有你能依赖的顺序

这一点直接关系到后续你能不能正确理解同步、可扩展性和调度。

### 10.8 本章使用的是一维线程组织，但内置变量本身支持 1D/2D/3D

后面到图像、矩阵和体数据时，这一点会非常自然地扩展出来。

---

## 11. 一个更适合练手的最小示例

下面给出一个比书里稍微工程化一点的版本，加入了最基本的错误检查。  
它仍然完全符合本章的知识范围。

```c
#include <stdio.h>
#include <stdlib.h>
#include <cuda_runtime.h>

#define CHECK_CUDA(call)                                                     \
do {                                                                         \
    cudaError_t err = (call);                                                \
    if (err != cudaSuccess) {                                                \
        fprintf(stderr, "CUDA error at %s:%d: %s\n",                         \
                __FILE__, __LINE__, cudaGetErrorString(err));                \
        exit(EXIT_FAILURE);                                                  \
    }                                                                        \
} while (0)

__global__ void vecAddKernel(const float* A, const float* B, float* C, int n) {
    int i = blockIdx.x * blockDim.x + threadIdx.x;
    if (i < n) {
        C[i] = A[i] + B[i];
    }
}

void vecAdd(const float* A_h, const float* B_h, float* C_h, int n) {
    const int size = n * sizeof(float);
    float *A_d, *B_d, *C_d;
    const int blockSize = 256;
    const int gridSize = (n + blockSize - 1) / blockSize;

    CHECK_CUDA(cudaMalloc((void **)&A_d, size));
    CHECK_CUDA(cudaMalloc((void **)&B_d, size));
    CHECK_CUDA(cudaMalloc((void **)&C_d, size));

    CHECK_CUDA(cudaMemcpy(A_d, A_h, size, cudaMemcpyHostToDevice));
    CHECK_CUDA(cudaMemcpy(B_d, B_h, size, cudaMemcpyHostToDevice));

    vecAddKernel<<<gridSize, blockSize>>>(A_d, B_d, C_d, n);
    CHECK_CUDA(cudaGetLastError());
    CHECK_CUDA(cudaDeviceSynchronize());

    CHECK_CUDA(cudaMemcpy(C_h, C_d, size, cudaMemcpyDeviceToHost));

    CHECK_CUDA(cudaFree(A_d));
    CHECK_CUDA(cudaFree(B_d));
    CHECK_CUDA(cudaFree(C_d));
}
```

这个版本比书里多出的两行：

```c
CHECK_CUDA(cudaGetLastError());
CHECK_CUDA(cudaDeviceSynchronize());
```

对学习阶段非常有帮助，因为它们能更早暴露 kernel 启动错误和设备端运行错误。

---

## 12. 本章学习后的最小记忆卡片

如果你只想把第 2 章压缩成最小可记忆知识，可以记这 6 条：

1. CUDA 程序由 `Host` 和 `Device` 两部分共同组成。
2. 一次 kernel 调用会在 GPU 上启动一个 `grid`。
3. `grid` 由多个 `block` 组成，`block` 由多个 `thread` 组成。
4. 一维索引公式是：
   `i = blockIdx.x * blockDim.x + threadIdx.x`
5. 启动配置通常写成：
   `kernel<<<(n + blockSize - 1) / blockSize, blockSize>>>(...)`
6. 基础数据流是：
   `cudaMalloc -> cudaMemcpy(H2D) -> kernel -> cudaMemcpy(D2H) -> cudaFree`

---

## 13. 对应任务

下面这组任务按“理解 -> 编码 -> 迁移”组织，做完以后，第 2 章就算真正掌握了。

### 13.1 基础任务：概念判断

任务：

1. 用你自己的话解释什么是数据并行。
2. 说明数据并行和任务并行的区别。
3. 判断下面哪些问题适合直接做成数据并行，并给出原因：
   - 向量加法
   - 彩图转灰度图
   - 顺序读取一个文本文件并逐行输出
   - 对一个大数组中每个元素乘以 2

完成标准：

- 不是只写结论，而是能明确指出“每个输出元素是否独立”
- 能说清楚“同一代码作用于不同数据”这一点

### 13.2 基础任务：手算索引映射

任务：

已知：

- `blockDim.x = 256`
- `blockIdx.x = 5`
- `threadIdx.x = 17`

请手算该线程的全局索引 `i`。  
然后回答：如果 `n = 1300`，该线程会不会进入 `if (i < n)` 分支？

完成标准：

- 正确写出索引公式
- 正确说明边界判断的作用

### 13.3 进阶任务：实现最小 `vecAdd`

任务：

自己写一个最小 CUDA 程序，实现向量加法。

要求：

1. 包含 `__global__` kernel
2. 使用 `cudaMalloc`
3. 使用 `cudaMemcpy`
4. 使用 `<<<gridSize, blockSize>>>`
5. kernel 中包含 `if (i < n)`
6. 至少测试三个输入规模：
   - `n = 1000`
   - `n = 1024`
   - `n = 1025`

完成标准：

- 输出结果与 CPU 版本一致
- 你能解释为什么 `1025` 这个测试特别重要

### 13.4 进阶任务：每个线程处理两个元素

任务：

把向量加法改成“每个线程处理两个相邻元素”。

思考点：

1. 第一个元素索引应该如何计算？
2. 第二个元素索引应该如何得到？
3. 需要增加哪些边界检查？

提示：

如果原始全局线程编号是：

```c
tid = blockIdx.x * blockDim.x + threadIdx.x;
```

那么第一个元素可以从 `2 * tid` 的思路开始想。

完成标准：

- 能写出正确索引公式
- 能处理奇数长度 `n`

### 13.5 挑战任务：把“教学模板”迁移到灰度图

任务：

把本章一开始的灰度图公式真正实现成 CUDA kernel。

建议简化方式：

- 先把图像展平成一维数组
- 每个线程处理一个像素
- 输入是 RGB 三通道
- 输出是单通道灰度值

公式可直接使用本章中的：

```text
L = r * 0.21 + g * 0.72 + b * 0.07
```

完成标准：

- 你能把“向量加法模板”和“像素级并行”对应起来
- 你能解释为什么灰度图比向量加法更接近真实应用

### 13.6 挑战任务：写一段反思

任务：

完成下面这个问题的书面回答：

> 为什么向量加法在教学上很合适，但在真实性能评估上往往并不是一个好的 GPU 基准？

完成标准：

- 至少提到“数据传输开销”
- 至少提到“计算量与数据量之比太低”
- 最好再提到“真实应用常把数据长期留在设备端、跨多个 kernel 复用”

---

## 14. 下一步怎么学最顺

如果你已经掌握本章，最自然的下一步是第 3 章，因为它会把本章的一维索引模型扩展到：

- 二维 / 三维 grid
- 图像与矩阵数据映射
- 更接近真实问题的数据布局

也就是说，第 2 章解决的是：

> “如何让很多线程并行处理一维独立元素”

第 3 章开始解决的是：

> “当数据本身是二维、三维，线程该如何组织和映射”

这正是从“能写出来”走向“能处理真实数据结构”的关键一步。
