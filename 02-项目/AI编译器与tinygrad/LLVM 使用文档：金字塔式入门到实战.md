# LLVM 使用文档：金字塔式入门到实战

本文不是试图一次性讲完 LLVM 的全部细节，而是想先帮你建立一套稳定的心智模型：**LLVM 是什么、平时怎么用、几条核心命令怎么串起来、看到 IR 时到底在看什么**。

如果按“金字塔”来读，可以这样理解：

```mermaid
flowchart TD
    L1["第 1 层：LLVM 是什么"]
    L2["第 2 层：工具链地图"]
    L3["第 3 层：最常见的使用方式"]
    L4["第 4 层：从 C 到 IR 再到汇编"]
    L5["第 5 层：手写 LLVM IR 并执行"]
    L6["第 6 层：SSA / Pass / Verifier 等关键概念"]
    L1 --> L2 --> L3 --> L4 --> L5 --> L6
```

你可以按自己的目标来读：

1. 只想知道 LLVM 大概是干什么的，读到第 2 层就够了。
2. 想直接会用几条命令，读到第 3 层。
3. 想真正看懂 IR、自己做实验，读到第 4 层和第 5 层。
4. 想写 pass、做前端或后端开发，第 6 层是起点。

> 注：本文中的核心命令已在当前机器的 `clang/LLVM 14.0.0` 上实际跑通过。不同 LLVM 版本在 pass 名称、默认 pipeline 和输出细节上可能略有差异，但整体工作流是稳定的。
>
> 这篇文档会继续在**同一个 `.md` 文件里**逐层细化，而不是拆成多个独立文档。你可以把它当作一份持续扩展的 LLVM 总文档。

---

## 第 1 层：LLVM 是什么

先用一句话概括：

> LLVM 是一套编译器基础设施。前端把源码翻译成 LLVM IR，中间层在 IR 上做分析和优化，后端再把 IR 变成不同平台的汇编或机器码。

把它看成一条流水线会更直观：

```mermaid
flowchart LR
    A["源码<br/>C / C++ / Rust / DSL"] --> B["前端<br/>Clang 等"]
    B --> C["LLVM IR<br/>.ll / .bc"]
    C --> D["优化器<br/>opt"]
    D --> E["后端<br/>llc"]
    E --> F["汇编 / 目标文件<br/>.s / .o"]
    F --> G["链接后可执行文件"]
    C -. 也可以直接执行 .-> H["lli"]
```

### 1.1 先区分几个最容易混淆的名字

- `LLVM`：整体基础设施，不只是某一个工具。
- `Clang`：LLVM 生态里最常见的 C/C++/Objective-C 前端。
- `LLVM IR`：LLVM 的中间表示，是工具链中间那层“通用语言”。
- `opt`：在 IR 上做分析和优化。
- `llc`：把 IR 变成目标平台汇编或目标文件。
- `lli`：直接执行 LLVM bitcode / IR，适合实验和验证。
- `lld`：LLVM 生态里的链接器，和本文主线关系不大，但常一起出现。

### 1.2 LLVM 解决的核心问题是什么

如果没有 LLVM，你做一个编译器，通常要自己解决三件大事：

1. 把源码翻译成中间表示。
2. 在中间表示上做优化。
3. 把结果翻译到不同 CPU / 平台。

LLVM 的价值在于：**它把中后端这件事做成了一套可复用的基础设施**。  
你可以自己写前端，把结果接到 LLVM IR；也可以直接使用 Clang，然后复用 LLVM 的优化器和后端。

### 1.3 LLVM IR 的定位

LLVM IR 不是源码，也不是最终汇编，它处在两者之间。

它有几个关键特征：

- 它是强类型 IR。
- 它是基于 SSA 的表示。
- 它既有文本形式 `.ll`，也有二进制 bitcode 形式 `.bc`。
- 文本形式适合阅读和调试，bitcode 适合存储、传输和工具处理。

你可以把 LLVM IR 理解成“编译器内部最重要的通用语言”。

---

## 第 2 层：LLVM 工具链地图

这一层的目标只有一个：**先把文件类型和工具关系记住**。

### 2.1 先记住这几种文件

