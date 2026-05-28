# Programming Massively Parallel Processors 第3章：多维网格和数据

> 基于 *Programming Massively Parallel Processors: A Hands-on Approach (4th Edition)* 第 3 章内容重写。  
> 目标是把原书第 3 章的核心思想重新整理成一份更适合学习、复习和后续编码实践的文档。

## 1. 本章定位

第 2 章解决的是：

> 如何把一个一维循环改写成“一批线程各做一个元素”的 CUDA 程序。

第 3 章则进一步回答真实问题里更常见的情况：

> 当数据天然是二维或三维时，线程应该怎样组织？  
> 多维线程坐标又怎样映射到线性内存里的真实地址？

这一章非常重要，因为现实中的 GPU 问题很少只有一维：

- 图像是二维的
- 矩阵是二维的
- 体数据是三维的
- 很多科学计算虽然最终存在线性内存里，但逻辑结构本质上是多维的

所以本章真正建立的心智模型是：

> 数据逻辑上可以是多维的，但内存通常仍是线性的；  
> CUDA 程序需要把多维线程坐标稳定地映射到线性地址上。

如果第 2 章是“线程替代循环”，那第 3 章就是“线程组织贴合数据形状”。

---

## 2. 3.1 Multidimensional Grid Organization：CUDA 的多维线程组织

### 2.1 grid 和 block 本来就不是只能一维

在 CUDA 中：

- 一个 `grid` 是 block 的数组
- 一个 `block` 是 thread 的数组

而且它们都不是只支持 1D。  
从抽象模型上看：

- `grid` 最多可以是 3D
- `block` 最多也可以是 3D

因此我们会看到这些内置变量都有三个分量：

- `gridDim.x`、`gridDim.y`、`gridDim.z`
- `blockDim.x`、`blockDim.y`、`blockDim.z`
- `blockIdx.x`、`blockIdx.y`、`blockIdx.z`
- `threadIdx.x`、`threadIdx.y`、`threadIdx.z`

### 2.2 `dim3`：多维配置的基本类型

kernel 调用配置参数使用的是 `dim3` 类型。  
它本质上是一个三元素整数向量：

```c
dim3 gridDimValue(x, y, z);
dim3 blockDimValue(x, y, z);
```

如果某一维你不打算使用，就把它设为 `1`。  
所以：

- 1D block：`(x, 1, 1)`
- 2D block：`(x, y, 1)`
- 3D block：`(x, y, z)`

### 2.3 一个最简单的 1D 例子

书里用第 2 章的向量加法说明，下面的 host 代码可以生成：

- 一个 1D grid
- 共有 32 个 block
- 每个 block 有 128 个线程

```c
dim3 dimGrid(32, 1, 1);
dim3 dimBlock(128, 1, 1);
vecAddKernel<<<dimGrid, dimBlock>>>(...);
```

总线程数是：

```text
32 * 128 = 4096
```

### 2.4 Host 端变量名可以随便起，但 kernel 内置变量不行

书里专门强调了一个很容易被忽略的细节：

- 你在 host 里自己定义的 `dim3` 变量，名字随便起
- 但在 kernel 里，`gridDim`、`blockDim`、`blockIdx`、`threadIdx` 是 CUDA 规定好的内置变量，不能改名

例如下面完全合法：

```c
dim3 dog(32, 1, 1);
dim3 cat(128, 1, 1);
vecAddKernel<<<dog, cat>>>(...);
```

但在 kernel 里你访问的仍然只能是：

```c
gridDim.x
blockDim.x
blockIdx.x
threadIdx.x
```

### 2.5 1D kernel 启动的“简写”

如果 grid 和 block 都是一维，CUDA 提供了一个简写形式：

```c
vecAddKernel<<<(n + 255) / 256, 256>>>(...);
```

它的含义是：

- 把第一个整数当成 `gridDim.x`
- 把第二个整数当成 `blockDim.x`
- `y` 和 `z` 维自动默认为 `1`

所以这本质上仍然是 `dim3(x, 1, 1)` 的语义，只是写法更短。

### 2.6 `gridDim` 和 `blockDim` 在 kernel 里是预初始化好的

当 host 发起 kernel 启动后，`gridDim` 和 `blockDim` 会根据启动配置被预先设定好。  
在线程执行期间：

- `gridDim` 反映整个 grid 的维度
- `blockDim` 反映每个 block 的维度

而且：

> 一旦这个 grid 被启动，这些维度在整个 grid 执行完成前都保持不变。

这意味着 thread 不需要“猜”自己所在的整体配置，它可以直接通过这些内置变量读取。

### 2.7 书中给出的 grid 维度典型范围

书里还给出了一个很实用的规模感：

- `gridDim.x` 的允许范围通常可到 `2^31 - 1`
- `gridDim.y`、`gridDim.z` 的常见范围通常可到 `65535`

这里你不一定要死记硬背数值，但要有一个概念：

> grid 的规模通常远大于 block，  
> block 受单块线程数限制，而 grid 是用来承载海量并行工作的。

### 2.8 多维配置的一个总图

