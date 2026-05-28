# 编译器中端由哪些东西组成：从 IR、Analysis、Pass 到优化流水线

> 这份文档面向“想把编译器中端拆开看清楚”的场景编写，重点放在 IR、CFG、SSA、分析框架、Pass、PassManager、优化流水线与工程边界上。  
> 当前机器上 `llvm-config --version` 为 `14.0.0`；同时当前 `llvm_C++` 项目里也能看到 `clang-18` 和 `/usr/lib/llvm-18/include` 的构建痕迹，因此文中的 LLVM 部分会优先采用不强依赖具体小版本的通用概念，并尽量使用 New PassManager 的术语。

## 目录

1. [先给结论](#先给结论)
2. [中端到底负责到哪里](#中端到底负责到哪里)
3. [一个标准中端的总流水线](#一个标准中端的总流水线)
4. [中端的操作对象：IR](#中端的操作对象ir)
5. [中端的结构底座：CFG、SSA、Def-Use、Dominance、Loop](#中端的结构底座cfgssadef-usedominanceloop)
6. [分析框架：Analysis](#分析框架analysis)
7. [变换框架：Transform Pass](#变换框架transform-pass)
8. [PassManager 与优化管线](#passmanager-与优化管线)
9. [中端里最常见的优化类别](#中端里最常见的优化类别)
10. [Canonicalization：把 IR 变成更适合优化的形状](#canonicalization把-ir-变成更适合优化的形状)
11. [验证、失效管理与固定点](#验证失效管理与固定点)
12. [中端与前端、后端的边界](#中端与前端后端的边界)
13. [LLVM 里的中端通常长什么样](#llvm-里的中端通常长什么样)
14. [结合你当前 llvm_C++ 项目来理解](#结合你当前-llvm_c-项目来理解)
15. [如果你自己写一个最小中端，至少要哪些模块](#如果你自己写一个最小中端至少要哪些模块)
16. [常见误区](#常见误区)
17. [一句话总结](#一句话总结)

---

## 先给结论

如果只记一句话，可以记住：

**编译器中端的职责，不是“理解源代码长什么样”，也不是“把代码翻译成某个 CPU 的机器码”，而是对一种目标无关的中间表示做分析、规范化和优化。**

所以，一个完整的中端通常不只是“跑几个优化 Pass”，而是至少包含下面这些东西：

- **IR（Intermediate Representation）**
  - 中端真正操作的数据模型
- **CFG（Control Flow Graph）**
  - 表达基本块与控制流边
- **SSA / Def-Use / Use-Def**
  - 表达值定义、使用关系和数据流
- **Dominance / Post-Dominance**
  - 支配关系，很多优化的基础
- **LoopInfo / 循环层次结构**
  - 循环优化依赖的重要结构
- **Analysis Framework**
  - 别名分析、支配树、循环分析、ScalarEvolution、MemorySSA 等
- **Transform Pass**
  - 常量传播、DCE、GVN、LICM、内联、SROA、InstCombine 等
- **PassManager / Pipeline**
  - 组织 Pass 的运行顺序、粒度和分析复用
- **Verifier / Invariant Checking**
  - 确保 IR 在每一步后仍然合法
- **Canonicalization / Lowering**
  - 把 IR 变成更统一、更利于后续优化的形状

也就是说：

- **前端的核心任务** 是理解源语言
- **中端的核心任务** 是理解和变换 IR
- **后端的核心任务** 是理解目标机器

---

## 中端到底负责到哪里

很多人第一次学编译器时，会把“中端”和“优化”直接画等号。这个方向不算错，但还是太粗了。

更准确地说，中端主要负责下面三件事：

1. **分析 IR**
   - 看清控制流、数据流、内存关系、调用关系
2. **规范化 IR**
   - 把 IR 转成更标准、更容易优化的形状
3. **优化 IR**
   - 在不改变程序语义的前提下，让 IR 更好

这里的“更好”通常包括：

- 更快
- 更小
- 更简单
- 更适合后端继续处理

### 中端不主要负责什么

这些事情通常不属于中端的核心职责：

- 词法分析
- 语法分析
- AST 构造
- 名字解析
- 源语言级类型检查
- 指令选择
- 寄存器分配
- 调度
- 目标文件格式细节

所以，如果把整个编译器粗略拆成三层，可以得到：

```text
前端：源码 -> AST / 语义信息 / IR
中端：IR -> 优化后的 IR
后端：IR -> 汇编 / 对象文件 / 机器码
```

### 一个很有用的判断标准

如果你问的是：

> 这段程序在源语言语义上对不对？

大概率是前端问题。

如果你问的是：

> 这段 IR 能不能在保持语义不变的前提下更规整、更快、更容易生成目标码？

那大概率就是中端问题。

如果你问的是：

> 这段代码该怎么映射到 x86 / ARM 指令、寄存器和调用约定？

那基本已经进入后端。

---

## 一个标准中端的总流水线

把中端展开后，通常可以画成下面这样：

```text
前端生成的 IR
  -> 验证 IR
  -> Canonicalization / Simplification
  -> 分析框架建立（CFG / Dominator / Loop / AA / SCEV / MemorySSA）
  -> 一系列 Transform Pass
  -> 失效管理与分析复用
  -> 再次验证 IR
  -> 输出优化后的 IR 给后端
```

如果用 LLVM 世界观来理解，中端常见形态就是：

```text
LLVM IR
  -> Analysis
  -> Pass Pipeline
  -> Optimized LLVM IR
```

### 中端的输入和输出常常是“同一种 IR”

这是一个特别关键的观察。

前端通常会改变表示层次：

```text
文本 -> token -> AST -> IR
```

而中端经常不是“换一种表示”，而是在同一种 IR 上反复做：

- 分析
- 规范化
- 变换
- 再分析

所以你经常会看到：

```text
LLVM IR -> LLVM IR
```

只是前一个是“朴素 IR”，后一个是“优化过的 IR”。

### 一个最典型的中端例子

前端可能先生成这种比较朴素的 IR：

```llvm
%x = alloca i32
store i32 1, i32* %x
%v = load i32, i32* %x
ret i32 %v
```

中端跑过 `mem2reg`、`instcombine` 之类的 Pass 后，可能变成：

```llvm
ret i32 1
```

这就是中端最典型的价值：

**不改变程序含义，但把 IR 变得更“计算意义明确”且更适合后端。**

---

## 中端的操作对象：IR

中端不是直接操作源码，也不是直接操作机器码，它操作的是 IR。

### IR 为什么适合中端

因为 IR 通常具备下面这些特点：

- 比 AST 更规则
- 比机器码更抽象
- 与源语言解耦
- 与目标机器相对解耦
- 方便做数据流分析和控制流分析

这使得很多优化能够在“目标无关”的层次完成。

### 中端常见接触的 IR 层次

不同编译器会有不同设计，中端不一定只有一种 IR。

常见情况包括：

- 前端先产出 HIR
- 再降到 MIR
- 再降到更低层 IR
- 或者直接把 AST 降到 LLVM IR

所以“中端”更本质的定义不是“某一种固定 IR”，而是：

**它所处理的那层表示，已经脱离源语言表面语法，并且还没绑定到具体目标机器。**

### 在 LLVM 语境下

如果你的项目是 LLVM 风格，那么中端最常操作的就是：

- `Module`
- `Function`
- `BasicBlock`
- `Instruction`
- `Value`

也就是说，中端是在一张 IR 对象图上做分析和变换。

---

## 中端的结构底座：CFG、SSA、Def-Use、Dominance、Loop

很多人会把中端想成“Pass 的列表”，但 Pass 能工作，前提是中端先拥有一套结构基础。

这套基础通常包括下面几块。

### 1. CFG：控制流图

CFG 表示：

- 基本块有哪些
- 块与块之间如何跳转
- 控制流可能经过哪些路径

有了 CFG，中端才能讨论：

- 不可达代码
- 条件分支合并
- 支配关系
- 循环结构

### 2. SSA：静态单赋值

SSA 是现代中端最重要的基础之一。

核心含义是：

- 每个值只定义一次
- 使用直接引用定义出来的值
- 多条路径汇合时用 `phi` 合并

SSA 的好处是：

- 数据流关系更清楚
- 常量传播和死代码删除更直接
- 很多分析和优化更容易写

### 3. Def-Use / Use-Def 链

中端需要知道：

- 一个值在哪里定义
- 谁在使用它
- 如果删掉一条指令，会不会影响其他地方

这些关系是：

- DCE
- CSE / GVN
- InstCombine
- 内联后清理

等优化的基本支撑。

### 4. Dominance：支配关系

如果一个基本块 A 的每条到 B 的路径都必须经过 A，那么 A 支配 B。

支配关系很重要，因为它决定了：

- 某个定义能否在某个使用点有效
- `phi` 节点应当出现在哪里
- 某个表达式是否可以安全上提

很多经典优化都会依赖：

- `DominatorTree`
- `PostDominatorTree`

### 5. Loop：循环层次与循环性质

循环优化离不开对循环结构的识别。

中端常常需要知道：

- 哪个块是循环头
- 哪些块属于循环体
- 循环是否规范化
- 哪些值是归纳变量
- 哪些语句可移到循环外

所以中端里通常会有：

- `LoopInfo`
- `LoopSimplify`
- `LCSSA`
- `ScalarEvolution`

这样的结构和分析。

### 一个实践上的重要结论

很多人以为：

> “优化器就是在指令上改来改去。”

更准确地说其实是：

> “优化器是在 CFG、SSA、支配树、循环结构这些约束下，对 IR 做可证明正确的变换。”

---

## 分析框架：Analysis

Analysis 的职责不是直接修改 IR，而是回答问题。

比如：

- 某个值在这里一定相等吗
- 这个内存访问和另一个访问会别名吗
- 这个循环执行次数能不能估出来
- 这个块是否可达
- 这个调用图上有哪些边

### 为什么中端一定需要分析框架

因为很多优化不是“看一眼两条指令”就能安全做掉。

例如你想把一条 load 删除，必须先知道：

- 这块内存有没有被别的 store 改写
- 这个 load 是否仍然可观测
- 路径上是否存在异常或副作用

如果没有分析框架，优化就会变成“凭感觉改 IR”，很容易改错。

### 常见分析类型

#### 控制流分析

- 可达性
- 支配树 / 后支配树
- 循环分析
- 分支概率
- 块频率

#### 数据流分析

- 活跃变量
- 到达定义
- 可用表达式
- 常量传播信息

#### 内存与别名分析

- Alias Analysis
- MemoryDependence
- MemorySSA

#### 标量与数学分析

- ScalarEvolution
- 归纳变量分析
- 常量范围分析

#### 调用图与跨函数分析

- CallGraph
- CGSCC 分析
- 函数属性推断

### LLVM 里常见的分析对象

在 LLVM 里，中端经常会接触到：

- `DominatorTree`
- `LoopInfo`
- `ScalarEvolution`
- `AssumptionCache`
- `TargetLibraryInfo`
- `AAManager`
- `MemorySSA`
- `BranchProbabilityInfo`
- `BlockFrequencyInfo`

### 分析和变换的关系

一个很好的理解方式是：

- **Analysis** 像“观察系统”
- **Transform Pass** 像“修改系统”

前者回答“能不能做”，后者执行“怎么做”。

---

## 变换框架：Transform Pass

Pass 是中端最常被直接提到的东西。

它的职责是：

**基于 IR 和分析结果，对程序做某种局部或全局变换。**

### Pass 的基本分类

从作用方式看，Pass 通常分两类：

1. **Analysis Pass**
   - 计算信息，通常不修改 IR
2. **Transform Pass**
   - 修改 IR，尝试让程序变得更好

### 按粒度划分

Pass 还可以按作用范围划分：

- **Module Pass**
  - 看整个模块
- **CGSCC Pass**
  - 看调用图中的强连通分量
- **Function Pass**
  - 看单个函数
- **Loop Pass**
  - 看单个循环

不同粒度适合不同事情：

- 内联更像跨函数或 CGSCC 级工作
- `InstCombine` 更像函数级工作
- LICM 更像循环级工作

### Pass 不只是“优化”

还可能用于：

- 规范化
- 降级
- 插桩
- 分析打印
- 验证
- 调试辅助

### 一个最小 Pass 心智模型

你可以把一个 Pass 简化理解成：

```text
输入：IR + 可用分析结果
处理：扫描 / 判断 / 替换 / 删除 / 插入
输出：变换后的 IR + 哪些分析仍然有效
```

这也是为什么现代 Pass 框架非常强调：

- 分析获取
- 分析缓存
- 分析失效
- `PreservedAnalyses`

---

## PassManager 与优化管线

有了很多 Pass 之后，中端还必须回答一个工程问题：

> 这些 Pass 到底按什么顺序跑？

这就是 PassManager 和 Pipeline 的职责。

### PassManager 解决什么问题

- 组织 Pass 运行顺序
- 区分不同粒度的 Pass
- 管理分析缓存和失效
- 复用已有分析结果
- 搭建默认优化流水线

### 为什么顺序很重要

因为很多优化并不是单独生效的，而是彼此喂养。

比如：

1. 先 `mem2reg`
2. 再 `instcombine`
3. 再 `simplifycfg`
4. 再 DCE

这条链往往比任意单独一个 Pass 更有效。

原因是：

- 前一个 Pass 会把 IR 变成更容易被后一个 Pass 看懂的形状
- 后一个 Pass 又会暴露出新的可优化机会

### 默认优化管线为什么常常够用

对很多项目来说，一开始不需要手写大量自定义 Pass。

更常见也更稳的策略是：

- 先生成正确、朴素的 IR
- 再使用现成的默认 O1/O2/O3 pipeline
- 只有出现明确瓶颈时，再做定制化优化

### LLVM 的 New PassManager 典型骨架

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

这个骨架至少传达了四件事：

1. 中端不是“直接调一个优化函数”
2. 分析管理器是显式存在的
3. PassManager 有明确粒度
4. 默认 pipeline 本身就是一套组织好的中端

---

## 中端里最常见的优化类别

从工程角度看，中端优化通常不是一团杂乱无章的技巧，而是几大类能力的组合。

### 1. Canonicalization / Simplification

目标是让 IR 更统一、更容易继续优化。

常见代表：

- `mem2reg`
- `instcombine`
- `simplifycfg`
- `sroa`

### 2. 标量优化

主要处理标量值和表达式。

常见代表：

- 常量折叠
- 常量传播
- DCE
- SCCP
- CSE / GVN
- reassociation

### 3. 控制流优化

主要让 CFG 更简单、更直接。

常见代表：

- 不可达块删除
- 分支合并
- Jump Threading
- `simplifycfg`

### 4. 循环优化

循环是程序热点最多的地方，所以是中端重头戏。

常见代表：

- Loop Simplify
- LCSSA
- LICM
- IndVar Simplify
- Loop Unroll
- Unswitch
- Vectorization

### 5. 内存优化

目标是减少不必要的内存访问、暴露更强的标量优化机会。

常见代表：

- `mem2reg`
- `sroa`
- `memcpyopt`
- DSE
- MemorySSA 驱动的清理

### 6. 跨函数优化

有些优化只能跨函数做。

常见代表：

- Inline
- IPSCCP
- Dead Argument Elimination
- 函数属性推断
- GlobalOpt

### 一个重要提醒

这些类别并不是严格隔离的。

例如：

- 内联会暴露新的常量传播机会
- `sroa` 会暴露新的标量优化机会
- `simplifycfg` 会让 loop analysis 更清晰

所以真正的中端更像一个“分析与变换不断相互促进”的系统。

---

## Canonicalization：把 IR 变成更适合优化的形状

这是中端里一个特别容易被低估的部分。

很多时候，中端的第一步并不是“冲着极致性能去优化”，而是先把 IR 变成标准形态。

### 为什么需要 Canonicalization

因为前端生成的 IR 往往：

- 正确，但不够规整
- 容易夹带源语言习惯
- 有很多冗余的内存访问
- 控制流结构不够干净

如果一上来就做复杂优化，很多机会根本看不见。

### 最典型的例子：`alloca + load/store`

很多前端在函数入口会这样表达可变局部变量：

```llvm
%x = alloca i32
store i32 3, i32* %x
%v = load i32, i32* %x
%r = add i32 %v, 1
ret i32 %r
```

在这种形态下，很多标量优化并不直接好做。

跑过寄存器提升后，IR 可能更接近：

```llvm
%r = add i32 3, 1
ret i32 %r
```

接下来常量折叠、DCE、InstCombine 才更容易继续发挥作用。

### 一个很实用的经验

如果你自己写前端或小型编译器，中端早期最有价值的 Pass 往往不是花哨优化，而是：

- `mem2reg`
- `instcombine`
- `simplifycfg`
- `sroa`

因为它们是在给后面的优化“铺路”。

---

## 验证、失效管理与固定点

中端不是“只要变快就行”，它首先必须保证：

**变换后的 IR 仍然合法，且语义不变。**

### 1. Verifier

很多中端错误不是性能问题，而是把 IR 改坏了。

所以开发时经常需要：

- 变换前后 `verifyFunction`
- 管线关键节点 `verifyModule`
- 输出 `.ll` 快照排查

### 2. 分析失效

如果一个 Pass 修改了 CFG，那么很多旧分析结果可能立刻失效。

例如：

- 支配树可能失效
- 循环信息可能失效
- MemorySSA 可能失效

这就是为什么现代 Pass 框架要求 Pass 明确返回：

- 哪些分析仍然有效
- 哪些需要重算

### 3. 固定点与工作列表

中端很多优化并不是“做一次就结束”。

实际情况往往是：

- 一个 Pass 暴露出新机会
- 另一个 Pass 接着消化这些机会
- 之后又反过来暴露更多机会

所以优化经常呈现“逐步逼近固定点”的形态。

这也是为什么：

- Pass 顺序很重要
- 多轮 canonicalization 很常见
- worklist 风格算法非常常见

---

## 中端与前端、后端的边界

中端最容易混淆的地方，在于它和前端、后端都“挨得很近”。

### 和前端的边界

前端关心的是：

- 名字是谁
- 类型是什么
- 语法和语义是否合法

中端关心的是：

- 这段 IR 的值关系是什么
- 这个内存访问有没有别名风险
- 这个循环能不能外提、展开、向量化

也就是说，前端的世界更像：

```text
Token / AST / Scope / Type / Symbol
```

中端的世界更像：

```text
Module / Function / CFG / SSA / Analysis / Pass
```

### 和后端的边界

中端仍然尽量目标无关。

后端则开始关心：

- 目标架构
- 寄存器集合
- 指令选择
- 调用约定
- 栈帧布局
- 汇编输出

所以后端的典型世界是：

```text
SelectionDAG / GlobalISel / MachineInstr / Register Allocator / TargetMachine
```

### 一个实践上最稳的分法

如果你在做的是：

- 目标无关分析
- 目标无关优化
- 目标无关规范化

那么大概率属于中端。

如果你已经开始依赖：

- 目标寄存器
- 指令时延
- 具体 ISA 指令

那通常已经不再是纯中端。

---

## LLVM 里的中端通常长什么样

在 LLVM 世界里，中端最典型的形态就是：

```text
LLVM IR + Analysis + Transform Passes + PassManager
```

### LLVM 中端最常见的组成

1. **IR 容器**
   - `Module`
   - `Function`
   - `BasicBlock`
   - `Instruction`
2. **分析对象**
   - `DominatorTree`
   - `LoopInfo`
   - `ScalarEvolution`
   - `AAManager`
   - `MemorySSA`
3. **Pass 基础设施**
   - `PassBuilder`
   - `ModulePassManager`
   - `FunctionPassManager`
   - `LoopAnalysisManager`
   - `ModuleAnalysisManager`
4. **变换 Pass**
   - `InstCombine`
   - `SimplifyCFG`
   - `GVN`
   - `LICM`
   - `SROA`
   - Inline 等

### LLVM 中端的一个关键特点

LLVM 的很多优化都非常依赖：

- SSA
- DominatorTree
- Alias Analysis
- Loop canonical form

所以如果前端生成的 IR 太“脏”、太绕、太偏内存风格，中端常常会先花不少力气把它整理成更 canonical 的形状。

### LLVM 里中端不一定只是一条线

虽然你经常看到“默认 O2 pipeline”这种说法，但底层其实是多层粒度交织的：

- Module 级
- CGSCC 级
- Function 级
- Loop 级

这也是为什么 LLVM 中端看上去像“一个优化器”，但实际上内部是分层运行的。

---

## 结合你当前 llvm_C++ 项目来理解

把上面的概念映射到你当前项目，会很清楚。

### 1. 理论上，这个项目的中端入口在哪里

从接口设计看，你当前项目里中端最自然的入口是：

- `CodeGen::optimizeModule()`

它的语义非常明确：

- 前端已经结束
- LLVM IR 已经生成
- 接下来应该进入“对 `Module` 做目标无关优化”的阶段

### 2. 但当前代码的真实状态是什么

需要特别说明，当前仓库的真实状态和旧说明文档并不完全一致。

当前代码里：

- `CodeGen.hpp` 里声明了 `void optimizeModule();`
- `CodeGen.cpp` 里的 `CodeGen::optimizeModule()` 目前还是：

```cpp
void CodeGen::optimizeModule() {
    // TODO: 实现优化 passes
}
```

- `main.cpp` 当前也 **没有调用** `optimizeModule()`

也就是说，当前项目实际主链更接近：

```text
source
  -> Lexer
  -> Parser
  -> TranslationUnitAST
  -> CodeGen::generateModule()
  -> raw LLVM IR
  -> writeIR / writeObjectFile
  -> clang-18 链接 runtime
```

而不是：

```text
source -> 前端 -> LLVM IR -> 中端优化 -> 后端
```

### 3. 当前项目已经具备哪些“中端前提”

虽然真正的优化 pipeline 还没接上，但这个项目已经有了中端的基本前提：

- 已经生成 LLVM IR
- 已经有 `Module`
- 已经能把 IR 落盘
- 已经能把 LLVM 生成的对象文件交给 `clang-18` 链接

这意味着：

**当前项目离“真正拥有中端”只差把 IR 优化层接进主链。**

### 4. 当前项目里哪些部分暂时还不算中端

需要注意，下面这些东西虽然与 IR 有关，但并不自动等于“中端已经完成”：

- `CodeGen` 生成 LLVM IR
- `writeIRFile()`
- `writeObjectFile()`
- `TargetMachine` 发射对象文件

它们分别更接近：

- 前后端交界的 IR 生成
- 调试输出
- 后端代码发射

真正的中端，应该出现在：

- IR 生成之后
- 对象文件发射之前

### 5. 如果把中端补到你当前项目，最自然的落点是什么

最自然的工程位置通常是：

```text
generateModule(ast)
  -> verifyModule
  -> write raw IR snapshot
  -> optimizeModule()
  -> verifyModule
  -> write optimized IR snapshot
  -> writeObjectFile()
```

### 6. 对你这个项目而言，第一版中端最值得先接什么

如果目标是“先把中端接起来，并且能明显看到 IR 变好”，最稳的第一步通常是：

- 先接 New PassManager 的默认 `O1` 或 `O2`
- 或者先接一组非常基础的 canonicalization / scalar passes

例如可以先追求下面这些效果：

- `alloca + load/store` 被提升
- 明显冗余指令被清掉
- 常量表达式被折叠
- 简单 CFG 被整理

### 7. 一个重要的现实提醒

你仓库里现有文档 [运行流程与结构](/home/zeke/data/docs/Seafile/mydayly/02-项目/llvm_C++/运行流程与结构.md) 把 `optimizeModule()` 描述成了已经接通的 O2 中端，但这和当前代码不一致。

更准确的表述应该是：

- **设计上预留了中端入口**
- **实现上还没有真正接通**

把这一点先说清楚，后面继续扩展时会省很多认知成本。

---

## 如果你自己写一个最小中端，至少要哪些模块

如果目标不是做工业级优化器，而是先做一个“真的能跑、真的有优化效果”的最小中端，通常至少需要下面这些部件。

### 最小必需集合

1. **一种可遍历、可修改的 IR**
   - 不一定非要 LLVM IR，但必须够规则
2. **CFG**
   - 至少能表达基本块和跳转
3. **基础 def-use 关系**
   - 至少要知道谁用了谁
4. **Verifier 或基本合法性检查**
   - 防止把 IR 改坏
5. **Pass 接口**
   - 能把单个优化组织起来
6. **PassManager**
   - 能按顺序运行多个 Pass
7. **几个基础优化**
   - 例如常量折叠、DCE、CFG 简化

### 如果再向上走一步

接下来通常最值得补的是：

- SSA
- DominatorTree
- LoopInfo
- Alias Analysis
- MemorySSA
- 更强的 canonicalization

### 一个很实用的建议

如果你是自己做小编译器，不要一开始就追求“几十个复杂优化 Pass”。

更稳的策略往往是：

```text
先保证 IR 正确
-> 再做 canonicalization
-> 再做几个简单但收益高的优化
-> 再补分析框架
-> 最后再考虑复杂 loop / interprocedural 优化
```

因为中端的真正难点，不在于“Pass 名字多不多”，而在于：

- 不变量是否守住
- 分析是否可信
- Pass 之间是否互相配合

---

## 常见误区

### 误区 1：中端就是“几个优化函数”

不是。

真正的中端至少还包括：

- IR 结构
- CFG / SSA
- 分析框架
- PassManager
- 合法性验证

### 误区 2：有了 LLVM IR 就等于有了中端

不是。

有了 LLVM IR 只是说明你已经有了“中端的原材料”。

真正拥有中端，还要看你是否：

- 跑了分析
- 跑了优化
- 管理了 pipeline
- 验证了变换正确性

### 误区 3：中端只关心“更快”

也不是。

中端还经常追求：

- 更小
- 更简单
- 更规范
- 更利于后端

### 误区 4：分析就是优化

不是。

分析是“看清楚”，优化是“改下去”。

很多中端 bug 恰恰来自：

- 分析没看清
- 却提前做了危险变换

### 误区 5：Pass 越多越好

不是。

Pass 的质量、顺序、失效管理、分析复用，通常比单纯“数量多”更重要。

### 误区 6：中端已经完全目标无关

大方向上是目标无关，但现实里很多中端优化仍可能参考目标信息，例如：

- 库函数语义
- 成本模型
- 向量化收益

所以“中端目标无关”更准确的理解是：

**它主要不直接面向具体机器指令。**

---

## 一句话总结

**编译器中端并不是“优化按钮”，而是一整套围绕 IR、CFG、SSA、分析框架、Pass、PassManager 和验证机制构建出来的目标无关优化系统；它的核心任务，是把前端生成的 IR 变成更规范、更高效、更适合后端继续处理的 IR。**
