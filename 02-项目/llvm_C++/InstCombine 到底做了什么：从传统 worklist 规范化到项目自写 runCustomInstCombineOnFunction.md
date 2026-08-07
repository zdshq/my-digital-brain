# InstCombine 到底做了什么：从传统 worklist 规范化到项目自写 `runCustomInstCombineOnFunction`

这篇文档想同时回答两件事：

1. 传统编译器，尤其是 LLVM 风格的 `instcombine`，通常是怎么做的？
2. 这个项目里自写的 `runCustomInstCombineOnFunction` 又是怎么做的，和传统做法差在哪？

如果只先记一句话，我建议先记成：

**传统 `instcombine` 本质上是一个“面向局部 IR 的、反复迭代到收敛的规范化重写器”；而这个项目里的实现也是在做同一类事情，只是把 LLVM 官方那套大规模 worklist 引擎，缩成了一个更教学化的“整函数反复扫描 + 局部规则分发”的子集版本。**

---

## 0. 先记住四句话

1. `instcombine` 不是寄存器分配，也不是全局优化，它主要做**局部、等价、目标无关的 IR 规范化**。
2. 传统 LLVM 风格的 `InstCombine`，核心是**worklist 驱动**，某条指令一旦被改写，就把受影响的用户重新放回工作队列。
3. 这个项目里的自写版本没有显式 worklist，而是采用**整函数多轮扫描，直到没有变化**。
4. 两者的共同点不是“规则列表完全一样”，而是都在做：  
   **找到一个局部模式 -> 用更规范 / 更简单的 IR 形态替换 -> 继续迭代到固定点。**

---

## 1. 传统的 `instcombine` 到底是什么

传统意义上的 `instcombine`，你可以先把它理解成：

- peephole optimization 的现代 SSA / IR 版本
- 局部等价变换器
- 规范化器（canonicalizer）
- 轻量级、可反复多次运行的局部整理 pass

它做的典型事情包括：

- 常量折叠
- 代数恒等式化简
- 布尔表达式整理
- cast 链折叠
- 比较与 `select` 互相化简
- 把同一种语义压成更统一的 canonical form

例如：

```llvm
add i32 %x, 0        -> %x
mul i32 %x, 8        -> shl i32 %x, 3
icmp eq i32 %x, %x   -> true
select i1 true, %a, %b -> %a
```

### 1.1 它和别的 pass 的边界

`instcombine` 很容易和下面几类 pass 混在一起：

- `sroa`
  - 关注内存对象拆分
- `mem2reg`
  - 关注 `alloca/load/store -> SSA`
- `simplifycfg`
  - 关注 CFG 结构清理
- `gvn/cse`
  - 关注冗余表达式消除
- `reassociate`
  - 关注更大范围的表达式重排

而 `instcombine` 更像是在做：

**不太依赖全局分析、但能大幅整理 IR 形状的局部重写。**

### 1.2 LLVM 官方视角里它是什么

如果按 LLVM 官方文档里的说法，`InstCombine` 的定位非常明确：

- 它是一个 **target-independent canonicalization pass**
- 重点是把 IR 带到更统一、更容易被后续优化理解的规范形态

这句话很重要，因为它说明：

- `instcombine` 不只是“顺手让代码快一点”
- 它更关键的任务是“让同一种语义尽量只剩下一两种表达方式”

比如：

```llvm
x * 2
```

和

```llvm
x << 1
```

语义上可以等价。

如果编译器希望后面的 pass 更容易识别这种模式，那么把它们尽量统一成一种表达，就会让整条优化流水线更稳定。

---

## 2. 传统 LLVM 风格 `InstCombine` 的总体流程

传统 LLVM 风格的 `InstCombine`，核心不是“按函数扫一遍就完”，而是：

**准备工作队列（worklist） -> 反复取一条指令尝试化简 -> 发生变化就把受影响邻域重新入队 -> 直到 worklist 为空。**

### 2.1 高层流程图

```mermaid
flowchart TD
    A["进入 InstCombine Pass"] --> B["准备工作队列 worklist"]
    B --> C["把可达代码中的指令加入 worklist"]
    C --> D{"worklist 为空?"}
    D -- 是 --> Z["固定点 reached, pass 结束"]
    D -- 否 --> E["取出一条指令 I"]
    E --> F["按指令种类调用对应 combine 逻辑"]
    F --> G{"I 被折叠 / 替换 / 删除?"}
    G -- 否 --> D
    G -- 是 --> H["把 I 的 users / operands / 新产生的相关指令重新加入 worklist"]
    H --> I["顺手清理新暴露出来的 dead instruction"]
    I --> D
```

### 2.2 为什么传统实现偏爱 worklist

因为局部 IR 重写有一个非常典型的连锁反应：

```llvm
%1 = add i32 %x, 0
%2 = mul i32 %1, 8
```

第一条一旦被化简成 `%x`，第二条就会立刻暴露成：

```llvm
mul i32 %x, 8
```

它又可以继续化简成：

```llvm
shl i32 %x, 3
```

所以传统 `instcombine` 最自然的工作方式不是“扫完这一轮再说”，而是：