```mermaid
flowchart TD
    G["Grid"] --> B00["Block (0,0)"]
    G --> B01["Block (0,1)"]
    G --> B10["Block (1,0)"]
    G --> B11["Block (1,1)"]
    B11 --> T000["Thread (0,0,0)"]
    B11 --> T001["Thread (0,0,1)"]
    B11 --> T010["Thread (0,1,0)"]
    B11 --> Txyz["..."]
```

上面只是示意图，想表达的是：

- `grid` 负责在更大范围切分工作
- `block` 负责在局部范围组织线程
- 线程真正执行 kernel

### 2.9 block 的总线程数限制

书中给出的关键约束是：

> 当前 CUDA 系统中，一个 block 的总线程数不能超过 1024。

这意味着下面这些通常可以：

- `(512, 1, 1)`，总数 `512`
- `(8, 16, 4)`，总数 `512`
- `(32, 16, 2)`，总数 `1024`

而下面这个不行：

- `(32, 32, 2)`，总数 `2048`

这里一定要记住：

> 限制的是总乘积，不是单独某一维。

### 2.10 grid 和 block 的维度不必一致

这是本章一个很值得记住的点：

- grid 可以比 block 维度更高
- block 也可以比 grid 维度更高

例如：

- grid 是 2D，block 是 3D
- grid 是 1D，block 是 2D

都可以，只要这种组织方式适合你的数据和计算逻辑。

### 2.11 一个具体例子：`gridDim=(2,2,1)`，`blockDim=(4,2,2)`

书中给了一个小例子：

- `gridDim = (2, 2, 1)`
- `blockDim = (4, 2, 2)`

它表示：

- grid 中有 `2 * 2 * 1 = 4` 个 block
- 每个 block 中有 `4 * 2 * 2 = 16` 个线程
- 整个 grid 中总线程数为 `64`

这个例子虽然很小，但它很适合建立一个准确认识：

> CUDA 的线程组织本身就是多维坐标系，而不是一串平铺的编号。

### 2.12 一个非常容易混淆的细节：坐标书写顺序

书里特意提醒了一个常见困惑：

- `dim3(x, y, z)` 的构造顺序是 `x -> y -> z`
- 但在讨论二维数据时，人们常常更自然地写 `(row, col)`，也就是 `(y, x)`

所以要始终区分：

1. CUDA 配置参数的维度顺序：`(x, y, z)`
2. 图像 / 矩阵逻辑坐标常用顺序：`(row, col)` 或 `(y, x)`

这两个顺序不一样，是初学者最容易乱掉的地方之一。

---

## 3. 3.2 Mapping Threads to Multidimensional Data：把线程坐标映射到多维数据

### 3.1 为什么这里是整章最关键的部分

多维线程组织本身并不难。  
难的是：

> 线程的多维坐标如何映射到数据的多维坐标，  
> 再如何继续映射到线性内存地址。

这一步一旦想清楚，后面的图像处理、矩阵乘法、stencil、卷积都会顺很多。

### 3.2 处理二维图像时，线程自然也适合二维

图片是一个二维像素数组。  
所以最自然的设计通常是：

- 用 2D grid
- 用 2D block
- 每个线程处理一个像素

假设图像高度为 `height`，宽度为 `width`，那么一个线程通常这样求自己的全局坐标：

```c
int row = blockIdx.y * blockDim.y + threadIdx.y;
int col = blockIdx.x * blockDim.x + threadIdx.x;
```

也就是：

- 垂直方向 `row` 来自 `y`
- 水平方向 `col` 来自 `x`

### 3.3 为什么 `row <- y`，`col <- x` 是事实标准

这不是语法强制，但几乎所有二维 CUDA 示例都会这么写。  
原因很自然：

- `x` 表示水平方向，贴近列 `col`
- `y` 表示垂直方向，贴近行 `row`

因此处理图像或矩阵时，最常见映射就是：

```text
col = x 方向全局坐标
row = y 方向全局坐标
```

### 3.4 书里的图像覆盖例子：`62 x 76` 图片 + `16 x 16` block

书里举了一个很典型的例子：

- 图片大小：`62 x 76`
  - `62` 是垂直方向像素数，也就是 `height`
  - `76` 是水平方向像素数，也就是 `width`
- block 大小：`16 x 16`

那就需要：

- `y` 方向 block 数：`ceil(62 / 16) = 4`
- `x` 方向 block 数：`ceil(76 / 16) = 5`

所以 grid 是：

```text
gridDim = (5, 4, 1)
```

总 block 数：

```text
5 * 4 = 20
```

总线程覆盖范围：

```text
80 x 64
```

这比真实图像 `76 x 62` 大一些，因此一定会出现“多出来的线程”。

### 3.5 Host 侧 2D 启动配置怎么写

```c
dim3 blockDim(16, 16, 1);
dim3 gridDim((width + blockDim.x - 1) / blockDim.x,
             (height + blockDim.y - 1) / blockDim.y,
             1);

colorToGrayscaleConversion<<<gridDim, blockDim>>>(Pin_d, Pout_d, width, height);
```

