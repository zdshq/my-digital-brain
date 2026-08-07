# LLVM 使用手册

> 这份手册面向“用 C++ 调用 LLVM API”的场景编写，重点放在 LLVM IR、核心类关系、代码生成、优化流程、JIT、调试与常见坑上。  
> 当前机器上 `llvm-config --version` 为 `14.0.0`，因此文中的示例尽量采用 LLVM 14 兼容写法；同时会补充 LLVM 15+ 常见差异说明。

## 如何使用这份手册

这份文档信息量比较大，建议不要从头到尾机械通读，而是按目标阅读：

- **第一次系统学习 LLVM**
  - 先看：
    1. [LLVM 简介](#llvm-简介)
    2. [LLVM 架构概览](#llvm-架构概览)
    3. [LLVM IR 核心概念](#llvm-ir-核心概念)
    4. [主要类及其关系](#主要类及其关系)
    5. [实际使用示例](#实际使用示例)
- **正在写一个前端 / DSL / 小型编译器**
  - 重点看：
    - `LLVMContext`
    - `Module`
    - `DataLayout`
    - `Type`
    - `Constant`
    - `IRBuilder`
- **IR 生成已经能跑，但老是报错**
  - 重点看：
    - [验证与打印 IR](#验证与打印-ir)
    - [错误处理与诊断](#4-错误处理与诊断)
    - [常见排错清单](#4-常见排错清单)
    - [几个特别高频的坑](#5-几个特别高频的坑)

如果你现在最困惑的是 `LLVMContext`，可以直接跳到 [LLVMContext 的内部组织](#llvmcontext-的内部组织)。

## 目录

1. [LLVM 简介](#llvm-简介)
2. [LLVM 架构概览](#llvm-架构概览)
3. [LLVM IR 核心概念](#llvm-ir-核心概念)
4. [主要类及其关系](#主要类及其关系)
5. [代码生成与优化](#代码生成与优化)
6. [实用工具与API](#实用工具与api)
7. [实际使用示例](#实际使用示例)
8. [常见工作流与调试](#常见工作流与调试)
9. [最佳实践](#最佳实践)
10. [参考资源](#参考资源)

---

## LLVM 简介

LLVM（Low Level Virtual Machine）是一个开源的编译器基础设施项目。更准确地说，它并不是单一的“编译器”，而是一整套围绕中间表示、分析框架、优化框架、代码生成、工具链和运行时能力构建起来的基础设施。

很多人第一次接触 LLVM 时，会把它和 Clang 混为一谈。一个更清晰的理解方式是：

- **Clang**：C/C++/Objective-C 等语言的前端
- **LLVM IR**：前端和后端之间的中间表示
- **LLVM Passes**：对 IR 做分析和优化
- **LLVM CodeGen**：把 IR 降低为目标架构相关代码
- **LLD / ORC JIT / MC**：链接、即时编译、汇编与对象文件处理等外围能力

### 主要特性

- **语言无关性**：LLVM IR 适合作为多种前端语言的统一中间表示
- **目标无关性**：同一份 IR 可以面向不同架构生成机器码
- **模块化设计**：可以只使用 Core、IR、Pass、JIT 等某一部分库
- **强大的优化框架**：内建大量分析与变换 Pass
- **JIT 支持**：支持运行时代码生成、符号查找、动态执行
- **生态成熟**：文档、教程、测试代码、生产级项目都很丰富

### 典型使用场景

- 自研编译器或解释器的后端
- DSL 或脚本语言的代码生成
- 静态分析工具或 IR 变换工具
- 做编译原理实验、优化实验、SSA 实验
- 需要在运行期生成本地代码的 JIT 场景

### 学 LLVM 时最重要的心智模型

如果只记一个核心观念，可以记住这一句：

**LLVM 的绝大多数 API，最终都围绕“构造、遍历、验证、变换一棵 IR 对象图”展开。**

也就是说，你写 LLVM 时通常在做以下几件事：

1. 创建 `LLVMContext`
2. 创建 `Module`
3. 往 `Module` 中放入 `Function`
4. 给 `Function` 添加 `BasicBlock`
5. 往 `BasicBlock` 中插入 `Instruction`
6. 验证 IR 是否合法
7. 运行优化 Pass
8. 输出 `.ll` / `.bc` / `.o`，或者直接 JIT 执行

---

## LLVM 架构概览

LLVM 常被概括为三层流水线：

```text
前端(Frontend)   ->   优化器(Optimizer)   ->   后端(Backend)
    |                      |                       |
  语法/语义分析          LLVM IR                目标相关代码生成
  AST / 符号表           Passes                 汇编 / 对象文件 / 机器码
```

如果把它展开成更完整的编译路径，通常会是下面这样：

```text
源代码
  -> 词法分析 / 语法分析
  -> AST / 语义检查
  -> 生成 LLVM IR
  -> 验证 IR
  -> 运行优化 Pass
  -> 指令选择 / 寄存器分配 / 调度
  -> 汇编 / 对象文件 / 可执行文件
```

### 核心组件

1. **LLVM Core**
   负责 IR 的核心数据结构，例如 `Module`、`Function`、`BasicBlock`、`Instruction`。
2. **LLVM Analysis**
   提供 CFG、别名分析、循环分析、支配树、目标信息等分析能力。
3. **LLVM Transforms**
   提供各种变换 Pass，例如常量折叠、指令合并、死代码删除、内联等。
4. **LLVM CodeGen**
   将中层 IR 降低到机器相关表示，最后生成汇编或对象文件。
5. **LLVM MC**
   处理汇编、反汇编、目标文件格式等更底层的机器码组件。
6. **ExecutionEngine / ORC JIT**
   负责 JIT 场景下的模块装载、编译、符号查找和执行。

### LLVM、Clang、LLD、MLIR 的关系

- **LLVM**：后端基础设施和 IR/优化生态
- **Clang**：C/C++ 前端，负责把源码转成 LLVM IR
- **LLD**：链接器
- **MLIR**：更上层、可多级抽象的 IR 框架，常用于在降到 LLVM IR 之前表达领域特定结构

对于大多数“自己写一个小编译器/解释器后端”的项目来说，常见路径仍然是：

**AST -> LLVM IR -> Pass -> 目标码/JIT**

### 一个实践上非常有用的分层理解

初学者最容易混乱的是“我现在到底是在操作什么层次的数据”。可以用下面这张表快速判断：

| 你在做什么 | 你接触的典型对象 | 所处层次 |
| --- | --- | --- |
| 解析源码、构建语法树 | `Token`、`ASTNode`、符号表 | 前端 |
| 构造控制流、值、调用关系 | `Module`、`Function`、`IRBuilder` | IR 层 |
| 优化 IR | `PassBuilder`、`FunctionPassManager` | 优化层 |
| 输出对象文件 | `TargetMachine` | 后端 |
| 直接运行生成的函数 | `LLJIT` / `ExecutionEngine` | 运行期 |

---

## LLVM IR 核心概念

LLVM IR 是 LLVM 的核心表示形式。它既不像 AST 那样保留源语言的大量语法细节，也不像最终机器码那样已经绑定到某一种架构。它的设计目标是在“足够接近硬件”与“仍然方便优化”之间取得平衡。

### IR 的三种表示形式

1. **内存形式**
   用 C++ 对象表示，例如 `Module`、`Function`、`Instruction`，适合程序内构造和分析。
2. **文本形式**
   即 `.ll` 文件，人类可读，适合调试和学习。
3. **位码形式**
   即 `.bc` 文件，二进制格式，便于存储和工具链传输。

### IR 的层次结构

```text
Module
├── GlobalVariable
├── Function
│   ├── Argument
│   └── BasicBlock
│       └── Instruction
│           ├── BinaryOperator
│           ├── CallInst
│           ├── LoadInst
│           ├── StoreInst
│           ├── PHINode
│           └── ...
└── GlobalAlias
```

### SSA 是什么，为什么重要

LLVM IR 的一个核心特点是 **SSA（Static Single Assignment，静态单赋值）**。

它的核心含义是：

- 每个 SSA 值只被定义一次
- 后续使用这个值时，直接引用这一次定义
- 如果一个变量在多条控制流路径上有多个可能来源，需要用 `phi` 指令在汇合点选择

例如下面这个 `max` 函数中的 `%result` 就是由 `phi` 合并得到的：

```llvm
define i32 @max(i32 %a, i32 %b) {
entry:
  %cond = icmp sgt i32 %a, %b
  br i1 %cond, label %then, label %else

then:
  br label %merge

else:
  br label %merge

merge:
  %result = phi i32 [ %a, %then ], [ %b, %else ]
  ret i32 %result
}
```

### `dominance frontier` 到底在找什么

学 `mem2reg` 时，你很容易看到一句比较口语化的话：

> “问：我的定义影响力在哪里开始需要汇合？”

这里的“影响力”不是一个非常正式的编译器术语，它只是一个帮助理解的比喻。  
更准确地说，应该把它理解成：

- 某次定义，例如 `x = 1`
- 会沿着控制流继续向后传播
- 后面的某些 `use` 可能读到它
- 但一旦走到某个控制流汇合点，这个定义可能不再是唯一来源，而要和别的定义合并

`dominance frontier` 找的，就是这种“从这里开始，这个定义不再能单独说了算”的位置。

所以它和 `def-use` 有关系，但不是同一个问题：

- `def-use` 更关心：这个定义最终会被哪些 `use` 读到
- `dominance frontier` 更关心：这个定义从哪里开始不再是唯一可能到达的定义

你可以先用下面这句最短的话记住：

**`def-use` 看“用了谁”，`dominance frontier` 看“从哪里开始要合并”。**

### 一个很容易混淆的反例

下面这段伪代码里，`x` 在两个分支里各被定义一次。为了和后面的 CFG / IR 名字对应，这里把两个关键位置记成 `L2` 和 `L3`：

```c
void test(int cond) {
  int x;
  if (cond) {
    x = 1;
  } else {
    x = 2;
  }

L2:
L3:
  print_i32(x);
}
```

把它画成 CFG，可以直观看到：

```text
      entry
      /   \
   then   else
      \   /
       L2
       |
       L3(use)
```

这里有一个非常关键的点：

- 真正的 `use` 在 `L3`
- 但 `then` 和 `else` 的定义是在 `L2` 这个汇合点开始需要合并

也就是说：

- `L3` 是“读值的地方”
- `L2` 是“必须先决定这个值到底来自哪条路径”的地方

这正好说明：

**`dominance frontier` 找到的不是 `use` 点本身，而是定义需要汇合的控制流位置。**

### 用这个例子看 `mem2reg`

前端初始生成的 IR 往往是“内存风格”的，也就是先 `alloca`，再 `store/load`：

```llvm
declare void @print_i32(i32)

define void @test(i1 %cond) {
entry:
  %x = alloca i32, align 4
  br i1 %cond, label %then, label %else

then:
  store i32 1, ptr %x, align 4
  br label %L2

else:
  store i32 2, ptr %x, align 4
  br label %L2

L2:
  br label %L3

L3:
  %0 = load i32, ptr %x, align 4
  call void @print_i32(i32 %0)
  ret void
}
```

`mem2reg` 做完后，会把这个局部变量提升成 SSA 值：

```llvm
declare void @print_i32(i32)

define void @test(i1 %cond) {
entry:
  br i1 %cond, label %then, label %else

then:
  br label %L2

else:
  br label %L2

L2:
  %x.0 = phi i32 [ 1, %then ], [ 2, %else ]
  br label %L3

L3:
  call void @print_i32(i32 %x.0)
  ret void
}
```

注意这里最值得观察的一点：

- `phi` 放在 `L2`
- 不是放在真正发生 `use` 的 `L3`

原因不是“`L2` 里有 `use`”，而是：

- `L2` 是两个定义的汇合点
- 从 `L2` 开始，`x` 的值不再是单一路径唯一决定的
- 所以必须先在 `L2` 用 `phi` 合并
- 后面的 `L3` 才能直接使用已经合并好的 SSA 值

这就是为什么说：`dominance frontier` 是 `mem2reg` 放置 `phi` 的关键输入。

换句话说，`mem2reg` 不是看“哪个块里有 `load/use` 就把 `phi` 放在哪”，而是看“哪些定义块的 `dominance frontier` 上需要先把多个可能来源合并起来”。

### 什么样的局部变量不能被 `mem2reg` 提升

这里的“不能优化”如果说得更准确一点，指的是：

**这个局部变量对应的 `alloca` 不能直接被提升成 SSA 值。**

也就是说，它不再是一个“固定大小、单值类型、只通过直接 `load/store` 访问、且地址不逃逸”的普通局部标量变量。

从判定条件的角度看，只要命中下面任意一种情况，这个 `alloca` 就会被视为 **不可提升（non-promotable）**：

- 不是静态 `alloca`
- 分配的不是单值类型
- 有 `load/store` 之外的 user
- 出现 `volatile load/store`
- 读写的不是这个 `alloca` 本身，而是经过别名、指针变量或地址运算后再访问
- use 出现在不可达基本块

这里还有一个很重要的边界要记住：

**“不能被 `mem2reg` 直接提升”不等于“整个 LLVM 优化流程永远无法继续优化”。**

例如某些聚合类型后面可能先被别的 Pass 拆开，再继续简化；这里只是在说，单独从这种 `alloca -> SSA` 提升规则来看，它当前不满足条件。

#### 用实际 C++ 例子看几类常见的“不能提升”

下面这些例子，都是从“这个局部变量能不能按 `mem2reg` / promotable alloca 的思路直接提升”这个角度来看的。

##### 1. 聚合类型：不像一个单独的标量值

```cpp
struct Pair {
    int x;
    int y;
};

int sumPair() {
    Pair p{1, 2};
    return p.x + p.y;
}
```

这里的 `p` 通常不是一个单值类型，而是一个聚合类型。  
在 IR 里，它往往会表现成：

- `%p = alloca %struct.Pair`
- 后面再配合 `getelementptr` 访问 `p.x`、`p.y`

这说明它已经不是“一个 `i32` 那样的普通标量槽位”，而更像“一块需要拆字段访问的内存区域”。  
因此它通常不会被这类简单的 `mem2reg` 判定直接提升。

##### 2. 地址逃逸：把变量地址传给别的函数

```cpp
void update(int* p);

int f() {
    int x = 1;
    update(&x);
    return x;
}
```

这里的关键不是 `x` 有没有 `load/store`，而是 `&x` 被传出去了。  
从 IR 视角看，`x` 对应的 `alloca` 会被 `call` 直接使用，例如：

- `%x = alloca i32`
- `call void @update(ptr %x)`

这时 `alloca` 的 user 已经不只是普通的 `load/store`，而是地址发生了逃逸。  
一旦地址逃逸，优化器就不能再把它简单当成“只存在于寄存器里的 SSA 局部值”。

##### 3. 间接访问：先把地址存进另一个指针变量

```cpp
int f() {
    int x = 3;
    int* p = &x;
    return *p;
}
```

这个例子特别适合理解“为什么代码里要检查 `store->getPointerOperand() == &alloca`”。  
表面上看，`x` 最后确实只是被读了一次；但从 IR 看，中间通常会多出一步：

- `%x = alloca i32`
- `%p = alloca ptr`
- `store ptr %x, ptr %p`

注意这里 `%x` 作为“被存进去的值”出现了，但真正被写入的目标是 `%p`，不是 `%x` 自己。  
这说明 `x` 的地址已经被保存到别的地方，后续访问不再是“直接对 `%x` 这块槽位做 `load/store`”，而是变成了间接访问。

##### 4. `volatile` 变量：必须保留内存语义

```cpp
int f() {
    volatile int x = 0;
    x = 5;
    return x;
}
```

这里 `x` 的读写通常会变成 `volatile load/store`。  
而 `volatile` 的含义正是：“这些内存访问本身有语义，不能因为看起来值能算出来就随便删掉或寄存器化。”

所以只要 `load/store` 带 `volatile`，这种 `alloca` 就不会被直接提升成纯 SSA 值。

##### 5. 动态大小对象：不是静态 `alloca`

```cpp
int f(int n) {
    int a[n];  // Clang/GNU 扩展，不是标准 C++
    a[0] = 1;
    return a[0];
}
```

这个例子在标准 C++ 里不常见，但很适合说明 `isStaticAlloca()` 这条限制。  
它在 IR 里常见的形态是：

- `%a = alloca i32, i64 %n`

也就是分配大小要到运行时才知道。  
这种对象已经不是“入口块里一个固定大小的普通局部标量槽”，因此不会被这类简单提升规则接受。

##### 6. 把自己的地址写回自己：极少见，但判定里会专门挡掉

```cpp
void* selfAddr() {
    void* p = &p;
    return p;
}
```

这个例子比较刻意，但它很适合解释为什么有些实现会显式检查：

- `store->getValueOperand() == &alloca`

对应的 IR 往往接近：

- `%p = alloca ptr`
- `store ptr %p, ptr %p`

这显然已经不是“普通局部变量保存一个普通值”的模式了，所以会被直接判定为不可提升。

##### 7. 不可达块里的 use：更像实现上的保守保护

有些实现还会额外检查：  
如果某个 `load/store` 所在基本块不在当前分析得到的 `reachableBlocks` 里，也直接拒绝提升。

这一条在普通 C++ 源码层面不太容易稳定构造，它更多是实现细节上的“保守保险”：

- 哪怕 use 形式上只是普通 `load/store`
- 只要它出现在不可达块
- 当前这份实现也宁愿先放弃提升

所以你读到这类判定代码时，可以把它总结成一句话：

**只有当一个 `alloca` 看起来真的就像“普通局部标量变量”时，`mem2reg` 才会放心把它改写成 SSA。**

### 理解 SSA 的一个常见误区

很多人在前端里有“变量可重复赋值”的概念，于是会下意识地想在 LLVM IR 里直接“修改变量”。实际上：

- **SSA 值本身不可重复定义**
- “变量”的可变语义通常通过内存表示
- 常见做法是：
  - `alloca` 分配栈槽
  - `store` 写入
  - `load` 读取
  - 再由优化 Pass（如 mem2reg）把合适的内存变量提升为 SSA 寄存器值

因此，很多语言前端在最开始都会生成“偏朴素”的 `alloca + load/store` IR，然后依赖优化把它变漂亮。

### 值、指令、名字三者的关系

在 LLVM IR 中：

- 不是每条指令都会产出值
- 会产出值的指令通常有一个 SSA 名
- `store`、`br`、`ret` 这类指令通常不产生可继续使用的 SSA 值

例如：

```llvm
%sum = add i32 %a, %b
store i32 %sum, i32* %p
ret i32 %sum
```

这里：

- `%sum` 是 `add` 的结果值
- `store` 没有结果值
- `ret` 也没有结果值

### 基本块与终结指令

`BasicBlock` 是一串顺序执行的指令序列，必须满足：

- 中间不能出现“跳转到别的地方之后还继续执行”的情况
- **每个基本块都必须以终结指令（terminator）结尾**

常见 terminator 有：

- `ret`
- `br`
- `switch`
- `indirectbr`
- `invoke`
- `unreachable`

这是 LLVM 新手最常见的错误之一：**忘记在基本块末尾插入 terminator**。  
如果发生这种情况，`verifyFunction` 往往会直接报错。

### 类型系统

LLVM IR 是强类型的。常见类型包括：

- 整数类型：`i1`、`i8`、`i32`、`i64`
- 浮点类型：`float`、`double`
- 指针类型：`i32*` 或 `ptr`
- 数组类型：`[10 x i32]`
- 结构体类型：`{ i32, double }`
- 函数类型：`i32 (i32, i32)`
- 向量类型：`<4 x i32>`

类型不匹配是生成 IR 时最常见的问题之一，例如：

- 返回值类型不一致
- `call` 的参数类型和函数声明不一致
- `load/store` 的元素类型与指针指向类型不一致
- `icmp` / `fcmp` 误用

### LLVM 15+ 的不透明指针（Opaque Pointers）

这是版本差异里最值得注意的一点。

- 在 **LLVM 14 以及更早**，你更常看到 `i32*`、`double*` 这样的“带元素类型的指针”
- 在 **LLVM 15+**，默认更常见的是统一的 `ptr`

也就是说，下面两种写法可能分别出现在不同版本里：

```llvm
; LLVM 14 常见
load i32, i32* %p

; LLVM 15+ 常见
load i32, ptr %p
```

这也是为什么很多较新的 API 更强调在 `CreateLoad`、`CreateGEP` 等调用中显式传入元素类型。

### 内存模型的直觉理解

LLVM IR 里可以粗略把值分成两大类：

- **寄存器值 / SSA 值**：比如 `add`、`icmp` 的结果
- **内存中的值**：通过 `alloca`、`load`、`store` 间接访问

一个很实用的经验是：

- 如果值只在表达式链中流动，优先直接用 SSA 值
- 如果语义上它是“可赋值变量”、局部地址、数组、结构体字段，通常需要内存对象

### 链接属性与可见性

在稍大的工程里，你很快会碰到 `Function` / `GlobalVariable` 的链接属性：

- `ExternalLinkage`
- `InternalLinkage`
- `PrivateLinkage`
- `LinkOnceODRLinkage`

简单理解：

- **External**：模块外可见
- **Internal / Private**：模块内使用
- **ODR 类链接属性**：模板、内联函数等场景更常见

小项目里最常用的仍然是：

- 对导出的函数使用 `ExternalLinkage`
- 对模块内部辅助函数或全局变量使用 `InternalLinkage`

### 一个最小 IR 例子

```llvm
define i32 @add(i32 %a, i32 %b) {
entry:
  %sum = add i32 %a, %b
  ret i32 %sum
}
```

这个例子已经包含了最核心的几个元素：

- 一个 `Module` 中的函数
- 一个函数的参数 `%a`、`%b`
- 一个入口基本块 `entry`
- 一条产生 SSA 值的指令 `%sum = add`
- 一个终结指令 `ret`

---

## 主要类及其关系

这一部分是“会写 API”最关键的基础。建议把它当作一张对象关系图来理解，而不是一堆零散类名。

### 快速关系表

| 类 | 作用 | 持有/包含什么 | 你最常做什么 |
| --- | --- | --- | --- |
| `LLVMContext` | 全局上下文 | 类型、常量、唯一化状态 | 创建上下文，贯穿全程 |
| `Module` | 一个编译单元 | 函数、全局变量、元数据 | 创建模块，查函数，输出模块 |
| `Function` | 函数定义或声明 | 参数、基本块 | 创建函数，遍历基本块 |
| `BasicBlock` | 控制流基本块 | 指令列表 | 设置插入点，构造控制流 |
| `Instruction` | 单条 IR 指令 | 操作数 | 读写操作数，检查 opcode |
| `Value` | 所有“值”的共同基类 | 类型、名字、使用者 | 作为统一接口处理各种值 |
| `Type` | 类型系统节点 | 各种具体类型 | 构造函数类型、整数类型等 |
| `Constant` | 常量值 | 常量操作数 | 创建字面量、常量聚合体 |
| `IRBuilder` | 构造指令的辅助器 | 当前插入点 | 快速生成 IR |

### 从头文件看内部结构

这一节专门补“类内部到底长什么样”。

先说明一个非常重要的边界：

- 下面的内容基于 **LLVM 14 公有头文件**
- 重点是帮助理解设计思路，而不是鼓励你依赖私有布局写代码
- 某些成员名、位域、缓存字段在不同 LLVM 版本里可能会变化

也就是说，这一节适合用来建立结构感，但不适合拿来做 ABI 假设。

### LLVM 容器层的共同特点

LLVM IR 的很多核心对象并不是用 `std::vector<T*>` 这种最直观的方式组织的，而是大量使用：

- `ilist<T>`
- `SymbolTableList<T>`
- `ilist_node<T>`
- `ilist_node_with_parent<T, Parent>`

这样做的原因主要有三点：

1. **节点对象自己就带链表节点信息**
   例如 `Function`、`BasicBlock`、`Instruction` 自身就是 intrusive list 的节点。
2. **对象地址稳定**
   很多 IR 对象会被其他地方频繁引用，intrusive list 更容易保持节点稳定，不像 `std::vector` 扩容会搬迁元素。
3. **便于在容器间 splice / move**
   例如把一个 `Instruction` 从一个块移动到另一个块、把一个 `BasicBlock` 挪到函数中别的位置，都比较自然。

`SymbolTableList<T>` 则是在 intrusive list 的基础上，再额外处理“名字到对象”的符号表同步。

### `Module` 的内部组织

从 `llvm/IR/Module.h` 看，`Module` 的核心成员可以概括成下面这样：

```cpp
class Module {
  LLVMContext &Context;

  SymbolTableList<GlobalVariable> GlobalList;
  SymbolTableList<Function> FunctionList;
  SymbolTableList<GlobalAlias> AliasList;
  SymbolTableList<GlobalIFunc> IFuncList;
  ilist<NamedMDNode> NamedMDList;

  std::unique_ptr<ValueSymbolTable> ValSymTab;
  StringMap<Comdat> ComdatSymTab;

  std::string GlobalScopeAsm;
  std::string ModuleID;
  std::string SourceFileName;
  std::string TargetTriple;
  DataLayout DL;

  // 还有 materializer、intrinsic 名字唯一化等辅助状态
};
```

可以把它理解成“几个并列的大区块”：

- **上下文区**
  - `Context`
- **IR 主体区**
  - 全局变量链表
  - 函数链表
  - alias / ifunc 链表
  - named metadata 链表
- **符号与链接区**
  - `ValSymTab`
  - `ComdatSymTab`
- **模块属性区**
  - `ModuleID`
  - `SourceFileName`
  - `TargetTriple`
  - `DataLayout`
- **延迟物化/内部缓存区**
  - `Materializer`
  - intrinsic 唯一名缓存等

这也解释了为什么 `Module` 是最顶层容器：它不是只装函数，而是把“编译单元级别”的所有实体都集中管理起来了。

### `LLVMContext` 的内部组织

这一节建议认真看，因为它是很多 LLVM API 行为的总开关。  
如果你对 `LLVMContext` 的理解只停留在“创建 `Module` 时要传进去的那个对象”，后面看到类型唯一化、常量池、metadata、诊断、线程安全时就会越来越乱。

先记一句话：

**`LLVMContext` 是对外暴露的上下文门面，`LLVMContextImpl` 才是真正存放共享状态的大仓库。**

在 LLVM 14 的公有头文件里，`LLVMContext` 几乎只露出一个 pImpl：

```cpp
class LLVMContext {
public:
  LLVMContextImpl *const pImpl;
  ...
};
```

这说明两件事：

- 对普通用户代码来说，`LLVMContext` 是稳定 API
- 对 LLVM 内部实现来说，大量复杂状态都被收进 `LLVMContextImpl`

### 为什么 LLVM 需要 `LLVMContext`

很多新手会自然地问：

> 既然已经有 `Module` 了，为什么还要多一个 `LLVMContext`？

原因是：`Module` 更像“这一次编译单元的 IR 容器”，而 `LLVMContext` 管的是“这个容器运行所依赖的共享基础设施”。

它至少负责下面几类事情：

1. **类型唯一化**
   - 例如同一个上下文里的 `i32`、`i64`、`void`、函数类型、结构体类型，不希望每次都新建一份对象
2. **常量唯一化**
   - 例如 `ConstantInt`、`ConstantFP`、`ConstantArray`、`ConstantExpr`
3. **metadata 相关状态**
   - metadata kind ID
   - `MDString`
   - 各种可唯一化/不可唯一化的 `MDNode`
4. **诊断与 remark**
   - `DiagnosticHandler`
   - optimization remark streamer
5. **一些“名字到整数 ID”的注册中心**
   - operand bundle tag
   - synchronization scope
6. **生命周期与清理辅助**
   - 跟踪当前上下文里创建过的 `Module`
   - 在 teardown 时统一清理相关对象

所以更准确地说：

- `Module`
  - 管“这份 IR 里有什么”
- `LLVMContext`
  - 管“这些 IR 对象共享的底层状态怎么建、怎么复用、怎么清理”

### `LLVMContext` 和 `LLVMContextImpl` 的分工

可以把它们的关系记成下面这张图：

```text
你的代码
  |
  |  调 LLVM API
  v
LLVMContext
  |
  |  pImpl
  v
LLVMContextImpl
  |- 类型唯一化表
  |- 常量唯一化表
  |- metadata 缓存与桥接
  |- 诊断处理器 / remark streamer
  |- bundle tag / sync scope ID
  |- Value 名字与句柄
  |- 模块注册与析构清理
```

换句话说：

- **`LLVMContext`**
  - 像接待窗口
  - 对外提供稳定接口
- **`LLVMContextImpl`**
  - 像后台机房
  - 真正保存状态，决定对象是否复用、何时清理、如何桥接

### 从 LLVM 14 源码看，`LLVMContextImpl` 里到底装了什么

下面这份分类是基于 LLVM 14 的这些源码文件整理的：  

- `llvm/IR/LLVMContext.h`
- `llvm/lib/IR/LLVMContext.cpp`
- `llvm/lib/IR/LLVMContextImpl.h`
- `llvm/lib/IR/LLVMContextImpl.cpp`

不用死背字段名，但强烈建议把“这些字段为什么会出现在这里”理解透。

如果你更习惯先看“类骨架”再看解释，可以先看这个按功能压缩后的版本：

```cpp
class LLVMContextImpl {
public:
  // 模块登记与上下文级生命周期管理
  SmallPtrSet<Module *, 4> OwnedModules;

  // 诊断、remark、让出执行权等运行时控制
  std::unique_ptr<remarks::RemarkStreamer> MainRemarkStreamer;
  std::unique_ptr<DiagnosticHandler> DiagHandler;
  bool RespectDiagnosticFilters = false;
  bool DiagnosticsHotnessRequested = false;
  Optional<uint64_t> DiagnosticsHotnessThreshold = 0;
  std::unique_ptr<LLVMRemarkStreamer> LLVMRS;
  LLVMContext::YieldCallbackTy YieldCallback = nullptr;
  void *YieldOpaqueHandle = nullptr;

  // Attribute 唯一化
  FoldingSet<AttributeImpl> AttrsSet;
  FoldingSet<AttributeListImpl> AttrsLists;
  FoldingSet<AttributeSetNode> AttrsSetNodes;

  // 标量常量池
  using IntMapTy =
      DenseMap<APInt, std::unique_ptr<ConstantInt>, DenseMapAPIntKeyInfo>;
  IntMapTy IntConstants;

  using FPMapTy =
      DenseMap<APFloat, std::unique_ptr<ConstantFP>, DenseMapAPFloatKeyInfo>;
  FPMapTy FPConstants;

  // metadata 缓存与 Value/Metadata 桥接
  StringMap<MDString, BumpPtrAllocator> MDStringCache;
  DenseMap<Value *, ValueAsMetadata *> ValuesAsMetadata;
  DenseMap<Metadata *, MetadataAsValue *> MetadataAsValues;
  Optional<DenseMap<const MDString *, DICompositeType *>> DITypeMap;
  std::vector<MDNode *> DistinctMDNodes;

  // 聚合常量与特殊常量
  DenseMap<Type *, std::unique_ptr<ConstantAggregateZero>> CAZConstants;
  ConstantUniqueMap<ConstantArray> ArrayConstants;
  ConstantUniqueMap<ConstantStruct> StructConstants;
  ConstantUniqueMap<ConstantVector> VectorConstants;
  DenseMap<PointerType *, std::unique_ptr<ConstantPointerNull>> CPNConstants;
  DenseMap<Type *, std::unique_ptr<UndefValue>> UVConstants;
  DenseMap<Type *, std::unique_ptr<PoisonValue>> PVConstants;
  StringMap<std::unique_ptr<ConstantDataSequential>> CDSConstants;
  DenseMap<std::pair<const Function *, const BasicBlock *>, BlockAddress *>
      BlockAddresses;
  DenseMap<const GlobalValue *, DSOLocalEquivalent *> DSOLocalEquivalents;
  DenseMap<const GlobalValue *, NoCFIValue *> NoCFIValues;
  ConstantUniqueMap<ConstantExpr> ExprConstants;
  ConstantUniqueMap<InlineAsm> InlineAsms;
  ConstantInt *TheTrueVal = nullptr;
  ConstantInt *TheFalseVal = nullptr;
  std::unique_ptr<ConstantTokenNone> TheNoneToken;

  // 基础类型实例与类型唯一化表
  Type VoidTy, LabelTy, HalfTy, BFloatTy, FloatTy, DoubleTy, MetadataTy,
      TokenTy;
  Type X86_FP80Ty, FP128Ty, PPC_FP128Ty, X86_MMXTy, X86_AMXTy;
  IntegerType Int1Ty, Int8Ty, Int16Ty, Int32Ty, Int64Ty, Int128Ty;

  BumpPtrAllocator Alloc;
  UniqueStringSaver Saver{Alloc};

  DenseMap<unsigned, IntegerType *> IntegerTypes;
  DenseSet<FunctionType *, FunctionTypeKeyInfo> FunctionTypes;
  DenseSet<StructType *, AnonStructTypeKeyInfo> AnonStructTypes;
  StringMap<StructType *> NamedStructTypes;
  unsigned NamedStructTypesUniqueID = 0;
  DenseMap<std::pair<Type *, uint64_t>, ArrayType *> ArrayTypes;
  DenseMap<std::pair<Type *, ElementCount>, VectorType *> VectorTypes;
  DenseMap<Type *, PointerType *> PointerTypes;
  DenseMap<std::pair<Type *, unsigned>, PointerType *> ASPointerTypes;

  // Value 名字、ValueHandle、metadata 附着信息
  DenseMap<const Value *, ValueName *> ValueNames;
  DenseMap<Value *, ValueHandleBase *> ValueHandles;
  StringMap<unsigned> CustomMDKindNames;
  DenseMap<const Value *, MDAttachments> ValueMetadata;

  // 其他上下文级注册表与配置
  DenseMap<const GlobalObject *, StringRef> GlobalObjectSections;
  DenseMap<const GlobalValue *, StringRef> GlobalValuePartitions;
  DenseMap<std::pair<const char *, unsigned>, unsigned> DiscriminatorTable;
  StringMap<uint32_t> BundleTagCache;
  StringMap<SyncScope::ID> SSC;
  DenseMap<const Function *, std::string> GCNames;
  bool DiscardValueNames = false;
  mutable OptPassGate *OPG = nullptr;

private:
  Optional<bool> OpaquePointers;
};
```

这个骨架最适合建立三个直觉：

1. `LLVMContextImpl` 不是“小型工具类”，而是 LLVM IR 的共享状态中心。
2. 它不只管类型，还同时管常量、metadata、诊断、注册表和清理顺序。
3. 它的很多字段本质上都是“唯一化表 / 缓存 / 桥接表 / 登记表”。

| 类别 | 典型字段 | 应该怎么理解 |
| --- | --- | --- |
| 模块注册与生命周期 | `OwnedModules` | 当前上下文里登记过的 `Module` 集合，用于 teardown 时清理 |
| 诊断与 remark | `DiagHandler`、`MainRemarkStreamer`、`LLVMRS`、`YieldCallback` | 所有诊断和 remark 都是挂在上下文上的，而不是挂在某个 `Module` 上 |
| 整数/浮点常量池 | `IntConstants`、`FPConstants` | 同一个上下文里相同值的常量对象尽量复用 |
| 聚合常量池 | `CAZConstants`、`ArrayConstants`、`StructConstants`、`VectorConstants`、`ExprConstants`、`InlineAsms` | 不只是字面量整数，数组、结构体、常量表达式、内联汇编也有唯一化或缓存 |
| 类型系统缓存 | 基础类型实例、`IntegerTypes`、`FunctionTypes`、`AnonStructTypes`、`NamedStructTypes`、`ArrayTypes`、`VectorTypes`、`PointerTypes` | 类型对象并不是随手 `new` 出来的，而是由上下文统一管理和复用 |
| metadata 桥接与缓存 | `MDStringCache`、`ValuesAsMetadata`、`MetadataAsValues`、各类 `MDNode` 集合、`DistinctMDNodes` | LLVM 里 metadata 不是附属小对象，而是单独一套系统，需要上下文管理 |
| 值名与句柄 | `ValueNames`、`ValueHandles` | 名字表和句柄监听器都需要全局登记 |
| 其他上下文级状态 | `CustomMDKindNames`、`ValueMetadata`、`BundleTagCache`、`SSC`、`GCNames`、`DiscardValueNames`、`OPG`、`OpaquePointers` | 这些状态都不是“某个函数独有”，所以放在上下文这一层最合适 |

这里最值得单独展开的是下面几组。

#### 1. `OwnedModules`：为什么上下文里还要记住模块

在 LLVM 14 的实现里：

- `Module::Module(...)` 会调用 `Context.addModule(this)`
- `Module::~Module()` 会调用 `Context.removeModule(this)`
- `LLVMContextImpl::~LLVMContextImpl()` 会遍历 `OwnedModules`，把还活着的模块删掉

这说明 `LLVMContext` 不是简单的“参数传递器”，它对模块生命周期确实有感知。

但这里有一个非常容易误会的点：

> `OwnedModules` 更像“登记表 + 兜底清理机制”，而不是鼓励你把模块裸指针乱扔。

日常写法依然建议：

```cpp
llvm::LLVMContext Context;
auto M = std::make_unique<llvm::Module>("demo", Context);
```

也就是：

- 你的代码用 RAII 管主生命周期
- `LLVMContextImpl` 维护内部登记与 teardown 兜底

#### 2. 类型缓存：为什么 `Type::getInt32Ty(Context)` 老是返回“同一个味道”的对象

很多 `Type::get...Ty(Context)` 看起来像工厂函数，实际上背后依赖的是 `LLVMContextImpl` 中的类型缓存。

你可以把下面这些字段理解成“类型注册中心”：

- 基础类型实例
  - `VoidTy`
  - `LabelTy`
  - `FloatTy`
  - `DoubleTy`
  - `MetadataTy`
  - `TokenTy`
  - 等等
- 常用整数类型实例
  - `Int1Ty`
  - `Int8Ty`
  - `Int16Ty`
  - `Int32Ty`
  - `Int64Ty`
  - `Int128Ty`
- 其他类型表
  - `IntegerTypes`
  - `FunctionTypes`
  - `AnonStructTypes`
  - `NamedStructTypes`
  - `ArrayTypes`
  - `VectorTypes`
  - `PointerTypes`
  - `ASPointerTypes`

这背后的核心思想是：

**类型对象属于“上下文级共享资源”，不是“某个模块私有资源”。**

所以在同一个 `LLVMContext` 里反复拿 `i32`，得到的是同一套上下文管理下的类型对象；但跨不同 `LLVMContext`，你就进入了不同的“唯一化宇宙”，不能混着用。

这也是为什么下面这种错误在 LLVM 里很常见：

- 在 `ContextA` 里创建了类型
- 却想把它塞进属于 `ContextB` 的 `Module` / `Value`

这种跨上下文混用，语义上就是不成立的。

#### 3. 常量缓存：为什么常量不是随手 new

`LLVMContextImpl` 里关于常量的字段特别多，这一点很能体现 LLVM 的设计思路。

常见几类有：

- 标量常量
  - `IntConstants`
  - `FPConstants`
- 聚合常量
  - `CAZConstants` 对应 `ConstantAggregateZero`
  - `ArrayConstants`
  - `StructConstants`
  - `VectorConstants`
- 其他上下文级常量
  - `CPNConstants` 对应空指针常量
  - `UVConstants` 对应 `undef`
  - `PVConstants` 对应 `poison`
  - `CDSConstants` 对应 `ConstantDataSequential`
  - `ExprConstants` 对应 `ConstantExpr`
  - `InlineAsms`

这意味着：

- `ConstantInt::get(...)`
- `ConstantFP::get(...)`
- `ConstantArray::get(...)`
- `ConstantExpr::get...(...)`

这些 API 的背后通常不是“无脑分配一个新对象”，而是“先去上下文的唯一化表里看看有没有现成可复用的”。

所以从设计味道上说：

**`LLVMContextImpl` 很像 LLVM IR 世界的 intern/cache 中心。**

#### 4. metadata 相关状态为什么也在这里

这是 `LLVMContextImpl` 最容易被忽略、但实际上很重的一部分。

你会看到它里面不只有：

- `MDStringCache`
- `CustomMDKindNames`
- `ValueMetadata`

还有：

- `ValuesAsMetadata`
- `MetadataAsValues`
- 各类可唯一化的 `MDNode` 集合
- `DistinctMDNodes`

这说明 LLVM 对 metadata 的处理不是“给指令顺手挂一个小注释”这么简单，而是有一套完整的对象系统和桥接机制：

- 有些场景里，`Value` 需要被包装成 metadata
- 有些场景里，metadata 又需要被包装成 `Value`
- 有些 metadata 适合唯一化
- 有些 metadata 必须保持 distinct 身份

所以 `LLVMContextImpl` 本质上也承担了“metadata 总调度中心”的角色。

顺着这个思路，你在很多头文件里会看到：

- `Type`
- `Constant`
- `Metadata`
- `DebugInfoMetadata`

这些类经常把 `LLVMContextImpl` 声明成 `friend`。  
这不是偶然，而是因为真正的创建、唯一化、销毁和桥接逻辑，需要这个内部实现统一协调。

#### 5. 诊断、remark、过滤器为什么挂在 `LLVMContext`

从接口层看，你设置诊断处理器时会写：

```cpp
Context.setDiagnosticHandler(...);
Context.setDiagnosticHandlerCallBack(...);
```

从实现层看，这些状态最终都会落到 `LLVMContextImpl` 的：

- `DiagHandler`
- `RespectDiagnosticFilters`
- `DiagnosticsHotnessRequested`
- `DiagnosticsHotnessThreshold`
- `MainRemarkStreamer`
- `LLVMRS`

这有两个重要含义：

1. **诊断是上下文级行为**
   - 不是某个 `Function` 自己决定怎么报错
   - 也不是某个 `Module` 私下决定怎么输出 remark
2. **同一个上下文里的 IR，默认共享同一套诊断环境**
   - 所以它更适合表达“一次编译会话”的公共设置

#### 6. operand bundle tag / sync scope 本质上也是上下文级注册表

在 `LLVMContextImpl` 里你还能看到：

- `BundleTagCache`
- `SSC`

这两个名字看起来零散，实际上很典型。

它们表达的是：

- 某些字符串名字要被注册成稳定的整数 ID
- 这些 ID 需要在一个上下文内部保持一致

比如：

- operand bundle tag
- synchronization scope
- metadata kind

都属于“名字 -> ID”的上下文级映射。

这也是为什么 `LLVMContext` 构造函数里会预注册一些固定项：

- 固定 metadata kind
- 内建 operand bundle tag，例如 `deopt`、`funclet`
- 内建 sync scope，例如 `singlethread` 和 system scope

### `LLVMContextImpl` 的构造和析构到底做了什么

这部分很关键，因为它会直接影响你对生命周期的理解。

#### 构造阶段

`LLVMContext` 自己的构造函数做的事并不多，但每一步都很有代表性：

1. `new LLVMContextImpl(*this)`
2. 注册固定 metadata kind
3. 预注册内建 operand bundle tag
4. 预注册内建 synchronization scope

而 `LLVMContextImpl` 的构造函数会进一步：

- 创建默认诊断处理器
- 直接构造基础 `Type` 实例
- 直接构造常用整数类型实例

你可以把它理解成：

**`LLVMContext` 一创建出来，就先把 IR 世界最基础的“公共基础设施”搭好。**

#### 析构阶段

`LLVMContextImpl::~LLVMContextImpl()` 做的事情非常多，大方向可以概括成：

1. 先删还挂在这个上下文上的 `Module`
2. 再清理 metadata 的引用关系和桥接关系
3. 再清理各种常量池
4. 再清理 attribute、`MetadataAsValue`、`ValueAsMetadata` 等剩余对象

这背后的原因很现实：

- IR 对象之间交叉引用非常多
- metadata 和 `Value` 之间还有桥接
- 常量对象也可能彼此引用

所以销毁顺序必须被小心编排，不然很容易产生悬空引用或无意义的 RAUW/清理开销。

这一点也解释了为什么：

- `LLVMContext` 不只是“无状态句柄”
- 它的生命周期最好覆盖整段 IR 构造与使用过程

### 使用 `LLVMContext` 时最该记住的 6 条结论

1. **`LLVMContext` 不是全局单例**
   - 你可以创建多个上下文
   - 但它们彼此隔离，不能混用类型、常量、`Value`
2. **它不是“只有类型工厂”**
   - 它还管理 metadata、诊断、remark、ID 注册表、模块登记等大量状态
3. **它本身不提供线程安全保证**
   - LLVM 头文件直接提醒了：普通 `LLVMContext` 更适合一线程一个
4. **JIT / 多线程场景要优先考虑线程安全封装**
   - ORC 常见的是 `ThreadSafeContext` / `ThreadSafeModule`
5. **不要在业务代码里依赖 `pImpl`**
   - 可以把它当作理解源码的入口
   - 但不要把私有布局当成稳定 API 使用
6. **`LLVMContextImpl` 是理解 LLVM IR“为什么会复用对象”的关键**
   - 类型为什么唯一化
   - 常量为什么唯一化
   - metadata 为什么要分 uniqued / distinct
   - 很多答案最后都在这里

### 1. 核心容器类

这一组最重要的对象关系可以先记成：

```text
LLVMContext
  └── Module
        └── Function
              └── BasicBlock
                    └── Instruction
```

如果把 `Module` 比作一棵 IR 语法树，那么：

- `LLVMContext`
  - 更像这棵树共享的运行环境
- `Module`
  - 更像树的根容器

#### LLVMContext 类

- **作用**：管理 LLVM IR 的共享上下文
- **你可以把它想成**：类型池、常量池、metadata 注册中心、诊断环境、若干内部登记表的总入口
- **关系**：几乎所有 IR 对象最终都依附于某个 `LLVMContext`

你最常见到它的地方有：

- 创建 `Module`
- 取基础类型
- 创建常量
- 处理 metadata kind
- 配置诊断 handler

典型代码：

```cpp
llvm::LLVMContext Context;
auto TheModule = std::make_unique<llvm::Module>("demo", Context);

llvm::Type *Int32Ty = llvm::Type::getInt32Ty(Context);
llvm::Constant *Zero = llvm::ConstantInt::get(Int32Ty, 0);
```

这里最应该建立的直觉不是“所有 API 都要传 `Context` 很烦”，而是：

**这些对象都必须属于同一个共享语义环境。**

实践建议：

- 单线程小项目里，一个长期存活的 `LLVMContext` 通常就够用
- 如果你在不同编译任务间想强隔离状态，可以使用多个 `LLVMContext`
- 多线程场景不要随意共享同一个普通 `LLVMContext`
- ORC JIT 里优先考虑 `ThreadSafeContext` / `ThreadSafeModule`

#### Module 类

- **作用**：表示一个编译单元
- **包含内容**：函数、全局变量、别名、元数据、目标信息
- **常用场景**：
  - 作为整个 IR 的根对象
  - 查找或插入函数声明
  - 打印、序列化、验证整个模块

常用方法：

- `getFunction(StringRef Name)`
- `getGlobalVariable(StringRef Name)`
- `getOrInsertFunction(...)`
- `print(raw_ostream &, AssemblyAnnotationWriter *)`
- `setTargetTriple(...)`
- `setDataLayout(...)`

```cpp
llvm::LLVMContext Context;
auto TheModule = std::make_unique<llvm::Module>("demo", Context);

TheModule->setSourceFileName("demo.toy");
```

这里的构造参数非常简单，但很值得先讲清楚：

- `llvm::Module("demo", Context)`
  - `"demo"`
    - 这是 `ModuleID`
    - 可以理解成这个模块的逻辑名字
    - 它不等于输出文件名，也不等于源码路径
  - `Context`
    - 这个模块归属的 `LLVMContext`
    - 模块里的类型、常量、metadata 等共享状态都通过它管理
- `setSourceFileName("demo.toy")`
  - 这是源码名/显示名
  - 更接近“这份 IR 对应哪份源文件”
  - 它和 `ModuleID` 不是一回事

一个非常重要的理解是：

**`Module` 不是“一个函数”，而是一次编译单元的容器。**  
通常一份源码文件、一个逻辑模块、或一个 JIT 单元，会对应一个 `Module`。

#### `DataLayout` 到底是干什么的

很多人第一次看到：

```cpp
TheModule->setDataLayout(TM->createDataLayout());
```

或者文本 IR 里的：

```llvm
target datalayout = "e-m:e-p270:32:32-p271:32:32-p272:64:64-i64:64-i128:128-f80:128-n8:16:32:64-S128"
```

会觉得它像一串“后端黑魔法参数”。  
更好理解的说法其实是：

**`DataLayout` 就是“这份 IR 在目标机器上，类型应该如何落到内存里”的说明书。**

它主要回答这些问题：

- 指针是 32 位还是 64 位
- 某个类型的 ABI 对齐是多少
- 某个类型实际占多少字节
- 结构体字段之间要不要插 padding
- 数组元素的步长是多少
- 某个字段在结构体里的字节偏移是多少

所以：

- `TargetTriple`
  - 更像“目标平台是谁”
- `DataLayout`
  - 更像“这个平台的数据怎么摆”

#### 为什么编译器前端也要关心它

如果你的前端只做到 AST，`DataLayout` 的存在感并不强。  
但一旦你开始做下面这些事，它马上就变得非常关键：

- 结构体/类字段访问
- 数组和指针下标
- `getelementptr` 的地址计算
- 多继承对象布局
- vptr / vtable 指针初始化
- this 指针调整

因为这些操作最后都绕不开一个问题：

**“这个字段或子对象，离对象起始地址到底有多少字节？”**

例如：

```llvm
%S = type { i8, i32 }
```

光看类型你只知道：

- 第一个字段是 `i8`
- 第二个字段是 `i32`

但你并不知道第二个字段的真实 offset 是不是 1。  
在大多数目标 ABI 下，`i32` 需要 4 字节对齐，所以真实布局通常更像：

- `i8` 在 offset 0
- padding 3 字节
- `i32` 在 offset 4

这就是 `DataLayout` 要告诉 LLVM 的事。

#### 一个特别实用的直觉

你可以把：

- `StructType`
  理解成“逻辑字段列表”
- `DataLayout`
  理解成“这些字段在目标机器上的真实排布规则”

两者缺一不可。

比如：

```llvm
%AbstractBase = type { ptr, i32 }
%ExtraBase = type { ptr, i32 }
%Worker = type { %AbstractBase, %ExtraBase, i32 }
```

从“类型结构”上你知道 `Worker` 里依次放了：

1. 一个 `AbstractBase`
2. 一个 `ExtraBase`
3. 一个 `i32`

但如果你想知道 `ExtraBase` 子对象距离 `Worker` 起始地址多少字节，就需要 `DataLayout`。  
在常见的 `x86_64` 布局下：

- `AbstractBase = { ptr, i32 }`
  - `ptr` 8 字节
  - `i32` 4 字节
  - 再加尾部 padding，整个子对象通常会对齐到 16 字节
- 所以 `ExtraBase` 在 `Worker` 里的 offset 通常就是 `16`

这也就解释了你项目里为什么会出现这种 this 调整：

```llvm
%this.adjust = getelementptr inbounds i8, ptr %this, i64 -16
```

这里的 `16` 不是拍脑袋来的，本质上就是对象布局信息的结果。

#### 它和 GEP 是什么关系

很多人会把：

```cpp
Builder.CreateStructGEP(StructTy, Ptr, 1, "field.addr");
```

误以为只是“第 1 个字段”这么简单。  
其实 LLVM 最终还得把这个“字段索引 1”翻译成“字节偏移多少”，而这一步就依赖 `DataLayout`。

所以可以把关系记成：

- 你写 GEP 时，用的是“结构化索引”
- LLVM 落到底层地址时，用的是 `DataLayout`

#### 常用 API

最常见的入口是：

```cpp
const llvm::DataLayout &DL = TheModule->getDataLayout();
```

然后你会经常问这些问题：

- `DL.getTypeAllocSize(Ty)`
  - 这个类型分配时占多少字节
- `DL.getTypeStoreSize(Ty)`
  - 这个类型存储时占多少字节
- `DL.getABITypeAlign(Ty)`
  - ABI 对齐是多少
- `DL.getStructLayout(StructTy)`
  - 取结构体布局对象，再继续查字段偏移

例如：

```cpp
const llvm::DataLayout &DL = TheModule->getDataLayout();
const llvm::StructLayout *SL = DL.getStructLayout(WorkerTy);
uint64_t ExtraBaseOffset = SL->getElementOffset(1);
```

这段代码的意思就是：

**“问目标机器：`Worker` 的第 1 个字段，也就是 `ExtraBase` 子对象，距离对象开头多少字节。”**

#### 一个很容易混淆的点

`DataLayout` 不是“优化器才关心的东西”，也不是“只有后端才会碰到的对象”。  
对于自己写前端的人来说，只要你已经开始显式构造：

- `alloca`
- `load/store`
- `GEP`
- 结构体字段访问
- 对象布局

那它就已经是你必须理解的核心对象了。

一句话总结：

**`DataLayout` = LLVM 用来回答“这个类型在目标机器内存里到底怎么排”的规则集合。**

### 2. 全局对象与函数类

#### GlobalVariable 类

- **继承关系**：`GlobalVariable -> GlobalObject -> GlobalValue -> Constant -> User -> Value`
- **作用**：表示模块级全局变量或全局常量
- **最关键的直觉**：
  - `GlobalVariable` 自己这个 `Value` 表示的是“一个全局对象的地址”
  - 它指向的内存内容可以可变，也可以不可变
  - 所以“它继承 `Constant`”并不等于“这个全局里存的内容一定不可改”

在文本 IR 里，你最常看到它长这样：

```llvm
@g = global i32 42
@msg = private constant [6 x i8] c"hello\00"
@.str.10 = private unnamed_addr constant [10 x i8] c"failures=\00"
```

这里要特别区分两层语义：

- `@g` 这个符号本身是一个固定地址的全局对象
- `42` 是它的初始化器
- 如果它不是 `constant`，运行期仍然可以对 `@g` 指向的内存执行 `store`

这里顺手把最容易一起卡住的 4 个点讲清楚：

1. 为什么字符串常量会长成 `GlobalVariable`
2. 为什么明明是字符串，却写成 `[N x i8]`
3. `c"hello\00"` 到底是什么语法
4. `unnamed_addr` 到底是什么意思

#### 为什么字符串常量会写成 `[N x i8]`

先说结论：

> LLVM IR 没有“内建 string 类型”，字符串字面量最终会被建模成“全局只读字节数组”。

所以：

```llvm
@msg = private constant [6 x i8] c"hello\00"
```

本质上表示的是：

- `@msg`
  - 一个全局对象符号
- `constant`
  - 这块全局内存只读
- `[6 x i8]`
  - 它的真实存储类型是“6 个 `i8` 的数组”
- `c"hello\00"`
  - 这是这段字节数组初始化器的文本简写

也就是说，LLVM 里字符串不是特殊的高层对象，本质就是：

**数组类型 + 常量数组值**

#### `c"hello\00"` 和数组值是什么关系

这个写法：

```llvm
c"hello\00"
```

不是“字符串类型字面量”，而是 LLVM 文本 IR 对字节数组的一种紧凑表示。

它和下面这个意思是一致的：

```text
['h', 'e', 'l', 'l', 'o', '\0']
```

区别只在于：

- 文本 IR 用 `c"..."` 显示
- 底层语义仍然是“一个 `[N x i8]` 数组常量”

#### `unnamed_addr` 是什么意思

这个关键字最容易被误解成“没有名字”，其实不是。

它真正的意思是：

> 这个全局对象的地址身份本身不重要，重要的是里面的内容。

也就是：

- 程序不依赖“这是不是一个独一无二的地址”
- 程序只依赖“这里面的字节内容是什么”

这会让 LLVM 优化器可以更自由地：

- 合并重复的字符串常量
- 复用相同内容的只读全局数据

例如两个内容完全相同的私有字符串：

```llvm
@.str1 = private unnamed_addr constant [4 x i8] c"abc\00"
@.str2 = private unnamed_addr constant [4 x i8] c"abc\00"
```

如果地址身份不重要，优化器就更容易把它们折叠成同一份底层数据。

所以：

- `unnamed_addr`
  - 更像在说“按值看，不按地址身份看”
- 它尤其常见于
  - 字符串字面量
  - 只读查表常量
  - 模块内部的重复静态数据

#### 为什么字符串常量通常也是 `GlobalVariable`

因为在 LLVM 里，模块级静态存储统一用全局对象建模。

所以：

- 可写全局整数
- 只读字符串字面量
- 只读查表数组

在 C++ API 层面，通常都还是通过 `GlobalVariable` 表达。

不要被 `Variable` 这个名字误导。它更准确的含义其实是：

> 一个模块级全局对象

其中：

- `global`
  - 表示全局可写对象
- `constant`
  - 表示全局只读对象

它们只是同一个类在 IR 语义上的不同模式。

对应的 C++ API 通常这样创建：

```cpp
llvm::Type *Int32Ty = llvm::Type::getInt32Ty(Context);

auto *GV = new llvm::GlobalVariable(
    *TheModule,
    Int32Ty,
    false,
    llvm::GlobalValue::ExternalLinkage,
    llvm::ConstantInt::get(Int32Ty, 42),
    "g"
);
```

这 6 个参数按顺序分别是：

1. `*TheModule`
   - 这个全局变量要挂到哪个 `Module`
   - 传进去后会自动插入 `Module::GlobalList`
2. `Int32Ty`
   - 全局对象里存放的元素类型
   - 这里表示“这是一个保存 `i32` 的全局对象”
   - 因而 `GV` 这个值本身可以理解为 `i32*`
3. `false`
   - 是否把它声明成只读全局
   - `false` 表示普通 `global`
   - `true` 表示 `constant`
4. `llvm::GlobalValue::ExternalLinkage`
   - 链接属性
   - 表示这个符号默认对模块外可见
5. `llvm::ConstantInt::get(Int32Ty, 42)`
   - 初始化器
   - 必须是一个 `Constant`
   - 类型要和全局对象保存的元素类型匹配
6. `"g"`
   - 全局符号名
   - 文本 IR 里通常会显示为 `@g`

如果把这行代码翻译成一句自然语言，就是：

**“在 `TheModule` 里创建一个名字叫 `g` 的 `i32` 全局变量，它可写、外部可见、初始值为 `42`。”**

这里还有三个容易漏掉、但在更复杂场景会出现的可选参数：

- `ThreadLocalMode`
  - 是否是线程局部变量
- `AddressSpace`
  - 放在哪个地址空间
- `isExternallyInitialized`
  - 在全局初始化器运行前，值是否可能已被外部环境改写

常见使用方式有三类：

1. **作为一个地址值使用**
   - 可以直接把它传给 `load` / `store`
   - 也可以继续做 `gep`
2. **作为别的全局初始化器的一部分**
   - 因为它本身是常量地址，所以可以出现在常量初始化器里
3. **作为链接层面的符号**
   - 它有 linkage、visibility、thread local、section、comdat 等属性

例如读取和写入一个全局变量：

```cpp
llvm::Value *OldV = Builder.CreateLoad(Int32Ty, GV, "oldv");
llvm::Value *NewV = Builder.CreateAdd(
    OldV,
    llvm::ConstantInt::get(Int32Ty, 1),
    "newv"
);
Builder.CreateStore(NewV, GV);
```

再比如，把一个全局对象的地址放进另一个全局的初始化器：

```cpp
auto *PtrTy = llvm::PointerType::get(Int32Ty, 0);
auto *PtrGV = new llvm::GlobalVariable(
    *TheModule,
    PtrTy,
    false,
    llvm::GlobalValue::InternalLinkage,
    GV,
    "g_ptr"
);
```

这一点非常关键：`GV` 之所以能作为另一个全局的初始化器，正是因为它在 LLVM 看来是一个 **constant pointer value**。

从 `llvm/IR/GlobalVariable.h` 看，`GlobalVariable` 自己新增的重要成员大致是：

```cpp
class GlobalVariable : public GlobalObject,
                       public ilist_node<GlobalVariable> {
  AttributeSet Attrs;
  bool isConstantGlobal : 1;
  bool isExternallyInitializedConstant : 1;
};
```

再结合它的构造和 `operator new`，可以推断出它的内部结构重点是：

- **作为 `Module::GlobalList` 里的节点**
  - 因为它继承了 `ilist_node<GlobalVariable>`
- **作为一个全局符号**
  - 从 `GlobalValue` / `GlobalObject` 继承 linkage、visibility、DLL storage、TLS、section、comdat、parent module 等状态
- **作为一个“带 1 个操作数的常量用户”**
  - 这个操作数通常就是初始化器 `Initializer`
  - 所以你会看到 `getInitializer()` / `setInitializer()`
- **作为一个可选只读内存对象**
  - `isConstantGlobal`
    - 决定它在 IR 语义上是不是只读全局
  - `isExternallyInitialized`
    - 表示它在运行期全局初始化器执行前，值可能已被外部环境改动
- **作为一个可命名对象**
  - 名字会进入模块级符号表

可以把 `GlobalVariable` 的底层抽象记成一句话：

**“模块里的一个全局符号节点，它这个值本身是地址，必要时再挂一个常量初始化器。”**

#### Function 类

- **继承关系**：`Function -> GlobalObject -> GlobalValue -> Constant -> User -> Value`
- **作用**：表示函数声明或定义
- **注意点**：
  - **有函数类型不代表有函数体**
  - **函数声明** 和 **函数定义** 在 LLVM 里都可以用 `Function` 表示

常见判断：

- `F->isDeclaration()`
  - `true`：只有声明，没有基本块
  - `false`：存在函数体

```cpp
llvm::FunctionType *FT = llvm::FunctionType::get(
    llvm::Type::getInt32Ty(Context),
    {llvm::Type::getInt32Ty(Context)},
    false
);

llvm::Function *F = llvm::Function::Create(
    FT, llvm::Function::ExternalLinkage, "testfunc", TheModule.get()
);
```

这段其实分成两步，最好分别记参数含义。

第一步是函数签名：

- `llvm::FunctionType::get(ReturnTy, ParamTys, IsVarArg)`
  - 第 1 个参数：返回类型
    - 这里是 `i32`
  - 第 2 个参数：参数类型列表
    - 这里是 `{i32}`
    - 表示函数接收一个 `i32`
  - 第 3 个参数：是否可变参数
    - `false` 表示不是 `printf` 这种变参函数

所以这行的意思是：

**“构造一个 `i32 (i32)` 类型的函数签名。”**

第二步才是创建函数对象：

- `llvm::Function::Create(Ty, Linkage, Name, Module)`
  - `Ty`
    - 就是刚才构造好的 `FunctionType`
  - `Linkage`
    - 链接属性
  - `Name`
    - 函数符号名
  - `Module`
    - 要插入哪个模块

所以这行的意思是：

**“在 `TheModule` 里创建一个叫 `testfunc` 的外部可见函数，它的签名是 `i32 (i32)`。”**

从 `llvm/IR/Function.h` 看，`Function` 最重要的内部成员大致是：

```cpp
class Function : public GlobalObject,
                 public ilist_node<Function> {
  SymbolTableList<BasicBlock> BasicBlocks;
  mutable Argument *Arguments = nullptr;
  size_t NumArgs;
  std::unique_ptr<ValueSymbolTable> SymTab;
  AttributeList AttributeSets;

  // 还有若干塞在 Value::SubclassData 里的位信息：
  // lazy arguments、calling convention、has GC、has personality 等
};
```

这说明 `Function` 的内部结构可以分成四层来理解：

- **作为模块中的节点**
  - 因为它继承了 `ilist_node<Function>`，所以它自己就是 `Module::FunctionList` 里的一个链表节点
- **作为控制流容器**
  - 它内部维护 `BasicBlocks`
- **作为签名实体**
  - 它有参数数组 `Arguments`
  - 有参数个数 `NumArgs`
  - 有 `AttributeSets`
- **作为可调用全局对象**
  - 继承链上带来 linkage、visibility、section、comdat 等全局属性能力

其中有两个点很值得注意：

1. `Arguments` 是 **lazy build** 的
   也就是参数列表不一定在一开始就完整构造出来，而是按需生成。
2. `BasicBlocks` 用的不是 `vector`
   而是 `SymbolTableList<BasicBlock>`，所以基本块既是“函数里的元素”，又能参与符号表管理。

#### Argument 类

- **继承关系**：`Argument : public Value`
- **作用**：表示函数参数
- **获取方式**：通过 `Function::arg_begin()` / 范围 for 遍历

```cpp
for (llvm::Argument &Arg : F->args()) {
    llvm::errs() << "arg: " << Arg.getName() << "\n";
}
```

参数本质上也是 SSA 值，因此：

- 它有类型
- 它可以被其他指令使用
- 它会出现在 use-def 链中

从结构上看，`Argument` 相比 `Instruction` 要轻量很多。它主要依靠从 `Value` 继承来的：

- 类型信息
- use list
- 名字
- 子类 ID

再加上它与所属 `Function` 和参数序号之间的关联。

### 3. 基本块和指令类

#### BasicBlock 类

- **继承关系**：`BasicBlock : public Value`
- **作用**：表示一个基本块
- **包含内容**：一串有序的 `Instruction`
- **关键约束**：必须以 terminator 结尾

```cpp
llvm::BasicBlock *EntryBB =
    llvm::BasicBlock::Create(Context, "entry", F);
```

这里的参数顺序是：

- `Context`
  - 这个基本块归属的 `LLVMContext`
- `"entry"`
  - 基本块名字
  - 在文本 IR 里通常显示成标签名 `entry:`
- `F`
  - 父函数
  - 传了它就会自动把这个块插进 `F` 里

`BasicBlock::Create` 其实还有一个常见但你这里没写出的第 4 个参数：

- `InsertBefore`
  - 如果传一个已有基本块，就会插到那个块前面
  - 如果不传，就默认追加到函数末尾

初学者要格外注意两件事：

1. `BasicBlock` 属于某个 `Function`
2. 不能向一个已经终结的基本块尾部继续盲目插入普通指令

从 `llvm/IR/BasicBlock.h` 看，`BasicBlock` 的骨架其实非常清楚：

```cpp
class BasicBlock final : public Value,
                         public ilist_node_with_parent<BasicBlock, Function> {
  SymbolTableList<Instruction> InstList;
  Function *Parent;
};
```

这说明 `BasicBlock` 同时扮演了三种角色：

- **它是一个 Value**
  - 因为分支指令会引用它
  - 它的类型是 `label`
- **它是函数中的 intrusive list 节点**
  - 因为函数内部按链表组织基本块
- **它是一个指令容器**
  - 用 `InstList` 保存顺序执行的指令

所以从内部结构上说，`BasicBlock` 并不复杂，核心就是：

- 一个父函数指针
- 一个指令链表
- 再加上从 `Value` 继承来的通用值能力

这也是为什么你遍历基本块时的感觉很自然：

- `for (BasicBlock &BB : *F)` 是在遍历函数里的块链表
- `for (Instruction &I : BB)` 是在遍历块里的指令链表

#### CFG 相关数据到底存在哪里

很多人刚接触 LLVM 时，会自然地把 `BasicBlock` 想成“内部直接带 predecessor / successor 数组的图节点”。  
但从数据结构上看，`BasicBlock` 本体其实没有单独维护这样两张表。

它和控制流最相关的东西，主要是下面几类：

- `InstList`
  - 保存块里的全部指令
  - 最后一条 terminator 定义这个块的出口
- `getTerminator()`
  - 让你拿到块尾的终结指令
  - 后继块信息就是从它身上读出来的
- `phis()` / `getFirstNonPHI()`
  - 让你区分块头的 `phi` 区域和普通指令区域
- 从 `Value` 继承来的 `UseList`
  - 因为 `BasicBlock` 也是 `Value`
  - 所以别的 terminator 一旦把它当作目标块引用，它就能在 use-list 里“看到谁跳向了我”

可以把它和 CFG 的关系先记成这张图：

```text
BasicBlock
├── InstList
│   ├── PHI...
│   ├── 普通指令...
│   └── Terminator
└── Value::UseList
    └── 谁把这个块当目标块在引用
```

因此：

- **successor**
  - 不是 `BasicBlock` 里直接存的数组
  - 而是“读取 terminator 的目标块操作数”得到的
- **predecessor**
  - 也不是 `BasicBlock` 里直接存的数组
  - 而是“顺着这个块的 use-list，反查哪些 terminator 在引用我”得到的

这也解释了为什么：

- `getTerminator()` 很核心
- `hasNPredecessors()` 这类接口本质上是查询，不是读一个现成字段
- 改 CFG 时，往往是在改 terminator 的 operand，而不是去改一张独立图表

#### Instruction 类层次

- **基类**：`Instruction : public User : public Value`
- **本质**：IR 中的一条操作

常见子类可以按用途分组理解：

```text
Instruction
├── 算术/逻辑
│   ├── BinaryOperator
│   ├── ICmpInst
│   └── FCmpInst
├── 内存
│   ├── AllocaInst
│   ├── LoadInst
│   ├── StoreInst
│   └── GetElementPtrInst
├── 控制流
│   ├── BranchInst
│   ├── SwitchInst
│   ├── ReturnInst
│   ├── InvokeInst
│   └── PHINode
├── 调用
│   └── CallInst
└── 类型转换
    ├── TruncInst
    ├── ZExtInst
    ├── SExtInst
    └── BitCastInst
```

#### `Instruction` 类的内部结构

从 `llvm/IR/Instruction.h` 看，`Instruction` 自己新增的字段其实并不多：

```cpp
class Instruction : public User,
                    public ilist_node_with_parent<Instruction, BasicBlock> {
  BasicBlock *Parent;
  DebugLoc DbgLoc;
  mutable unsigned Order = 0;
};
```

这说明 `Instruction` 的结构重点并不是“自己再塞一个很大的字段堆”，而是把责任拆在继承链里：

- `Value`
  - 提供类型、名字、use-list、子类 ID 等通用值能力
- `User`
  - 提供操作数数组管理能力
- `ilist_node_with_parent<Instruction, BasicBlock>`
  - 让指令能作为 intrusive list 节点挂到基本块里
- `Instruction`
  - 再补上指令特有的少量状态
    - `Parent`
    - `DbgLoc`
    - `Order`

可以把这三个字段理解成：

- `Parent`
  - 这条指令当前属于哪个 `BasicBlock`
  - 所以 `removeFromParent()`、`eraseFromParent()`、`insertBefore()`、`moveBefore()` 这类操作才有意义
- `DbgLoc`
  - 调试位置信息缓存
  - 让 IR 能和源码位置信息对应起来
- `Order`
  - 指令在父基本块中的局部顺序编号缓存
  - 主要服务于 `comesBefore(...)` 和局部 dominance 检查

#### `Instruction` 自己统一提供了哪些能力

除了字段本体，`Instruction` 还统一给所有具体指令提供了一批很核心的接口：

```cpp
unsigned getOpcode() const;
const char *getOpcodeName() const;

bool isTerminator() const;
unsigned getNumSuccessors() const;
BasicBlock *getSuccessor(unsigned Idx) const;
void setSuccessor(unsigned Idx, BasicBlock *BB);
```

这里最值得抓住的有两点：

1. **opcode 是统一分类入口**
   - `Add`、`Load`、`Br`、`Ret` 这些最后都会落成一个 opcode
   - `isa<>` / `dyn_cast<>` 是静态类型层
   - `getOpcode()` / `isTerminator()` 是运行时分类层
2. **terminator 的 CFG 接口被提到了 `Instruction` 基类**
   - 这样泛型 CFG 代码只要拿到一条 terminator
   - 就可以统一调用 `getNumSuccessors()` / `getSuccessor()`

也就是说，LLVM 的很多图算法并不要求“我先知道这是 `BranchInst` 还是 `SwitchInst`”，而是：

- 先把它当 `Instruction`
- 确认它是 terminator
- 再通过统一 successor 接口遍历后继块

#### 操作数为什么不直接放在 `Instruction` 这几个字段里

这是理解 `Instruction` 内部结构时最容易误判的一点：

**`Instruction` 的大部分“体积感”其实来自它继承的 `User`，而不是来自 `Instruction` 自己那几个字段。**

也就是说，它并不是：

```cpp
class Instruction {
  std::vector<Value *> Operands;
};
```

真正的设计是：

- `Instruction` 继承 `User`
- `User` 内部维护的是 `Use` 数组
- 不同指令子类再通过 `OperandTraits` 选择不同的操作数布局

这会带来两种常见存储模式：

- **co-allocated / intrusive operands**
  - `Use` 数组和对象本体连续分配
  - 适合操作数数量在创建时就确定的指令
- **hung-off uses**
  - `Use` 数组单独堆分配
  - 适合后续可能扩容的指令

这也是为什么你在 LLVM 头文件里会看到一些很特别的写法：

- `new(1) BranchInst(...)`
- `new(3) BranchInst(...)`
- `new(!!retVal) ReturnInst(...)`
- `OperandTraits<SwitchInst> : HungoffOperandTraits<2>`

它们都在表达同一件事：

**“这条指令需要多少个 operand，以及这些 operand 应该怎样布局。”**

#### terminator 到底是什么

从概念上说，terminator 就是“结束一个基本块、定义其出口控制流”的指令。  
从内部实现上说，在 LLVM 14 这套公有头文件里，你更应该把它理解成：

**“opcode 落在 terminator 区间的一类 `Instruction`。”**

也就是说，LLVM 不是让你围绕一个单独的巨大 `Terminator` 数据结构去理解它，而是：

- `Instruction::isTerminator()`
  - 根据 opcode 是否落在 terminator 区间判断
- `BasicBlock::getTerminator()`
  - 返回块尾那条 `Instruction *`
- 再由具体子类实现 successor 逻辑

常见 terminator 包括：

- `ReturnInst`
- `BranchInst`
- `SwitchInst`
- `IndirectBrInst`
- `InvokeInst`
- `ResumeInst`
- `UnreachableInst`
- `CleanupReturnInst`
- `CatchReturnInst`
- `CatchSwitchInst`
- `CallBrInst`

这也是为什么 `BasicBlock::getTerminator()` 的返回类型是：

```cpp
Instruction *
```

而不是某个更“显眼”的专用 terminator 基类。

#### 几个典型 terminator 的内部布局

如果你想真正理解 CFG 是怎么挂在指令上的，看几个典型 terminator 就够了。

##### `ReturnInst`

`ReturnInst` 最简单：

- 没有返回值时
  - 0 个 operand
- 有返回值时
  - `operand[0]` 就是返回值
- `getNumSuccessors() == 0`

所以它表达的是：

- “函数在这里结束”
- “没有后继基本块”

##### `BranchInst`

`BranchInst` 是最值得仔细看的 terminator，因为 `if` / `while` / 跳转骨架几乎都绕不开它。

它的 operand 布局不是随便排的，而是：

```text
无条件分支：
[TrueDest]

条件分支：
[Cond, FalseDest, TrueDest]
```

也就是说：

- 无条件 `br`
  - 1 个 operand
  - 就是目标块
- 条件 `br`
  - 3 个 operand
  - 条件值 + 假分支目标 + 真分支目标

所以：

- `isUnconditional()` 本质是在看 operand 个数是否为 1
- `isConditional()` 本质是在看 operand 个数是否为 3
- `getNumSuccessors()` 返回 `1 + isConditional()`

你会发现这非常“LLVM 风格”：

- 不额外存一份 successor 数组
- 直接把目标块作为 operand 放进指令
- 访问器只是按既定布局去解释 operand 位置

##### `SwitchInst`

`SwitchInst` 的结构更像一个线性展开的 `(case value, dest)` 数组：

```text
operand[0] = 条件值
operand[1] = default 目标块
operand[2] = case0 的值
operand[3] = case0 的目标块
operand[4] = case1 的值
operand[5] = case1 的目标块
...
```

它的特点是：

- successor 数量等于
  - `1 + case 数量`
- 默认分支也算一个 successor
- case 数量可能变化
  - 所以更适合用 hung-off uses

这就是为什么 `CreateSwitch(..., NumCases)` 里的 `NumCases` 只是容量提示，不是语义约束。

##### `IndirectBrInst` / `InvokeInst`

这两个 terminator 可以帮助你建立更完整的直觉：

- `IndirectBrInst`
  - `operand[0]` 是间接跳转地址
  - 后面一串 operand 是“可能到达的目标块”
- `InvokeInst`
  - 既是调用指令，也是 terminator
  - 有两个 successor
    - normal destination
    - unwind destination

所以 terminator 家族并不只是在“跳转形式”上有区别，很多时候它们还会混合：

- 调用语义
- 异常边
- 间接跳转
- 多路分发

但统一不变的规则仍然是：

**“当前基本块的出口控制流，最终要由这条 terminator 的 successor 语义来定义。”**

#### CFG 在内部是怎样从 `BasicBlock` + terminator + `UseList` 形成的

把前面的结构拼起来，LLVM 里的 CFG 内部就非常清楚了：

```text
Function
└── BasicBlock
    ├── InstList
    │   └── Terminator
    │       ├── operand 里保存 successor BasicBlock
    │       └── 定义当前块的出口
    └── Value::UseList
        └── 反向看到哪些 terminator 把我当目标块
```

从这个角度看：

- **后继块**
  - 直接从 terminator 的 operand 里读
- **前驱块**
  - 通过目标块的 `UseList` 反查
  - 再过滤出真正的 terminator use

这正是 LLVM 里 `successors(BB)` / `predecessors(BB)` 背后的数据来源。

也就是说，LLVM 并不总是“显式维护一张独立 CFG 图”，而更像是：

- 图的节点是 `BasicBlock`
- 图的边编码在 terminator 里
- 反向边通过 `Value::UseList` 可追踪

你可以把它想成下面这张更直观的图：

```text
entry:
  %cond = icmp ...
  br i1 %cond, label %then, label %else
              |                    |
              v                    v
then:                         else:
  br label %merge               br label %merge
            \                  /
             \                /
              v              v
                  merge:
                    %r = phi ...
                    ret %r
```

在这张图内部：

- `entry` 的 terminator 保存了 `then` 和 `else`
- `then` / `else` 的 terminator 保存了 `merge`
- `merge` 作为 `BasicBlock`，其 `UseList` 会被这些前驱 terminator 引用
- `phi` 再根据“来自哪个前驱块”选值

所以 CFG 和 SSA 的连接点其实非常紧：

- terminator 负责“边”
- `PHI` 负责“沿哪条边进来时该取哪个值”

到这里你就能明白，为什么 LLVM 里控制流和 use-def 系统不是两套互不相干的东西，而是底层就相互咬合在一起。

### 4. 值系统类

#### Value 类

`Value` 是 LLVM 中最重要的抽象之一。你几乎可以把它理解为：

**“凡是能被别人引用、作为操作数出现、具有类型的信息对象，很多都可以视为 Value。”**

典型子类包括：

- `Argument`
- `Instruction`
- `BasicBlock`
- `Function`
- `Constant`
- `GlobalVariable`

常用接口：

- `getType()`
- `getName()`
- `setName()`
- `users()`
- `uses()`
- `replaceAllUsesWith(...)`
- `replaceNonMetadataUsesWith(...)`
- `replaceUsesWithIf(...)`
- `replaceUsesOutsideBlock(...)`

`replaceAllUsesWith` 很强大，但也很危险。它常用于优化或变换中做值替换；如果替换类型不匹配，或替换时机不对，很容易制造非法 IR。

#### 一定要先建立的直觉：这些接口不是“改字符串”，而是在改 use-def 图

很多人第一次看到：

```cpp
OldV->replaceAllUsesWith(NewV);
```

会下意识把它想成：

> “把 IR 里所有 `OldV` 这个名字换成 `NewV`。”

这个理解不够准确。

它真正做的事情是：

**把所有“指向 `OldV` 的 use 边”重新接到 `NewV` 上。**

也就是说，它改的不是“文本名字”，而是：

- 哪个 `User`
- 的哪个 operand
- 现在应该指向哪个 `Value`

所以你最好把这些接口理解成：

**LLVM IR 图重写接口。**

不是字符串替换器，也不是 AST 变量名替换器。

比如下面这段：

```llvm
%flag = alloca i32
%calltmp = call i32 @getint()
store i32 %calltmp, ptr %flag
%flag2 = load i32, ptr %flag
%cmptmp = icmp sgt i32 %flag2, 0
```

如果后续优化已经知道：

- `%flag2` 读出来的一定就是 `%calltmp`

那么：

```cpp
FlagLoad->replaceAllUsesWith(CallTmp);
FlagLoad->eraseFromParent();
```

它的语义是：

- 把所有“原来用 `%flag2` 的地方”
- 直接改成“现在用 `%calltmp`”
- 然后把 `%flag2 = load ...` 这条旧指令删掉

最后 IR 会更像：

```llvm
%calltmp = call i32 @getint()
%cmptmp = icmp sgt i32 %calltmp, 0
```

所以这里不是“保留一个 `%flag2 = %calltmp` 的中间赋值”，而是：

**直接把 `%flag2` 的使用点改接到 `%calltmp`。**

---

#### 一张常用接口速查表

下面这张表，可以先当作你写 IR 变换时最常用的“替换/重接线/删除”接口索引：

| 接口 | 作用层级 | 典型用途 |
| --- | --- | --- |
| `Value::replaceAllUsesWith(New)` | 一个值的所有 use | 用新值整体替换旧值 |
| `Value::replaceNonMetadataUsesWith(New)` | 一个值的普通 use | 不动 metadata，只替换普通 IR use |
| `Value::replaceUsesWithIf(New, Pred)` | 一个值的部分 use | 有选择地替换某些 user/operand |
| `Value::replaceUsesOutsideBlock(New, BB)` | 一个值的块外 use | 只替换某个块外的 uses |
| `User::replaceUsesOfWith(From, To)` | 某一个 user 自己的 operands | 只改这一个 user 里等于 `From` 的 operand |
| `User::setOperand(i, V)` | 某一个 operand 槽位 | 直接把第 `i` 个 operand 改成另一个值 |
| `User::getOperandUse(i).set(V)` | 某一个具体 `Use` 边 | 需要精确操作某条 use 边时 |
| `Instruction::eraseFromParent()` | 指令删除 | 从父块摘下并销毁 |
| `Instruction::removeFromParent()` | 指令摘链 | 先从块里拿出来，但暂时不销毁 |
| `User::dropAllReferences()` | 清空 operands | 删除复杂对象前先断开引用 |

如果只先记一句话：

**`replace...` 系列是在“改边”，`eraseFromParent()` 是在“删节点”。**

很多初学者最容易漏掉的，就是这两步往往要配套出现。

---

#### `replaceAllUsesWith` 到底做了什么

先看最核心的接口：

```cpp
OldV->replaceAllUsesWith(NewV);
```

它的效果可以压成一句话：

**把所有“原来把 `OldV` 当 operand 的地方”，全部改成把 `NewV` 当 operand。**

这里要注意三件事：

1. 它改的是 **use 边**
2. 它不负责自动删除 `OldV`
3. 它也不等于“语义一定安全”，安全性要你自己保证

##### 它会改什么

如果原来有：

```llvm
%old = add i32 %a, %b
%x = mul i32 %old, 2
%y = sub i32 %old, 1
```

然后你执行：

```cpp
Old->replaceAllUsesWith(New);
```

那么会变成概念上这样的结果：

```llvm
%new = ...
%x = mul i32 %new, 2
%y = sub i32 %new, 1
```

也就是说：

- `%x` 里原来那个 operand 不再指向 `%old`
- `%y` 里原来那个 operand 也不再指向 `%old`

##### 它不会做什么

它不会自动做下面这些事：

- 不会自动 `eraseFromParent()` 删除旧指令
- 不会自动检查“旧值有没有副作用”
- 不会自动保证“新值一定比旧值更早支配所有使用点”
- 不会自动帮你修 CFG 或 `PHI`

所以最常见的正确用法其实是两步：

```cpp
OldI->replaceAllUsesWith(NewV);
OldI->eraseFromParent();
```

但第二步能不能删，要看旧指令是不是纯值指令。

像下面这些通常可以这样删：

- `add`
- `mul`
- `icmp`
- `bitcast`
- 纯 `load`（前提是你已经证明它可替代）

但像下面这些就不能因为“结果没人用了”就直接删：

- `store`
- 有副作用的 `call`
- `atomicrmw`
- `fence`

因为它们的意义不只在“产出一个 SSA 值”。

##### 最重要的两个前提

`replaceAllUsesWith` 最常见的两个前提是：

1. **类型必须匹配**
   - `OldV->getType()` 和 `NewV->getType()` 要一致
2. **替换后的 IR 仍然必须合法**
   - 例如 `NewV` 在使用点必须可见
   - 不能制造自引用怪圈

一个很经典的坑是：

```cpp
%new = add i32 %old, 1
Old->replaceAllUsesWith(New);
```

因为 `New` 自己也在用 `Old`，这时如果你直接 RAUW，很可能把 `New` 自己的 operand 也改坏，甚至搞出自引用。

所以经验法则是：

**不要把旧值替换成一个“直接或间接依赖旧值本身”的新值，除非你非常确定这样改是合法的。**

---

#### `replaceNonMetadataUsesWith`：只替换普通 uses，不动 metadata

这个接口的语义比名字还直接：

```cpp
OldV->replaceNonMetadataUsesWith(NewV);
```

它表示：

- 普通 IR 里的 uses 要替换
- 但是 metadata 里的引用先不要动

为什么会有这个接口？

因为 LLVM 里不是只有：

- 指令 operand
- `PHI` incoming
- 分支目标块

会引用某个 `Value`。

调试信息、profile、其他 metadata 桥接对象也可能引用它。

而在很多中端优化里，你真正想改的是：

- 程序语义层面的 use-def 图

并不想顺手把调试信息也立刻全改掉。

所以：

- 想“一锅端”，用 `replaceAllUsesWith`
- 想“先只改普通 IR，metadata 以后再说”，用 `replaceNonMetadataUsesWith`

这在带调试信息的 IR 变换里尤其有用。

---

#### `replaceUsesWithIf`：只改满足条件的那些 use

这个接口适合你已经知道：

- 不是所有 use 都该替换
- 只有一部分 use 能安全改

形式大概是：

```cpp
OldV->replaceUsesWithIf(NewV, [&](Use &U) {
    ...
    return ShouldReplace;
});
```

这里最关键的一点是：

**谓词拿到的是 `Use&`，不是单纯的 `User*`。**

这意味着你可以按非常细的粒度判断：

- 这是哪个 user
- 这是这个 user 的第几个 operand
- 这个 use 所在的位置是不是你想改的那一条边

典型场景包括：

- 只替换某类指令里的 use
- 只替换某个基本块里的 use
- 只替换同一个 user 的某几个 operand，而保留另几个 operand

它很像“局部版 RAUW”。

---

#### `replaceUsesOutsideBlock`：只替换某个块外的使用

这个接口很适合做：

- loop simplify
- 局部值提升
- 块内临时值规范化

形式是：

```cpp
OldV->replaceUsesOutsideBlock(NewV, BB);
```

它的含义是：

- `BB` 里面的 use 保留不动
- `BB` 外面的 use 改成 `NewV`

它为什么有用？

因为很多变换都不是想“全局替换旧值”，而是想：

**“块内先继续用原值，块外统一改成一个新代表值。”**

这在做块内重写和块间导出值时特别方便。

---

#### `replaceUsesOfWith`：只在某一个 `User` 里替换

如果说 `replaceAllUsesWith` 是：

- “站在旧值视角，改掉所有使用者”

那：

```cpp
SomeUser->replaceUsesOfWith(From, To);
```

就是：

- “站在这个 user 视角，只改它自己里面等于 `From` 的 operand”

这个接口很适合下面这种场景：

- 整个模块里有很多地方都在用 `From`
- 但我现在只想改一条具体指令里的那几个 operand

例如：

```llvm
%x = add i32 %a, %a
%y = sub i32 %a, 1
```

如果你只想把 `%x` 里的 `%a` 换成 `%b`，而不碰 `%y`，那就更像该用：

```cpp
X->replaceUsesOfWith(A, B);
```

而不是 `A->replaceAllUsesWith(B)`。

所以这两个接口的差别可以记成：

- `replaceAllUsesWith`
  - 站在 **旧值** 视角
- `replaceUsesOfWith`
  - 站在 **某个 user** 视角

---

#### `setOperand(i, V)` 和 `getOperandUse(i).set(V)`：改一个槽位，别动别的

有时候你根本不想“按值全替换”，你只是明确知道：

- 这条指令的第 `i` 个 operand
- 现在应该改成另一个值

那最直接的做法就是：

```cpp
I->setOperand(i, V);
```

这是一种很“定点修改”的接口。

它适合：

- 你已经知道具体 operand index
- 而且只想改这一格

再往细一点，如果你已经拿到了那条 `Use` 边本身，也可以：

```cpp
I->getOperandUse(i).set(V);
```

这和 `setOperand(i, V)` 的目标很接近，但视角更偏底层：

- `setOperand`
  - 站在 `User` 的 operand 槽位视角
- `Use::set`
  - 站在“这一条边对象”视角

一般写 pass 时：

- 想写清楚“第几个 operand 改了”
  - 用 `setOperand`
- 已经在处理 `Use&`
  - 直接 `U.set(V)` 更自然

---

#### `eraseFromParent` 和 `removeFromParent`：一个是删，一个是摘

这两个接口经常一起被提到，但语义差别非常大。

##### `eraseFromParent()`

```cpp
I->eraseFromParent();
```

它表示：

1. 先把这条指令从父 `BasicBlock` 的链表里摘掉
2. 然后直接销毁对象

所以它适合：

- 你已经确定这条指令彻底没用了
- 而且后面也不会再拿这个指针做别的事

这是最常见的“真正删除 IR 节点”接口。

##### `removeFromParent()`

```cpp
I->removeFromParent();
```

它只做：

1. 从父块链表里摘下来

但对象本身还活着。

所以它更适合：

- 你打算把这条指令挪到别处
- 或者暂时脱链后再插回去

如果你只是想“删掉一条死指令”，通常应该用的是：

- `eraseFromParent()`

而不是：

- `removeFromParent()`

因为后者只摘不删，很容易造成对象泄漏或悬空逻辑。

---

#### `dropAllReferences()`：先断边，再删大对象

这个接口常见于删除：

- `BasicBlock`
- `Function`
- 一组互相引用的复杂对象

它的作用不是“删除对象”，而是：

**先把这个对象对外的 operand 引用全部清空。**

典型作用是：

- 断开循环引用
- 防止后续删除时还残留复杂 use-def 链

所以它更像是“拆房子前先断电断水”，不是“直接把房子推倒”。

常见直觉是：

- `dropAllReferences()`
  - 先把边清掉
- `eraseFromParent()` / 其他删除逻辑
  - 再把节点删掉

平时写单条纯值指令优化时，你未必经常手动用它。  
但一旦开始删块、删函数、删一大串互相咬合的 IR，对它就要有概念。

---

#### 最常见的一套组合拳

写 LLVM 变换时，最常见的其实不是“单独调用某一个接口”，而是下面几种组合。

##### 1. 值替换 + 删除旧纯值指令

```cpp
OldI->replaceAllUsesWith(NewV);
OldI->eraseFromParent();
```

适合：

- 旧指令只是纯计算
- 你已经有了更好的等价值

##### 2. 只改一条指令里的某个 operand

```cpp
I->setOperand(1, NewV);
```

适合：

- 你不想动别的 user
- 也不想动这条指令别的 operand

##### 3. 只在一个 user 里把 `From` 换成 `To`

```cpp
I->replaceUsesOfWith(From, To);
```

适合：

- 当前只关心这个 user 自己

##### 4. 先断引用，再删复杂对象

```cpp
Obj->dropAllReferences();
...
```

适合：

- 大块删除
- CFG 结构级改写

---

#### 最后用一句话把这些接口串起来

如果你只想把这批常用接口记成一句话，我建议记成下面这句：

**LLVM 里的 `replaceAllUsesWith`、`replaceUsesOfWith`、`setOperand` 这些接口，本质上都在重写 use-def 图上的边；而 `eraseFromParent`、`removeFromParent`、`dropAllReferences` 则是在处理节点本身的生命周期和链表归属。写 LLVM pass 时，真正要练熟的不是某一个孤立函数名，而是“什么时候改边，什么时候删节点，什么时候先断边再删”。**

从 `llvm/IR/Value.h` 看，`Value` 的内部结构是 LLVM IR 的底座之一：

```cpp
class Value {
  Type *VTy;
  Use *UseList;

  const unsigned char SubclassID;
  unsigned char HasValueHandle : 1;
  unsigned char SubclassOptionalData : 7;
  unsigned short SubclassData;

  unsigned NumUserOperands : 27;
  unsigned IsUsedByMD : 1;
  unsigned HasName : 1;
  unsigned HasMetadata : 1;
  unsigned HasHungOffUses : 1;
  unsigned HasDescriptor : 1;
};
```

很多人第一次看到这里会下意识地问：

**“这是不是 `union`？”**

不是。这里主要用到的是 **C++ 位域（bit-field）**，不是 `union`。

- `unsigned char HasValueHandle : 1;`
  - 表示这个成员只占 1 bit
- `unsigned char SubclassOptionalData : 7;`
  - 表示这个成员只占 7 bit
- `unsigned NumUserOperands : 27;`
  - 表示这个成员只占 27 bit

它的目的，是把很多“小状态”尽量压缩到几个字节里，减少 `Value` 作为 IR 基类的对象体积。

而 `union` 的含义是：

- 多个成员**共用同一块存储**
- 同一时刻通常只把其中一种解释当真

这里并不是“几个字段轮流复用同一块内存”，而是“很多字段按位切分后打包存储”。  
所以更准确的理解应该是：

**`Value` 对象头里有一组经过压缩布局的状态字段。**

#### 这些字段分别在表达什么

- `VTy`
  - 这个 `Value` 的类型指针
  - 例如某个 `Instruction` 的结果类型、某个 `BasicBlock` 的 `label` 类型、某个 `Function` 的函数类型
- `UseList`
  - 指向反向 use-list 的入口
  - 也就是“谁正在使用我”的链表头
- `SubclassID`
  - 具体子类编号
  - LLVM 用它支撑 `isa<>` / `cast<>` / `dyn_cast<>`
  - 可以把它理解成轻量级的运行时类型标签
- `HasValueHandle`
  - 是否有 `ValueHandle` 正在跟踪这个值
  - `ValueHandle` 会监听 `RAUW` 和销毁事件
- `SubclassOptionalData`
  - 留给子类使用的 7 bit“可丢弃附加信息”
  - 这类信息通常偏优化辅助，清零后不应改变保守语义
  - 一个典型例子是某些 fast-math flag
- `SubclassData`
  - 留给子类使用的 16 bit 通用数据槽
  - 它本身没有统一固定语义，不同子类会自己解释这些位
  - 例如 `Function` 会把部分状态位和 calling convention 编进去，`ConstantExpr` 也会借它存 opcode 一类信息
- `NumUserOperands`
  - 这个 `Value` 作为 `User` 时拥有多少个 operand
  - 这个字段主要服务于 `User` 体系，不建议把它当通用 `Value` 属性来理解
- `IsUsedByMD`
  - 是否有 metadata 在引用这个值
  - 例如某些调试信息会通过 `ValueAsMetadata` 间接引用 `Value`
- `HasName`
  - 这个值当前是否有名字
  - 例如函数名、全局变量名，或文本 IR 里的 `%tmp`、`%sum`
- `HasMetadata`
  - 这个值本身是否附着了 metadata
  - 例如 `!dbg`、`!range`、profile metadata
- `HasHungOffUses`
  - 这个 `User` 的 operand / `Use[]` 是否采用 hung-off 布局
  - 也就是 operand 数组不是紧挨对象本体，而是单独分配再挂接
- `HasDescriptor`
  - 这个对象是否还带有一段额外 descriptor 内存
  - 这是 LLVM 为少数子类准备的紧凑存储技巧，用来保存额外描述信息

可以把 `SubclassData` 和 `SubclassOptionalData` 特别单独记住：

- 它们不是“LLVM 给所有 `Value` 统一定义好的固定含义字段”
- 它们更像是 `Value` 基类预留给子类复用的小型位存储槽
- 真正的语义，要结合具体子类去看

这里面最值得抓住的是五个核心点：

1. **`VTy`**
   - 每个值都知道自己的类型
2. **`UseList`**
   - 指向“谁在使用我”的链表起点
3. **`SubclassID`**
   - 支撑 `isa<>` / `dyn_cast<>`
4. **`SubclassData` / `SubclassOptionalData`**
   - 给子类塞位信息用
5. **若干标志位**
   - 是否有名字、metadata、hung-off uses 等

一个很关键、但很多人第一次不会注意到的点是：

**`Value` 自己就保存了 use-list 入口，因此“从定义找到所有使用者”是底层数据结构直接支持的，不是临时现算的。**

#### User 类

- **继承关系**：`User : public Value`
- **作用**：表示“使用其他 Value 的对象”
- **特点**：维护操作数列表

大多数指令都是 `User`，因为它们通常会引用其他值作为操作数。

```cpp
for (unsigned i = 0; i < I.getNumOperands(); ++i) {
    llvm::Value *Op = I.getOperand(i);
    llvm::errs() << "operand " << i << ": " << *Op << "\n";
}
```

`User` 的内部结构很特别，因为它没有简单写成一个 `std::vector<Value*> Operands;`。

从 `llvm/IR/User.h` 看，它的核心思路是：

- 操作数真正以 `Use` 数组的形式存在
- 这些 `Use` 可以是：
  - **intrusive / co-allocated**
    - 跟对象本体连续分配在一起
  - **hung-off uses**
    - 单独分配，再由对象间接指向

很多人第一次看到这两个词时，会以为这是两种完全不同的 use-def 机制。  
其实不是，它们表达的是：

**“operand 这段 `Use[]` 内存，到底是怎么摆放的。”**

#### `intrusive / co-allocated` 到底是什么意思

它的意思是：

**`Use` 数组和对象本体在同一次分配里连续放在一起。**

你可以把它近似理解成：

```text
一整块内存
+---------+---------+---------+------------------+
| Use[0]  | Use[1]  | Use[2]  | BranchInst 对象   |
+---------+---------+---------+------------------+
```

这类布局的特点是：

- 内存紧凑
- 少一次额外指针间接跳转
- 很适合 operand 个数在创建时就已经基本确定的对象

最典型的例子就是：

- `ReturnInst`
- `BranchInst`

例如条件分支：

```llvm
br i1 %cond, label %then, label %else
```

它的 operand 个数就是固定的 3 个：

- 条件值 `%cond`
- 假分支目标 `%else`
- 真分支目标 `%then`

所以很适合在创建对象时，直接把这 3 个 `Use` 和对象本体一起分配好。

#### `hung-off uses` 到底是什么意思

它的意思是：

**对象本体自己不直接挨着 `Use[]`，而是额外保存一个指针，去指向另一块单独分配的 operand 内存。**

可以把它近似理解成：

```text
User 对象
+----------------------+
| 指向 Use[] 的指针     |
| 其它字段              |
+----------------------+

另外一块内存
+---------+---------+---------+---------+
| Use[0]  | Use[1]  | Use[2]  | Use[3]  |
+---------+---------+---------+---------+
```

这类布局的特点是：

- 多一层间接访问
- 但更灵活
- 更适合 operand 数量可能继续增长的对象

最典型的例子就是：

- `SwitchInst`
- `PHINode`

例如：

- `SwitchInst`
  - `case` 数量可能很多
  - 后续还可能继续 `addCase`
- `PHINode`
  - incoming edge 往往会随着 CFG 构造逐步补齐

这时候如果把 operand 数组死死跟对象本体绑在一起，就不太方便扩容。

#### 这两种布局和 use-def / def-use 的关系

这里还有一个很重要的点：

**`co-allocated` 和 `hung-off uses` 只是在说“内存怎么放”，不是在说“语义怎么变”。**

也就是说，不管 operand 的 `Use[]`：

- 是和对象本体挨着放
- 还是单独堆分配

use-def / def-use 的核心关系都不变：

- `User`
  - 正向持有 operand 对应的 `Use`
- `Use`
  - 指向被使用的 `Value`
- `Value`
  - 反向通过 `UseList` 知道谁在使用自己

所以这两种布局的区别，本质上只是：

- 一种更紧凑、更高效
- 一种更灵活、更适合增长

而不是：

- 一种支持 use-def
- 另一种不支持 use-def

相关接口包括：

- `getOperandList()`
- `getOperand(i)`
- `setOperand(i, V)`
- `getNumOperands()`

这样设计的好处是：

- 节省内存
- 让 `Use` 和 `User` 之间的跳转更高效
- 让不同子类根据操作数数量特点选择不同布局

放到具体指令上看，会更容易理解：

- `ReturnInst` / `BranchInst`
  - 操作数个数在创建时基本就定下来了
  - 很适合 co-allocated / variadic 这类布局
- `SwitchInst`
  - `case` 数量可能很多
  - 更适合可扩容的 hung-off uses
- `PHINode`
  - incoming edge 数量往往要随着 CFG 构造逐步补齐
  - 也更适合单独管理 operand 空间

所以 `User` 这一层并不是单纯“放操作数的容器”，它其实是在为不同 IR 对象提供不同的 operand 内存布局策略。

因此可以把 `User` 理解成：

**“一个带操作数数组管理能力的 Value 基类。”**

#### Use 类

`Use` 连接了 `User` 和 `Value`：

- `User` 视角：我用了哪些值
- `Value` 视角：谁在用我

这就是 LLVM 中经典的 **use-def / def-use 链**。

```cpp
for (llvm::User *U : SomeValue->users()) {
    if (auto *Inst = llvm::dyn_cast<llvm::Instruction>(U)) {
        llvm::errs() << "used by: " << Inst->getOpcodeName() << "\n";
    }
}
```

这一套关系在做优化、死代码删除、常量传播、替换表达式时非常关键。

从 `llvm/IR/Use.h` 看，`Use` 本身非常小，但非常关键：

```cpp
class Use {
  Value *Val = nullptr;
  Use *Next = nullptr;
  Use **Prev = nullptr;
  User *Parent = nullptr;
};
```

这四个指针分别表示：

- `Val`
  - 这条边指向哪个被使用的值
- `Next`
  - 同一个 `Value` 的 use-list 中，下一个 use
- `Prev`
  - 指向“前一个 next 指针”或链表头，便于 O(1) 删除
- `Parent`
  - 这条 use 属于哪个 `User`

所以 `Use` 本质上不是“值”也不是“用户”，而是：

**一条从 `User` 指向 `Value` 的边对象。**

这也是 LLVM 的一个非常精妙的设计点：

- `User` 视角可以顺着 operand 数组走到每个 `Use`
- `Value` 视角可以顺着 `UseList` 找到所有使用者
- 双向跳转都很高效

对于 `BasicBlock` 来说，这个机制还有一个非常重要的副作用：

- 分支类 terminator 会把目标基本块当成 operand
- 所以目标块的 `UseList` 里天然就记录了“谁跳向了我”
- 这也是 `predecessors(BB)` 能反推出前驱块的底层原因之一

换句话说，LLVM 里的 CFG 并不是和 use-def 系统平行摆着的两套结构；它们在 `BasicBlock` / terminator / `UseList` 这一层是直接咬合在一起的。

### 5. 类型系统类

#### Type 类层次

```text
Type
├── IntegerType
├── FloatingPointType
├── PointerType
├── ArrayType
├── VectorType
├── StructType
├── FunctionType
└── VoidType
```

#### 最容易混淆：`SubclassID` 和 `TypeID` 不是一回事

这两个名字看起来都像“类型编号”，所以非常容易混在一起。  
但它们回答的问题完全不同：

- `SubclassID` / `getValueID()`
  - 回答：**这个 LLVM 对象本身是什么 kind**
  - 例如：
    - `BasicBlock`
    - `Function`
    - `ConstantInt`
    - `Instruction`
- `TypeID` / `getType()->getTypeID()`
  - 回答：**这个值在 LLVM IR 语义上是什么类型**
  - 例如：
    - `IntegerTyID`
    - `PointerTyID`
    - `LabelTyID`
    - `VoidTyID`

你可以把它们记成：

- `SubclassID`
  - 看“你是谁”
- `TypeID`
  - 看“你的 IR 类型是什么”

这两个维度可以同时存在，而且完全不冲突。

##### 例子一：`BasicBlock`

```cpp
llvm::BasicBlock *BB = ...;
```

这里：

- `BB->getValueID()`
  - 对应的是 `BasicBlockVal`
  - 说明“这个对象是一个基本块”
- `BB->getType()->getTypeID()`
  - 对应的是 `LabelTyID`
  - 说明“这个值的 IR 类型是 `label`”

##### 例子二：`BranchInst`

```cpp
llvm::BranchInst *Br = Builder.CreateBr(MergeBB);
```

这里：

- `Br->getValueID()`
  - 本质上是 `InstructionVal + Br`
  - 说明“这是一个 instruction，而且 opcode 是 `br`”
- `Br->getType()->getTypeID()`
  - 对应 `VoidTyID`
  - 因为分支指令没有 SSA 结果值

##### 例子三：`ConstantInt`

```cpp
llvm::Value *C = llvm::ConstantInt::get(Int32Ty, 42);
```

这里：

- `C->getValueID()`
  - 对应 `ConstantIntVal`
  - 说明“这个对象是一个整型常量对象”
- `C->getType()->getTypeID()`
  - 对应 `IntegerTyID`
  - 说明“这个值的 IR 类型是整数类型”

所以你会发现：

- `BranchInst` 和 `StoreInst`
  - 可能都有 `VoidTyID`
  - 但它们的 `SubclassID` / opcode 完全不同
- `ConstantInt 42` 和一条产生 `i32` 结果的 `add`
  - 可能都有 `IntegerTyID`
  - 但前者是常量对象，后者是指令对象

#### `Instruction` 为什么还能从 `SubclassID` 里解出 opcode

对普通 `Value` 来说：

- `SubclassID`
  - 直接表示它是哪一种 `Value`

但对 `Instruction` 来说，LLVM 做了一个特殊约定：

- `Instruction` 的 `ValueID`
  - 不是单独一个固定枚举值
  - 而是 `InstructionVal + opcode`

所以：

```cpp
unsigned Opcode = I->getValueID() - llvm::Value::InstructionVal;
```

就能还原出这条指令的 opcode。  
这也是为什么 `Instruction::getOpcode()` 的实现会这么写。

#### 不要把它和 C++ 的 `typeid(...)` 混在一起

如果你以后看到 `typeid(...)` 这个词，还要再多分一层：

- C++ `typeid(...)`
  - 问的是“这个 C++ 对象的动态类型是什么”
- LLVM `SubclassID`
  - 问的是“这个 LLVM 对象属于哪种 IR 节点 kind”
- LLVM `TypeID`
  - 问的是“这个值的 IR 类型是什么”

所以最准确的一句话总结就是：

**`SubclassID` 看对象 kind，`TypeID` 看 IR 语义类型。**

```cpp
llvm::Type *Int32Ty = llvm::Type::getInt32Ty(Context);
llvm::Type *DoubleTy = llvm::Type::getDoubleTy(Context);
llvm::PointerType *Int32PtrTy = llvm::PointerType::get(Int32Ty, 0);
```

这里前两行比较直观，第三行最容易让新手停一下：

- `PointerType::get(ElementType, AddressSpace)`
  - `ElementType`
    - LLVM 14 里是指针指向的元素类型
    - 这里是 `Int32Ty`
    - 所以构造出来的是“指向 `i32` 的指针类型”
  - `AddressSpace`
    - 地址空间编号
    - `0` 是默认地址空间

所以 `PointerType::get(Int32Ty, 0)` 在 LLVM 14 里可以近似理解成 `i32*`。

一些很常用的类型构造：

- `Type::getVoidTy(Context)`
- `Type::getInt1Ty(Context)`
- `Type::getInt8Ty(Context)`
- `Type::getInt32Ty(Context)`
- `Type::getInt64Ty(Context)`
- `PointerType::get(...)`
- `FunctionType::get(ReturnTy, ParamTys, IsVarArg)`
- `StructType::create(...)`

#### 什么时候该先想 Type

如果你在写下面这些 API，经常要优先把类型想清楚：

- `CreateLoad`
- `CreateStore`
- `CreateCall`
- `CreateAlloca`
- `CreateGEP`
- `CreateInBoundsGEP`
- `CreateStructGEP`
- `CreateRet`

原因很简单：LLVM 的很多 API 表面上是在“创建指令”，本质上是在“创建类型一致的指令”。

从 `llvm/IR/Type.h` 看，`Type` 的骨架大致如下：

```cpp
class Type {
  LLVMContext &Context;
  TypeID ID : 8;
  unsigned SubclassData : 24;

  unsigned NumContainedTys = 0;
  Type *const *ContainedTys = nullptr;
};
```

这几个字段已经把 LLVM 类型系统的底层思路讲得很清楚了：

- **`Context`**
  - 类型归属哪个上下文
- **`TypeID`**
  - 这到底是整数、函数、指针、结构体还是数组
- **`SubclassData`**
  - 给具体类型塞附加信息
- **`NumContainedTys` + `ContainedTys`**
  - 如果这个类型“包含别的类型”，就通过这里挂起来

例如：

- `FunctionType`
  - 包含返回类型和参数类型
- `PointerType`
  - 在 LLVM 14 里仍然有 pointee 相关信息
- `ArrayType`
  - 包含元素类型
- `StructType`
  - 包含字段类型列表

所以 `Type` 的底层抽象其实非常统一：

**“一个带类型种类 ID 的节点，必要时再挂一组子类型指针。”**

### 6. 常量类

#### Constant 类层次

- **基类**：`Constant : public User : public Value`
- **常见子类**：
  - `ConstantInt`
  - `ConstantFP`
  - `ConstantPointerNull`
  - `ConstantArray`
  - `ConstantStruct`
  - `UndefValue`
  - `PoisonValue`
  - `GlobalVariable`
  - `Function`

```cpp
llvm::ConstantInt *Zero =
    llvm::ConstantInt::get(Context, llvm::APInt(32, 0));

llvm::ConstantFP *Pi =
    llvm::ConstantFP::get(Context, llvm::APFloat(3.14f));
```

这两个 API 看起来短，但里面其实各套了一层“底层字面量对象”：

- `ConstantInt::get(Context, APInt(32, 0))`
  - `Context`
    - 这个常量属于哪个 `LLVMContext`
  - `APInt(32, 0)`
    - 一个任意精度整数对象
    - `32` 表示位宽
    - `0` 表示数值
- `ConstantFP::get(Context, APFloat(3.14f))`
  - `Context`
    - 所属上下文
  - `APFloat(3.14f)`
    - 一个任意精度浮点包装对象
    - 这里的初始值是 `3.14f`

不过在实际写前端时，整数常量更常用、更好记的写法通常是：

```cpp
llvm::ConstantInt::get(Int32Ty, 42)
```

它的参数含义是：

- `Int32Ty`
  - 这个整数常量要是什么 LLVM 类型
- `42`
  - 它的值

也就是：**“创建一个类型为 `i32`、数值为 `42` 的整数常量。”**

需要注意：

- `Function` 和 `GlobalVariable` 从某种意义上说也属于常量值体系的一部分
- `undef` 与 `poison` 不是“普通的默认值”，优化语义和直觉差异很大，初学阶段应谨慎使用

从 `llvm/IR/Constant.h` 看，`Constant` 自己反而很“薄”：

```cpp
class Constant : public User {
  // Constant 基类自己几乎不新增数据成员
};
```

这恰恰说明了它的设计重点不在“自己多存一堆字段”，而在：

- **继承 `User`**
  - 因此常量也可以有操作数
  - 例如 `ConstantArray`、`ConstantStruct`、`ConstantExpr`
- **保持不可变**
  - 一旦创建后不允许像普通指令那样随意改写
- **按结构唯一化**
  - 结构相同的常量会共享实例

所以从内部结构角度看，`Constant` 更像是：

**“带有 User/Value 能力，但受唯一化与不可变规则约束的一类对象。”**

也正因为如此：

- 简单常量通常很轻量
- 聚合常量/常量表达式会通过 operand list 挂更多子常量
- 真正的“唯一化池”主要由 `LLVMContext` 内部管理，而不是写在 `Constant` 基类字段里

#### 为什么 `Function` 和 `GlobalVariable` 也继承 `Constant`

这是 LLVM 初学者最容易困惑、但其实非常核心的一点。

先说结论：

- `Function` / `GlobalVariable` 继承 `Constant`
- **不是因为“函数体”或“全局内存内容”永远不变**
- 而是因为 **它们作为 IR 里的值时，表示的是一个稳定的全局地址/符号引用**

也就是说：

- `Function` 这个值，表示“某个函数入口地址”
- `GlobalVariable` 这个值，表示“某块全局存储的地址”

这两个地址值都不需要运行期通过指令计算出来，所以它们天然属于“常量值体系”。

LLVM 官方头文件在 `GlobalValue.h` 里写得很直接：之所以单独有 `GlobalValue` 这一层，是因为这类对象有些能力是别的值没有的，例如：

- **你可以把它们的地址当作常量来使用**

这带来三个非常实际的好处：

1. **它们可以出现在常量初始化器里**

```llvm
@g = global i32 42
@p = global i32* @g
@fp = global i32 (i32, i32)* @add
```

如果 `@g` 和 `@add` 不是 `Constant`，上面这种“用全局符号初始化另一个全局”的 IR 就没法统一建模。

2. **它们可以参与常量表达式/地址计算**

例如全局数组、字符串、结构体字段地址，常常要在初始化器里配合 `bitcast`、`getelementptr` 一起出现。  
这些初始化器要求操作数仍然是常量，而全局对象地址正好满足这个条件。

3. **它们和普通运行期值有本质区别**

- 普通 `Instruction` 结果值
  - 运行到那条指令时才产生
- `Function` / `GlobalVariable`
  - 在模块装载和链接语义上就已经存在
  - 更接近“符号地址”而不是“运行期临时结果”

不过这里还有一个非常值得补上的细节：

- `Function` / `GlobalVariable` 虽然继承 `Constant`
- 但它们又不是 `ConstantInt`、`ConstantArray` 那种“纯字面量常量”
- 它们额外挂了模块归属、链接属性、节区、可见性、函数体、初始化器等全局对象语义

所以更准确的理解方式应该是：

**`Constant` 在这里表达的是“这个 Value 可以作为常量地址/符号引用使用”，而不是“这个对象背后的所有内容都不可变”。**

尤其是 `GlobalVariable`，最容易混淆的就是这句：

- **全局变量是 constant pointer，不一定是 constant memory**

换句话说：

- `@g` 这个“地址值”是常量
- `load i32, i32* @g` 读出来的那个内存内容，不一定是常量
- 只有当它被声明为 `constant` 全局时，那个内存对象本身才承诺只读

#### 为什么 `Function` / `GlobalVariable` 都要放进 `Constant` 体系

这个问题最容易因为“constant”这个英文单词而误解。

LLVM 这里的 `Constant` 更准确地是在表达：

> 这个 `Value` 能不能在不依赖运行时指令计算的前提下，直接作为常量值使用。

从这个角度看：

- `ConstantInt`
  - 是常量值
- `ConstantArray`
  - 是常量值
- `@g` 这个全局对象的地址
  - 也是常量值
- `@puts` 这个函数入口地址
  - 也是常量值

所以：

- `Function`
- `GlobalVariable`

继承 `Constant`，强调的不是“函数体永远不变”或者“全局内存永远只读”，而是：

**“它们作为 IR 里的值时，代表稳定的全局符号地址，因此可以出现在常量上下文中。”**

例如：

```llvm
@p = global ptr @g
@fp = global ptr @puts
```

如果 `@g` 和 `@puts` 不是 `Constant`，这种“用全局符号去初始化另一个全局对象”的 IR 就没法统一建模。

#### 为什么字符串常量既和数组有关，又还是 `Constant`

这里必须分清 **类型层** 和 **值层**。

例如：

```llvm
[10 x i8]
```

这是类型，不是值。

也就是说：

- `ArrayType`
  - 只回答“这块东西的类型是不是数组”
- `ConstantArray` / `ConstantDataArray`
  - 才回答“这块数组里具体装了哪些元素”

所以对于：

```llvm
@.str.10 = private unnamed_addr constant [10 x i8] c"failures=\00"
```

要把它拆成两层看：

1. 类型层
   - `[10 x i8]`
   - 这是一个 `ArrayType`
2. 值层
   - `c"failures=\00"`
   - 这是一个数组常量初始化器

因此“字符串能不能直接用 array 代替”这个问题，换成 LLVM 术语后更准确的说法应该是：

- 字符串在 **类型层** 本来就是数组
- 但在 **值层** 仍然需要一个具体的常量对象去承载这段内容

#### `ConstantArray` 和 `ConstantDataArray` 是什么关系

这两个都属于常量数组值，但用途略有不同。

##### `ConstantArray`

它是更通用的聚合常量数组表示，适合：

- 元素是任意 `Constant`
- 结构更一般化

例如概念上可以表示：

```text
[ ConstantInt(1), ConstantInt(2), ConstantInt(3) ]
```

##### `ConstantDataArray`

它是更紧凑的“纯数据数组常量”表示，特别适合：

- 字节数组
- 字符串常量
- 连续的原始数据块

很多字符串字面量在 C++ API 里都会优先通过：

```cpp
llvm::ConstantDataArray::getString(...)
```

来构造。

也就是说，字符串常量最终往往可以理解成：

```text
GlobalVariable
  element type = ArrayType([N x i8])
  initializer  = ConstantDataArray("...")
```

#### 再把几层关系串成一句话

对于：

```llvm
@.str.10 = private unnamed_addr constant [10 x i8] c"failures=\00"
```

更完整的理解方式应该是：

1. `@.str.10`
   - 一个 `GlobalVariable`
2. `[10 x i8]`
   - 它的存储类型是 `ArrayType`
3. `c"failures=\00"`
   - 它的初始化器在值层面是数组常量，常见实现会落到 `ConstantDataArray`
4. `constant`
   - 这块全局内存只读
5. `unnamed_addr`
   - 地址身份不重要，内容更重要

所以你以后看到字符串常量时，脑子里最好自动翻译成：

**“一个只读全局数组对象，它的初始化器是常量字节数组。”**

### 7. 常见遍历模式

这段代码能很好地帮助你把类关系串起来：

```cpp
for (llvm::Function &F : *TheModule) {
    if (F.isDeclaration())
        continue;

    llvm::errs() << "Function: " << F.getName() << "\n";

    for (llvm::BasicBlock &BB : F) {
        llvm::errs() << "  BasicBlock: " << BB.getName() << "\n";

        for (llvm::Instruction &I : BB) {
            llvm::errs() << "    " << I.getOpcodeName() << "\n";
        }
    }
}
```

### 8. 所有权与生命周期

这也是一处高频踩坑点。

- `Module` 拥有它内部的 `Function`
- `Function` 拥有它内部的 `BasicBlock`
- `BasicBlock` 拥有它内部的 `Instruction`

所以通常：

- 你**不应该手动 `delete Function` / `BasicBlock` / `Instruction`**
- 你应该让容器来管理这些对象
- 最常见的写法是用 `std::unique_ptr<Module>`

```cpp
llvm::LLVMContext Context;
auto TheModule = std::make_unique<llvm::Module>("demo", Context);
```

### 9. `IRBuilderBase` 的内部状态

很多人会把 `IRBuilder` 当成“纯语法糖”，其实它内部也维护了不少状态。

从 `llvm/IR/IRBuilder.h` 看，`IRBuilderBase` 的关键成员大致是：

```cpp
class IRBuilderBase {
  SmallVector<std::pair<unsigned, MDNode *>, 2> MetadataToCopy;

  BasicBlock *BB;
  BasicBlock::iterator InsertPt;
  LLVMContext &Context;
  const IRBuilderFolder &Folder;
  const IRBuilderDefaultInserter &Inserter;

  MDNode *DefaultFPMathTag;
  FastMathFlags FMF;

  bool IsFPConstrained;
  fp::ExceptionBehavior DefaultConstrainedExcept;
  RoundingMode DefaultConstrainedRounding;

  ArrayRef<OperandBundleDef> DefaultOperandBundles;
};
```

这说明 `IRBuilder` 远不只是“帮你调用 `new Instruction`”：

- **它维护当前插入点**
  - `BB`
  - `InsertPt`
- **它维护插入策略**
  - `Inserter`
- **它维护常量折叠/构造策略**
  - `Folder`
- **它维护默认 metadata / fast-math / operand bundle 状态**
  - 所以连续生成的一批指令可以自动继承一致配置

这也是为什么：

- `SetInsertPoint` 很重要
- `InsertPointGuard` 很实用
- 调试信息、fast-math、constrained FP 这些设置会“粘”在 builder 上

### 10. `DominatorTree`、`DominanceFrontier` 与 `IDF` 的内部组织

如果你开始读 `mem2reg`、`LoopInfo`、`GVN`、`SimplifyCFG`，或者想自己写函数级分析，这一节非常值得认真看。  
很多教学实现会显式维护每个基本块完整的 `Dom(B)` 集合，但 LLVM 官方基础设施的长期表示方式并不是这样。

先记一句话：

**LLVM 正式实现通常不会长期保存“每个基本块完整的支配者集合”，而是主要保存一棵支配树。**

下面这部分基于 LLVM 14 的这些公有头文件整理：

- `llvm/IR/Dominators.h`
- `llvm/Support/GenericDomTree.h`
- `llvm/Support/GenericDomTreeConstruction.h`
- `llvm/Analysis/DominanceFrontier.h`
- `llvm/Analysis/IteratedDominanceFrontier.h`

#### 对外 API 和内部模板层

从用户代码视角看，你最常接触的是：

- `llvm::DominatorTree`
- `llvm::PostDominatorTree`

但真正的骨架在模板层：

```text
DominatorTree
  -> DominatorTreeBase<BasicBlock, false>
       -> DomTreeNodeBase<BasicBlock>

PostDominatorTree
  -> DominatorTreeBase<BasicBlock, true>
       -> DomTreeNodeBase<BasicBlock>
```

也就是说：

- `DominatorTree`
  - 是面向 `BasicBlock` 的前向支配树包装类
- `DominatorTreeBase<NodeT, IsPostDom>`
  - 是真正通用的树容器
- `DomTreeNodeBase<NodeT>`
  - 是树上的单个节点

所以如果你想理解“LLVM 到底保存了什么”，重点不是只看 `llvm::DominatorTree` 这个名字，而是要看：

- `DomTreeNodeBase`
- `DominatorTreeBase`
- `GenericDomTreeConstruction.h` 里的构建器

#### `DomTreeNodeBase` 这个树节点里真正存了什么

在 LLVM 14 的公有头文件里，`DomTreeNodeBase` 的关键字段大致是：

```cpp
template <class NodeT> class DomTreeNodeBase {
  NodeT *TheBB;
  DomTreeNodeBase *IDom;
  unsigned Level;
  SmallVector<DomTreeNodeBase *, 4> Children;
  mutable unsigned DFSNumIn = ~0;
  mutable unsigned DFSNumOut = ~0;
};
```

这几个字段非常值得一个个看明白：

| 字段 | 它表示什么 | 你可以怎么理解 |
| --- | --- | --- |
| `TheBB` | 当前树节点对应的 CFG 节点 | 这棵树上的“真实基本块” |
| `IDom` | 直接支配者树节点 | 当前节点在支配树里的父节点 |
| `Level` | 当前节点在支配树里的深度 | 根深度为 0，孩子是父亲深度 + 1 |
| `Children` | 直接支配的孩子节点集合 | 只存直接孩子，不存完整后代 |
| `DFSNumIn` / `DFSNumOut` | 支配树 DFS 进入/离开编号 | 用于快速判断祖先关系 |

这说明两件事：

1. LLVM 长期保存的是 **`idom` + 直接孩子** 这棵树。
2. LLVM 还会给树节点补 DFS 区间，方便把“是否支配”变成区间包含判断。

这里最容易和教学实现混起来的一点是：

- `Children`
  - 表示“支配树孩子”
- 不是 CFG successor

也就是说，`A` 的 `Children` 里放的是所有满足 `idom(B) = A` 的块，而不是所有有 CFG 边 `A -> B` 的块。

#### `DominatorTreeBase` 这个树容器里真正存了什么

`DominatorTreeBase` 的关键字段大致是：

```cpp
template <typename NodeT, bool IsPostDom>
class DominatorTreeBase {
  SmallVector<NodeT *, IsPostDom ? 4 : 1> Roots;
  DenseMap<NodeT *, std::unique_ptr<DomTreeNodeBase<NodeT>>> DomTreeNodes;
  DomTreeNodeBase<NodeT> *RootNode = nullptr;
  ParentPtr Parent = nullptr;

  mutable bool DFSInfoValid = false;
  mutable unsigned int SlowQueries = 0;
};
```

这几个字段的分工可以记成下面这张表：

| 字段 | 它表示什么 | 你可以怎么理解 |
| --- | --- | --- |
| `Roots` | CFG 层的根集合 | 前向支配树通常只有函数 `entry`；postdom 可能有多个逻辑根 |
| `DomTreeNodes` | CFG 节点到支配树节点的映射 | 通过基本块快速拿到对应的树节点 |
| `RootNode` | 支配树根节点 | forward dom 通常就是 `entry` 对应节点 |
| `Parent` | 所属 `Function` | 这棵树是为哪个函数服务的 |
| `DFSInfoValid` | DFS 编号当前是否可用 | 如果无效，某些查询要走慢路径 |
| `SlowQueries` | 慢查询次数计数 | 查询多了以后会触发一次 DFS 编号更新 |

这里还有一个很重要的行为语义：

- 对前向 `DominatorTree`
  - 可达块通常都在树里
  - 明显不可达块，`getNode(BB)` 可能返回 `nullptr`
- 对 `PostDominatorTree`
  - 可能会有虚拟根
  - 根集合也可能不止一个

所以在 LLVM 里：

- “这个块有没有支配树节点”
  - 本身就是一个需要注意的状态
- 不是任何 `BasicBlock *` 都保证一定能查到 `DomTreeNode *`

#### 为什么 LLVM 通常不长期保存完整的 `Dom(B)` 集合

教学实现里显式保存：

```text
Dom(B) = { 所有支配 B 的块 }
```

有一个很明显的优点：

- 好理解
- 好打印
- 好序列化成报告

但 LLVM 官方基础设施更关心的是：

- 查询快不快
- 更新 CFG 后好不好维护
- 内存占用是否合理

因此它更偏向于长期保存下面这些信息：

- `idom(B)`
- 支配树孩子
- 节点深度 `Level`
- 支配树 DFS 区间

因为很多高频问题都可以直接从这些信息回答：

| 你想问的问题 | LLVM 更直接依赖什么 |
| --- | --- |
| `idom(B)` 是谁 | `DomTreeNodeBase::IDom` |
| `A` 是否支配 `B` | 树祖先关系 + DFS 区间 |
| `A` 和 `B` 的最近共同支配者是谁 | `Level` + 沿 `IDom` 往上爬 |
| `A` 支配哪些块 | 从 `A` 的树节点向下遍历 `Children` |

也就是说：

**LLVM 不是“不会算支配关系”，而是它不需要把每个块的完整 `Dom(B)` 集合都长期存下来。**

#### 从头构建时 LLVM 具体怎么做

真正的全量构建逻辑在 `GenericDomTreeConstruction.h`。  
LLVM 14 在文件头注释里写得很明确：全量构建使用的是 **Semi-NCA** 算法，而不是朴素的“反复对前驱取交集直到收敛”。

先看构建阶段最重要的临时记录：

```cpp
struct InfoRec {
  unsigned DFSNum = 0;
  unsigned Parent = 0;
  unsigned Semi = 0;
  NodePtr Label = nullptr;
  NodePtr IDom = nullptr;
  SmallVector<NodePtr, 2> ReverseChildren;
};
```

它的字段职责可以这样理解：

| 字段 | 作用 |
| --- | --- |
| `DFSNum` | CFG DFS 编号 |
| `Parent` | DFS 生成树父节点编号 |
| `Semi` | semidominator 编号 |
| `Label` | `eval` 路径压缩过程中记录“当前最优半支配候选” |
| `IDom` | 临时或最终的直接支配者 |
| `ReverseChildren` | 反向边来源集合，避免后续反复现算前驱 |

如果按“时间线”看，一次 `recalculate(F)` 大致会做下面几步。

##### 第 1 步：建立根信息

对前向支配树来说，根非常简单：

- 根就是函数入口块 `entry`

也就是说，forward dominator tree 一开始就是单根树。

##### 第 2 步：做一次 CFG DFS，给块编号

LLVM 会先做一次 DFS，核心工作是：

- 给每个可达块分配 DFS 编号
- 记录 DFS 生成树父亲
- 初始化 `Semi`
- 初始化 `Label`
- 收集 `ReverseChildren`

这一步对应的是：

- `doFullDFSWalk(...)`
- `runDFS(...)`

这里最关键的不是“只是走一遍图”，而是：

**LLVM 会把后面构建 `idom` 所需要的临时信息在这一步一次性铺好。**

##### 第 3 步：运行 `runSemiNCA(...)` 计算 semidominator 和 `idom`

这一步是构建算法的核心。

它大体分成两段：

1. 先按逆 DFS 序处理每个节点，计算 `Semi`
2. 再根据 `Semi` 和 DFS 树父关系提炼真正的 `IDom`

源码里的注释直接写了第二步的核心关系：

```text
IDom[i] = NCA(SDom[i], SpanningTreeParent(i))
```

也就是说，LLVM 不是先构造出完整的 `Dom(B)` 集合再去找最近严格支配者，而是：

- 先用 Semi-NCA 算法求出半支配信息
- 再直接推导 `idom`

这和很多教学代码的思路有本质区别。

##### 第 4 步：把 `idom` 结果物化成真正的树节点

当 `idom` 都算出来以后，LLVM 才开始真正创建 `DomTreeNodeBase`：

- 先创建根节点
- 然后逐个为 CFG 块创建树节点
- 把每个块挂到自己的 `IDom` 下面

这一步对应的是：

- `createNode(...)`
- `createChild(...)`
- `attachNewSubtree(...)`

所以长期留在 `DominatorTree` 里的，是：

- `DomTreeNodeBase`
- `IDom`
- `Children`
- `Level`
- 以及可选的 DFS 区间

而 `InfoRec` 这一套只是构建阶段的临时脚手架，不会作为最终长期结果暴露给普通用户代码。

#### 查询时 LLVM 是怎么利用这棵树的

你前面问过一个很关键的问题：

> LLVM 是不是主要只保存直接支配关系，然后再链式向上或向下找？

答案是：

- **方向上是的**
- 但 LLVM 还额外加了 `Level` 和 DFS 区间来加速

最常见的几个查询可以这样理解。

##### 1. `getNode(BB)`

这一步通过 `DomTreeNodes` 找到 `BB` 对应的树节点。

注意：

- 如果块不可达
  - 返回值可能是 `nullptr`

所以写分析代码时不能默认：

```cpp
DT.getNode(BB) 一定非空
```

##### 2. `dominates(A, B)`

LLVM 14 的 `dominates(const DomTreeNodeBase *, const DomTreeNodeBase *)` 大致按下面的顺序判断：

1. `A == B`
   - 直接返回真
2. `B` 不可达
   - 视作“被任何可达点支配”
3. `A` 不可达
   - 不支配任何可达点
4. 如果 `B->getIDom() == A`
   - 直接返回真
5. 如果 `A->getLevel() >= B->getLevel()`
   - 直接返回假
6. 如果 DFS 编号有效
   - 用区间包含判断
7. 否则
   - 先走慢路径沿树往上爬
   - 查询太多时再自动补 `updateDFSNumbers()`

当 DFS 编号有效时，祖先关系会退化成一个非常漂亮的区间判断：

```text
A dominates B
<=> B.DFSNumIn >= A.DFSNumIn && B.DFSNumOut <= A.DFSNumOut
```

这就是为什么 `DFSNumIn/DFSNumOut` 这么重要：

- 它们不是为了“打印好看”
- 而是为了把“祖先判断”变成常数级的区间比较

##### 3. `findNearestCommonDominator(A, B)`

这个查询主要依赖的是：

- `Level`
- `IDom`

它的思路非常直接：

1. 先让更深的那个节点沿 `IDom` 往上爬
2. 爬到和另一个节点同一深度
3. 两边再一起往上爬
4. 第一次相遇的点就是最近共同支配者

所以你可以把它理解成：

**“支配树上的最近公共祖先”问题。**

#### CFG 变化后，LLVM 不一定每次都整棵重建

这一点也很有 LLVM 味道。

在 LLVM 14 的构建器注释里：

- 全量构建使用 **Semi-NCA**
- 增量更新使用 **Depth Based Search** 动态算法

也就是说，LLVM 不只是提供：

- `recalculate(F)`

还提供：

- `insertEdge(From, To)`
- `deleteEdge(From, To)`
- `applyUpdates(Updates)`

这背后的意思是：

- 如果 CFG 只做了局部边更新
  - LLVM 会尽量增量维护支配树
- 如果变化过于复杂，或者某些根信息发生了本质变化
  - 也可能回退到整棵重建

所以从工程实现角度看，LLVM 的支配树设施并不是“算完一次就丢”的纯教学算法，而是：

**既考虑全量构建，也考虑真实优化流程里的动态维护成本。**

#### `DominanceFrontier` 在 LLVM 里不是支配树本体的一部分

这也是很多人第一次接触 LLVM 时最容易混的地方。

`DominatorTree` 负责的是：

- `idom`
- 树结构
- 支配查询

而 `dominance frontier` 并不是 `DominatorTree` 本体长期保存的字段。  
LLVM 14 确实还有一个单独的数据结构 `DominanceFrontier`，它的骨架大致是：

```cpp
template <class BlockT, bool IsPostDom>
class DominanceFrontierBase {
  std::map<BlockT *, std::set<BlockT *>> Frontiers;
  SmallVector<BlockT *, IsPostDom ? 4 : 1> Roots;
};
```

它本质上保存的是：

- 每个块对应一个 frontier 集合

但这里有一个非常重要的版本现实：

**LLVM 14 头文件已经明确把 `DominanceFrontier` 标成了 deprecated。**

也就是说：

- 这个类还存在
- 但 LLVM 官方并不鼓励你继续增加对它的依赖

#### 现在更常用的是 `IDFCalculator`

在 SSA 构造、`phi` 放置这类场景里，LLVM 更常用的是：

- `ForwardIDFCalculator`
- `ReverseIDFCalculator`

它们的公共骨架来自：

```cpp
template <class NodeTy, bool IsPostDom>
class IDFCalculatorBase {
  DominatorTreeBase<NodeTy, IsPostDom> &DT;
  const SmallPtrSetImpl<NodeTy *> *DefBlocks;
  const SmallPtrSetImpl<NodeTy *> *LiveInBlocks;
  bool useLiveIn = false;
};
```

你可以把它理解成：

- 输入：
  - 哪些块里有定义 `DefBlocks`
  - 可选地，哪些块入口处这个值是活跃的 `LiveInBlocks`
- 输出：
  - 这些定义块的 **迭代支配边界** `IDF`

它和旧式 `DominanceFrontier` 最大的区别是：

- `DominanceFrontier`
  - 更像“把每个块的 frontier 全都算出来并存起来”
- `IDFCalculator`
  - 更像“围绕当前这批定义点，按需算出需要放 `phi` 的那些块”

这也解释了为什么在 `mem2reg` 语境里，LLVM 更愿意走 `IDF`：

- 更贴近“给某个变量放 `phi`”这个实际问题
- 还可以用 `LiveInBlocks` 做剪枝
- 避免把整张 frontier 表完整算一遍

#### 把这几类设施放在一起看，就不容易混了

| 你现在关心的问题 | LLVM 更接近的设施 | 它长期保存的核心信息 |
| --- | --- | --- |
| `idom(B)` 是谁 | `DominatorTree` | 树节点、`IDom`、`Children`、`Level` |
| `A` 是否支配 `B` | `DominatorTree` | 树祖先关系 + `DFSNumIn/Out` |
| `A` 和 `B` 最近共同支配者是谁 | `DominatorTree` | `Level` + 沿 `IDom` 往上爬 |
| 某个定义集合该在哪些块放 `phi` | `ForwardIDFCalculator` | `DefBlocks` + 可选 `LiveInBlocks` + `DominatorTree` |
| 我要完整打印每个块的 frontier | `DominanceFrontier` | `Frontiers` 映射，但它在 LLVM 14 已被标为 deprecated |

所以如果把一句话压到最短，可以这样记：

**LLVM 正式实现里，支配问题的底座是 `DominatorTree`；`dominance frontier` 是独立设施；而面向 `phi` 放置的主流做法更接近 `IDFCalculator`。**

---

## 代码生成与优化

这一部分关注“怎么把想法变成合法的 IR”，以及“怎么把生成的 IR 变得更好”。

### IRBuilder 类

`IRBuilder` 是写 LLVM 时最常见、最好用的辅助类。它帮你封装了：

- 当前插入点
- 常见指令构造
- 一些便捷的类型/常量处理
- 某些常用 pattern 的封装

#### IRBuilder 的核心思路

你可以把它理解成一个“带光标的 IR 编辑器”：

- 光标指向当前基本块的某个位置
- 你调用 `CreateXXX()`，就会在当前位置插入对应指令

```cpp
llvm::IRBuilder<> Builder(Context);
Builder.SetInsertPoint(BB);

llvm::Value *Add = Builder.CreateAdd(LHS, RHS, "addtmp");
llvm::Value *CallResult = Builder.CreateCall(CalledFunc, Args, "calltmp");
```

这几行里最常用的参数顺序如下：

- `IRBuilder<>(Context)`
  - `Context` 是它服务的上下文
- `SetInsertPoint(BB)`
  - 后续新建指令要插到哪个基本块
- `CreateAdd(LHS, RHS, "addtmp")`
  - 左操作数
  - 右操作数
  - 结果 SSA 名字
- `CreateCall(CalledFunc, Args, "calltmp")`
  - 被调用者
  - 实参数组
  - 调用结果名字

你可以把 `CreateCall` 的顺序记成：

**“先说调用谁，再说传什么参数，最后说结果起什么 SSA 名。”**

#### 常用方法

- 算术与逻辑
  - `CreateAdd`
  - `CreateSub`
  - `CreateMul`
  - `CreateSDiv`
  - `CreateICmpEQ`
  - `CreateICmpSLT`
- 内存
  - `CreateAlloca`
  - `CreateLoad`
  - `CreateStore`
  - `CreateGEP`
  - `CreateInBoundsGEP`
  - `CreateStructGEP`
- 控制流
  - `CreateBr`
  - `CreateCondBr`
  - `CreateRet`
  - `CreatePHI`
- 调用
  - `CreateCall`
- 选择与转换
  - `CreateSelect`
  - `CreateZExt`
  - `CreateSExt`
  - `CreateBitCast`

#### 一个更完整的 IRBuilder 片段

```cpp
llvm::IRBuilder<> Builder(Context);
Builder.SetInsertPoint(EntryBB);

llvm::AllocaInst *Var = Builder.CreateAlloca(Int32Ty, nullptr, "var");
Builder.CreateStore(llvm::ConstantInt::get(Int32Ty, 42), Var);

llvm::Value *Loaded = Builder.CreateLoad(Int32Ty, Var, "loaded");
llvm::Value *Inc = Builder.CreateAdd(
    Loaded,
    llvm::ConstantInt::get(Int32Ty, 1),
    "inc"
);

Builder.CreateRet(Inc);
```

这段里几个最容易写反的参数是：

- `CreateAlloca(Int32Ty, nullptr, "var")`
  - `Int32Ty`
    - 要分配的元素类型
  - `nullptr`
    - 数组长度
    - 传空表示“只分配 1 个元素”，不是数组
  - `"var"`
    - 这个地址值的名字
- `CreateStore(Value, Ptr)`
  - 顺序一定是“先值，后地址”
  - 所以 `CreateStore(42, Var)` 的含义是“把 42 写到 `Var` 指向的位置”
- `CreateLoad(Ty, Ptr, "loaded")`
  - 第 1 个参数是你想读出的元素类型
  - 第 2 个参数是地址
  - 第 3 个参数是读出来的 SSA 结果名
- `CreateRet(Inc)`
  - 返回哪个值

很多初学者最容易混淆的正是：

- `CreateLoad`：先写类型，再写地址
- `CreateStore`：先写要存的值，再写地址

#### 用 `alloca / load / store` 例子把“值”和“地址”分开看

很多人第一次写这几个 API 时，脑子里很容易把：

- “变量本身”
- “变量地址”
- “从地址里读出来的值”

混成一团。

先看一个最小例子：

```cpp
llvm::AllocaInst *A = Builder.CreateAlloca(Int32Ty, nullptr, "A");
llvm::AllocaInst *B = Builder.CreateAlloca(Int32Ty, nullptr, "B");

llvm::Value *AValue = Builder.CreateLoad(Int32Ty, A, "a.val");
Builder.CreateStore(AValue, B);
```

在 LLVM 14 文本 IR 里，它大致会变成：

```llvm
%A = alloca i32, align 4
%B = alloca i32, align 4
%a.val = load i32, i32* %A, align 4
store i32 %a.val, i32* %B, align 4
```

如果是 LLVM 15+ 的不透明指针风格，更可能看到：

```llvm
%A = alloca i32, align 4
%B = alloca i32, align 4
%a.val = load i32, ptr %A, align 4
store i32 %a.val, ptr %B, align 4
```

这里最关键的是把四个东西彻底分开：

| 名字 | 它是什么 | 类型上怎么理解 |
| --- | --- | --- |
| `%A` | 栈上对象的地址值 | 指针类型：LLVM 14 常见 `i32*`，LLVM 15+ 常见 `ptr` |
| `%B` | 另一个栈上对象的地址值 | 同样是指针类型 |
| `%a.val` | 从 `%A` 指向地址里读出来的内容 | 普通 `i32` 值 |
| `i32` / `ptr` / `i32*` | 类型信息 | 不是额外的 SSA 值，而是打印 IR 时附着在值旁边的类型描述 |

也就是说：

- `A`
  - 是地址
- `AValue`
  - 是从这个地址里读出来的内容
- `B`
  - 也是地址

因此：

- `CreateLoad(Int32Ty, A, "a.val")`
  - 含义是“把 `A` 当地址，从里面读一个 `i32` 出来”
- `CreateStore(AValue, B)`
  - 含义是“把普通值 `AValue` 写到地址 `B` 里”

这也是为什么：

- `CreateLoad` 的“地址参数”是第二个参数
- `CreateStore` 的“地址参数”是第二个参数
- 但 `CreateStore` 的第一个参数不是地址，而是“要写进去的值”

如果你想写“把常量 123 写到 `B` 里”，对应就是：

```cpp
Builder.CreateStore(llvm::ConstantInt::get(Int32Ty, 123), B);
```

#### `ptr %p`、`i32* %p` 到底是不是 operand 本身

从文本 IR 阅读角度，你会看到：

- `load i32, i32* %p`
- `load i32, ptr %p`

但从 LLVM 对象模型角度，operand 存的是：

- `%p` 这个 `Value*`

而：

- `i32*` 或 `ptr`
  - 是这个 `Value` 的类型信息
  - 不是和 `%p` 并列再存一份的独立 operand 对象

所以更准确地说：

- 文本 IR 里的 `ptr %p`
  - 是“类型 + 值”的打印形式
- 底层 operand 里真正挂着的是 `%p` 这个值

#### `getPointerOperand()` / `getValueOperand()` 本质上在取什么

这几个访问器非常容易让人误会成“是不是去某条 use-def 链里搜索了一个指针”。  
其实不是。它们更接近：

**“按照这类指令预先规定好的 operand 槽位，直接把那个位置的值取出来。”**

在 LLVM 14 里：

- `LoadInst::getPointerOperand()`
  - 本质上就是 `getOperand(0)`
- `StoreInst::getValueOperand()`
  - 本质上就是 `getOperand(0)`
- `StoreInst::getPointerOperand()`
  - 本质上就是 `getOperand(1)`

所以：

```llvm
%x = load i32, i32* %p
```

这里：

- `load->getPointerOperand()`
  - 取到的是 `%p`

而：

```llvm
store i32 %x, i32* %p
```

这里：

- `store->getValueOperand()`
  - 取到的是 `%x`
- `store->getPointerOperand()`
  - 取到的是 `%p`

这说明一个非常重要的设计点：

- LLVM 不是根据“这个 operand 看起来像不像指针”去猜地址参数
- 而是由每种指令的格式约定好“哪个下标位置是地址、哪个下标位置是值”

#### `getOperand(i)`、`getOperandUse(i)`、`users()` 三者不要混

它们分别站在不同视角上：

| API | 站在哪一侧看 | 你拿到的是什么 |
| --- | --- | --- |
| `getOperand(i)` | 当前这条 `User/Instruction` 内部 | 第 `i` 个 operand 对应的 `Value*` |
| `getOperandUse(i)` | 当前这条 `User/Instruction` 内部 | 第 `i` 个 operand 对应的 `Use` |
| `users()` | 某个 `Value` 的反向 use-list | 哪些 `User` 正在使用这个值 |

所以：

- `load->getPointerOperand()`
  - 是在 `load` 自己内部读 operand 槽位
- `alloca.users()`
  - 才是沿 `alloca` 的 use-list 反查“谁用了我”

如果你把这两个动作分开，很多之前看起来很绕的代码就会瞬间清楚：

- `alloca.users()`
  - 先找到哪些指令引用了这个 `alloca`
- `load->getPointerOperand() == &alloca`
  - 再确认这条 `load` 的地址操作数确实就是这个 `alloca`

这类写法经常就出现在“判断某个 `alloca` 能不能做 `mem2reg` 提升”的代码里：  
先沿 `alloca.users()` 看它到底被哪些指令使用，再逐个排除“地址逃逸”“间接访问”“`volatile` 访问”“聚合类型访问”这些不可提升情形。

#### `CreateCondBr` 等控制流 API 的内部运行机制

很多人第一次写 LLVM 时，会把 `CreateCondBr` 理解成“执行一次 if 跳转”。  
但从内部实现上看，它做的事情其实更朴素：

- 构造一条 terminator instruction
- 把它插入到 `IRBuilder` 当前插入点
- 用这条 terminator 上记录的目标块关系，隐式形成 CFG

从 `llvm/IR/IRBuilder.h` 看，`CreateBr` / `CreateCondBr` / `CreateSwitch` 的主体逻辑大致可以理解成：

```cpp
BranchInst *CreateBr(BasicBlock *Dest) {
  return Insert(BranchInst::Create(Dest));
}

BranchInst *CreateCondBr(Value *Cond, BasicBlock *True, BasicBlock *False) {
  return Insert(BranchInst::Create(True, False, Cond));
}

SwitchInst *CreateSwitch(Value *V, BasicBlock *DefaultDest, unsigned NumCases) {
  return Insert(SwitchInst::Create(V, DefaultDest, NumCases));
}
```

也就是说，这类 API 的本质不是“维护一张额外的控制流图”，而是：

- 先创建具体的控制流指令对象
  - `CreateBr` 对应 `BranchInst`
  - `CreateCondBr` 对应条件 `BranchInst`
  - `CreateSwitch` 对应 `SwitchInst`
  - `CreateRet` 对应 `ReturnInst`
- 再把它插入当前基本块
- 后续所有 CFG 分析，都是通过“读基本块末尾的 terminator”推导出来的

这背后有个非常重要的结构事实：

- `BasicBlock` 本身也是 `Value`
- 它的 IR 类型是 `label`
- 所以分支指令可以把目标块当作自己的操作数来保存

换句话说，LLVM 里的“边”不是单独存成一张图，而是挂在 terminator instruction 身上的：

- `br label %merge`
  - 当前块只有 1 个 successor
- `br i1 %cond, label %then, label %else`
  - 当前块有 2 个 successor
- `switch i32 %x, label %default [...]`
  - 当前块有多个 successor

#### terminator 一旦插入，当前块就封口了

这是 `CreateCondBr` 这类 API 最容易让人“以为 builder 会替我做更多事”的地方。

- `CreateBr`
- `CreateCondBr`
- `CreateRet`
- `CreateSwitch`

它们插进去之后，当前 `BasicBlock` 就已经有 terminator 了。  
这意味着：

- 这个块的顺序执行路径已经结束
- 你不应该再往这个块尾部继续插普通指令
- `IRBuilder` 也**不会**自动帮你把插入点切到 `ThenBB` / `ElseBB` / `MergeBB`

所以你在写：

```cpp
Builder.CreateCondBr(Cond, ThenBB, ElseBB);
```

之后，通常都要马上显式做下一步：

```cpp
Builder.SetInsertPoint(ThenBB);
```

或者：

```cpp
Builder.SetInsertPoint(ElseBB);
```

这是因为 `IRBuilder` 维护的只是“当前写入位置”，不是“解释器程序计数器”。

你可以把它理解成：

- `CreateCondBr(...)`
  - 是在当前块末尾写下“以后运行到这里时，按条件跳到哪”
- `SetInsertPoint(...)`
  - 是告诉前端“我接下来要继续往哪个块里生成代码”

这两件事看起来相关，但其实是两层完全不同的含义。

#### `CreateCondBr` 对条件和值的要求

`CreateCondBr` 的第一个参数必须是布尔条件值，通常就是一个 `i1`：

```cpp
llvm::Value *Cond = Builder.CreateICmpSGT(A, B, "cond");
Builder.CreateCondBr(Cond, ThenBB, ElseBB);
```

也就是说，前端通常要先：

- 生成比较指令
- 得到一个 `i1` 条件
- 再把这个条件交给 `CreateCondBr`

不能直接把一个普通 `i32` 当条件塞进去期待 LLVM 帮你自动转换。  
在 LLVM IR 层，条件跳转和“算出条件值”是两步。

#### `CreatePHI` 为什么总和控制流汇合绑在一起

`CreatePHI` 自己不是 terminator，但它和 `CreateCondBr` / `CreateBr` 经常成套出现，因为它负责处理“多条路径汇合后这个值到底是谁”。

最经典的模式就是：

1. `CreateCondBr` 把控制流从 `entry` 分到 `then` / `else`
2. `then` 和 `else` 各自用 `CreateBr` 跳到 `merge`
3. `merge` 块开头创建 `PHI`
4. `PHI` 根据“来自哪个前驱块”选不同的值

```cpp
Builder.SetInsertPoint(MergeBB);
llvm::PHINode *Result = Builder.CreatePHI(Int32Ty, 2, "result");
Result->addIncoming(A, ThenBB);
Result->addIncoming(B, ElseBB);
```

这里有几个非常关键的内部约束：

- `CreatePHI(Int32Ty, 2, "result")`
  - 这里的 `2` 是“预留容量提示”
  - 不是语义上的硬上限
- `addIncoming(Value, PredBB)`
  - 绑定的是“某个前驱块过来时应该选哪个值”
  - 不是单纯往数组里 push 一个值
- `PHI` 节点必须出现在基本块开头
  - 在 LLVM IR 里，所有 `phi` 都要排在该块其他普通指令之前
- 如果你后面改了 CFG
  - 比如删掉前驱块、改了跳转目标、拆了块
  - 那么相关 `PHI` 也要同步更新

所以 `PHI` 其实是在值层面“读取 CFG”：

- `CreateCondBr` / `CreateBr` 决定控制流边怎么走
- `PHI` 决定不同边流入同一个块时，SSA 值该怎么合并

#### `CreateSwitch` 和 `CreateRet` 可以放到同一心智模型里

如果你把控制流 API 都放到“terminator 负责定义当前块出口”这个框架里，它们就很好记：

| API | 底层指令 | successor 数量 | 作用 |
|---|---|---:|---|
| `CreateBr` | `BranchInst` | 1 | 无条件跳转到一个块 |
| `CreateCondBr` | `BranchInst` | 2 | 按条件跳到真/假两个块 |
| `CreateSwitch` | `SwitchInst` | 1 + case 数量 | 多路分发 |
| `CreateRet` | `ReturnInst` | 0 | 从函数返回 |

其中 `CreateSwitch(Value, DefaultDest, NumCases)` 里：

- `Value`
  - 被分派的值
- `DefaultDest`
  - 没匹配到 case 时跳转到哪里
- `NumCases`
  - 只是预留容量提示，方便内部少做几次扩容

所以 `CreateSwitch` 和 `CreateCondBr` 的差别，本质不是“一个高级一个低级”，而是：

- 前者创建多 successor 的 terminator
- 后者创建两个 successor 的 terminator

#### 生成 `if` / `while` 时，内部真正发生的事情

无论你写的是 `if`、`while` 还是短路逻辑，内部都可以还原成同一套动作：

1. 先创建若干 `BasicBlock`
2. 在当前块里生成条件值
3. 插入一个 terminator，把当前块的出口定下来
4. 切换 `IRBuilder` 插入点，分别去填各个后继块
5. 如果有汇合点，就在汇合块头部补 `PHI`

以 `while` 为例，常见骨架通常是：

- `entry -> cond`
- `cond -> body` 或 `exit`
- `body -> cond`

而内部关键点永远是这几个：

- 控制流边靠 terminator 建立
- builder 插入点要手动切换
- 汇合值靠 `PHI` 表达
- 每个块最终都必须有 terminator

如果你把这四件事想清楚，`CreateCondBr` 就不会再像一个“黑盒 API”，而更像：

**“在当前块末尾写下一条带后继块引用的终结指令。”**

#### `CreateGEP` / `CreateInBoundsGEP` / `CreateStructGEP` 到底怎么分

这一组 API 是很多前端最常写、也最容易写晕的部分。  
一句话先记住：

**GEP 只负责“算地址”，不负责“取值”。**

也就是说：

- `CreateStructGEP(...)` 得到的是“字段地址”
- `CreateInBoundsGEP(...)` 得到的是“元素地址”
- 真正要读出内容，还要再接一个 `CreateLoad(...)`

最常见的三种情况可以这样分：

1. **结构体字段寻址**
   - 优先用 `CreateStructGEP`
   - 因为字段索引就是固定的整数槽位
2. **数组元素寻址**
   - 通常用 `CreateInBoundsGEP`
   - 常见索引形式是 `{0, index}`
3. **普通指针做下标偏移**
   - 也常用 `CreateInBoundsGEP`
   - 但这时一般是“元素类型 + 基指针 + 单个 index”

#### `CreateStructGEP`

它最适合“我已经明确知道这是某个 `StructType*`，我要取第几个字段”的情况。

```cpp
llvm::Value *FieldAddr = Builder.CreateStructGEP(
    WorkerTy,   // 结构体类型
    WorkerPtr,  // 指向结构体对象的指针
    2,          // 第 3 个字段
    "c.addr"
);

llvm::Value *FieldVal = Builder.CreateLoad(Int32Ty, FieldAddr, "c");
```

可以把它理解成：

**“从一个结构体对象地址出发，按字段编号向下走一步。”**

如果是嵌套结构体或继承布局，常见写法是连续做多次：

```cpp
llvm::Value *BaseAddr = Builder.CreateStructGEP(WorkerTy, WorkerPtr, 0, "base.addr");
llvm::Value *AAddr = Builder.CreateStructGEP(AbstractBaseTy, BaseAddr, 1, "a.addr");
```

这和你项目里处理成员访问、继承字段访问的方式是一致的。  
在 [CodeGen/CodeGen.cpp](/home/zeke/data/project/llvm_C++/CodeGen/CodeGen.cpp) 里，字段路径就是靠连续的 `CreateStructGEP` 走出来的。

#### `CreateInBoundsGEP`

这个 API 更通用，常用于数组、指针偏移、字符串、线性元素访问。

如果你有一个真实数组对象地址，例如 `[10 x i32]*`，典型写法是：

```cpp
llvm::Value *Zero = Builder.getInt32(0);
llvm::Value *ElemAddr = Builder.CreateInBoundsGEP(
    ArrayTy,        // [10 x i32]
    ArrayPtr,       // 指向整个数组对象
    {Zero, Index},  // 先进数组对象，再进第 Index 个元素
    "elem.addr"
);
```

为什么这里是 `{0, Index}`？

- 第一个 `0`：从“数组对象本身”进入它的第 0 个实例
- 第二个 `Index`：进入数组里的第 `Index` 个元素

如果你手里已经是“元素指针”，例如 `i32*`，那通常就是单级偏移：

```cpp
llvm::Value *ElemAddr = Builder.CreateInBoundsGEP(
    Int32Ty,  // 元素类型
    BasePtr,  // i32*
    Index,
    "elem.addr"
);
```

这个可以近似理解成 C 里的：

```c
BasePtr + Index
```

#### `CreateGEP` 和 `CreateInBoundsGEP` 的区别

- `CreateGEP`
  - 更通用
  - 不额外声明“这个偏移一定仍落在同一个已知对象边界内”
- `CreateInBoundsGEP`
  - 语义更强
  - 告诉 LLVM：这个地址计算保持在对象合法边界语义内
  - 优化器更容易利用这个信息

实践里，如果你的地址计算确实是“同一对象内部合法寻址”，通常优先用 `CreateInBoundsGEP`。

#### 一个最容易踩坑的点：GEP 不会自动 load

很多人第一次写成员访问会下意识把它当成“取字段值”。

实际上：

```cpp
llvm::Value *FieldAddr = Builder.CreateStructGEP(WorkerTy, WorkerPtr, 2, "c.addr");
```

这里得到的是：

- `FieldAddr`
- 类型是“指向字段的指针”

如果你真正想要字段值，还要再来一句：

```cpp
llvm::Value *FieldVal = Builder.CreateLoad(Int32Ty, FieldAddr, "c");
```

也就是：

- `GEP` 负责地址计算
- `Load` 负责读值
- `Store` 负责写值

#### 前端里最常见的 4 种组合模式

1. **结构体字段读取**

```cpp
llvm::Value *FieldAddr = Builder.CreateStructGEP(StructTy, ObjPtr, FieldIndex, "field.addr");
llvm::Value *FieldVal = Builder.CreateLoad(FieldTy, FieldAddr, "field");
```

2. **结构体字段写入**

```cpp
llvm::Value *FieldAddr = Builder.CreateStructGEP(StructTy, ObjPtr, FieldIndex, "field.addr");
Builder.CreateStore(NewValue, FieldAddr);
```

3. **数组元素读取**

```cpp
llvm::Value *ElemAddr = Builder.CreateInBoundsGEP(ArrayTy, ArrayPtr, {Zero, Index}, "elem.addr");
llvm::Value *ElemVal = Builder.CreateLoad(ElemTy, ElemAddr, "elem");
```

4. **指针下标读取**

```cpp
llvm::Value *ElemAddr = Builder.CreateInBoundsGEP(ElemTy, BasePtr, Index, "elem.addr");
llvm::Value *ElemVal = Builder.CreateLoad(ElemTy, ElemAddr, "elem");
```

#### LLVM 15+ 不透明指针下更要显式传类型

这也是为什么较新的代码里你会看到：

- `CreateLoad(Int32Ty, Ptr, ...)`
- `CreateInBoundsGEP(ArrayTy, BaseAddr, {...}, ...)`
- `CreateStructGEP(StructTy, BaseAddr, Index, ...)`

因为在不透明指针模式下，指针本身常常只是 `ptr`，元素类型需要你显式告诉 LLVM。

#### 插入点管理是大坑高发区

如果你在生成 `if/else`、循环、短路逻辑时频繁切换基本块，建议关注插入点是否正确。一个常见习惯是：

```cpp
llvm::IRBuilderBase::InsertPointGuard Guard(Builder);
```

它可以在离开当前作用域时自动恢复插入点，减少“把指令插到了错误基本块里”的问题。

#### `alloca` 应该放在哪

在多数前端实践中：

- 局部变量的 `alloca` 通常放到函数入口块
- 这样便于后续 `mem2reg` 等 Pass 识别和提升

如果你把 `alloca` 散落在复杂控制流里，虽然有时也是合法的，但通常不利于优化，也更容易引入理解成本。

### 验证与打印 IR

生成 IR 之后，**第一时间验证** 是非常重要的习惯。

```cpp
llvm::verifyFunction(*F);
llvm::verifyModule(*TheModule);
TheModule->print(llvm::outs(), nullptr);
```

建议把这几件事当成开发中的固定步骤：

1. 生成一个函数后先 `verifyFunction`
2. 所有函数生成完后再 `verifyModule`
3. 打印 `.ll` 看看输出是不是符合你的预期

### Pass 框架

Pass 的作用是对 IR 做分析或变换，但如果只把它理解成“一个优化函数”，通常还是不够。更准确地说：

- **Pass** 是一个“作用在某种 IR 单元上的处理步骤”
- **PassManager** 是“负责调度这些步骤的人”
- **Analysis** 是“给 Pass 提供上下文信息的缓存结果”
- **IR Unit** 是“Pass 当前处理的对象粒度”，例如 `Module`、`Function`、`Loop`

如果把 Pass 框架只记成一句话，可以记成：

**Pass 框架 = 在某个 IR 粒度上，按顺序调度分析与变换，并维护分析结果失效关系的系统。**

常见目的包括：

- 常量折叠
- 死代码删除
- 公共子表达式消除
- 内联
- 控制流简化
- 寄存器提升

#### 先建立一个最重要的心智模型

LLVM 里的 IR 是分层的：

```text
Module
└── Function
    └── BasicBlock
        └── Instruction
```

Pass 也是按这个层次组织的。也就是说，一个 Pass 不一定直接对整个模块工作，它可能只负责：

- 看一个 `Module`
- 看一个 `Function`
- 看一个 `Loop`

这就是为什么你会看到 `ModulePassManager`、`FunctionPassManager`、`LoopAnalysisManager` 这类名字。  
它们本质上都在回答同一个问题：

**“这个 Pass 是对哪一层 IR 运行的？”**

#### Pass、Analysis、PassManager 三者是什么关系

这三者最容易混淆，最好分开理解。

1. **Pass**
   真正干活的对象。它可能只是分析 IR，也可能会修改 IR。
2. **Analysis**
   给 Pass 提供辅助信息，例如支配树、循环信息、别名分析、目标信息。
3. **PassManager**
   负责按顺序运行 Pass，并决定分析结果能不能复用、哪些需要失效重算。

可以把它想成：

```text
PassManager
  ├── 调度 Pass A
  ├── 调度 Pass B
  ├── 维护 Analysis Cache
  └── 在 IR 被修改后让相关 Analysis 失效
```

也就是说，PassManager 不是“优化本身”，它更像“优化流水线的调度器”。

#### Analysis Pass 和 Transform Pass 的区别

- **Analysis Pass**
  主要目的是“计算信息”，例如支配树、循环结构、调用图，不一定改 IR。
- **Transform Pass**
  主要目的是“改 IR”，例如 `mem2reg`、`instcombine`、`simplifycfg`。

很多变换 Pass 在运行时会依赖分析结果。  
例如一个优化 Pass 可能会先查询支配树，再安全地删除或重写某些指令。

所以你可以把 LLVM Pass 框架看成：

```text
先拿分析结果
-> 根据分析结果修改 IR
-> 告诉框架哪些分析结果还有效
```

#### Legacy PassManager 与 New PassManager

这一点必须说明清楚，因为很多旧教程和新教程写法差异很大，而你的项目里这两种风格都会碰到。

- **Legacy PM**
  - 老教程里很常见
  - 类层次围绕 `Pass`、`FunctionPass`、`ModulePass`、`legacy::PassManager`、`legacy::FunctionPassManager`
  - 很多旧版本示例、部分后端路径、历史代码仍然使用它
- **New PM**
  - 现在更推荐
  - 类层次围绕 `PassBuilder`、`ModulePassManager`、`FunctionPassManager`、各类 `AnalysisManager`
  - 更明确地建模了“分析缓存”和“失效传播”

如果你是新项目，建议优先学习 **New PassManager**。  
但如果你正在读 LLVM 14 左右的旧代码、教材代码、或者像你这个仓库一样为了调试清晰而直接使用已有工厂函数，那么 **Legacy PM 仍然非常值得懂**。

#### Legacy PM 的内部结构和类关系

Legacy 风格可以粗略理解成下面这样：

```text
Pass
├── ModulePass
├── FunctionPass
├── LoopPass
└── ...

legacy::PassManager
└── 负责在 Module 粒度上调度 Pass

legacy::FunctionPassManager
└── 负责在 Function 粒度上调度 FunctionPass
```

如果一个 Pass 是 `FunctionPass`，它的典型运行方式就是：

```text
给定一个 Module
-> PassManager 遍历 Module 中每个非声明函数
-> 对每个 Function 调用该 Pass
-> Pass 原地修改这个 Function 的 IR
```

这也是为什么 `mem2reg`、`instcombine`、`gvn` 这一类常见中层优化，经常可以用 `legacy::FunctionPassManager` 驱动。

#### New PM 的内部结构和类关系

New PM 的设计更“显式”，它把“运行哪个粒度的 Pass”和“缓存哪个粒度的分析”都拆开了：

```text
PassBuilder
├── 负责帮你组装默认优化管线
├── 注册分析
└── 连接各层 AnalysisManager

Analysis Managers
├── LoopAnalysisManager
├── FunctionAnalysisManager
├── CGSCCAnalysisManager
└── ModuleAnalysisManager

Pass Managers
├── LoopPassManager
├── FunctionPassManager
├── CGSCCPassManager
└── ModulePassManager
```

它们之间的关系不是“谁继承谁”那么简单，而是“按 IR 层级嵌套”：

```text
ModulePassManager
  └── 通过 adaptor 可以调度 FunctionPassManager
        └── 再通过 adaptor 可以调度 LoopPassManager
```

也就是说，New PM 允许你把“小粒度 Pass 管线”嵌进“大粒度 Pass 管线”。

一个很典型的写法是：

```cpp
llvm::FunctionPassManager FPM;
FPM.addPass(llvm::InstCombinePass());
FPM.addPass(llvm::ReassociatePass());

llvm::ModulePassManager MPM;
MPM.addPass(llvm::createModuleToFunctionPassAdaptor(std::move(FPM)));
```

这里的含义不是“函数 Pass 直接能跑模块”，而是：

- `ModulePassManager` 负责拿到整个 `Module`
- adaptor 负责把模块拆成一个个 `Function`
- `FunctionPassManager` 再对每个函数运行自己的 Pass 序列

#### New PM 为什么要有这么多 AnalysisManager

这是 New PM 里最容易让人觉得“类太多”的地方，但背后逻辑其实很统一。

因为不同分析结果依附在不同 IR 单元上：

- 循环分析结果依附在 `Loop`
- 支配树通常依附在 `Function`
- 某些全局信息依附在 `Module`

所以 New PM 不是用一个大而全的“万能分析缓存”，而是每一层一个 AnalysisManager。  
`PassBuilder::crossRegisterProxies(...)` 的作用，就是把这些不同层级的分析管理器连接起来，让失效信息可以跨层传播。

你可以把它理解成：

```text
某个 FunctionPass 改了函数 IR
-> Function 级分析可能失效
-> 某些更高层依赖这个函数状态的分析也可能需要同步失效
```

这就是 New PM 比 Legacy PM 更系统化的地方。

#### Legacy PM 示例

```cpp
llvm::legacy::PassManager PM;
PM.add(llvm::createPromoteMemoryToRegisterPass());
PM.add(llvm::createInstructionCombiningPass());
PM.add(llvm::createReassociatePass());
PM.run(*TheModule);
```

这个写法的特点是简单直接，但隐藏了很多分析缓存和失效细节。  
在教学、小工具、旧项目里仍然很常见。

#### New PM 示例

```cpp
llvm::LoopAnalysisManager LAM;
llvm::FunctionAnalysisManager FAM;
llvm::CGSCCAnalysisManager CGAM;
llvm::ModuleAnalysisManager MAM;

llvm::PassBuilder PB;
PB.registerModuleAnalyses(MAM);
PB.registerCGSCCAnalyses(CGAM);
PB.registerFunctionAnalyses(FAM);
PB.registerLoopAnalyses(LAM);
PB.crossRegisterProxies(LAM, FAM, CGAM, MAM);

llvm::ModulePassManager MPM =
    PB.buildPerModuleDefaultPipeline(llvm::OptimizationLevel::O2);

MPM.run(*TheModule, MAM);
```

这段代码背后的真实逻辑是：

1. 创建各层分析管理器
2. 用 `PassBuilder` 注册 LLVM 内建分析
3. 让不同层的分析管理器互相知道对方
4. 构造默认的 `O2` 模块级优化管线
5. 在整个模块上运行该管线

#### 自定义 New PM Pass 的最小骨架

```cpp
class MyFunctionPass : public llvm::PassInfoMixin<MyFunctionPass> {
public:
    llvm::PreservedAnalyses run(
        llvm::Function &F,
        llvm::FunctionAnalysisManager &AM
    ) {
        bool Changed = false;

        for (llvm::BasicBlock &BB : F) {
            for (llvm::Instruction &I : BB) {
                (void)I;
            }
        }

        return Changed
            ? llvm::PreservedAnalyses::none()
            : llvm::PreservedAnalyses::all();
    }
};
```

这个骨架至少传达了四件关键事情：

- 这是一个 **Function 粒度** 的 Pass
- 入口是 `run(Function&, FunctionAnalysisManager&)`
- Pass 可以通过 `AM` 查询函数级分析
- 你需要返回 `PreservedAnalyses` 告诉框架哪些分析结果还能继续复用

其中最后一点非常关键：

- `PreservedAnalyses::all()` 表示“我没改坏任何分析依赖的信息”
- `PreservedAnalyses::none()` 表示“保守起见，全部视为失效”

在真正复杂的 Pass 里，你通常不会只返回这两个极端值，而是会精细声明“哪些分析仍然有效”。

#### 本项目里的 Pass 框架是怎么实现的

你这个仓库现在也没有直接使用 `PassBuilder + buildPerModuleDefaultPipeline(O2)` 那条“默认 O2 大管线”。  
它采用的是另一种更便于教学和调试的实现：**基于 New PassManager 手工维护一条函数级优化序列，并在每一轮 Pass 之后立刻保存快照。**

如果你前面看各种类名看晕了，先只记住下面这句：

**你的项目并不是“直接把一个 Pass 跑在代码上”，而是先由项目代码搭一层调度框架，再由 LLVM 的 PassManager 帮你真正执行每个优化。**

#### 先分清楚：哪些是你项目自己的，哪些是 LLVM 自带的

这一步非常重要，因为很多人看不懂，就是因为把“项目里的调度代码”和“LLVM 框架类”混成了一团。

可以先分成三层：

```text
第 1 层：你的项目代码
  - main.cpp
  - CodeGen::optimizeModule(...)
  - runFunctionPass(...)
  - FunctionPassSpec
  - writeIRSnapshot / writeUseDefSnapshot / writeCFGSnapshot

第 2 层：LLVM Pass 框架
  - PassBuilder
  - ModulePassManager
  - FunctionPassManager
  - ModuleAnalysisManager
  - FunctionAnalysisManager
  - LoopAnalysisManager
  - CGSCCAnalysisManager
  - createModuleToFunctionPassAdaptor(...)

第 3 层：真正被处理的数据
  - Module
  - Function
  - BasicBlock
  - Instruction
```

这三层的关系可以用一句很直白的话概括：

- **项目代码** 决定“我要按什么顺序跑哪些优化”
- **LLVM Pass 框架** 负责“真正把这些优化调度起来”
- **IR 对象** 是“被优化的东西”

#### 再分清楚：每个类到底扮演什么角色

下面这张表建议你反复看几次，因为它基本就是这块的“角色表”：

| 名字 | 它是什么 | 它负责什么 | 你可以怎么理解 |
| --- | --- | --- | --- |
| `FunctionPassSpec` | 项目自定义结构体 | 描述“这一轮要跑哪个 pass” | 一张任务清单的一项 |
| `CodeGen::optimizeModule(...)` | 项目自定义函数 | 按顺序驱动整条优化流水线 | 总调度器 |
| `runFunctionPass(...)` | 项目自定义函数 | 搭建一轮 New PM 执行环境 | 一轮优化的执行器 |
| `PassBuilder` | LLVM 类 | 注册分析、连接不同层的 AnalysisManager | 框架初始化器 |
| `FunctionPassManager` | LLVM 类 | 保存“函数级 pass 的列表” | 函数优化队列 |
| `ModulePassManager` | LLVM 类 | 保存“模块级 pass 的列表”并提供总入口 | 模块入口调度器 |
| `createModuleToFunctionPassAdaptor(...)` | LLVM 提供的适配器 | 把函数级 pass 包成模块级入口 | 翻译器 / 桥接器 |
| `FunctionAnalysisManager` | LLVM 类 | 缓存函数级分析结果 | 函数分析缓存 |
| `ModuleAnalysisManager` | LLVM 类 | 缓存模块级分析结果 | 模块分析缓存 |
| `PromotePass`、`InstCombinePass` 等 | LLVM 自带 Pass 类 | 真正执行 `mem2reg`、`instcombine` 等优化 | 真正干活的人 |

看到这里，你可以先建立一个最关键的区分：

- `PromotePass`、`GVNPass` 这些是 **优化算法本身**
- `FunctionPassManager`、`ModulePassManager` 这些是 **管理这些优化算法的人**
- `CodeGen::optimizeModule(...)` 是 **你项目用来组织这一切的外层逻辑**

#### 谁调用谁：看这张关系图

如果只看类名，很难形成画面。换成“调用关系图”就容易多了：

```text
main.cpp
  -> CodeGen::optimizeModule(...)
      -> 读取项目里定义的 pass 列表(FunctionPassSpec)
      -> 对列表里的每一项：
           -> runFunctionPass(module, configurePass)
               -> 创建 AnalysisManagers
               -> 创建 PassBuilder
               -> 创建 FunctionPassManager
               -> 把当前 pass 加进 FPM
               -> 创建 ModulePassManager
               -> 用 adaptor 把 FPM 挂到 MPM 上
               -> MPM.run(module, MAM)
                    -> adaptor 遍历 module 里的每个 function
                    -> FPM 对每个 function 运行当前 pass
      -> verifyModule(...)
      -> 写快照
```

把它再压缩成一句话，就是：

**`optimizeModule` 负责“选 pass”，`runFunctionPass` 负责“搭框架”，`ModulePassManager` 负责“从 module 入口启动”，`FunctionPassManager` 负责“对每个 function 真正执行 pass”。**

#### 为什么明明是函数级 Pass，却还要有 `ModulePassManager`

这是最常见的卡点之一。

你当前的优化，例如：

- `mem2reg`
- `instcombine`
- `gvn`
- `simplifycfg`

它们都是 **函数级 pass**。  
也就是说，它们真正处理的对象是 `Function`，不是整个 `Module`。

但是你手里一开始拿到的是整个模块 `Module`，而不是单个函数。  
所以就需要一个“桥”：

```text
Module
  --(ModulePassManager 作为总入口)-->
  adaptor
  --(把 Module 拆成一个个 Function)-->
  FunctionPassManager
  --(对每个 Function 跑 pass)-->
  PromotePass / InstCombinePass / GVNPass / ...
```

`createModuleToFunctionPassAdaptor(...)` 干的就是这件事。  
它本质上不是优化本身，而是一个“转接头”。

所以这里不要把它理解成“多了一层没必要的包装”，而要理解成：

**New PM 规定最终入口必须在某个 pass manager 上运行，而你的 pass 是函数级的，所以必须先把函数级队列包装成模块级入口。**

#### `PassBuilder` 到底在干嘛，为什么看起来像“什么也没做”

这也是一个很容易让人困惑的点。

很多人看到：

```cpp
PassBuilder PB;
PB.registerModuleAnalyses(MAM);
PB.registerFunctionAnalyses(FAM);
...
```

会觉得：“它又没有直接优化 IR，为什么一定要有？”

原因是 `PassBuilder` 不是来“执行优化”的，而是来“把 Pass 框架搭起来”的。  
它主要做两件事：

1. 把 LLVM 内建的分析注册到各层 `AnalysisManager`
2. 把不同层级的分析管理器连接起来，让失效信息能传播

所以它更像：

- 框架装配器
- 分析系统初始化器

而不是“优化器本体”。

#### `AnalysisManager` 又是干嘛的，为什么有四个

很多人第一次看到这四个类会直接崩：

- `LoopAnalysisManager`
- `FunctionAnalysisManager`
- `CGSCCAnalysisManager`
- `ModuleAnalysisManager`

其实你先不用管 `CGSCC` 这个名字多陌生，只要记住一个原则：

**分析结果是分层缓存的。哪个层级的数据，放在哪个层级的 AnalysisManager 里。**

比如：

- 一个函数的支配树，属于函数级分析，所以归 `FunctionAnalysisManager`
- 一个模块级的整体信息，归 `ModuleAnalysisManager`

所以不是“故意设计四个类折磨你”，而是因为 LLVM 的 IR 本来就分层，分析缓存也必须跟着分层。

你可以把它想成：

```text
ModuleAnalysisManager
  缓存整个模块的分析结果

FunctionAnalysisManager
  缓存每个函数自己的分析结果

LoopAnalysisManager
  缓存循环层级的分析结果
```

#### 一次 pass 运行时，内部到底发生了什么

这部分如果不讲成“时间线”，确实会很抽象。  
下面就按你项目里“跑一轮 `mem2reg`”来讲：

```text
第 1 步
CodeGen::optimizeModule(...)
  取出当前这一轮的 pass 说明：
  fileTag = "mem2reg"
  displayName = "Promote allocas to SSA"
  configurePass = 往 FPM 里 addPass(PromotePass())

第 2 步
调用 runFunctionPass(module, configurePass)

第 3 步
runFunctionPass 创建：
  - LAM
  - FAM
  - CGAM
  - MAM

第 4 步
创建 PassBuilder，并把各层分析注册进去

第 5 步
创建 FunctionPassManager FPM

第 6 步
调用 configurePass(FPM)
  这一步会把 PromotePass 放进 FPM

第 7 步
创建 ModulePassManager MPM

第 8 步
MPM.addPass(createModuleToFunctionPassAdaptor(std::move(FPM)))
  也就是：把“函数级优化队列”挂到“模块级入口”下面

第 9 步
MPM.run(module, MAM)
  这时真正开始执行

第 10 步
adaptor 遍历 module 中每个非声明函数
  对每个函数调用 FPM

第 11 步
FPM 对当前函数执行 PromotePass
  也就是对这个函数做 mem2reg
  在这一步里，pass 会利用支配信息和 `dominance frontier` 决定哪些汇合块需要插入 `phi`

第 12 步
整轮 pass 跑完后，返回 optimizeModule(...)

第 13 步
verifyModule(...)

第 14 步
写出：
  - 02_after_mem2reg 的 IR 快照
  - 02_after_mem2reg 的 use-def 快照
  - 02_after_mem2reg 的 CFG 快照
```

如果你把这一轮看懂了，后面的 `instcombine`、`gvn`、`dce` 本质上只是“换了一个真正干活的 pass 类”，外层框架是一样的。

#### 用“公司组织结构”打个比方

如果你对类之间的关系还是有点抽象，可以用下面这个比方：

- `CodeGen::optimizeModule(...)`
  - 像项目经理，决定这周先做什么再做什么
- `FunctionPassSpec`
  - 像任务列表中的一张卡片
- `PassBuilder`
  - 像搭建办公系统和权限的人
- `AnalysisManager`
  - 像资料库 / 缓存中心
- `ModulePassManager`
  - 像总部门经理，手里拿的是整个 module
- `createModuleToFunctionPassAdaptor(...)`
  - 像总部门和各小组之间的转接秘书
- `FunctionPassManager`
  - 像函数级小组长，专门安排某个函数上的优化步骤
- `PromotePass`、`GVNPass`
  - 像真正写代码干活的工程师

这个比方虽然不严格，但很适合先建立直觉。

调用链可以概括成：

```text
main.cpp
  -> CodeGen::optimizeModule(...)
      -> 逐个选择一个函数级 New PM Pass
      -> runFunctionPass(Module&, configurePass)
          -> 创建 AnalysisManager / PassBuilder
          -> 创建 FunctionPassManager
          -> 用 createModuleToFunctionPassAdaptor 包成 ModulePassManager
          -> 在整个 module 上运行
      -> verifyModule(...)
      -> 写出 IR / use-def / CFG 快照
```

项目里的相关职责大致如下：

- `CodeGen::optimizeModule(...)`
  - 定义优化顺序
  - 驱动每一轮 Pass
  - 做验证
  - 管理快照文件输出路径
- `runFunctionPass(Module&, configurePass)`
  - 创建 New PM 所需的 `LoopAnalysisManager`、`FunctionAnalysisManager`、`CGSCCAnalysisManager`、`ModuleAnalysisManager`
  - 用 `PassBuilder` 注册分析并连接跨层代理
  - 创建 `FunctionPassManager`
  - 把单个函数级 Pass 加进去
  - 通过 `createModuleToFunctionPassAdaptor(...)` 包成模块级入口
- `writeIRSnapshot(...)`
  - 保存当前模块的 `.ll` 文本快照
- `writeUseDefSnapshot(...)`
  - 保存当前模块的 use-def / def-use 报告
- `writeCFGSnapshot(...)`
  - 保存当前模块的 CFG 报告

#### 本项目中 `optimizeModule` 的实际管线

当前实现里维护了一张 `FunctionPassSpec` 表，每个元素包含三部分信息：

- `fileTag`：用于命名快照文件
- `displayName`：用于日志打印
- `configurePass`：把当前 New PM 函数级 Pass 加入 `FunctionPassManager`

目前的执行顺序是：

1. `mem2reg`
2. `instcombine`
3. `reassociate`
4. `gvn`
5. `simplifycfg`
6. `dce`

也就是先把适合提升的栈变量转成 SSA，再做局部化简、表达式重排、冗余消除、CFG 简化，最后做死代码删除。

这一设计和很多教材里直接 `PM.add(...); PM.add(...); PM.run(...)` 的区别在于：

- 教材示例更紧凑
- 你的项目更强调“每一轮发生了什么变化”

所以它不是一次把整条管线塞进同一个长期复用的默认 PM，而是：

```text
for pass in pipeline:
    创建一套新的 AnalysisManagers
    创建一个新的 FunctionPassManager
    只加入当前这个 New PM function pass
    用 ModuleToFunction adaptor 包装
    跑完整个 module
    verifyModule
    写快照
```

这样做的优点是：

- 非常适合教学和调试
- 每个阶段的 IR 演化清晰可见
- use-def / CFG 报告可以和 Pass 逐轮对应

代价是：

- 不如一次性构建大管线高效
- 每轮都会重建一套 PassManager / AnalysisManager
- 某些分析缓存不能像单次长流水线那样持续复用

但对“理解 LLVM 优化过程”这个目标来说，这个取舍是合理的。

#### 本项目 Pass 流程的实现逻辑

你可以把 `optimizeModule` 理解成以下伪代码：

```cpp
clearAllSnapshotPaths();

for (auto &PassSpec : Pipeline) {
    runFunctionPass(*TheModule, PassSpec.configurePass);

    if (verifyModule(*TheModule, &llvm::errs())) {
        setError(...);
        return false;
    }

    writeIRSnapshot(...);
    writeUseDefSnapshot(...);
    writeCFGSnapshot(...);
}

writeIRSnapshot(..., "99_optimized_ir");
writeUseDefSnapshot(..., "99_optimized_ir");
writeCFGSnapshot(..., "99_optimized_ir");
return true;
```

而 `runFunctionPass(...)` 做的事情则更底层一些：

```cpp
llvm::LoopAnalysisManager LAM;
llvm::FunctionAnalysisManager FAM;
llvm::CGSCCAnalysisManager CGAM;
llvm::ModuleAnalysisManager MAM;

llvm::PassBuilder PB;
PB.registerModuleAnalyses(MAM);
PB.registerCGSCCAnalyses(CGAM);
PB.registerFunctionAnalyses(FAM);
PB.registerLoopAnalyses(LAM);
PB.crossRegisterProxies(LAM, FAM, CGAM, MAM);

llvm::FunctionPassManager FPM;
configurePass(FPM);

llvm::ModulePassManager MPM;
MPM.addPass(llvm::createModuleToFunctionPassAdaptor(std::move(FPM)));
MPM.run(module, MAM);
```

这里每一步都很有含义：

- `LoopAnalysisManager / FunctionAnalysisManager / CGSCCAnalysisManager / ModuleAnalysisManager`
  - 分别管理不同 IR 粒度上的分析结果缓存
- `PassBuilder`
  - 负责注册分析并建立跨层失效传播关系
- `FunctionPassManager`
  - 装下当前这一轮要运行的函数级优化
- `createModuleToFunctionPassAdaptor(...)`
  - 把函数级 Pass 管线包成模块级入口，便于对整个模块运行
- `ModulePassManager::run(module, MAM)`
  - 真正开始执行这一轮 New PM 管线

#### 为什么 `verifyModule` 要放在每轮 Pass 后面

很多同学只在“生成完 IR”后验证一次，但你的项目在每轮 Pass 后都验证一次，这其实是非常好的工程习惯。

原因是：

- 前端生成的 IR 可能有问题
- Pass 运行后理论上也可能暴露之前隐藏的问题
- 如果你在第 6 轮才发现模块非法，就很难知道问题是在第 1 轮还是第 5 轮引入的

而“每轮 Pass 后立刻验证”能把问题快速定位到某个具体阶段。

#### 为什么你的快照文件名是 `02_after_mem2reg` 这种形式

这是项目里这条调试链路的一部分：

- `01_raw_ir`：未经优化的原始 IR
- `02_after_mem2reg`：跑完第一轮 Pass 后的快照
- `03_after_instcombine`
- ...
- `99_optimized_ir`：最终优化结果

这样命名的好处是：

- 排序稳定
- 很容易肉眼对比前后变化
- 可以让 IR / use-def / CFG 三套文件保持同一编号体系

#### 代码生成阶段为什么还会出现 `legacy::PassManager`

除了中层优化，这个项目在输出对象文件/汇编文件时也会创建一个 `legacy::PassManager`。  
这和上面的 New PM 优化链不是同一件事。

这里的逻辑是：

```text
TargetMachine
  -> addPassesToEmitFile(...)
      -> 往 PassManager 里塞入后端代码生成所需 Pass
  -> PassManager.run(module)
      -> 生成汇编或对象文件
```

也就是说：

- `optimizeModule(...)` 负责的是 **基于 New PM 的 IR 中层优化**
- `addPassesToEmitFile(...)` 负责的是 **后端代码生成流水线**

两者都叫 Pass，但所处阶段不同，目的也不同。

#### 什么时候应该自己写 Pass

如果只是做前端原型、小实验、课程作业，常见策略是：

- 先直接生成朴素 IR
- 先用内建优化管线
- 只有当你明确需要特殊变换时，再自己写 Pass

这是因为 LLVM 内建优化已经足够强，很多前端问题不必一开始就靠自定义 Pass 解决。

对你这个仓库来说，更推荐的顺序通常是：

1. 先把 IR 生成正确
2. 先学会读 `mem2reg`、`instcombine`、`simplifycfg` 之后的变化
3. 再考虑是否真的需要自定义 Pass

因为如果连现有 Pass 在做什么都还没看清，太早写自定义 Pass 往往只会把问题复杂化。

---

## 实用工具与API

这一章整理日常最常碰到的“外围但关键”的 API。

### 1. 目标机器（TargetMachine）

如果你要把 LLVM IR 输出为目标文件、汇编或机器码，就会接触 `TargetMachine`。

典型流程：

1. 初始化目标后端
2. 获取目标 triple
3. 查找目标
4. 创建 `TargetMachine`
5. 给 `Module` 设置 `TargetTriple` 和 `DataLayout`
6. 发射对象文件或汇编

```cpp
llvm::InitializeNativeTarget();
llvm::InitializeNativeTargetAsmPrinter();

std::string Error;
std::string TargetTriple = llvm::sys::getDefaultTargetTriple();

TheModule->setTargetTriple(TargetTriple);

auto *Target = llvm::TargetRegistry::lookupTarget(TargetTriple, Error);
if (!Target) {
    llvm::errs() << "lookupTarget failed: " << Error << "\n";
    return;
}

llvm::TargetOptions Options;
auto RM = llvm::Optional<llvm::Reloc::Model>(llvm::Reloc::PIC_);
std::unique_ptr<llvm::TargetMachine> TM(
    Target->createTargetMachine(TargetTriple, "generic", "", Options, RM)
);

TheModule->setDataLayout(TM->createDataLayout());
```

#### 输出对象文件示例

```cpp
std::error_code EC;
llvm::raw_fd_ostream Dest("output.o", EC, llvm::sys::fs::OF_None);
if (EC) {
    llvm::errs() << "open file failed: " << EC.message() << "\n";
    return;
}

llvm::legacy::PassManager PM;
if (TM->addPassesToEmitFile(PM, Dest, nullptr, llvm::CGFT_ObjectFile)) {
    llvm::errs() << "target machine cannot emit object file\n";
    return;
}

PM.run(*TheModule);
Dest.flush();
```

### 2. IR / Bitcode 的读写

这是非常实用的一组 API，常见于：

- 写 IR 工具
- 调试生成结果
- 做离线优化
- 在不同工具之间传递模块

#### 读取 `.ll` / `.bc`

```cpp
#include "llvm/IRReader/IRReader.h"
#include "llvm/Support/SourceMgr.h"

llvm::SMDiagnostic Err;
std::unique_ptr<llvm::Module> M =
    llvm::parseIRFile("input.ll", Err, Context);

if (!M) {
    Err.print("my-tool", llvm::errs());
    return;
}
```

#### 写出 bitcode

```cpp
#include "llvm/Bitcode/BitcodeWriter.h"

std::error_code EC;
llvm::raw_fd_ostream Out("output.bc", EC, llvm::sys::fs::OF_None);
if (EC) {
    llvm::errs() << "open output.bc failed: " << EC.message() << "\n";
    return;
}

llvm::WriteBitcodeToFile(*TheModule, Out);
```

#### 直接打印文本 IR

```cpp
TheModule->print(llvm::outs(), nullptr);
```

### 3. JIT 执行引擎

LLVM 中 JIT 有两套常见世界观：

- **ExecutionEngine / MCJIT**
  - 传统接口
  - 老教程常见
- **ORC JIT / LLJIT**
  - 更现代、功能更强
  - 新项目更推荐

#### 传统 ExecutionEngine 示例

```cpp
std::string ErrStr;
llvm::ExecutionEngine *EE =
    llvm::EngineBuilder(std::move(TheModule))
        .setErrorStr(&ErrStr)
        .create();

if (!EE) {
    llvm::errs() << "create ExecutionEngine failed: " << ErrStr << "\n";
    return;
}

void *FPtr = EE->getPointerToFunction(F);
auto *FP = reinterpret_cast<int (*)(int, int)>(FPtr);
int Result = FP(1, 2);
```

#### ORC LLJIT 的典型思路

ORC 的完整样板会比 `ExecutionEngine` 略长，但思想其实很清晰：

1. 创建 `LLJIT`
2. 用 `ThreadSafeContext` / `ThreadSafeModule` 包装模块
3. 将模块加入 JIT
4. `lookup` 查找符号
5. 把地址转成函数指针并调用

```cpp
auto JITOrErr = llvm::orc::LLJITBuilder().create();
if (!JITOrErr) {
    llvm::errs() << "LLJITBuilder failed\n";
    return;
}

auto &JIT = **JITOrErr;

if (auto Err = JIT.addIRModule(std::move(TSM))) {
    llvm::errs() << "addIRModule failed\n";
    llvm::consumeError(std::move(Err));
    return;
}

auto SymOrErr = JIT.lookup("add");
if (!SymOrErr) {
    llvm::errs() << "lookup failed\n";
    llvm::consumeError(SymOrErr.takeError());
    return;
}

auto Addr = SymOrErr->getAddress();
auto *AddFn = llvm::jitTargetAddressToFunction<int (*)(int, int)>(Addr);
int Result = AddFn(40, 2);
```

如果你是第一次接触 JIT，不建议一开始就追求最完整的 ORC 管线，先掌握：

- 模块如何进入 JIT
- 符号怎么查找
- 地址怎么转换为函数指针

就已经足够。

### 4. 错误处理与诊断

LLVM 很多接口不直接抛异常，而是返回：

- `bool`
- `nullptr`
- `Expected<T>`
- `Error`

这意味着你需要主动检查错误路径。

#### `Error` 的常见写法

```cpp
if (llvm::Error E = SomeOperation()) {
    llvm::errs() << "Error happened\n";
    llvm::consumeError(std::move(E));
    return;
}
```

#### `Expected<T>` 的常见写法

```cpp
llvm::Expected<int> V = SomeExpectedOperation();
if (!V) {
    llvm::consumeError(V.takeError());
    return;
}

int X = *V;
```

#### 输出流

LLVM 常用输出流包括：

- `llvm::outs()`：标准输出
- `llvm::errs()`：标准错误

```cpp
llvm::outs() << "hello llvm\n";
llvm::errs() << "something went wrong\n";
```

### 5. 内存管理

LLVM 自身的大量 IR 节点生命周期由容器维护，因此你的关注点通常是：

- `Module` 用智能指针管理
- `LLVMContext` 生命周期足够长
- 不要手动释放由容器管理的子对象
- 如果要跨线程/JIT 传递模块，使用对应线程安全包装

---

## 实际使用示例

这一章给出几个更接近真实开发的例子。

### 完整示例一：构建简单函数

目标函数：

```cpp
int add(int a, int b) { return a + b; }
```

对应构造代码：

```cpp
#include "llvm/IR/IRBuilder.h"
#include "llvm/IR/LLVMContext.h"
#include "llvm/IR/Module.h"
#include "llvm/IR/Verifier.h"

llvm::Function *createAddFunction(
    llvm::LLVMContext &Context,
    llvm::Module *TheModule
) {
    llvm::Type *Int32Ty = llvm::Type::getInt32Ty(Context);

    llvm::FunctionType *AddFuncType =
        llvm::FunctionType::get(Int32Ty, {Int32Ty, Int32Ty}, false);

    llvm::Function *AddFunc = llvm::Function::Create(
        AddFuncType,
        llvm::Function::ExternalLinkage,
        "add",
        TheModule
    );

    llvm::Function::arg_iterator Args = AddFunc->arg_begin();
    llvm::Value *A = Args++;
    A->setName("a");
    llvm::Value *B = Args++;
    B->setName("b");

    llvm::BasicBlock *EntryBB =
        llvm::BasicBlock::Create(Context, "entry", AddFunc);

    llvm::IRBuilder<> Builder(Context);
    Builder.SetInsertPoint(EntryBB);

    llvm::Value *Sum = Builder.CreateAdd(A, B, "sum");
    Builder.CreateRet(Sum);

    llvm::verifyFunction(*AddFunc);
    return AddFunc;
}
```

它生成的文本 IR 大致如下：

```llvm
define i32 @add(i32 %a, i32 %b) {
entry:
  %sum = add i32 %a, %b
  ret i32 %sum
}
```

### 完整示例二：构建带分支的 `max`

目标函数：

```cpp
int max(int a, int b) { return a > b ? a : b; }
```

这个例子比 `add` 更重要，因为它展示了：

- 条件比较
- 条件分支
- 多个基本块
- `phi` 节点合流

```cpp
llvm::Function *createMaxFunction(
    llvm::LLVMContext &Context,
    llvm::Module *TheModule
) {
    llvm::Type *Int32Ty = llvm::Type::getInt32Ty(Context);

    llvm::FunctionType *FT =
        llvm::FunctionType::get(Int32Ty, {Int32Ty, Int32Ty}, false);

    llvm::Function *F = llvm::Function::Create(
        FT, llvm::Function::ExternalLinkage, "max", TheModule
    );

    auto ArgIt = F->arg_begin();
    llvm::Value *A = ArgIt++;
    A->setName("a");
    llvm::Value *B = ArgIt++;
    B->setName("b");

    llvm::BasicBlock *EntryBB = llvm::BasicBlock::Create(Context, "entry", F);
    llvm::BasicBlock *ThenBB = llvm::BasicBlock::Create(Context, "then", F);
    llvm::BasicBlock *ElseBB = llvm::BasicBlock::Create(Context, "else", F);
    llvm::BasicBlock *MergeBB = llvm::BasicBlock::Create(Context, "merge", F);

    llvm::IRBuilder<> Builder(Context);
    Builder.SetInsertPoint(EntryBB);

    llvm::Value *Cond = Builder.CreateICmpSGT(A, B, "cond");
    Builder.CreateCondBr(Cond, ThenBB, ElseBB);

    Builder.SetInsertPoint(ThenBB);
    Builder.CreateBr(MergeBB);

    Builder.SetInsertPoint(ElseBB);
    Builder.CreateBr(MergeBB);

    Builder.SetInsertPoint(MergeBB);
    llvm::PHINode *Result = Builder.CreatePHI(Int32Ty, 2, "result");
    Result->addIncoming(A, ThenBB);
    Result->addIncoming(B, ElseBB);
    Builder.CreateRet(Result);

    llvm::verifyFunction(*F);
    return F;
}
```

### 类关系在实际使用中的体现

```cpp
void demonstrateClassRelationships() {
    llvm::LLVMContext Context;
    llvm::Module TheModule("demo", Context);

    llvm::Function *F = createAddFunction(Context, &TheModule);

    for (llvm::BasicBlock &BB : *F) {
        llvm::errs() << "BasicBlock: " << BB.getName() << "\n";

        for (llvm::Instruction &I : BB) {
            llvm::errs() << "  Instruction: " << I.getOpcodeName() << "\n";

            for (unsigned i = 0; i < I.getNumOperands(); ++i) {
                llvm::Value *Op = I.getOperand(i);
                llvm::errs() << "    Operand " << i << ": ";

                if (llvm::isa<llvm::Argument>(Op)) {
                    llvm::errs() << "Argument\n";
                } else if (llvm::isa<llvm::Instruction>(Op)) {
                    llvm::errs() << "Instruction\n";
                } else if (llvm::isa<llvm::Constant>(Op)) {
                    llvm::errs() << "Constant\n";
                } else {
                    llvm::errs() << "Other Value\n";
                }
            }
        }
    }

    llvm::Argument *FirstArg = F->arg_begin();
    llvm::errs() << "First argument used by:\n";

    for (llvm::User *U : FirstArg->users()) {
        if (llvm::Instruction *Inst = llvm::dyn_cast<llvm::Instruction>(U)) {
            llvm::errs() << "  " << Inst->getOpcodeName() << "\n";
        }
    }
}
```

### 如何输出生成结果

```cpp
llvm::verifyModule(*TheModule);
TheModule->print(llvm::outs(), nullptr);
```

### 一个常用的编译命令模板

在当前环境下，可以通过 `llvm-config` 拼出编译参数：

```bash
clang++ demo.cpp \
  $(llvm-config --cxxflags --ldflags --system-libs --libs core passes native nativecodegen orcjit) \
  -O0 -g -o demo
```

如果你的示例只涉及 Core IR，不需要 JIT、Pass、CodeGen，可以只保留较小的库集合。

---

## 常见工作流与调试

这一章尽量回答“真正写 LLVM 时，一天里最常干什么”。

### 1. 从 AST 到 LLVM IR 的典型流程

绝大多数前端都会采用类似下面的结构：

1. 词法/语法分析得到 AST
2. 做符号表和类型检查
3. 为每个函数建立 LLVM `Function`
4. 为局部变量建立 `alloca`
5. 递归生成表达式对应的 `Value *`
6. 为 `if/while/for` 构造基本块和分支
7. 结束时补齐 `ret` / `br` 等 terminator
8. `verifyFunction`
9. 全模块生成完后 `verifyModule`
10. 运行优化或输出结果

如果你正在写一个小型编译器，这套流程通常已经够用了。

### 2. 表达式代码生成的常见约定

非常推荐统一约定：

- 表达式节点的 `codegen()` 返回 `llvm::Value *`
- 语句节点在内部直接生成控制流，不一定返回 SSA 值
- 左值和右值需要明确区分

例如：

- 数字字面量：返回 `ConstantInt` / `ConstantFP`
- 二元表达式：返回 `CreateAdd` / `CreateSub` 的结果
- 变量引用：
  - 如果变量保存在内存里，先 `load`
  - 如果已经是 SSA 值，则直接返回

### 3. 常用命令行工具

#### 查看 LLVM 版本与编译参数

```bash
llvm-config --version
llvm-config --cxxflags --ldflags --system-libs --libs core
```

#### 把 bitcode 反汇编成文本 IR

```bash
llvm-dis input.bc -o output.ll
```

#### 把文本 IR 汇编成 bitcode

```bash
llvm-as input.ll -o output.bc
```

#### 运行优化并输出优化后的 IR

```bash
opt -S -passes='default<O2>' input.ll -o optimized.ll
```

#### 验证 IR

```bash
opt -S -passes=verify input.ll -o /dev/null
```

#### 用解释器直接运行 IR

```bash
lli input.ll
```

#### 生成对象文件或汇编

```bash
llc input.ll -filetype=obj -o output.o
llc input.ll -filetype=asm -o output.s
```

### 4. 常见排错清单

当你生成出来的 IR 不工作时，优先按下面顺序排查：

1. **先跑 `verifyFunction` / `verifyModule`**
2. **把模块打印成 `.ll`**
3. **确认每个基本块都有 terminator**
4. **确认 `call` 的参数类型与函数声明一致**
5. **确认 `load/store` 类型匹配**
6. **确认所有跳转目标块都属于当前函数**
7. **确认 `phi` 的 incoming 块与实际前驱块一致**
8. **确认 Builder 的插入点没有跑偏**

### 5. 几个特别高频的坑

#### 坑一：忘记终结指令

错误现象：

- 验证失败
- 打印出的基本块结尾不完整

根因：

- `if` / `while` 生成过程中漏掉 `CreateBr` 或 `CreateRet`

#### 坑二：Builder 插入点错了

错误现象：

- 指令插到了不该在的基本块中
- 控制流结构很奇怪

根因：

- 生成完一个分支后，没有切回新的块
- 嵌套生成时没有保存/恢复插入点

#### 坑三：函数声明和实际调用签名不一致

错误现象：

- `call` 语句看起来没问题，但验证失败
- JIT 或代码生成阶段出错

根因：

- `getOrInsertFunction` 给出的签名和你实际传参不一致

#### 坑四：`phi` 节点写错

错误现象：

- 验证报 CFG 或 PHI 相关错误

根因：

- incoming 值和 incoming 块不对应
- 前驱块变化后忘记同步更新 `phi`

#### 坑五：把“变量”当成 SSA 值直接反复赋值

错误现象：

- 代码生成逻辑越来越混乱
- 难以表示可变变量语义

根因：

- 没有区分“SSA 临时值”和“内存中的变量”

### 6. 学习 LLVM IR 最有效的办法

如果你想真正加深理解，建议形成这个习惯：

1. 写一小段 C/C++ 示例
2. 用 Clang 生成 `.ll`
3. 观察它的控制流和指令形式
4. 再用自己的代码去模仿生成同样结构

例如：

```bash
clang -S -emit-llvm test.c -o test.ll
```

这是理解 LLVM IR 最直接、最省时间的方法之一。

---

## 最佳实践

### 1. 内存管理

- 优先使用 `std::unique_ptr<llvm::Module>`
- 不要手动释放由 `Module` / `Function` / `BasicBlock` 管理的子对象
- 让 `LLVMContext` 生命周期覆盖整个 IR 构造过程
- JIT 和多线程场景优先使用线程安全封装

### 2. 类型安全

- 使用 `llvm::isa<>`、`llvm::dyn_cast<>`、`llvm::cast<>` 做安全类型转换
- 构造指令前先想清楚返回类型和操作数类型
- 每生成一批 IR 就做一次验证

### 3. 控制流构造

- 每个基本块都要有明确 terminator
- 复杂控制流先画 CFG，再写代码
- `phi` 节点应在汇合块统一创建
- 对于简单条件表达式，可以先考虑 `select`

### 4. 性能考虑

- 初版前端先生成正确 IR，再谈优化
- 把局部变量 `alloca` 放到入口块，便于 mem2reg
- 大模块场景下优先复用标准优化管线
- 不要过早自定义大量 Pass

### 5. 调试技巧

- 善用 `TheModule->print(llvm::outs(), nullptr)`
- 对关键函数调用 `verifyFunction`
- 用 `opt`、`llvm-dis`、`lli` 等工具做外部验证
- 遇到类型问题时，把每个 `Value` 的类型打印出来

### 6. 错误处理

- 不要忽略 `Expected<T>` 和 `Error`
- 失败路径及时打印上下文信息
- 对文件读取、目标初始化、符号查找等外围操作都做检查

### 7. 版本兼容

- 老教程中的 Pass/JIT 写法可能偏旧
- LLVM 15+ 的 opaque pointers 与 LLVM 14 及更早存在明显差异
- 如果某个 API 在本机上编不过，优先检查对应版本头文件和官方文档

### 8. 测试策略

- 小步生成、小步验证
- 给每种语法结构都准备最小测试样例
- 同时保留“正确样例”和“错误样例”
- 不只测试运行结果，也测试生成 IR 的形状是否符合预期

---

## 参考资源

### 官方文档

- [LLVM Language Reference Manual](https://llvm.org/docs/LangRef.html)
- [LLVM Programmer's Manual](https://llvm.org/docs/ProgrammersManual.html)
- [Using the New Pass Manager](https://llvm.org/docs/NewPassManager.html)
- [ORCv2 Design and Usage](https://llvm.org/docs/ORCv2.html)
- [Opaque Pointers](https://llvm.org/docs/OpaquePointers.html)
- [Writing an LLVM New PM Pass](https://llvm.org/docs/WritingAnLLVMNewPMPass.html)
- [Kaleidoscope Tutorial](https://llvm.org/docs/tutorial/MyFirstLanguageFrontend/index.html)

### 重要头文件

- `llvm/IR/Module.h`：`Module` 类定义
- `llvm/IR/Function.h`：`Function` 类定义
- `llvm/IR/BasicBlock.h`：`BasicBlock` 类定义
- `llvm/IR/Instruction.h`：指令层次
- `llvm/IR/IRBuilder.h`：IR 构造辅助类
- `llvm/IR/LLVMContext.h`：上下文管理
- `llvm/IR/Verifier.h`：IR 验证
- `llvm/IRReader/IRReader.h`：IR 读取
- `llvm/Bitcode/BitcodeWriter.h`：bitcode 输出
- `llvm/Passes/PassBuilder.h`：New PassManager
- `llvm/ExecutionEngine/Orc/LLJIT.h`：ORC JIT
- `llvm/Support/raw_ostream.h`：输出流支持

### 示例项目与学习路径

- **Kaleidoscope 教程**：官方最经典的 LLVM 入门项目
- **LLVM 源码中的 unittests**：能看到很多精炼而真实的 API 用法
- **Clang 前端**：适合在你已经熟悉基础 API 后再阅读
- **先模仿 Clang 生成的 `.ll`**：这是前期学习最稳妥的办法

### 建议的学习顺序

1. 先理解 `Module`、`Function`、`BasicBlock`、`Instruction`
2. 再掌握 `IRBuilder`
3. 再理解 SSA、`phi`、控制流
4. 然后学习 `verifyFunction` / `verifyModule`
5. 再接触 PassManager、TargetMachine、JIT

---

*本手册以 LLVM 14 兼容写法为主，并补充 LLVM 15+ 的常见差异。不同版本 API 可能存在细微变化，落地时请始终对照本机 `llvm-config --version` 与对应版本文档。*