- 哪里的局部语义刚变了
- 就把它附近的指令重新拿出来看

worklist 正是为这种“局部变化会引发邻域继续变化”的场景设计的。

### 2.3 传统实现里单条指令的子流程

```mermaid
flowchart TD
    A["取出指令 I"] --> B{"I 的 kind 是什么?"}
    B -- BinaryOperator --> C["visitAdd/visitMul/visitAnd/..."]
    B -- ICmp --> D["visitICmpInst"]
    B -- Cast --> E["visitCastInst"]
    B -- GEP --> F["visitGetElementPtrInst"]
    B -- Select --> G["visitSelectInst"]
    B -- 其他 --> H["对应 visit* 或直接跳过"]
    C --> I{"得到 replacement/new inst ?"}
    D --> I
    E --> I
    F --> I
    G --> I
    H --> I
    I -- 否 --> Z["这条指令本轮结束"]
    I -- 是 --> J["replace uses / erase old inst / push users back to worklist"]
    J --> Z
```

---

## 3. 传统 LLVM 风格里常见的数据结构

成熟版 `InstCombine` 并不只是“有很多规则”而已，它还有一套非常成熟的工作数据结构。

### 3.1 `InstructionWorklist`

这是传统 LLVM 风格里最核心的结构之一。

它管理的是：

- 还有哪些指令需要被重新审视
- 变化发生后，哪些用户应该重新入队
- 如何避免无意义重复和漏掉受影响节点

你可以把它理解成：

**传统 InstCombine 的调度中心。**

它为什么关键？

- 因为传统实现不是每次都重扫整函数
- 而是靠 worklist 精确追踪“变化可能继续传播到哪里”

### 3.2 `Instruction*` / `Value*` / `Use`

`instcombine` 本质上是在重写 use-def 图，所以它天然围绕下面这些对象工作：

- `Instruction*`
  - 当前想要化简的 IR 指令
- `Value*`
  - 指令的操作数、替代值、已有 SSA 值
- `Use`
  - 某个值被谁使用，以及替换后影响会往哪里扩散

如果你把 `SROA` 想成“地址树驱动”，那 `instcombine` 更像是：

**值图和 use-def 链驱动。**

### 3.3 `Constant` / `ConstantInt` / `APInt`

传统 `instcombine` 做大量局部折叠，所以一定会大量依赖：

- `Constant`
- `ConstantInt`
- `APInt`

其中 `APInt` 特别重要，因为它可以：

- 精确表示任意 bitwidth 的整数
- 直接做加减乘除、位运算、移位
- 避免把常量折叠写死成宿主机整数宽度

### 3.4 `IRBuilder<>`

`instcombine` 并不只是“删除指令”，很多时候还会：

- 造一条新的更规范的指令
- 把旧指令的 uses 改到新值上
- 再删掉旧指令

例如：

```llvm
x + x -> shl x, 1
```

这里就需要一个 builder 在旧指令附近插入新指令。

### 3.5 Pattern Match 设施

成熟版 LLVM `InstCombine` 还大量使用：

- `PatternMatch::match`
- `m_Add`
- `m_And`
- `m_Specific`
- `m_APInt`
- `m_OneUse`

这类 matcher 让“识别某种局部图形”变得非常紧凑。

你可以把它看成：

**用声明式局部图匹配，替代大量手写 if-else。**

### 3.6 分析依赖

成熟版 LLVM `InstCombine` 往往还会拿到一批辅助分析或上下文：

- `DataLayout`
- `TargetLibraryInfo`
- `TargetTransformInfo`
- `AssumptionCache`
- `DominatorTree`
- `AAResults`
- `OptimizationRemarkEmitter`

这不代表它变成了“重全局分析 pass”，而是说：

- 很多局部等价变换，需要一点上下文才能安全
- 但它的主工作重心，仍然是局部 combine

### 3.7 传统实现的核心气质

如果把这些数据结构压成一句话，那传统 LLVM 风格 `InstCombine` 的气质就是：

**worklist 调度 + 局部图匹配 + 常量/位宽精确推理 + 变更后邻域重访。**

---

## 4. 这个项目里的 `instcombine` 在管线中的位置

在当前仓库里，优化顺序是：

1. `sroa`
2. `mem2reg`
3. `simplifycfg`
4. `instcombine`
5. `reassociate`
6. `inline`
7. `globaldce`
8. `cse`
9. `gvn`
10. `sccp`
11. `adce`
12. `loop-*`

也就是说，这一轮看到的 IR 已经具备：

- `alloca -> SSA` 的基本整理
- 一轮 CFG 清理

但还没进入：

- 更重的冗余消除
- 更全局的值传播

所以它很适合拿来做：

**面向 SSA 值流的局部整理。**

---

## 5. 这个项目里真实入口在哪里

这个项目里 `instcombine` 的入口主要有三层：

- `runCustomInstCombine(...)`
- `runCustomInstCombineOnFunction(...)`
- `tryRunCustomInstCombineOnInstruction(...)`

整体关系可以画成：