这里非常值得记住的是：

- `gridDim.x` 负责覆盖列方向
- `gridDim.y` 负责覆盖行方向

### 3.6 二维线程如何覆盖二维数据

可以把它理解成：

```mermaid
flowchart LR
    A["blockIdx + threadIdx"] --> B["得到全局 (row, col)"]
    B --> C["检查 row < height && col < width"]
    C --> D["把 (row, col) 线性化为 index"]
    D --> E["访问线性内存中的真实元素"]
```

这就是本章的核心模板。

### 3.7 为什么必须边界检查

继续上面的 `62 x 76` 图片例子：

- 线程总覆盖范围是 `64 x 80`
- 真实图像范围只有 `62 x 76`

所以：

- 底部多出 `2` 行线程
- 右侧多出 `4` 列线程

因此 kernel 必须做：

```c
if (row < height && col < width) {
    ...
}
```

### 3.8 书里把这些多余线程分成了四类区域

这个分析非常细，也很值得保留：

1. 完全落在图像内部的 block  
   这些 block 的全部线程都有效。

2. 右边界 block  
   `row` 合法，但部分 `col` 超界。

3. 下边界 block  
   `col` 合法，但部分 `row` 超界。

4. 右下角 block  
   一部分线程同时在行和列上都可能超界。

在 `62 x 76`、`16 x 16` 这个例子里：

- 完整 block：`12` 个，每个 `256` 个有效线程
- 右边界 block：`3` 个，每个 `192` 个有效线程
- 下边界 block：`4` 个，每个 `224` 个有效线程
- 右下角 block：`1` 个，有效线程 `168`

这说明：

> 用 block 对齐时，线程数通常不是“刚好贴着数据边界”，  
> 越界线程由条件判断负责屏蔽。

### 3.9 一个示意图：线程覆盖比图片稍大

```mermaid
flowchart TD
    A["真实图片: 76 x 62"] --> B["用 16 x 16 block 覆盖"]
    B --> C["实际线程覆盖: 80 x 64"]
    C --> D["内部区域: 全线程有效"]
    C --> E["右边缘: 部分列越界"]
    C --> F["下边缘: 部分行越界"]
    C --> G["右下角: 行列都可能越界"]
```

### 3.10 动态分配的二维数组为什么通常要手动线性化

这是本章最需要严谨对待的知识点之一。

理想情况下，我们很想把图像写成：

```c
Pin[row][col]
```

但对于运行时大小才确定的动态二维数组，ANSI C 语境下通常没法直接这么做，原因是：

> 编译器在编译期不知道每一行到底有多少列，  
> 就无法把二维索引语法稳定翻译成线性偏移。

所以在当前 CUDA C 语境下，程序员通常需要自己完成“展平”：

```text
(row, col) -> index
```

### 3.11 所有多维数组本质上最终都会落到线性内存

书里专门通过“Memory Space”做了说明：

- 现代处理器看到的是一片线性地址空间
- 多字节对象放在连续地址上
- 多维数组只是程序员视角上的逻辑结构

因此无论你写的是 2D 还是 3D，最终都要转成一维偏移。

### 3.12 行优先存储：C/CUDA 最重要的默认假设

在 C/C++ 语境里，最常见的是 `row-major`：

- 第 0 行所有元素连续存放
- 然后是第 1 行
- 再然后是第 2 行

如果数组每行有 `width` 个元素，那么二维坐标 `(row, col)` 的线性下标就是：

```c
int index = row * width + col;
```

### 3.13 为什么公式是 `row * width + col`

因为在第 `row` 行之前，已经有：

```text
row * width
```

个元素了。  
再往当前行里偏移 `col` 个位置，就得到最终位置。

这条公式必须背熟。  
后面几乎所有二维 kernel 都会反复出现它。

### 3.14 一个二维线性化例子

假设：

- `height = 4`
- `width = 5`

那么：

```text
(0,0) -> 0
(0,4) -> 4
(1,0) -> 5
(2,3) -> 13
```

因为：

```text
index = 2 * 5 + 3 = 13
```

### 3.15 列优先存储是什么

书里还顺带提到了 `column-major`：

- 同一列连续放
- 列和列之间再顺次排布

FORTRAN 更常见这种布局。  
本书强调它的目的不是让你用它，而是提醒你：

> CUDA C 默认思维应该是 row-major，  
> 但和 FORTRAN 或某些线代库交互时要警惕布局差异。

### 3.16 灰度图转换：把二维线程映射和线性内存结合起来

本章继续沿用第 2 章的彩色转灰度图作为二维映射示例。  
思路是：

- 每个线程处理一个输出像素
- 先根据 `(row, col)` 找到灰度图中的像素位置
- 再找到输入 RGB 图像中对应的三个字节

下面是一个与书中思路一致的教学版 kernel：

