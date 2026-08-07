# Make、CMake、Makefile 与 CMakeLists.txt 关系说明

更新时间：2026-03-26

项目上下文：`/home/zeke/data/project/cuda_test`

## 1. 先说结论

最容易混淆的是这 4 个名字：

| 名称 | 它是什么 | 作用 | 你通常直接改它吗 |
|---|---|---|---|
| `Makefile` | 构建规则文件 | 告诉 `make` “怎么编译、怎么链接、怎么清理” | 会 |
| `make` | 构建执行工具 | 按 `Makefile` 的规则真正执行编译命令 | 不改，用它来运行 |
| `CMakeLists.txt` | CMake 配置文件 | 告诉 `cmake` “这个项目有哪些目标、源文件、依赖、选项” | 会 |
| `cmake` | 构建系统生成器 | 读取 `CMakeLists.txt`，生成 `Makefile`、`Ninja` 文件、Visual Studio 工程等 | 不改，用它来生成 |

一句话记忆：

- `make` 像施工队，负责“干活”。
- `Makefile` 像施工图，写着“怎么干活”。
- `cmake` 像制图工具，负责“生成施工图”。
- `CMakeLists.txt` 像建模说明书，写着“项目结构和要求是什么”。

## 2. 它们之间的关系图

```mermaid
flowchart LR
    A["源代码<br/>.c .cc .cu"] --> B["构建描述文件"]
    B --> B1["Makefile<br/>直接给 make 用"]
    B --> B2["CMakeLists.txt<br/>先给 cmake 用"]

    B2 --> C["cmake<br/>生成器 / 配置器"]
    C --> D["Makefile / Ninja / VS 工程"]

    B1 --> E["make"]
    D --> E
    E --> F["编译器<br/>gcc / g++ / nvcc"]
    F --> G["可执行文件 / 库"]
```

这个图里最关键的点：

- `Makefile -> make` 是直接关系。
- `CMakeLists.txt -> cmake -> Makefile -> make` 是间接关系。
- 所以很多项目里看到“CMake + Make”，并不是两套互相冲突的系统，而是前后串起来的一条链路。

## 3. 两条最常见的构建路径

### 路径 A：纯 Make

```mermaid
flowchart TD
    A["你手写 Makefile"] --> B["执行 make"]
    B --> C["make 读取 Makefile"]
    C --> D["调用 gcc / g++ / nvcc"]
    D --> E["生成目标文件和可执行文件"]
```

特点：

- 简单直接。
- 小项目很好用。
- 你要自己维护编译参数、依赖关系、平台差异。

### 路径 B：CMake + Make

```mermaid
flowchart TD
    A["你手写 CMakeLists.txt"] --> B["执行 cmake"]
    B --> C["cmake 检测平台、编译器、依赖"]
    C --> D["生成 Makefile"]
    D --> E["执行 make"]
    E --> F["调用 gcc / g++ / nvcc"]
    F --> G["生成目标文件和可执行文件"]
```

特点：

- 多了一步“生成构建文件”。
- 更适合跨平台、中大型项目。
- 更方便管理多个目标、第三方库、安装规则、测试规则。

## 4. `Makefile` 和 `CMakeLists.txt` 分别在写什么

### 4.1 `Makefile` 更像“操作步骤”

比如你会直接写：

| 关注点 | 在 `Makefile` 里通常怎么写 |
|---|---|
| 用哪个编译器 | `NVCC = /usr/local/cuda/bin/nvcc` |
| 编译参数是什么 | `NVCCFLAGS = -std=c++14 ...` |
| 源文件是什么 | `SRC = Chapter_2/vecadd_plus.cu` |
| 目标文件怎么生成 | `$(BUILD_DIR)/vecadd_plus.o: $(SRC)` |
| 最终程序怎么链接 | `$(BUILD_DIR)/vecadd: $(OBJ)` |
| 清理怎么做 | `clean: rm -rf build_make` |

也就是说，`Makefile` 里面通常是“非常具体的命令和规则”。

### 4.2 `CMakeLists.txt` 更像“项目声明”

比如你会写：

| 关注点 | 在 `CMakeLists.txt` 里通常怎么写 |
|---|---|
| 项目是什么 | `project(cuda_test LANGUAGES CUDA)` |
| 最低 CMake 版本 | `cmake_minimum_required(VERSION 3.18)` |
| 目标是什么 | `add_executable(vecadd ...)` |
| 用哪些源文件 | `Chapter_2/vecadd_plus.cu` |
| CUDA 架构是什么 | `set(CMAKE_CUDA_ARCHITECTURES 89-real)` |
| 运行时链接策略 | `CUDA_RUNTIME_LIBRARY Shared` |

也就是说，`CMakeLists.txt` 通常不是直接写一长串编译命令，而是在描述：

- 项目长什么样
- 目标之间什么关系
- 平台和工具链需要满足什么条件

然后由 `cmake` 帮你翻译成具体的 `Makefile` 或别的构建文件。

## 5. 关系与差异对比表

| 维度 | `make` / `Makefile` | `cmake` / `CMakeLists.txt` |
|---|---|---|
| 核心定位 | 执行构建 | 生成构建系统 |
| 文件层级 | 偏底层 | 偏上层 |
| 规则表达方式 | 接近 shell 命令和依赖规则 | 接近项目声明和配置 |
| 学习门槛 | 开始简单，复杂后会陡增 | 入门抽象一些，但规模化更稳 |
| 跨平台能力 | 弱，需要自己处理差异 | 强，CMake 帮你处理很多差异 |
| 适合场景 | 小项目、学习项目、单机固定环境 | 中大型项目、多人协作、跨平台 |
| 常见输出 | 可执行文件、库 | `Makefile`、`build.ninja`、VS 工程等 |
| 是否直接编译源码 | `make` 通过规则调用编译器，算直接执行构建 | `cmake` 本身通常不直接编译，它先生成构建系统 |