| 文件 | 含义 | 你什么时候会看到 |
|---|---|---|
| `.c` / `.cpp` | 源码 | 前端输入 |
| `.ll` | 文本 LLVM IR | 想读 IR、调试 IR 时 |
| `.bc` | bitcode | 工具交换、存盘、执行时 |
| `.s` | 汇编 | 后端输出 |
| `.o` | 目标文件 | 链接前产物 |
| 可执行文件 | 最终程序 | 运行阶段 |

### 2.2 最常用工具表

| 工具 | 输入 | 输出 | 最常见用途 |
|---|---|---|---|
| `clang` | 源码 | `.ll` / `.bc` / `.o` / 可执行文件 | 从源码进入 LLVM 世界 |
| `llvm-as` | `.ll` | `.bc` | 把文本 IR 组装成 bitcode |
| `llvm-dis` | `.bc` | `.ll` | 把 bitcode 反汇编为文本 IR |
| `opt` | `.ll` / `.bc` | `.ll` / `.bc` | 对 IR 做分析或优化 |
| `llc` | `.ll` / `.bc` | `.s` / `.o` | 把 IR 变成目标平台代码 |
| `lli` | `.ll` / `.bc` | 直接执行 | 快速验证 IR 逻辑 |

### 2.3 一个最小工作流

如果只记一条命令链，记住这条就够了：

```bash
clang -S -emit-llvm demo.c -o demo.ll
opt -S -passes='default<O2>' demo.ll -o demo.opt.ll
llc demo.opt.ll -o demo.s
clang demo.s -o demo
```

这四步的意思分别是：

1. `clang` 把 C 代码转成 LLVM IR。
2. `opt` 在 IR 层做优化。
3. `llc` 把优化后的 IR 变成目标汇编。
4. `clang` 再调用汇编器和链接器，得到最终程序。

### 2.4 一个非常有用但经常被忽略的命令

```bash
clang -### demo.c
```

它不会真的编译，而是把 `clang` 计划调用的底层命令打印出来。  
你想知道“clang 到底帮我做了哪些事”时，这条命令非常有用。

### 2.5 遇到一个需求时，先选对工具

很多人刚接触 LLVM 时，不是不知道概念，而是不知道“眼前这个需求到底该用哪个工具”。  
下面这张表可以直接拿来反查：

| 你的目标 | 最常用工具 | 典型命令 |
|---|---|---|
| 看编译器生成的 LLVM IR | `clang` | `clang -S -emit-llvm demo.c -o demo.ll` |
| 把文本 IR 变成 bitcode | `llvm-as` | `llvm-as demo.ll -o demo.bc` |
| 把 bitcode 还原成人能读的 IR | `llvm-dis` | `llvm-dis demo.bc -o demo.ll` |
| 观察某个优化前后 IR 如何变化 | `opt` | `opt -S -passes=mem2reg demo.ll -o demo.opt.ll` |
| 生成目标平台汇编 | `llc` | `llc demo.opt.ll -o demo.s` |
| 不走完整链接流程，先把 IR 跑起来 | `lli` | `lli demo.bc` |
| 想知道 `clang` 背后调了哪些工具 | `clang` | `clang -### demo.c` |

你可以把这部分理解成一条经验法则：

> 看源码到 IR，用 `clang`；看 IR 变化，用 `opt`；看 IR 到汇编，用 `llc`；看 IR 能不能直接跑，用 `lli`。

---

## 第 3 层：最常见的 LLVM 使用方式

这一层开始进入“平时真正会敲的命令”。

### 3.1 从 C/C++ 源码生成 LLVM IR

如果你想看文本 IR：

```bash
clang -S -emit-llvm demo.c -o demo.ll
```

如果你想直接得到 bitcode：

```bash
clang -c -emit-llvm demo.c -o demo.bc
```

如果你想看“尽量原始”的 IR，并且后面还想自己手动跑 `opt`，推荐这样：

```bash
clang -S -emit-llvm -O0 -Xclang -disable-O0-optnone demo.c -o demo.ll
```

原因是：

- `-O0` 方便你看到更接近前端输出的 IR。
- 但默认 `-O0` 常会带上 `optnone` 属性。
- 加 `-Xclang -disable-O0-optnone` 后，更适合你后续自己跑 `opt` 观察变化。