```c
#define CHANNELS 3

__global__ void colorToGrayscaleConversion(unsigned char *Pin,
                                           unsigned char *Pout,
                                           int width,
                                           int height) {
    int col = blockIdx.x * blockDim.x + threadIdx.x;
    int row = blockIdx.y * blockDim.y + threadIdx.y;

    if (row < height && col < width) {
        int grayOffset = row * width + col;
        int rgbOffset  = grayOffset * CHANNELS;

        unsigned char r = Pin[rgbOffset + 0];
        unsigned char g = Pin[rgbOffset + 1];
        unsigned char b = Pin[rgbOffset + 2];

        Pout[grayOffset] = (unsigned char)(0.21f * r + 0.72f * g + 0.07f * b);
    }
}
```

### 3.17 为什么灰度图里要区分 `grayOffset` 和 `rgbOffset`

因为：

- 输出灰度图每个像素只占 `1` 个字节
- 输入 RGB 图每个像素占 `3` 个字节

所以：

```c
grayOffset = row * width + col
rgbOffset  = grayOffset * 3
```

这个设计很重要，它让你清楚看到：

- 逻辑上同一个 `(row, col)` 像素
- 在不同存储格式里可能对应不同的线性地址规则

### 3.18 一个具体算例

沿用书里的 `62 x 76` 图像。  
假设线程对应到：

- `row = 16`
- `col = 0`

则：

```text
grayOffset = 16 * 76 + 0 = 1216
rgbOffset  = 1216 * 3 = 3648
```

含义是：

- 输出灰度像素写到 `Pout[1216]`
- 输入 RGB 像素从 `Pin[3648]` 开始读取三个字节

### 3.19 进一步扩展到三维数据

如果是 3D 数组，就再增加一个维度坐标，例如：

```c
int plane = blockIdx.z * blockDim.z + threadIdx.z;
int row   = blockIdx.y * blockDim.y + threadIdx.y;
int col   = blockIdx.x * blockDim.x + threadIdx.x;
```

在 row-major 思维下，三维线性化公式通常写成：

```c
int index = plane * height * width + row * width + col;
```

书中的符号形式是：

```text
P[plane * m * n + row * m + col]
```

只要你明确：

- `width` 是每行元素数
- `height` 是每个平面的行数

这个三维公式就不难理解。

---

## 4. 3.3 Image Blur: A More Complex Kernel：从单点计算走向邻域计算

### 4.1 为什么 blur 比灰度图转换更重要

灰度图转换里：

- 一个输出像素只依赖输入中的同一个像素

但 blur 不一样。  
blur 的每个输出像素，通常依赖输入中的一整块邻域。

这意味着：

- 线程之间仍然是数据并行的
- 但单个线程内部的工作变复杂了
- 线程开始需要处理“邻域访问”和“边界条件”

这正是很多真实 GPU 程序的样子。

### 4.2 本章采用的是“均值模糊”的简化版本

书里说明，严格说图像模糊常属于卷积模式，很多实际算法会使用带权重的核，例如 Gaussian blur。  
但为了把重点放在并行映射和边界处理上，本章使用了一个简化版本：

> 输出像素 = 周围 `N x N` patch 中像素的平均值

不再额外根据距离分配不同权重。

### 4.3 3x3 patch 的直观理解

如果模糊窗口是 `3 x 3`，那么输出 `(row, col)` 取决于输入中：

```text
(row-1, col-1) (row-1, col) (row-1, col+1)
(row  , col-1) (row  , col) (row  , col+1)
(row+1, col-1) (row+1, col) (row+1, col+1)
```

```mermaid
flowchart TD
    A["(row-1,col-1)"] --> O["输出 (row,col)"]
    B["(row-1,col)"] --> O
    C["(row-1,col+1)"] --> O
    D["(row,col-1)"] --> O
    E["(row,col)"] --> O
    F["(row,col+1)"] --> O
    G["(row+1,col-1)"] --> O
    H["(row+1,col)"] --> O
    I["(row+1,col+1)"] --> O
```

### 4.4 `BLUR_SIZE` 的含义

书里的写法不是直接写 patch 边长，而是使用一个半径常量 `BLUR_SIZE`：

- `BLUR_SIZE = 1` 对应 `3 x 3`
- `BLUR_SIZE = 2` 对应 `5 x 5`
- `BLUR_SIZE = 3` 对应 `7 x 7`

通式是：

```text
patch 边长 = 2 * BLUR_SIZE + 1
```

### 4.5 blur kernel 的核心骨架

与书中思路一致的教学版代码如下：

```c
#define BLUR_SIZE 1

__global__ void blurKernel(const unsigned char *in,
                           unsigned char *out,
                           int width,
                           int height) {
    int col = blockIdx.x * blockDim.x + threadIdx.x;
    int row = blockIdx.y * blockDim.y + threadIdx.y;

    if (row < height && col < width) {
        int pixVal = 0;
        int pixels = 0;

        for (int blurRow = -BLUR_SIZE; blurRow <= BLUR_SIZE; ++blurRow) {
            for (int blurCol = -BLUR_SIZE; blurCol <= BLUR_SIZE; ++blurCol) {
                int curRow = row + blurRow;
                int curCol = col + blurCol;

                if (curRow >= 0 && curRow < height &&
                    curCol >= 0 && curCol < width) {
                    pixVal += in[curRow * width + curCol];
                    ++pixels;
                }
            }
        }

        out[row * width + col] = (unsigned char)(pixVal / pixels);
    }
}
```