```mermaid
flowchart TD
    A["optimizeModule(...) 当前 pass = instcombine"] --> B["runCustomInstCombine(module, context, error)"]
    B --> C["逐函数调用 runCustomInstCombineOnFunction(function, error)"]
    C --> D["逐 block / 逐 instruction 扫描"]
    D --> E["tryRunCustomInstCombineOnInstruction(instruction)"]
    E --> F["按 Binary / ICmp / Select / Cast 分发规则"]
```

和传统 LLVM 风格最大的差异就在这里：

- 传统：显式 worklist
- 本项目：显式整函数扫描

---

## 6. 这个项目版 `instcombine` 的总体执行策略

如果先不看具体规则，只看算法骨架，这版实现的风格可以概括成：

- 逐函数处理
- 每轮先遍历所有 block
- 每个 block 内顺序扫描所有 instruction
- 只要本轮任何地方发生变化，就再来一整轮
- 直到整函数收敛

### 6.1 总流程图

```mermaid
flowchart TD
    A["进入 runCustomInstCombineOnFunction"] --> B{"声明函数 / 空函数?"}
    B -- 是 --> Z["return true"]
    B -- 否 --> C["localChange = false"]
    C --> D["收集当前函数里的 BasicBlock* 快照"]
    D --> E["逐 block 处理"]
    E --> F["simplifyTrivialPhiNodesInBlock(block)"]
    F --> G["逐 instruction 扫描"]
    G --> H{"tryRunCustomInstCombineOnInstruction 成功?"}
    H -- 是 --> I["localChange = true"]
    H -- 否 --> J{"isTriviallyDeadForInstCombine ?"}
    J -- 是 --> K["erase dead instruction; localChange = true"]
    J -- 否 --> L["继续下一条指令"]
    I --> L
    K --> L
    L --> M{"本轮 block 扫描完?"}
    M -- 否 --> G
    M -- 是 --> N{"还有下一个 block?"}
    N -- 是 --> E
    N -- 否 --> O{"localChange ?"}
    O -- 是 --> C
    O -- 否 --> Z
```

### 6.2 这和传统 worklist 的差别在哪

传统 LLVM 风格：

- 有变化
  - 只把受影响的邻域放回 worklist

这个项目版：

- 有变化
  - 直接整函数再扫一遍

这样做的取舍很明显：

- 好处
  - 代码骨架非常直白
  - 不用维护显式 worklist 状态
  - 更适合教学和扩规则
- 代价
  - 不够精细
  - 收敛时可能会多做一些重复扫描

所以它是一种非常典型的“可读性优先”实现。

---

## 7. 这个项目版 `instcombine` 用到了哪些数据结构

这版实现和前面那篇 `SROA` 文档很不一样。

`SROA` 那边有比较明确的自定义结构体，比如：

- `SROACandidateAlloca`
- `SROALeafSlice`

而这里的 `instcombine`，几乎没有专门为 pass 自己发明一套复杂 `struct`。

它更多是靠：

- LLVM 原生 IR 对象
- 少量局部容器
- 少量局部状态变量

一起撑起整个 pass。

换句话说，这版 `instcombine` 的“数据结构感”，更多体现在：

- 它如何组织扫描状态
- 如何传递模式匹配结果
- 如何安全地边遍历边改写 IR

### 7.1 `Function` / `BasicBlock` / `Instruction`

这是整套 pass 的最外层骨架。

- `Function`
  - 一次 `runCustomInstCombineOnFunction` 的工作单位
- `BasicBlock`
  - 每轮扫描里的 block 级单位
- `Instruction`
  - 具体尝试局部重写的最小单位

这版实现的控制结构就是：

```text
function
  -> blocks
    -> instructions
```

所以它天然更像一个：

**顺序扫描型局部重写器**

而不是图算法型 pass。

### 7.2 `vector<BasicBlock*> blocks`

在每轮扫描开始时，代码会先做：

```cpp
vector<BasicBlock*> blocks;
blocks.reserve(function.size());
for (BasicBlock& block : function) {
    blocks.push_back(&block);
}
```

这张表的作用不是“记录 CFG”，而是：

**拿一份当前函数 block 列表的快照。**

为什么要这么做？

因为 pass 在扫描过程中会修改 IR。

先把 block 指针收集出来，有两个好处：

- 外层遍历更稳定
- 即使中途有局部变化，也不至于一边遍历 block 容器一边被自己改坏

这里它很像一个：

- 当前轮次的扫描计划表

### 7.3 `auto instructionIt = block->begin(); ... instructionIt++`

块内扫描的写法是：

```cpp
for (auto instructionIt = block->begin(); instructionIt != block->end();) {
    Instruction* instruction = &*instructionIt++;
    ...
}
```

这个写法非常关键。

它解决的问题是：

- 当前这条指令可能被 `replaceInstructionWithValue(...)` 删掉
- 也可能被 trivial dead 删除
- 如果先不把 iterator 前移，后面 erase 就容易让遍历状态失效

所以这里的 iterator 不是普通语法细节，而是：

**保证“边扫描边删指令”仍然安全的控制数据结构。**

### 7.4 `bool localChange`

这是整轮 fixed-point 驱动的核心状态位：

```cpp
bool localChange = false;
do {
    localChange = false;
    ...
    if (发生任何改写或删除) {
        localChange = true;
    }
} while (localChange);
```