### 3.2 在 `.ll` 和 `.bc` 之间转换

文本 IR 转 bitcode：

```bash
llvm-as demo.ll -o demo.bc
```

bitcode 转文本 IR：

```bash
llvm-dis demo.bc -o demo.ll
```

最常见的用法是：

- `.ll` 方便人看。
- `.bc` 方便工具继续处理。

### 3.3 对 LLVM IR 运行优化

最常用的是 `opt`。

例如：

```bash
opt -S -passes=mem2reg,instcombine demo.ll -o demo.opt.ll
```

或者直接跑一条类似 `-O2` 的默认优化流水线：

```bash
opt -S -passes='default<O2>' demo.ll -o demo.O2.ll
```

几个你会经常用到的选项：

- `-S`：输出文本 IR，而不是 bitcode。
- `-passes=...`：指定 pass pipeline。
- `-print-passes`：查看当前版本有哪些 pass 可用。
- `-verify-each`：每跑完一个 pass 都验证 IR 是否合法。
- `-time-passes`：统计各 pass 耗时。

### 3.4 把 IR 变成汇编或目标文件

生成汇编：

```bash
llc demo.opt.ll -o demo.s
```

直接生成目标文件：

```bash
llc -filetype=obj demo.opt.ll -o demo.o
```

然后你可以继续：

```bash
clang demo.o -o demo
```

如果你要面向特定架构输出，也可以显式指定目标。例如：

```bash
llc -march=riscv64 demo.opt.ll -o demo.riscv.s
```

当然，前提是当前 LLVM 构建里带了对应 target。

### 3.5 直接执行 IR / bitcode

这时用 `lli`：

```bash
lli demo.bc
```

适合这些场景：

- 你写了一个 LLVM 前端，想先验证语义对不对。
- 你手写了一段 `.ll`，想先试着跑起来。
- 你还不想走完整的汇编和链接流程。

`lli` 更像“实验工具”和“验证工具”，不是最终部署路径。

### 3.6 最常见命令速查

如果你只是临时要查命令，不想从头往下翻，可以直接看这一节。

从源码生成文本 IR：

```bash
clang -S -emit-llvm demo.c -o demo.ll
```

生成更适合手工观察和再优化的原始 IR：

```bash
clang -S -emit-llvm -O0 -Xclang -disable-O0-optnone demo.c -o demo.ll
```

生成 bitcode：

```bash
clang -c -emit-llvm demo.c -o demo.bc
```

文本 IR 转 bitcode：

```bash
llvm-as demo.ll -o demo.bc
```

bitcode 转文本 IR：

```bash
llvm-dis demo.bc -o demo.ll
```

跑指定 pass：

```bash
opt -S -passes=mem2reg,instcombine demo.ll -o demo.opt.ll
```

跑类似 `-O2` 的默认 pipeline：

```bash
opt -S -passes='default<O2>' demo.ll -o demo.O2.ll
```

每一步都做验证：

```bash
opt -S -passes='default<O2>' -verify-each demo.ll -o demo.O2.ll
```

生成汇编：

```bash
llc demo.opt.ll -o demo.s
```

生成目标文件：

```bash
llc -filetype=obj demo.opt.ll -o demo.o
```

直接执行 bitcode：

```bash
lli demo.bc
```

---

## 第 4 层：端到端例子 1，从 C 到优化后的 IR 再到汇编

这一层我们用一个非常小的例子，把整条链路真正跑一遍。

### 4.1 示例源码

```c
int foo(int a) {
  int b = a + 1;
  return b * 2;
}
```

### 4.2 先生成未优化 IR

```bash
clang -S -emit-llvm -O0 -Xclang -disable-O0-optnone demo.c -o demo.ll
```

得到的核心 IR 片段大致会像这样：

```llvm
define dso_local i32 @foo(i32 noundef %0) {
  %2 = alloca i32, align 4
  %3 = alloca i32, align 4
  store i32 %0, i32* %2, align 4
  %4 = load i32, i32* %2, align 4
  %5 = add nsw i32 %4, 1
  store i32 %5, i32* %3, align 4
  %6 = load i32, i32* %3, align 4
  %7 = mul nsw i32 %6, 2
  ret i32 %7
}
```