### 4.6 这段 blur kernel 真正教了什么

这段代码最重要的不是“会写模糊”，而是建立了三个概念：

1. 线程到输出数据的映射仍然可以保持“一线程一个输出元素”
2. 单个线程内部可以通过小循环处理局部邻域
3. 边界像素会让 patch 部分超出有效范围，因此必须动态过滤

### 4.7 为什么 kernel 里仍然有循环

这也是本章很重要的一点：

> GPU 并行并不意味着 kernel 内部完全不能有循环。

blur 里的循环不是对整个图像做顺序处理，而是：

- 每个线程只遍历自己负责的那个小 patch
- 这个 patch 通常很小
- 不同线程仍然在并行处理不同输出像素

所以：

- 线程间并行
- 线程内局部聚合

这是一种非常常见的 GPU 编程模式。

### 4.8 以 `(25, 50)` 为例理解 patch 遍历

如果：

- `BLUR_SIZE = 1`
- 当前线程负责输出像素 `(25, 50)`

那么它要访问的九个输入像素就是：

```text
(24,49) (24,50) (24,51)
(25,49) (25,50) (25,51)
(26,49) (26,50) (26,51)
```

也就是说：

- 外层循环负责遍历 patch 的行
- 内层循环负责遍历 patch 的列

### 4.9 边界为什么会变复杂

当输出像素靠近图像边缘时，patch 会伸出图片范围。

例如左上角 `(0,0)` 的 `3 x 3` patch 理想上想访问：

```text
(-1,-1) (-1,0) (-1,1)
( 0,-1) ( 0,0) ( 0,1)
( 1,-1) ( 1,0) ( 1,1)
```

其中有五个坐标根本不存在。

所以必须做：

```c
if (curRow >= 0 && curRow < height &&
    curCol >= 0 && curCol < width)
```

只有合法像素才参与累加和计数。

### 4.10 为什么还要维护 `pixels` 计数器

因为边界处并不是所有像素都能参与平均。  
如果你固定直接除以 `9`，角落和边缘的结果就会错误。

对于 `3 x 3` 模糊：

- 图像内部像素：通常累计 `9` 个点
- 四个角：只累计 `4` 个点
- 非角落边缘：累计 `6` 个点

这正是 `pixels` 变量存在的原因。

### 4.11 四类边界情况

书里把边界问题举得很具体。  
对于 `3 x 3` 模糊，可以把线程分为：

1. 中心区域线程  
   patch 完全在图像内部，使用 9 个像素。

2. 角落线程  
   patch 大量越界，只使用 4 个像素。

3. 上下左右边缘线程  
   patch 部分越界，使用 6 个像素。

4. 其他内部线程  
   使用完整 patch。

### 4.12 blur 示例为什么对后面章节特别重要

因为它已经暴露了很多后续优化的入口：

- 邻域访问
- 重复读取相邻数据
- 边界带来的条件分支
- 数据复用潜力

这些正是后面 shared memory、tiling、convolution、stencil 等章节要继续深入的地方。

---

## 5. 3.4 Matrix Multiplication：每个线程计算一个输出矩阵元素

### 5.1 为什么矩阵乘法是 GPU 教材中的经典示例

矩阵乘法非常重要：

- 它是基础线性代数的核心运算
- 是很多求解器和数值算法的基础
- 在深度学习里更是高频核心算子

书里还把它放进了 BLAS 背景中：

- Level 1：向量运算
- Level 2：矩阵-向量运算
- Level 3：矩阵-矩阵运算

本章的矩阵乘法就是一个最典型的 Level 3 示例。

### 5.2 矩阵乘法的数学定义

设：

- `M` 是 `i x j` 矩阵
- `N` 是 `j x k` 矩阵
- `P = M x N`

那么 `P` 是 `i x k` 矩阵，并且：

```text
P[row, col] = sum over k of M[row, k] * N[k, col]
```

也就是说：

> 输出矩阵中一个元素，等于左矩阵的一整行与右矩阵的一整列做点积。

### 5.3 本章的并行策略：一线程算一个 `P[row, col]`

这是一种最朴素也最经典的映射方式：

- 一个线程负责结果矩阵的一个元素
- block 负责结果矩阵中的一个 tile

这个思路和前面的图像处理其实是一致的：

- 每个线程先确定自己负责的 `(row, col)`
- 再在这个坐标上执行对应运算

### 5.4 书中的教学版假设：只先处理方阵

为了把索引逻辑讲清楚，书中这一节暂时假设：

- 输入矩阵是方阵
- 用一个统一的 `Width` 表示矩阵边长

这样公式更容易读。  
工程里当然可以进一步推广到非方阵。

### 5.5 教学版矩阵乘法 kernel

与书中思路一致的教学版代码：