它的语义就是：

- 这一整轮函数扫描里，有没有发生任何 IR 变化

它相当于替代了传统 worklist 中“队列是否还非空”的一部分收敛职责。

传统 LLVM 风格靠：

- worklist 里是否还有待处理节点

这版实现靠：

- 再扫一轮是否还能继续改

所以 `localChange` 是这里最重要的收敛信号。

### 7.5 `Value* replacement` / `replaceInstructionWithValue(...)`

几乎所有局部规则最后都会落到：

```cpp
bool replaceInstructionWithValue(Instruction& instruction, Value* replacement)
```

它做的事很集中：

1. 检查 replacement 是否有效
2. `instruction.replaceAllUsesWith(replacement)`
3. `instruction.eraseFromParent()`

也就是说，这个 helper 是这版 `instcombine` 的：

**统一提交点（commit point）**

很多规则函数不直接操心：

- 所有 use 怎么改
- 旧指令怎么删

它们只负责回答：

- “如果要替换，这个新值是什么？”

而真正的替换动作由这个 helper 统一完成。

### 7.6 `Constant` / `ConstantInt` / `APInt`

这三样是常量折叠和嵌套常量合并的核心数据结构。

#### `Constant`

用来表达：

- 某条规则最后可以直接折成一个常量值

例如：

```llvm
add i32 3, 4 -> i32 7
```

#### `ConstantInt`

用来判断：

- 某个 operand 是不是整数常量
- 这个常量是不是 `0`
- 是不是 `1`
- 是不是 `-1`
- 是不是 2 的幂

#### `APInt`

这是这里最值得强调的一个。

它负责：

- 任意位宽整数运算
- 位运算
- 精确处理移位
- 检查 power-of-two / exactLogBase2

这意味着这版实现虽然教学化，但在整数常量推理上并不“玩具化”。

它并没有偷懒写成宿主机 `int` 运算，而是老老实实跟着 LLVM 的位宽语义走。

### 7.7 `IRBuilder<>`

一旦规则不是“直接返回已有值”或“直接返回常量”，就要现场造新 IR。

例如：

- `x + x -> shl x, 1`
- `x * 8 -> shl x, 3`
- `udiv x, 8 -> lshr x, 3`
- `icmp eq i1 %c, 0 -> not %c`

这些都会在旧指令位置前，用：

```cpp
IRBuilder<> builder(&instruction);
```

创建新指令。

所以 `IRBuilder<>` 是：

**这版重写器的造指令工具。**

### 7.8 `vector<PHINode*> phisToErase`

在 `simplifyTrivialPhiNodesInBlock(...)` 里，代码会先收集：

```cpp
vector<PHINode*> phisToErase;
```

而不是一边遍历 `PHI` 一边直接删。

这样做的原因很简单：

- 正在遍历 block 头部那串 PHI
- 立刻 erase 容易干扰当前遍历

所以这里采用的是：

- 先 `replaceAllUsesWith`
- 再延迟统一 `eraseFromParent`

它是一个典型的：

**延迟删除队列**

### 7.9 matcher 输出参数：`Value*&` / `ConstantInt*&` / `bool&`

像下面这些 helper：

```cpp
matchCommutativeIntegerBinOpWithConstant(...)
matchIntegerAddSubWithConstant(...)
```

虽然没有自定义 `struct MatchResult`，但其实它们在干的事就是：

- 从某棵局部表达式树里
- 解出“变量那部分是谁”
- 常量那部分是谁
- 当前是不是减法

例如：

```cpp
Value*& variableOperand
ConstantInt*& constantOperand
bool& isSubtraction
```

这组参数本质上就是一份：

**轻量级模式匹配结果载体。**

如果更工程化一点，完全可以把它们打包成 struct。

但当前版本为了可读性和直观性，选择直接用输出参数。

### 7.10 `string name`

这版实现还很在意新指令的可读性。

很多新指令都会带上类似：

- `.shl`
- `.lshr`
- `.and`
- `.add.combine`
- `.icmp.not`

这种后缀。

它不是算法核心，但对调试非常友好，因为你一眼就能看出来：

- 这是不是 `instcombine` 新造的指令
- 它来自哪类规则

所以它更像是：

**教学友好的可观测性数据。**

### 7.11 把这版实现的数据结构压成一句话

如果只压成一句话，我会建议记成：

**这版 `instcombine` 没有官方 LLVM 那种显式 `InstructionWorklist`，它主要靠 `Function/BasicBlock/Instruction` 形成扫描骨架，靠 `localChange` 驱动固定点，靠 `Value* / ConstantInt* / APInt / IRBuilder<>` 实现局部匹配、常量推理和新指令构造。**

---

## 8. 子流程一：`runCustomInstCombineOnFunction(...)`

这是整套项目实现的总控函数。

### 8.1 它做的不是“一轮扫描”，而是“扫描到收敛”

源码骨架很简洁：

```cpp
bool localChange = false;
do {
    localChange = false;
    ...
    for (BasicBlock* block : blocks) {
        simplifyTrivialPhiNodesInBlock(*block);
        for (instruction in block) {
            tryRunCustomInstCombineOnInstruction(...)
            or erase dead inst
        }
    }
} while (localChange);
```