## 6. 一个非常实用的理解方式

可以把它们分成“描述层”和“执行层”：

```mermaid
flowchart LR
    A["描述层"] --> A1["CMakeLists.txt<br/>描述项目结构"]
    A --> A2["Makefile<br/>描述具体构建规则"]

    B["执行层"] --> B1["cmake<br/>把描述转成构建系统"]
    B --> B2["make<br/>按规则执行命令"]
```

但两者不是完全对等的：

- `Makefile` 是“可直接执行的规则描述”。
- `CMakeLists.txt` 是“更抽象的项目描述”，往往要先经过 `cmake` 转换。

## 7. 在你这个 `cuda_test` 里的对应关系

你当前项目里这两套文件分别代表：

| 文件 | 在这个项目里的含义 |
|---|---|
| `/home/zeke/data/project/cuda_test/CMakeLists.txt` | 用 CMake 描述一个 CUDA 可执行程序 `vecadd`，源文件是 `Chapter_2/vecadd_plus.cu` |
| `/home/zeke/data/project/cuda_test/Makefile` | 直接告诉 `make` 如何用 `nvcc` 编译和链接 CUDA 示例 |

当前项目对应的两条命令链：

### 以前的链路

```text
CMakeLists.txt
   -> cmake
   -> build/Makefile
   -> make
   -> nvcc
   -> vecadd
```

### 现在你想要的链路

```text
Makefile
   -> make
   -> nvcc
   -> build_make/vecadd
```

所以你这次说“不要用 CMake，用 Make”，本质上是在说：

- 不想先写 `CMakeLists.txt` 再生成构建文件
- 想直接写一份 `Makefile`
- 让 `make` 直接调用 `nvcc`

这是完全可行的，尤其适合你现在这个小型 CUDA 示例项目。

## 8. 为什么很多项目会同时出现 CMake 和 Make

因为它们经常不是替代关系，而是配合关系：

| 你看到的现象 | 实际含义 |
|---|---|
| 项目里有 `CMakeLists.txt` | 项目作者选择用 CMake 作为“上层描述工具” |
| `build/` 目录里出现 `Makefile` | 这是 `cmake` 生成出来给 `make` 用的 |
| 你执行 `cmake --build build` | CMake 帮你调用底层构建器，底层可能还是 `make` |
| 项目文档写 `mkdir build && cmake .. && make` | 前半段是生成构建系统，后半段才是真正编译 |

## 9. 什么时候该选 Make，什么时候该选 CMake

| 场景 | 更推荐 |
|---|---|
| 只有 1 到 3 个源文件的小实验 | `Makefile` |
| 学 CUDA、学编译流程，想看清每条编译命令 | `Makefile` |
| 只在一台 Linux 机器上构建 | `Makefile` |
| 项目会变大，有多个子目录、多个目标、测试、安装、第三方库 | `CMakeLists.txt` |
| 要支持 Linux、Windows、macOS | `CMakeLists.txt` |
| 团队协作，希望别人用不同 IDE 或不同构建器也能编 | `CMakeLists.txt` |

一个很实在的建议：

- 学习阶段：先把 `Makefile` 看懂，能帮助你真正理解“编译到底做了什么”。
- 工程阶段：再学 `CMakeLists.txt`，你会更容易明白它为什么存在。

## 10. 最容易混淆的几个点

| 常见误解 | 更准确的说法 |
|---|---|
| “CMake 是编译器” | 不是。编译器通常是 `gcc`、`g++`、`nvcc` |
| “CMake 和 Make 是一回事” | 不是。`cmake` 更像生成器，`make` 更像执行器 |
| “有了 CMake 就不需要 Make” | 不一定。很多情况下 CMake 生成的底层构建器就是 Make |
| “Make 一定比 CMake 低级所以没用” | 不是。小项目里 Make 往往更直接、更清楚 |
| “CMake 一定更高级所以任何情况都该用它” | 也不是。小项目直接写 `Makefile` 往往更省事 |

## 11. 一张总图记住全部关系

```mermaid
flowchart TD
    A["你要构建一个项目"] --> B{"你怎么描述构建规则？"}
    B -->|直接写具体规则| C["Makefile"]
    B -->|写抽象项目配置| D["CMakeLists.txt"]

    C --> E["make"]
    D --> F["cmake"]
    F --> G["生成 Makefile / Ninja / VS 工程"]
    G --> H["make / ninja / msbuild"]

    E --> I["gcc / g++ / nvcc"]
    H --> I
    I --> J["程序 / 库"]
```

## 12. 对你当前项目的建议

如果 `cuda_test` 只是：

- 学 CUDA
- 跑书上的例子
- 目标数很少
- 主要在你自己的 Linux + CUDA 环境里跑

那么直接保留 `Makefile` 是很合适的。

如果后面你这个项目会继续扩展到：

- 多个 chapter
- 多个可执行程序
- 公共头文件和公共源文件
- 自动测试
- 不同 GPU 架构配置

那时再切回 `CMakeLists.txt` 会更省心。

## 13. 你可以怎么记

最后给一个最短版：

| 关键词 | 最短理解 |
|---|---|
| `Makefile` | 给 `make` 看的规则文件 |
| `make` | 按规则执行编译 |
| `CMakeLists.txt` | 给 `cmake` 看的项目配置 |
| `cmake` | 生成底层构建系统 |

最短关系式：

```text
Makefile -> make -> 编译器
CMakeLists.txt -> cmake -> Makefile/Ninja -> make/ninja -> 编译器
```