这段 IR 可以这样读：

- `define` 表示定义了一个函数。
- `@foo` 是全局符号名。
- `%0` 是参数。
- `%2`、`%3`、`%4` 这些 `%` 开头的名字是局部 SSA 值。
- `alloca` / `load` / `store` 说明此时 IR 还保留了比较“接近前端 lowering”的内存风格。

### 4.3 在 IR 上跑优化

```bash
opt -S -passes=mem2reg,instcombine demo.ll -o demo.opt.ll
```

优化后，核心部分会收敛成：

```llvm
define dso_local i32 @foo(i32 noundef %0) {
  %2 = shl i32 %0, 1
  %3 = add i32 %2, 2
  ret i32 %3
}
```

这里发生了两件很重要的事：

1. `mem2reg` 把本地变量从内存形式提升成 SSA 寄存器值，`alloca/load/store` 基本消失了。
2. `instcombine` 继续做代数整理，把 `(a + 1) * 2` 改写成 `a * 2 + 2`，因此出现了 `shl` 和 `add`。

这一步很关键，因为它让你真正看到 LLVM 的价值：  
**LLVM 不是只会存一份 IR，它会持续把 IR 变成更适合分析和生成机器码的形态。**

### 4.4 再把优化后的 IR 变成汇编

```bash
llc demo.opt.ll -o demo.s
```

在当前 `x86_64` 机器上，核心汇编片段大致会像这样：

```asm
leal    (%rdi,%rdi), %eax
addl    $2, %eax
retq
```

你可以这样理解：

- `rdi` 是 x86-64 System V ABI 下第一个整型参数寄存器。
- `leal (%rdi,%rdi), %eax` 等价于把 `a * 2` 算出来。
- 然后再 `addl $2, %eax`。

也就是说，从高层 C 代码一路走下来，最终已经变成了非常接近机器执行模型的表示。

### 4.5 把这条链路再抽象一层

上面这个例子虽然很小，但它其实对应着 LLVM 最核心的一条主线：

```text
源码语义
  -> 前端翻译成 LLVM IR
  -> IR 在 pass pipeline 中被不断重写
  -> 后端根据 target 信息生成汇编
  -> 汇编再经过汇编与链接变成最终程序
```

你以后看到更复杂的例子，比如：

- 函数调用
- 分支和循环
- 向量化
- 跨平台 codegen

本质上都还是在这条主线里，只是 IR 更复杂、pass 更多、目标约束更强。

---

## 第 5 层：端到端例子 2，手写 LLVM IR 并执行

如果你想真正开始“直接和 LLVM IR 交流”，最好的方式就是手写一个最小例子。

### 5.1 最小可执行 IR

写一个 `simple.ll`：

```llvm
define i32 @main() {
entry:
  ret i32 42
}
```

### 5.2 组装、反汇编、执行

先组装成 bitcode：

```bash
llvm-as simple.ll -o simple.bc
```

再反汇编回来看看：

```bash
llvm-dis simple.bc -o -
```

最后直接执行：

```bash
lli simple.bc
echo $?
```

如果一切正常，shell 会看到退出码 `42`。

### 5.3 这个例子说明了什么

- `@main` 是函数名。
- `entry:` 是 basic block 标签。
- `ret i32 42` 表示返回一个 `i32` 值。

虽然它非常小，但已经足够说明 LLVM IR 的基本语法骨架：

1. 模块里有函数。
2. 函数里有 basic block。
3. block 里有指令。
4. 指令必须类型一致。
5. 控制流必须以终结指令结束，比如 `ret`、`br`。

---

## 第 6 层：真正理解 LLVM 时必须抓住的几个概念

这一层适合你准备继续深入的时候看。

### 6.1 Module、Function、Basic Block

LLVM IR 不是一团平铺的指令，它是有层次的：

```llvm
define i32 @add1(i32 %x) {
entry:
  %y = add i32 %x, 1
  ret i32 %y
}
```

这里的层次是：

- `Module`：整个 IR 文件。
- `Function`：例如 `@add1`。
- `Basic Block`：例如 `entry`。
- `Instruction`：例如 `add`、`ret`。