这说明它的策略不是：

- 规则命中一次就结束

而是：

- 本轮局部变化可能暴露下一轮的机会

### 8.2 详细流程图

```mermaid
flowchart TD
    A["进入函数级 instcombine"] --> B{"function 是 declaration 或 empty ?"}
    B -- 是 --> Z["return true"]
    B -- 否 --> C["开始一轮 do-while"]
    C --> D["localChange = false"]
    D --> E["收集 vector<BasicBlock*> blocks"]
    E --> F["for block in blocks"]
    F --> G{"block 仍属于当前 function ?"}
    G -- 否 --> F
    G -- 是 --> H["simplifyTrivialPhiNodesInBlock(block)"]
    H --> I["for instruction in block (early-inc iterator)"]
    I --> J{"tryRunCustomInstCombineOnInstruction 成功 ?"}
    J -- 是 --> K["localChange = true"]
    J -- 否 --> L{"instruction 还在原 block 且 trivially dead ?"}
    L -- 是 --> M["eraseFromParent(); localChange = true"]
    L -- 否 --> N["继续下一条"]
    K --> N
    M --> N
    N --> O{"block 扫描结束 ?"}
    O -- 否 --> I
    O -- 是 --> P{"还有下一个 block ?"}
    P -- 是 --> F
    P -- 否 --> Q{"localChange ?"}
    Q -- 是 --> C
    Q -- 否 --> Z
```

### 8.3 为什么先做 trivial PHI 简化

因为：

- 一些局部规则可能被无意义 PHI 挡住
- 先把 `phi(a, a)`、单输入 PHI、空输入 PHI 清掉
- 会让后面的普通 instruction combine 更容易命中

所以这里的 `PHI` 清理有点像：

**进入 block 内普通规则前的预整理。**

---

## 9. 子流程二：`simplifyTrivialPhiNodesInBlock(...)`

这个 helper 虽然短，但很值得单独讲。

### 9.1 它处理哪些 trivial PHI

它会处理三类：

1. 没有 incoming value
   - 替换成 `undef`
2. 只有一个 incoming value
   - 直接替换成那个值
3. 多个 incoming，但除去自引用后都一样
   - 直接替换成这个共同值

例如：

```llvm
%p = phi i32 [ %x, %bb1 ], [ %x, %bb2 ] -> %x
```

### 9.2 流程图

```mermaid
flowchart TD
    A["进入 simplifyTrivialPhiNodesInBlock(block)"] --> B["phisToErase = {}"]
    B --> C["从 block 头部开始扫描 PHI"]
    C --> D{"当前还是 PHI ?"}
    D -- 否 --> Z["结束 PHI 扫描并统一 erase"]
    D -- 是 --> E{"incoming 数量 = 0 ?"}
    E -- 是 --> F["replacement = undef"]
    E -- 否 --> G{"incoming 数量 = 1 ?"}
    G -- 是 --> H["replacement = 唯一 incoming value"]
    G -- 否 --> I["检查除去自引用后的 incoming 是否全相同"]
    I --> J{"allSame && candidate 存在 ?"}
    J -- 是 --> K["replacement = candidate"]
    J -- 否 --> L["保持原 PHI"]
    F --> M{"replacement 有效且 replacement != phi ?"}
    H --> M
    K --> M
    L --> C
    M -- 否 --> C
    M -- 是 --> N["phi->replaceAllUsesWith(replacement)"]
    N --> O["phisToErase.push_back(phi)"]
    O --> C
    Z --> P["逐个 erase phisToErase"]
    P --> Q["返回是否有删除"]
```

### 9.3 为什么它是 `instcombine` 里的一部分

因为 trivial PHI 的消除，本质上也是：

- 局部
- 等价
- 规范化

它不需要复杂全局分析，却能明显让值图变得更干净。

---

## 10. 子流程三：`tryRunCustomInstCombineOnInstruction(...)`

这个函数是整个项目版 `instcombine` 的规则分发中心。

它的工作方式很直接：

- 先看 instruction 动态类型
- 再把它分发到对应规则族

### 10.1 分发流程图

```mermaid
flowchart TD
    A["输入一条 Instruction"] --> B{"BinaryOperator ?"}
    B -- 是 --> C["先尝试 foldIntegerBinaryOperatorToConstant"]
    C --> D{"成功?"}
    D -- 是 --> Z["replaceInstructionWithValue 并返回 true"]
    D -- 否 --> E["尝试 combineNestedIntegerConstants"]
    E --> F{"成功?"}
    F -- 是 --> Z
    F -- 否 --> G["尝试 simplifyIntegerBinaryOperator"]
    G --> H{"成功?"}
    H -- 是 --> Z
    H -- 否 --> R["return false"]
    B -- 否 --> I{"ICmpInst ?"}
    I -- 是 --> J["simplifyICmpInstruction"]
    J --> K{"成功?"}
    K -- 是 --> Z
    K -- 否 --> R
    I -- 否 --> L{"SelectInst ?"}
    L -- 是 --> M["simplifySelectInstruction"]
    M --> N{"成功?"}
    N -- 是 --> Z
    N -- 否 --> R
    L -- 否 --> O{"CastInst ?"}
    O -- 是 --> P["simplifyCastInstruction"]
    P --> Q{"成功?"}
    Q -- 是 --> Z
    Q -- 否 --> R
    O -- 否 --> R["return false"]
```