```c
__global__ void matrixMulKernel(const float *M,
                                const float *N,
                                float *P,
                                int Width) {
    int row = blockIdx.y * blockDim.y + threadIdx.y;
    int col = blockIdx.x * blockDim.x + threadIdx.x;

    if (row < Width && col < Width) {
        float Pvalue = 0.0f;

        for (int k = 0; k < Width; ++k) {
            Pvalue += M[row * Width + k] * N[k * Width + col];
        }

        P[row * Width + col] = Pvalue;
    }
}
```

### 5.6 这段代码的关键是三条索引公式

#### 访问 `M` 的一行

线程需要取 `M[row, k]`。  
行优先布局下，线性地址是：

```c
row * Width + k
```

#### 访问 `N` 的一列

线程需要取 `N[k, col]`。  
线性地址是：

```c
k * Width + col
```

#### 写回 `P[row, col]`

结果位置是：

```c
row * Width + col
```

### 5.7 为什么访问 `N` 的列看起来“跳得很大”

因为 `N` 也是 row-major 存储。  
同一列的相邻元素并不是连续存放的，而是每次都要跨过整整一行。

所以：

```c
N[k * Width + col]
```

看上去就像“每次跳 `Width` 个元素”。

这一点非常重要，因为它后面会直接引向访存效率和共享内存优化。

### 5.8 一个线程内部在做什么

对于线程 `(row, col)` 来说，它本质上在做：

1. 固定住输出位置 `P[row, col]`
2. 沿着 `k = 0 ... Width-1` 扫过
   - `M` 的第 `row` 行
   - `N` 的第 `col` 列
3. 逐项相乘并累加

这又一次体现出：

- 线程之间并行
- 线程内部做局部聚合

### 5.9 一个 `4 x 4` 小例子

书里用了一个很适合手算的例子：

- 输出矩阵 `P` 是 `4 x 4`
- `BLOCK_WIDTH = 2`

那么：

- `P` 会被划成 `2 x 2` 的 tile
- 每个 block 负责一个 tile
- 每个 block 里有 `2 x 2 = 4` 个线程
- 每个线程负责一个输出元素

```mermaid
flowchart TD
    P["输出矩阵 P"] --> T00["Tile (0,0)"]
    P --> T01["Tile (0,1)"]
    P --> T10["Tile (1,0)"]
    P --> T11["Tile (1,1)"]
    T00 --> E00["一个线程算一个 P[row,col]"]
```

### 5.10 手动验证一个线程：`block(0,0)` 中的 `thread(0,0)`

这个线程负责：

```text
row = 0
col = 0
```

所以它计算的是：

```text
P[0,0]
```

在 `Width = 4` 情况下，循环会做：

```text
M[0,0] * N[0,0]
M[0,1] * N[1,0]
M[0,2] * N[2,0]
M[0,3] * N[3,0]
```

把这些乘积加起来，结果写到：

```text
P[0,0]
```

这正好对应矩阵乘法定义里“第 0 行和第 0 列的点积”。

### 5.11 为什么每个 block 可以看成在计算一个输出 tile

因为 block 内的线程 `(threadIdx.y, threadIdx.x)` 会覆盖一个小矩形区域。  
当 block 通过：

- `blockIdx.x`
- `blockIdx.y`

定位到输出矩阵中的某块区域时，它的线程自然会一起填满那块区域。

所以哪怕本章还没有讲“shared memory tiled matmul”，  
你也已经可以从逻辑上把它理解成：

> 输出矩阵被分块，而 block 负责这些块。

### 5.12 本章矩阵乘法的局限性

书里也非常诚实地指出了这版 kernel 的限制：

1. grid 尺寸受设备允许的 block 数限制
2. block 尺寸受线程数限制
3. 每个线程只算一个元素，计算粒度较细

如果输出矩阵太大，后续有两种常见思路：

- host 端把结果矩阵进一步切成多个子矩阵，多次发 kernel
- 让每个线程计算多个输出元素

而再往后，就会进入更重要的优化版本：

- tiling
- shared memory
- 提升访存局部性

---

## 6. 3.5 Summary：本章真正需要记住的核心结论

### 6.1 多维 grid / block 是为了让线程组织贴近数据结构

这一章的第一性原理不是“炫技式用 2D/3D API”，而是：

> 如果数据天然是二维或三维，那么用同样维度的线程组织方式通常更自然。

### 6.2 数据逻辑维度和存储维度要分开看

这是本章最重要的一条总结：

- 逻辑上：你在处理 `(row, col)` 或 `(plane, row, col)`
- 物理上：你最终访问的是一维线性地址

### 6.3 二维 row-major 公式必须熟练

```c
index = row * width + col;
```

### 6.4 三维 row-major 公式必须会扩展

```c
index = plane * height * width + row * width + col;
```

### 6.5 一线程一个输出元素，是最常见也最基础的映射模板

这一章的三个主要例子：

- 灰度图转换
- 图像模糊
- 矩阵乘法

都沿用了这个基本模板：

> 先确定线程负责哪个输出元素，再让线程完成这一个输出元素所需的全部工作。

### 6.6 边界条件是多维 kernel 的常态