你读 IR、写 pass、调试 verifier 时，必须脑子里一直有这套层级。

### 6.2 SSA 为什么重要

LLVM IR 是基于 SSA 的。可以粗略理解为：

> 一个 SSA 值只定义一次。

例如：

```llvm
define i32 @add1(i32 %x) {
entry:
  %y = add i32 %x, 1
  ret i32 %y
}
```

这里 `%y` 只被定义一次，然后被使用。

如果有分支合流，LLVM 会用 `phi` 节点表示“这个值到底来自哪条前驱路径”。例如：

```llvm
merge:
  %v = phi i32 [ 1, %then ], [ 2, %else ]
```

它的意思是：

- 如果控制流来自 `%then`，那 `%v` 就取 `1`。
- 如果控制流来自 `%else`，那 `%v` 就取 `2`。

SSA 的好处是：数据依赖更清晰，分析和优化更容易做。

### 6.3 Pass 是 LLVM 的工作单位

你可以把 pass 理解为：

> 一个在 IR 上运行的分析或变换步骤。

例如：

- `mem2reg`：把局部变量从内存形式提升为 SSA 值。
- `instcombine`：做局部指令合并与代数整理。
- `verify`：检查 IR 是否满足 LLVM 规则。

很多人初学 LLVM 时容易把“LLVM 优化”理解成一个黑箱，其实它本质上是**一串 pass 按顺序作用在 IR 上**。

### 6.4 Verifier 为什么特别重要

写自定义前端、pass、IR 生成逻辑时，最常见的问题不是“语法解析失败”，而是：

- IR 语法能过，但语义不合法。
- SSA 关系不对。
- 类型不一致。
- 某个值没有支配所有 use。

这时 verifier 非常重要。

一个很实用的习惯是：

```bash
opt -S -passes=instcombine -verify-each demo.ll -o demo.opt.ll
```

如果某个 pass 把 IR 搞坏了，`-verify-each` 往往能更快把问题定位出来。

### 6.5 新手最常见的坑

- 看到很多 `alloca/load/store` 不要慌，这通常只是较早期的 IR 形态。
- `-O0` 下 IR 经常带 `optnone`，你会误以为 `opt` 没生效。
- `lli` 很方便，但它不是替代完整链接流程的最终方案。
- 不同 LLVM 版本的 pass 名称、默认 pipeline 可能有差异。
- `llc` 的输出高度依赖 `target triple`、`-march`、`-mcpu` 等目标信息。

### 6.6 target triple 和 datalayout 是什么

你在 `.ll` 文件开头经常会看到类似这样的信息：

```llvm
target datalayout = "..."
target triple = "x86_64-pc-linux-gnu"
```

它们分别回答两个问题：

- `target triple`：我要为哪类平台生成代码。
- `target datalayout`：这个平台上的数据类型、对齐和内存布局规则是什么。

可以粗略理解为：

- `triple` 更像“平台身份证”。
- `datalayout` 更像“数据布局规则表”。

为什么它们重要？

- 同一段 IR，面向 `x86_64` 和 `riscv64`，后端生成结果会不同。
- 指针大小、类型对齐、ABI 约定不一致时，生成代码也会不同。
- 你手写 IR 或做跨平台实验时，如果这些信息不对，`llc` 输出可能会很奇怪，甚至直接报错。

### 6.7 调试 LLVM IR 的一条最小套路

当你发现“这段 IR 不对劲”时，推荐按下面顺序排查：

1. 先确认 IR 能不能被 `llvm-as` 正常组装。
2. 再用 `opt -verify-each` 看是不是某个 pass 之后才坏掉。
3. 再用 `llvm-dis` 或 `opt -S` 把中间结果打印出来逐步比较。
4. 最后再看是不是 `target triple`、ABI、调用约定或属性信息出了问题。

一个很常见的调试闭环是：

```bash
llvm-as demo.ll -o demo.bc
opt -S -passes=mem2reg -verify-each demo.bc -o demo.opt.ll
llc demo.opt.ll -o demo.s
```

这条链的意义是：