### 10.2 这个分发顺序为什么重要

对于 `BinaryOperator`，顺序是：

1. 先常量折叠
2. 再做嵌套常量合并
3. 最后做一般代数简化

这个顺序是有逻辑的：

- 纯常量最确定，优先处理
- 树上常量合并比一般恒等式更“结构性”
- 最后再做更普通的 `x + 0 -> x` 这类规则

所以这里的分发顺序其实已经编码了：

**规则优先级。**

---

## 11. 子流程四：`foldIntegerBinaryOperatorToConstant(...)`

这是最直接的一类规则。

### 11.1 它在做什么

它只处理：

- 两个 operand 都是 `ConstantInt`
- 当前结果类型是整数类型

然后按 opcode 用 `APInt` 算出结果。

支持的 opcode 包括：

- `Add`
- `Sub`
- `Mul`
- `UDiv`
- `SDiv`
- `URem`
- `SRem`
- `And`
- `Or`
- `Xor`
- `Shl`
- `LShr`
- `AShr`

### 11.2 为什么这里要显式防御非法情况

你会看到它对下面这些情况直接返回 `nullptr`：

- 除零
- 余数除零
- 移位量大于等于 bitwidth

这说明它不是“看到常量就无脑算”，而是在老老实实守 LLVM IR 的整数语义边界。

### 11.3 子流程图

```mermaid
flowchart TD
    A["输入 BinaryOperator"] --> B{"两侧都是 ConstantInt 且结果是整数?"}
    B -- 否 --> X["return nullptr"]
    B -- 是 --> C{"opcode 是什么?"}
    C -- Add/Sub/Mul/And/Or/Xor --> D["直接用 APInt 计算"]
    C -- UDiv/SDiv/URem/SRem --> E{"rhs 为 0 ?"}
    E -- 是 --> X
    E -- 否 --> F["用 APInt 计算"]
    C -- Shl/LShr/AShr --> G{"shift >= bitwidth ?"}
    G -- 是 --> X
    G -- 否 --> H["用 APInt 计算"]
    D --> Y["构造 ConstantInt 返回"]
    F --> Y
    H --> Y
```

---

## 12. 子流程五：`combineNestedIntegerConstants(...)`

这是这版实现里最像“小型表达式树整理器”的部分。

### 12.1 它在解决什么问题

它不是处理：

```llvm
add 3, 4
```

这种平面常量折叠。

它处理的是：

```llvm
((x + 3) + 4) - 2
```

这类“常量散落在多层树上”的情况。

目标是把它压成更规范的形状，比如：

```llvm
x + 5
```

### 12.2 它支持的几类嵌套合并

当前主要支持三类：

1. `add/sub` 链上的常量汇总
2. `and` 链上的常量汇总
3. `or/xor` 链上的常量汇总

例如：

```llvm
((x + 8) - 3)   -> x + 5
(x & 255) & 15  -> x & 15
(x | 1) | 4     -> x | 5
(x ^ 3) ^ 7     -> x ^ 4
```

### 12.3 这一步为什么重要

因为很多局部表达式虽然“看起来已经没法做常量折叠”，但其实还不够规范。

把常量往外收紧以后：

- 表达式更短
- 语义更统一
- 后续 `reassociate/cse/gvn` 更容易继续命中

### 12.4 子流程图

```mermaid
flowchart TD
    A["输入 BinaryOperator"] --> B{"结果类型是整数?"}
    B -- 否 --> X["return nullptr"]
    B -- 是 --> C{"opcode = Add ?"}
    C -- 是 --> D["若某侧是常量，尝试把另一侧识别成 add/sub + 常量"]
    D --> E{"识别成功?"}
    E -- 是 --> F["把两层常量合并成一个 add 常量"]
    E -- 否 --> G
    C -- 否 --> H{"opcode = Sub ?"}
    H -- 是 --> I["要求 rhs 是常量，并把 lhs 识别成 add/sub + 常量"]
    I --> J{"识别成功?"}
    J -- 是 --> K["计算新的 combinedConstant，返回 add(variable, C)"]
    J -- 否 --> G
    H -- 否 --> L["尝试把当前指令识别成 commutative op + 常量"]
    L --> M{"outer 匹配成功?"}
    M -- 否 --> X
    M -- 是 --> N["再把 inner 识别成同 opcode + 常量"]
    N --> O{"inner 匹配成功?"}
    O -- 否 --> X
    O -- 是 --> P{"opcode 是 And / Or / Xor ?"}
    P -- And --> Q["合并两个常量位掩码并返回新 and"]
    P -- Or --> R["合并两个常量并返回新 or"]
    P -- Xor --> S["合并两个常量并返回新 xor"]
    P -- 其他 --> X
    F --> Y["返回新指令"]
    K --> Y
    Q --> Y
    R --> Y
    S --> Y
    G --> X
```