一旦 grid 是按 block 对齐扩张出来的，就几乎总会有“多余线程”。  
所以：

```c
if (row < height && col < width)
```

这种判断是多维 kernel 的标准组件。

---

## 7. 严谨理解本章时最容易混淆的 10 个点

### 7.1 `dim3(x, y, z)` 的顺序和 `(row, col)` 的顺序不是一回事

CUDA 配置参数优先说 `x, y, z`，  
图像和矩阵逻辑更常写 `row, col`，也就是 `y, x`。

### 7.2 `gridDim.x` 覆盖列方向，`gridDim.y` 覆盖行方向

只要你采用标准的：

```c
row <- y
col <- x
```

这个对应关系就一直成立。

### 7.3 block 的总线程数受乘积限制

不是每一维单独都“差不多”就行，  
而是：

```text
blockDim.x * blockDim.y * blockDim.z <= 1024
```

### 7.4 逻辑二维不等于物理二维

你可以在脑子里把图像当二维矩阵，  
但真正访问显存时，通常仍然在访问线性数组。

### 7.5 `width` 和 `height` 最容易写反

在线性化公式里乘的通常是 `width`：

```c
row * width + col
```

因为每一行有 `width` 个元素。

### 7.6 输入和输出的数据格式可能不同

灰度图例子里：

- 输入是 RGB，3 字节一个像素
- 输出是 grayscale，1 字节一个像素

所以同一个 `(row, col)` 并不意味着输入输出偏移公式完全一样。

### 7.7 kernel 内部有循环不代表“没并行”

blur 和 matmul 都说明：

- 并行的是不同输出元素之间
- 循环只是线程在完成自己的局部工作

### 7.8 边缘像素和中心像素的工作量可能不同

blur 中：

- 中间像素常处理完整 patch
- 边缘像素只处理部分 patch

这会影响控制流和性能行为。

### 7.9 row-major 和 column-major 不能混

如果你和 FORTRAN 风格数据或某些线代库交互，布局意识必须非常清楚。

### 7.10 “一个 block 对应一个 tile” 目前还只是逻辑划分

在本章矩阵乘法里，这个“tile”主要是输出矩阵上的工作分块。  
真正利用 shared memory 做 tiled optimization，是后续章节的事。

---

## 8. 三个最小模板

为了方便你后续写代码，这里把本章最常用的三个模式抽成模板。

### 8.1 模板一：二维逐点处理

适用：

- 图像逐像素变换
- 矩阵逐元素运算

```c
__global__ void pointwise2D(const float *in, float *out, int height, int width) {
    int row = blockIdx.y * blockDim.y + threadIdx.y;
    int col = blockIdx.x * blockDim.x + threadIdx.x;

    if (row < height && col < width) {
        int idx = row * width + col;
        out[idx] = in[idx];
    }
}
```

### 8.2 模板二：二维邻域处理

适用：

- blur
- convolution
- stencil 的简化版本

```c
__global__ void neighborhood2D(const float *in, float *out, int height, int width) {
    int row = blockIdx.y * blockDim.y + threadIdx.y;
    int col = blockIdx.x * blockDim.x + threadIdx.x;

    if (row < height && col < width) {
        float sum = 0.0f;
        int count = 0;

        for (int dy = -R; dy <= R; ++dy) {
            for (int dx = -R; dx <= R; ++dx) {
                int r = row + dy;
                int c = col + dx;
                if (r >= 0 && r < height && c >= 0 && c < width) {
                    sum += in[r * width + c];
                    ++count;
                }
            }
        }

        out[row * width + col] = sum / count;
    }
}
```

### 8.3 模板三：二维输出 + 一维归约

适用：

- 朴素矩阵乘法
- 一线程一个输出元素、内部对 `k` 做累加

```c
__global__ void matmulNaive(const float *A, const float *B, float *C, int Width) {
    int row = blockIdx.y * blockDim.y + threadIdx.y;
    int col = blockIdx.x * blockDim.x + threadIdx.x;

    if (row < Width && col < Width) {
        float value = 0.0f;
        for (int k = 0; k < Width; ++k) {
            value += A[row * Width + k] * B[k * Width + col];
        }
        C[row * Width + col] = value;
    }
}
```

---

## 9. 本章学习后的最小记忆卡片

如果把整章压成最小可记忆知识，建议记住下面 8 条：

1. CUDA 的 `grid` 和 `block` 都可以是 1D、2D、3D。
2. 多维数据最自然的写法通常是用同维度线程组织去处理。
3. 二维线程坐标常写成：
   `row = blockIdx.y * blockDim.y + threadIdx.y`
   `col = blockIdx.x * blockDim.x + threadIdx.x`
4. 二维 row-major 线性化公式：
   `index = row * width + col`
5. 三维 row-major 线性化公式：
   `index = plane * height * width + row * width + col`
6. 多维 kernel 基本都需要边界检查。
7. 一线程一个输出元素，是最常见的并行映射方式。
8. blur 和 matmul 说明：线程之间并行，不妨碍线程内部做局部循环。

---

## 10. 对应任务