- `llvm-as` 先检查文本 IR 是否能被接受。
- `opt` 检查变换之后的 IR 是否仍然合法。
- `llc` 最后验证这段 IR 是否真的能落到目标后端。

### 6.8 从报错反推问题在哪一层

如果你平时做实验，经常会遇到“命令报错，但不知道该从哪一层查”。可以按这个思路快速定位：

| 现象 | 更可能出问题的层 |
|---|---|
| `clang` 直接报语法或前端错误 | 源码 / 前端 |
| `llvm-as` 过不去 | `.ll` 文本 IR 本身 |
| `opt` 某个 pass 后崩了 | IR 合法性或 pass 逻辑 |
| `llc` 报 target / instruction selection 相关错误 | 后端或目标相关信息 |
| `lli` 跑出来结果不对 | IR 语义、调用约定或运行行为 |

这张表的价值不在于 100% 精确，而在于它能让你第一时间把问题缩到正确的层里。

---

## 一个建议的 LLVM 学习 / 使用顺序

如果你是第一次系统接触 LLVM，建议按下面顺序推进：

1. 先把 `clang -> .ll -> opt -> llc` 这条链跑通。
2. 再学会看懂 `define`、`alloca`、`load`、`store`、`call`、`ret`。
3. 再理解 `SSA`、`basic block`、`phi`。
4. 再去理解 pass pipeline、分析与优化。
5. 最后再做自定义 pass、前端或后端。

这条顺序的好处是：**先把“工具链会用”建立起来，再逐步追到底层理论。**

---

## 和你现有笔记体系的连接

如果你已经在看 `tinygrad`、AI 编译器或 IR 相关内容，这篇文档可以和下面几篇一起看：

- [[什么是IR]]
- [[LLVM Phi 节点、SSA 与 Def-Use、UseList 数据结构详解]]
- [[传统 AI 编译器范式：总框架与分层结构]]
- [[AI 编译器技术文档：架构、分层、范式与工业化设计]]

其中：

- 如果你想先理解“为什么需要 IR”，先看 [[什么是IR]]。
- 如果你想把 `phi`、SSA 和 LLVM 的 `Def-Use` 底层结构连起来看，读 [[LLVM Phi 节点、SSA 与 Def-Use、UseList 数据结构详解]]。
- 如果你想把 LLVM 放回更大的编译器系统中理解，看 [[传统 AI 编译器范式：总框架与分层结构]]。
- 如果你想从工程视角看分层和范式，看 [[AI 编译器技术文档：架构、分层、范式与工业化设计]]。

---

## 一个面向实战的阅读方式

如果你不是纯看概念，而是想边敲边学，可以这样用这篇文档：

1. 先直接照着第 3 层和第 4 层把命令跑一遍。
2. 遇到某条命令不理解，再回头看第 2 层工具地图。
3. 遇到 IR 看不懂，再去看第 6 层的 `Module / SSA / Pass` 概念。
4. 等你真的开始写 IR 或做 pass，再把第 5 层和第 6 层反复多看几轮。

这样读的好处是：你不会一上来就陷进理论细节，而是先建立“会用”的抓手。

---

## 官方资料

下面这些是最值得反复查的官方资料：

- [LLVM Language Reference Manual](https://llvm.org/docs/LangRef.html)
- [opt Command Guide](https://llvm.org/docs/CommandGuide/opt.html)
- [llvm-as Command Guide](https://llvm.org/docs/CommandGuide/llvm-as.html)
- [llvm-dis Command Guide](https://llvm.org/docs/CommandGuide/llvm-dis.html)
- [llc Command Guide](https://llvm.org/docs/CommandGuide/llc.html)
- [lli Command Guide](https://llvm.org/docs/CommandGuide/lli.html)
- [Using the New Pass Manager](https://llvm.org/docs/NewPassManager.html)
- [Clang Toolchain Overview](https://clang.llvm.org/docs/Toolchain.html)

---

## 最后一句话总结

如果把本文再压缩成一句话，那就是：

> 学 LLVM，先别急着写 pass。先把 `clang -> LLVM IR -> opt -> llc` 这条主链路看明白、跑通、读懂，你对 LLVM 的理解就已经迈过最关键的一道门槛了。