### 12.5 这里用到的关键小数据结构

这部分虽然没定义新的 struct，但其实有两组非常关键的“临时语义数据”：

1. `variableOperand + constantOperand`
   - 把一条局部表达式拆成“变量部分”和“常量部分”
2. `isSubtraction`
   - 标记这层到底是 `x + C` 还是 `x - C`

它们一起让函数能把：

- 语法树层面的 `add/sub`

压缩成：

- 一个变量值
- 一个常量偏移
- 一个符号方向

所以它其实已经是在做一个很轻量的“局部代数归一化”。

---

## 13. 子流程六：`simplifyIntegerBinaryOperator(...)`

这是规则覆盖面最广的一支。

### 13.1 它做的事情可以分成三层

1. 恒等式
   - `x + 0 -> x`
   - `x * 1 -> x`
   - `x | 0 -> x`
2. 同操作数化简
   - `x - x -> 0`
   - `x & x -> x`
   - `x ^ x -> 0`
3. 简单 strength reduction
   - `x * 8 -> shl x, 3`
   - `udiv x, 8 -> lshr x, 3`
   - `urem x, 8 -> and x, 7`

### 13.2 高层流程图

```mermaid
flowchart TD
    A["输入 BinaryOperator"] --> B{"结果类型是整数?"}
    B -- 否 --> X["return nullptr"]
    B -- 是 --> C{"opcode 是什么?"}
    C -- Add --> D["处理 x+x, x+0, 0+x"]
    C -- Sub --> E["处理 x-x, x-0"]
    C -- Mul --> F["处理 x*1, x*0, 2^k strength reduction"]
    C -- UDiv --> G["处理 x/1, 0/x, 2^k -> lshr"]
    C -- SDiv --> H["处理 x/1, 0/x"]
    C -- URem --> I["处理 0%x, x%1, 2^k -> and(mask)"]
    C -- SRem --> J["处理 0%x, x%1"]
    C -- And/Or/Xor --> K["处理同值、0、全 1 等布尔恒等式"]
    C -- Shl/LShr/AShr --> L["处理 shift by 0"]
    C -- 其他 --> X
    D --> Y{"命中某条规则?"}
    E --> Y
    F --> Y
    G --> Y
    H --> Y
    I --> Y
    J --> Y
    K --> Y
    L --> Y
    Y -- 否 --> X
    Y -- 是 --> Z["返回 replacement"]
```

### 13.3 为什么这一支是 `instcombine` 的主干

因为它最接近大家对 `instcombine` 的第一印象：

- 小代数规则
- 小布尔规则
- 小强度削弱

你看到这里时，基本就能感受到：

**`instcombine` 的日常工作，并不是“做一个宏大的全局优化”，而是持续不断地把局部表达式修成更顺手的样子。**

---

## 14. 子流程七：`simplifyICmpInstruction(...)`

这一支主要做三类事情：

1. 常量比较折叠
2. 同值比较折叠
3. `i1` 布尔比较化简

例如：

```llvm
icmp eq i32 %x, %x -> true
icmp ne i32 %x, %x -> false
icmp eq i1 %c, 1   -> %c
icmp eq i1 %c, 0   -> not %c
icmp ne i1 %c, 0   -> %c
icmp ne i1 %c, 1   -> not %c
```

### 14.1 子流程图

```mermaid
flowchart TD
    A["输入 ICmpInst"] --> B{"foldICmpInstructionToConstant 成功?"}
    B -- 是 --> Z["返回常量"]
    B -- 否 --> C{"两侧是同一个 Value ?"}
    C -- 是 --> D["按 predicate 返回 true/false"]
    C -- 否 --> E{"两侧都是 i1 比较相关形态?"}
    E -- 否 --> X["return nullptr"]
    E -- 是 --> F["识别 variableOperand + constantOperand"]
    F --> G{"predicate = EQ ?"}
    G -- 是 --> H{"常量是 1 还是 0 ?"}
    H -- 1 --> I["返回 variableOperand"]
    H -- 0 --> J["创建 not variableOperand"]
    G -- 否 --> K{"predicate = NE ?"}
    K -- 否 --> X
    K -- 是 --> L{"常量是 0 还是 1 ?"}
    L -- 0 --> M["返回 variableOperand"]
    L -- 1 --> N["创建 not variableOperand"]
    D --> Z
    I --> Z
    J --> Z
    M --> Z
    N --> Z
```

### 14.2 为什么布尔 `icmp` 是 `instcombine` 的高收益区

因为很多前端或前序 pass 会把布尔值写成：

```llvm
icmp eq i1 %cond, 1
```

但在 canonical form 里，通常更喜欢直接写：

```llvm
%cond
```

或者：

```llvm
not %cond
```

所以这类折叠虽然局部，却特别能提升 IR 可读性和后续优化一致性。

---

## 15. 子流程八：`simplifySelectInstruction(...)` 和 `simplifyCastInstruction(...)`

这两支相对短，但很典型。

### 15.1 `simplifySelectInstruction(...)`

它会处理：

- 常量条件
- true/false 分支相同
- 布尔 `select`

典型例子：