下面这组任务按“索引理解 -> 代码实现 -> 迁移分析”组织。  
做完以后，第 3 章的核心内容就真的落地了。

### 10.1 基础任务：二维线程坐标手算

任务：

已知：

- `blockDim = (16, 16, 1)`
- `blockIdx = (3, 2, 0)`
- `threadIdx = (5, 7, 0)`

请计算：

1. 该线程的 `row`
2. 该线程的 `col`
3. 如果图像大小是 `height = 40`、`width = 60`，该线程是否有效

完成标准：

- 正确写出二维全局坐标公式
- 能明确解释为什么 `row` 用 `y` 算、`col` 用 `x` 算

### 10.2 基础任务：二维数组线性化

任务：

有一张大小为 `height = 8`、`width = 10` 的图像，问：

1. `(row=0, col=0)` 的线性下标是多少
2. `(row=3, col=4)` 的线性下标是多少
3. `(row=7, col=9)` 的线性下标是多少

完成标准：

- 正确使用 `row * width + col`
- 能说明为什么公式里乘的是 `width` 而不是 `height`

### 10.3 基础任务：三维数组线性化

任务：

一个 3D tensor：

- `width = 400`
- `height = 500`
- `depth = 300`

采用 row-major 布局，求：

- `(x=10, y=20, z=5)` 的线性下标

完成标准：

- 正确写出三维线性化公式
- 正确区分 `x/y/z` 和 `col/row/plane`

### 10.4 进阶任务：实现灰度图 kernel

任务：

自己写一个 `colorToGrayscaleConversion` kernel。

要求：

1. 使用 2D block 与 2D grid
2. 每个线程处理一个输出像素
3. 正确计算 `grayOffset`
4. 正确计算 `rgbOffset`
5. 使用本章公式：
   `0.21 * r + 0.72 * g + 0.07 * b`

完成标准：

- 能解释为什么输入输出偏移不一样
- 能解释为什么 `rgbOffset = grayOffset * 3`

### 10.5 进阶任务：实现 blur kernel

任务：

实现一个 `3 x 3` 的均值模糊 kernel。

要求：

1. 使用 `BLUR_SIZE = 1`
2. 每个线程计算一个输出像素
3. 用嵌套循环遍历 patch
4. 正确处理越界像素
5. 使用计数器 `pixels` 做平均

完成标准：

- 左上角像素不会越界访问
- 中心像素能处理 9 个输入点
- 边缘像素能处理正确数量的输入点

### 10.6 进阶任务：实现朴素矩阵乘法

任务：

实现一个方阵乘法 kernel：

```text
P = M x N
```

要求：

1. 每个线程计算一个 `P[row, col]`
2. 使用 2D grid 和 2D block
3. 在线程内部用 `for (k...)` 计算点积
4. 正确使用：
   - `M[row * Width + k]`
   - `N[k * Width + col]`
   - `P[row * Width + col]`

完成标准：

- 能用一个 `4 x 4` 小样例手工验证至少一个线程
- 输出结果与 CPU 版本一致

### 10.7 挑战任务：比较三种并行映射

任务：

比较下面三种矩阵乘法思路：

1. 一个线程算一个输出元素
2. 一个线程算一个输出行
3. 一个线程算一个输出列

你需要分析：

- 并行度
- 每个线程的工作量
- 是否容易产生负载不均
- 是否方便扩展到大矩阵

完成标准：

- 不是只写“哪种更好”，而是能给出结构性理由
- 至少指出“一线程一元素”并行度最高但线程最细

### 10.8 挑战任务：解释边界线程的四个区域

任务：

针对书中的 `62 x 76` 图像、`16 x 16` block 例子，解释：

1. 为什么会有 `80 x 64` 个线程
2. 为什么会出现四种区域
3. 每种区域的有效线程数为什么不同

完成标准：

- 能说出 `ceil` 覆盖的思想
- 能说明边界 block 为什么会“部分有效、部分空转”

### 10.9 挑战任务：写一段总结

任务：

用你自己的话回答这个问题：

> 为什么第 3 章的重点不只是“会写二维 kernel”，而是“理解多维逻辑坐标与线性内存之间的映射关系”？

完成标准：

- 至少提到“逻辑多维 vs 物理线性”
- 至少提到“row-major 线性化”
- 最好再提到“后续卷积、矩阵乘法、stencil 都建立在这个基础上”

---

## 11. 下一步怎么学最顺

如果第 2 章让你会写最基本的 CUDA 程序，第 3 章让你会把线程映射到更真实的数据结构上，  
那么第 4 章就会开始回答另一个关键问题：

> 这些 block 和 thread 在 GPU 硬件上到底是怎样被调度执行的？

也就是说，第 4 章会把抽象编程模型和真实硬件执行联系起来，进入：

- block scheduling
- warp
- SIMT / SIMD
- divergence
- occupancy

所以学习顺序上非常自然：

1. 第 2 章：会写最小 CUDA 程序
2. 第 3 章：会把线程映射到真实多维数据
3. 第 4 章：开始理解这些线程在硬件上如何运行