```llvm
select true,  %a, %b -> %a
select false, %a, %b -> %b
select %c, %x, %x    -> %x
select %c, true, false -> %c
select %c, false, true -> not %c
```

### 15.2 `simplifyCastInstruction(...)`

这支目前只做：

- `trunc`
- `zext`
- `sext`

上的整数常量折叠，以及：

- 源类型和目标类型相同时直接去掉 cast

例如：

```llvm
zext i8 3 to i32 -> i32 3
trunc i32 257 to i8 -> i8 1
```

### 15.3 这两支的共同点

它们都属于：

- 规则不算多
- 但非常典型的 local canonicalization

也很适合继续往外扩。

---

## 16. 这个项目版 `instcombine` 刻意没做什么

和成熟版 LLVM 官方 `InstCombine` 相比，这版实现故意留白了很多区域。

当前明显没做的包括：

- 大量浮点规则
- 更复杂的 cast 链折叠
- 指针 / `gep` 规范化
- 更大范围的布尔代数
- `select` / `icmp` / `phi` 之间更深入的互相折叠
- 和 `poison` / `undef` / `nsw` / `nuw` / `exact` 紧耦合的精细规则
- 显式 worklist 驱动的局部增量调度

这不是缺点，而是当前版本的非常明确的定位：

- 先把整数局部规则主线做清楚
- 让每条规则都容易观察
- 让整个 pass 骨架足够短，适合继续扩展

---

## 17. 传统 LLVM 风格 vs 这个项目版：最关键的对照

| 维度 | 传统 LLVM 风格 `InstCombine` | 这个项目里的 `runCustomInstCombineOnFunction` |
| --- | --- | --- |
| 调度方式 | worklist 驱动 | 整函数多轮扫描 |
| 核心收敛信号 | worklist 为空 | `localChange == false` |
| 规则规模 | 非常大，覆盖面广 | 教学化子集 |
| 局部重访 | 精细，只重访受影响邻域 | 粗粒度，再扫整函数 |
| 数据结构重心 | `InstructionWorklist` + matcher + 分析句柄 | `Function/Block/Instruction` + 若干 helper |
| 常量推理 | 很强 | 已支持整数 `APInt` 级折叠 |
| 规则分发 | 大量 `visit*` + matcher | `tryRunCustomInstCombineOnInstruction` 手写分发 |
| CFG/全局依赖 | 主体仍偏局部，但可使用更多上下文 | 几乎纯局部 |
| 工程目标 | 真实生产级 canonicalizer | 可读、可教学、可继续手写扩展 |

---

## 18. 如果你要继续扩这个项目版 `instcombine`

一个比较顺手的扩展顺序通常是：

1. 更完整的 `add/sub/mul` 常量归并
2. 更完整的布尔 `icmp/select` 互相折叠
3. 简单 one-use 驱动的局部重写
4. 更稳妥的 cast 链折叠
5. 简单 pointer / `gep` canonicalization
6. 再考虑是否引入显式 worklist

为什么建议把“显式 worklist”放后面？

因为对这个项目当前阶段来说：

- 规则库还不算大
- 整函数扫描已经足够工作
- 先把规则语义摸熟，比先引入复杂调度更重要

---

## 19. 最后把整件事压成一句话

如果你读完整篇文档，最后只想记一句话，我建议记成：

**传统 LLVM 风格的 `instcombine` 是一个 worklist 驱动的目标无关局部规范化器；而这个项目里的 `runCustomInstCombineOnFunction` 则是它的教学化子集版本，用“整函数多轮扫描 + 类型分发 + 局部规则 helper”的方式，实现了整数常量折叠、嵌套常量合并、代数恒等式、简单强度削弱、`icmp/select/cast` 化简以及 trivial PHI 与 dead instruction 清理。**

---

## 20. 相关源码与参考

项目内最关键的实现位置：

- [CodeGen/CodeGen.cpp](/home/zeke/data/project/llvm_C++/CodeGen/CodeGen.cpp)
  - `replaceInstructionWithValue`
  - `isTriviallyDeadForInstCombine`
  - `foldIntegerBinaryOperatorToConstant`
  - `combineNestedIntegerConstants`
  - `simplifyIntegerBinaryOperator`
  - `simplifyCastInstruction`
  - `simplifySelectInstruction`
  - `simplifyICmpInstruction`
  - `tryRunCustomInstCombineOnInstruction`
  - `runCustomInstCombineOnFunction`
  - `runCustomInstCombine`
  - `simplifyTrivialPhiNodesInBlock`

项目内已有文档：

- [docs/15-custom-instcombine-implementation.md](/home/zeke/data/project/llvm_C++/docs/15-custom-instcombine-implementation.md)
- [README.md](/home/zeke/data/project/llvm_C++/README.md)

LLVM 官方参考：

- InstCombine contributor guide  
  <https://llvm.org/docs/InstCombineContributorGuide.html>
- InstructionWorklist doxygen  
  <https://llvm.org/doxygen/classllvm_1_1InstructionWorklist.html>
- InstCombinerImpl doxygen  
  <https://llvm.org/doxygen/classllvm_1_1InstCombinerImpl.html>

