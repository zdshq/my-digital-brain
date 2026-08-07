# runCustomSCCPOnFunction 到底做了什么：从三值格、可执行边到把常量折进 CFG

这篇文档讲的不是 LLVM 官方源码里的 `SCCP`，而是这个项目自己手写的这套实现：

```cpp
bool runCustomSCCPOnFunction(Function& function, string& error)
bool runCustomSCCP(Module& module, LLVMContext&, string& error)
```

它们位于项目的 `CodeGen/CodeGen.cpp` 中，并且在 `CodeGen::optimizeModule()` 里作为优化流水线中靠后的一个标量优化步骤被调用。

如果只先记一句话，那就是：

**这个项目里的 `SCCP`，本质上是在“只追踪可执行控制流”的前提下，对 SSA 值做三值格常量传播；然后把已经证明成常量的指令替换掉，再配合 `simplifycfg` 把死边、死块和无用 `phi` 收掉。**

但它只做到这里为止。

它**不会**：

- 自己做完整的内存值传播
- 分析 `load/store` 背后的别名关系
- 推导调用返回值
- 像 IPSCCP 那样做跨函数传播

这些事情，不是这版实现的目标。

相关源码位置可以先记这几处：

- `CodeGen/CodeGen.cpp`
  - `SCCPLatticeKind`
  - `SCCPLatticeValue`
  - `SCCPState`
  - `makeUnknownSCCPValue`
  - `makeOverdefinedSCCPValue`
  - `makeConstantSCCPValue`
  - `meetSCCPValues`
  - `getSCCPValueState`
  - `mergeSCCPValueState`
  - `markSCCPBlockExecutable`
  - `markSCCPEdgeExecutable`
  - `evaluateSCCPPhi`
  - `evaluateSCCPSelect`
  - `evaluateSCCPInstruction`
  - `visitSCCPInstruction`
  - `eraseTriviallyDeadInstructionsAfterSCCP`
  - `runCustomSCCPOnFunction`
  - `runCustomSCCP`
- `CodeGen/CodeGen.cpp` 中 `runCustomSimplifyCFGOnFunction`
- `CodeGen/CodeGen.cpp` 中 `isTrackedDataflowValue`
- `CodeGen::optimizeModule()` 里的 pass 顺序定义
- `tests/cases/test_sccp_phi.c`
- `artifacts/test_sccp_phi/ir/10_after_gvn.txt`
- `artifacts/test_sccp_phi/ir/11_after_sccp.txt`

---

## 0. 先记住三句话

如果你还没开始读源码，可以先把下面三句话记住：

1. 这版 `SCCP` 的核心不是“见到常量就折”，而是“只在当前已知可执行的路径上折”。
2. 它维护的不是普通布尔标记，而是一个三值格：`Unknown / Constant / Overdefined`。
3. 它真正让 CFG 收缩的关键，不是常量替换本身，而是“边可不可执行”的传播。

---

## 1. 它在这个项目里的位置

从 `CodeGen::optimizeModule()` 可以看出，这个项目当前的优化顺序是：

```text
sroa
-> mem2reg
-> simplifycfg
-> instcombine
-> reassociate
-> inline
-> globaldce
-> cse
-> gvn
-> sccp
-> adce
-> loop-rotate
-> licm
-> loop-unroll
-> loop-vectorize
```

也就是说，`sccp` 在这里不是最早做的“初始常量折叠器”，而是位于：

- `mem2reg` 之后
- `instcombine / cse / gvn` 之后
- `adce` 之前

这在工程上很有意思：

- 前面的 `mem2reg` 已经把大量局部变量变成 SSA 值
- `instcombine / gvn` 可能已经把一些比较局部的表达式折成常量
- 到 `sccp` 这里，就特别适合去利用“某个分支条件已经变成常量”这件事，把不可达边真的裁掉

### 优化流水线位置图

```mermaid
flowchart LR
    A["sroa"] --> B["mem2reg"]
    B --> C["simplifycfg"]
    C --> D["instcombine"]
    D --> E["reassociate"]
    E --> F["inline"]
    F --> G["globaldce"]
    G --> H["cse"]
    H --> I["gvn"]
    I --> J["sccp"]
    J --> K["adce"]
    K --> L["loop-rotate"]
    L --> M["licm"]
    M --> N["loop-unroll"]
    N --> O["loop-vectorize"]

    style J fill:#ffe6b3,stroke:#c88719,stroke-width:2px
```

---

## 2. 先抓住它的主线

这版 pass 既不是：

- `instcombine`
- 也不是 `gvn`
- 更不是 `adce`

它重点做的是三件事：

1. 给 SSA 值维护一个三值格状态
2. 给 CFG 边维护一个“是否可执行”的事实
3. 在固定点收敛后，把可证常量替换回 IR，并把死 CFG 清掉

所以它表面上看是在改：

- `branch`
- `switch`
- `phi`
- 普通算术/比较/选择指令

但本质上做的是：

**把“值传播”和“控制流可达性”绑在一起，让它们互相增强。**

---

## 3. 它不是在做什么

第一次看这种代码时，很容易把它和别的标量 pass 混在一起。

这里先切开：

### `instcombine` 更像什么

- 它更像局部代数恒等式整理
- 只盯某一条指令周围的小模式
- 不显式维护“这个块是否可执行”

### `gvn` 更像什么

- 它更像“值编号 + 冗余消除”
- 关心表达式等价、支配可见性
- 不直接把 CFG 当成主战场

### `sccp` 更像什么

- 它把 SSA 值放进格里
- 它把 CFG 边放进可执行集合里
- 它不是“看到常量就折”，而是“只有可执行路径上的事实才参与合流”

如果压成一句话：

**这版 `SCCP` 的关注点不是“表达式长得像不像”，而是“这个值在当前可执行路径上究竟是不是常量”。**

---

## 4. 它的整体流程是什么

按源码顺序看，`runCustomSCCPOnFunction` 大概分成 7 个阶段：

1. 过滤空函数 / 声明函数
2. 初始化 `SCCPState`
3. 把参数先记成 `Overdefined`
4. 把入口块标成 executable
5. 用 “block worklist + instruction worklist” 做固定点传播
6. 把已证明为常量的 SSA 指令替换成常量
7. 跑一轮局部死代码清理和 `simplifycfg`

如果画成流程图，就是：

```mermaid
flowchart TB
    A["进入 runCustomSCCPOnFunction"] --> B{"声明函数 / 空函数?"}
    B -- 是 --> Z["直接返回 true"]
    B -- 否 --> C["构造 SCCPState"]
    C --> D["把参数初始化为 Overdefined"]
    D --> E["markSCCPBlockExecutable(entry)"]
    E --> F["进入双工作表固定点循环"]
    F --> G["先弹 block worklist，把块内所有指令入队"]
    G --> H["再弹 instruction worklist"]
    H --> I["visitSCCPInstruction 传播值和可执行边"]
    I --> J{"工作表都空了吗?"}
    J -- 否 --> F
    J -- 是 --> K["扫描函数，把 Constant 状态的 SSA 指令替换成常量"]
    K --> L["eraseTriviallyDeadInstructionsAfterSCCP"]
    L --> M["runCustomSimplifyCFGOnFunction"]
    M --> N["再跑一次 eraseTriviallyDeadInstructionsAfterSCCP"]
    N --> Z
```

---

## 5. 它到底在操作哪些 LLVM 数据结构

这段代码表面上是在“做常量传播”，但实际同时维护三层信息。

第一层是被跟踪的值：

- `Value`
- `Argument`
- `Instruction`
- `Constant`
- `PHINode`
- `SelectInst`

第二层是被跟踪的控制流：

- `BasicBlock`
- `BranchInst`
- `SwitchInst`
- `successor`
- `predecessor`

第三层是常量求值本身：

- `ConstantInt`
- `Constant`
- `DataLayout`
- `ConstantFoldInstOperands(...)`

如果压成一句话：

**这个 pass 真正维护的是“值状态 + 控制流可执行性 + 常量折叠能力”三者之间的耦合。**

### 5.1 除了 LLVM 原生节点，这套 SCCP 还自己定义了哪些数据结构

上面这一节讲的是 LLVM 本身提供的 IR 节点类型。

但如果你继续往源码里看，会发现这套 `SCCP` 还专门定义了几份**项目自己的辅助数据结构**，把“格状态”“边可达性”“工作表去重”这些信息固定下来。

对应源码大致是：

```cpp
enum class SCCPLatticeKind {
    Unknown,
    Constant,
    Overdefined,
};

struct SCCPLatticeValue {
    SCCPLatticeKind kind = SCCPLatticeKind::Unknown;
    Constant* constant = nullptr;
};

struct SCCPState {
    Function& function;
    const DataLayout& dataLayout;

    unordered_map<Value*, SCCPLatticeValue> valueStates;
    unordered_set<BasicBlock*> executableBlocks;
    unordered_map<BasicBlock*, unordered_set<BasicBlock*>> executablePredecessors;

    vector<BasicBlock*> pendingBlocks;
    unordered_set<BasicBlock*> queuedBlocks;
    vector<Instruction*> pendingInstructions;
    unordered_set<Instruction*> queuedInstructions;
};
```

如果先用一句话压缩它们的分工，可以记成：

- `SCCPLatticeKind`
  - 描述值当前处于哪一类格状态
- `SCCPLatticeValue`
  - 描述一个具体值的格状态以及常量载荷
- `SCCPState`
  - 把整个函数这轮 SCCP 运行时需要的上下文都装起来

也就是说，LLVM 原生类型负责表达“IR 里实际有什么指令和块”，而这些项目内结构负责表达：

**当前这套 SCCP 自己脑子里已经推导出来的中间事实。**

### 5.2 `SCCPLatticeKind`：这版实现的核心不变量

先看最小、但最关键的那个：

```cpp
enum class SCCPLatticeKind {
    Unknown,
    Constant,
    Overdefined,
};
```

它表达的是一个典型的 SCCP 三值格：

- `Unknown`
  - 现在还不知道
  - 既不能说它是常量，也不能说它一定不是常量
- `Constant`
  - 现在已经证明成了某个具体常量
- `Overdefined`
  - 现在已经知道它不能再保守地当成单一常量处理

这里最重要的不是枚举本身，而是它背后的“单调收敛方向”：

```text
Unknown -> Constant -> Overdefined
Unknown -> Overdefined
```

也就是说：

- 你可以从“不知道”升级到“是常量”
- 也可以从“不知道”直接升级到“太复杂，只能认为不是单一常量”
- 但一旦成了 `Overdefined`，就不会再退回去

### 三值格关系图

```mermaid
flowchart TB
    U["Unknown"] --> C["Constant"]
    U --> O["Overdefined"]
    C --> O

    style U fill:#eef7ff,stroke:#3a7bd5
    style C fill:#eaf8ea,stroke:#2d8a34
    style O fill:#ffeaea,stroke:#c23b22
```

### 5.3 `SCCPLatticeValue`：枚举之外还要带一个常量载荷

光有 `Unknown / Constant / Overdefined` 还不够。

如果一个值真成了常量，还得知道它具体是什么：

```cpp
struct SCCPLatticeValue {
    SCCPLatticeKind kind = SCCPLatticeKind::Unknown;
    Constant* constant = nullptr;
};
```

它回答的是两个问题：

1. 当前这个值处在哪个格状态
2. 如果它是 `Constant`，那个常量对象是谁

所以你可以把它理解成：

- `kind`
  - 状态标签
- `constant`
  - 当状态是 `Constant` 时的实际 payload

注意这里还做了一个很细的工程选择：

- `undef` / `poison` 不会被当成“正常已知常量”
- 它们会在 `makeConstantSCCPValue` 里被压回 `Unknown`

这表示这版实现不想把“值未定义”误当成“已经知道一个确定常量”。

### 5.4 `SCCPState`：把整个传播现场打包

这份结构是运行期核心容器：

```cpp
struct SCCPState {
    Function& function;
    const DataLayout& dataLayout;

    unordered_map<Value*, SCCPLatticeValue> valueStates;
    unordered_set<BasicBlock*> executableBlocks;
    unordered_map<BasicBlock*, unordered_set<BasicBlock*>> executablePredecessors;

    vector<BasicBlock*> pendingBlocks;
    unordered_set<BasicBlock*> queuedBlocks;
    vector<Instruction*> pendingInstructions;
    unordered_set<Instruction*> queuedInstructions;
};
```

如果把它拆开理解，可以分成四组：

#### 5.4.1 函数级上下文

- `function`
  - 当前正在跑 SCCP 的函数
- `dataLayout`
  - 常量折叠时需要的数据布局信息

#### 5.4.2 值状态表

- `valueStates`
  - `Value* -> SCCPLatticeValue`
  - 这是整个 pass 的“值事实数据库”

#### 5.4.3 可执行控制流事实

- `executableBlocks`
  - 哪些块已经证明是可执行的
- `executablePredecessors`
  - 对每个块来说，哪些前驱边当前是可执行的

这里 `executablePredecessors` 特别重要，因为：

- `phi` 合流不是看“这个块有几个前驱”
- 而是看“这个块当前有几个**可执行前驱**”

#### 5.4.4 双工作表和去重集合

- `pendingBlocks`
- `queuedBlocks`
- `pendingInstructions`
- `queuedInstructions`

这四个成员一起构成：

- block worklist
- instruction worklist
- 对应的去重集合

也就是说，它不是简单“遇到变化就递归往下跑”，而是：

**显式维护两张待处理表，用迭代固定点的方式收敛。**

### 5.5 把这几份结构串起来看

如果把这几个项目内数据结构连成一条线，大概就是：

1. `SCCPLatticeKind`
   - 定义“值状态空间”
2. `SCCPLatticeValue`
   - 给某个值挂上一个具体状态
3. `SCCPState::valueStates`
   - 把整个函数里所有被关心的值装成一张状态表
4. `SCCPState::executableBlocks / executablePredecessors`
   - 给控制流再补一张“可执行事实表”
5. `pendingBlocks / pendingInstructions`
   - 让这些事实能通过工作表逐步传播到固定点

### `SCCPState` 关系图

```mermaid
flowchart LR
    A["SCCPLatticeKind"] --> B["SCCPLatticeValue"]
    B --> C["valueStates: Value -> LatticeValue"]
    C --> D["visitSCCPInstruction"]
    D --> E["executableBlocks"]
    D --> F["executablePredecessors"]
    E --> G["pendingBlocks / queuedBlocks"]
    F --> H["pendingInstructions / queuedInstructions"]
```

---

## 6. 它为什么是“稀疏 + 条件”的

很多人会把 “SCCP” 记成“常量传播的一种”，但这还不够具体。

这里的两个词都不能丢：

### 为什么叫 Sparse

因为它不是对“所有程序点”维护一个大而全的数据流方程表。

它更像：

- 哪个 SSA 值真的参与传播，就给哪个值建状态
- 哪条边真的变成可执行，就把那条边加入集合
- 哪条指令因为某个值发生变化而受影响，就只重算那条指令

这是一种更“按需触发”的传播方式。

### 为什么叫 Conditional

因为它不是把所有 CFG 边一开始都当成活的。

它明确地区分：

- 这个块存在于 CFG 里
- 这个块当前是不是已知可执行
- 这个前驱是不是当前已知会流到这个 `phi`

所以 `phi` 的合流结果，依赖的不是静态 CFG，而是：

**当前已经被证明可执行的边子图。**

### “值传播 + 边传播”联动图

```mermaid
flowchart TB
    A["某个值变成 Constant"] --> B["条件 branch / switch 可判定"]
    B --> C["某些边变成 executable"]
    C --> D["某些 phi 只剩可执行来边"]
    D --> E["phi 结果可能进一步变成 Constant"]
    E --> A
```

这就是它的固定点循环核心。

---

## 7. `runCustomSCCPOnFunction` 到底具体做了什么

### 7.1 它的输入和输出分别是什么

先看函数签名：

```cpp
bool runCustomSCCPOnFunction(Function& function, string& error)
```

它的输入是：

- 当前函数 `function`
- 错误输出字符串 `error`

它的输出不是一份分析结果对象，而是：

- 直接原地改写函数 IR
- 返回 `true / false`

如果成功，函数会被改到一种更收敛的形态：

- 部分 SSA 指令被常量替换
- 死指令被删掉
- `simplifycfg` 之后 CFG 进一步收缩

### 7.2 它的执行流程图

```mermaid
flowchart TB
    A["error.clear()"] --> B{"declaration / empty ?"}
    B -- 是 --> Z["return true"]
    B -- 否 --> C["拿到 parentModule 和 DataLayout"]
    C --> D{"module 存在吗?"}
    D -- 否 --> E["error = 自定义 SCCP 需要 module"]
    E --> F["return false"]
    D -- 是 --> G["构造 SCCPState"]
    G --> H["把参数都标成 Overdefined"]
    H --> I["entry block 标 executable"]
    I --> J["固定点循环：处理 block / instruction worklist"]
    J --> K["扫描所有指令，把 Constant 状态替换成 Constant"]
    K --> L["删掉被替代的旧指令"]
    L --> M["第一次死代码清理"]
    M --> N["runCustomSimplifyCFGOnFunction"]
    N --> O["第二次死代码清理"]
    O --> Z
```

### 7.3 为什么参数一开始先设成 `Overdefined`

源码里一上来就做了这件事：

```cpp
for (Argument& argument : function.args()) {
    if (isTrackedDataflowValue(argument)) {
        state.valueStates[&argument] = makeOverdefinedSCCPValue();
    }
}
```

这说明这版实现对函数参数非常保守。

它没有试图猜：

- 参数是不是某个常量
- 这个函数是不是总被常量调用

而是直接认为：

**参数是“普通未知运行时输入”，不能作为单一常量来传播。**

这和 IPSCCP 的方向正好相反。

### 7.4 为什么入口块要先标 executable

这一句是传播起点：

```cpp
markSCCPBlockExecutable(function.getEntryBlock(), state);
```

原因很朴素：

- 如果入口块都不算可执行
- 那后面的任何指令都不会进工作表
- 整个传播链就启动不起来

所以这个 pass 的“种子事实”其实就两个：

1. 函数参数默认 `Overdefined`
2. 入口块默认 executable

---

## 8. 工作表推进器到底是怎么转起来的

这版实现用了两张工作表：

- `pendingBlocks`
- `pendingInstructions`

外层循环条件是：

```cpp
while (!state.pendingBlocks.empty() || !state.pendingInstructions.empty())
```

它不是随便写两个队列，而是在做一个很典型的“块驱动 + 指令驱动”联动：

1. 先消费 block worklist
2. 把可执行块里的所有指令压进 instruction worklist
3. 再消费 instruction worklist
4. 指令传播时可能：
   - 更新值状态
   - 激活新边
   - 激活新块
   - 重新唤醒某些 `phi`

### 双工作表循环图

```mermaid
flowchart TB
    A["pendingBlocks 非空"] --> B["弹出一个 block"]
    B --> C["把块内所有指令 enqueueInstruction"]
    C --> D["pendingInstructions 非空"]
    D --> E["弹出一条 instruction"]
    E --> F["visitSCCPInstruction"]
    F --> G{"产生新值 / 新边 / 新块 ?"}
    G -- 是 --> H["把受影响 block / instruction 重新入队"]
    G -- 否 --> I["继续"]
    H --> A
    I --> A
```

这里配套的去重集合：

- `queuedBlocks`
- `queuedInstructions`

就是为了避免同一个块、同一条指令在还没被消费前被反复塞进工作表。

---

## 9. `makeConstantSCCPValue` 为什么还要特判 `undef/poison`

先看它的逻辑：

```cpp
SCCPLatticeValue makeConstantSCCPValue(Constant* constant) {
    if (!constant || isUnknownLikeSCCPConstant(constant)) {
        return makeUnknownSCCPValue();
    }
    ...
}
```

这个设计非常关键。

它表达的不是：

- “只要是 LLVM Constant，就都是好常量”

而是：

- “只有能当作确定运行时值使用的常量，才算 `Constant`”

所以：

- `nullptr` 不算
- `undef`
- `poison`

都被压回 `Unknown`

这表示这版实现刻意避免把：

- “没定义”
- “值不稳定”

误当成：

- “已经有一个确定常量”

---

## 10. `mergeSCCPValueState`：格状态到底怎么合流

这是值状态传播的核心合流点。

它不是简单地“新事实覆盖旧事实”，而是按格规则单调推进。

### 10.1 它的规则可以先压成这样

- 当前是 `Unknown`
  - 任何非 `Unknown` 新信息都能写进去
- 当前是 `Constant`
  - 如果来了相同常量，不变
  - 如果来了不同常量或 `Overdefined`，升级成 `Overdefined`
- 当前是 `Overdefined`
  - 不再变化

### 10.2 它的内部流程图

```mermaid
flowchart TB
    A["进入 mergeSCCPValueState"] --> B{"value 可跟踪吗?"}
    B -- 否 --> Z["return false"]
    B -- 是 --> C["如果 incoming 是 Constant，先走 makeConstantSCCPValue 归一化"]
    C --> D{"current.kind == Unknown ?"}
    D -- 是 --> E{"incoming 还是 Unknown ?"}
    E -- 是 --> Z
    E -- 否 --> F["current = incoming"]
    F --> Y["return true"]
    D -- 否 --> G{"current.kind == Constant ?"}
    G -- 是 --> H{"incoming == Unknown ?"}
    H -- 是 --> Z
    H -- 否 --> I{"incoming 也是相同 Constant ?"}
    I -- 是 --> Z
    I -- 否 --> J["current = Overdefined"]
    J --> Y
    G -- 否 --> K["current 已经是 Overdefined"]
    K --> Z
```

### 10.3 为什么它是“只会越来越保守”

这段逻辑真正保证的是：

- 传播一定会收敛
- 不会出现状态来回震荡

因为它从来不会让状态朝更精确的方向“回退”：

- `Overdefined` 不会回到 `Constant`
- `Constant(11)` 不会回到 `Unknown`

这正是工作表算法能停下来的基础之一。

---

## 11. `evaluateSCCPPhi`：它不是看所有来边，而是只看可执行来边

这是 Conditional 的核心体现。

先看它干的事：

1. 找到这个 `phi` 所在块
2. 去 `state.executablePredecessors` 里看，当前哪些前驱边真的可执行
3. 只对这些可执行来边做值状态合流

### `phi` 评估流程图

```mermaid
flowchart TB
    A["进入 evaluateSCCPPhi"] --> B["拿到 phi 所在 block"]
    B --> C{"这个 block 有 executable predecessors 记录吗?"}
    C -- 否 --> Z["返回 Unknown"]
    C -- 是 --> D["merged = Unknown"]
    D --> E["遍历 phi 每个 incoming"]
    E --> F{"incoming block 当前可执行吗?"}
    F -- 否 --> E
    F -- 是 --> G["取 incoming value 的格状态"]
    G --> H["merged = meet(merged, incomingState)"]
    H --> I{"merged 变成 Overdefined 了吗?"}
    I -- 是 --> Y["提前结束"]
    I -- 否 --> E
    Y --> X["如果至少看过一个可执行来边，返回 merged；否则返回 Unknown"]
```

### 11.1 为什么这里不能看静态 CFG 上的所有来边

假设有：

```llvm
if (true) goto then else else
merge:
  %x = phi [11, then], [22, else]
```

如果你把静态 CFG 上的两条来边都算进去，那 `%x` 会被合成：

- 11 和 22 冲突
- 于是只能变成 `Overdefined`

但 SCCP 真正想表达的是：

- 当前 `else` 这条边根本不执行
- 所以 `%x` 实际只应该看 `[11, then]`

这样 `%x` 就能被保成常量 11。

这正是 SCCP 和“普通常量传播”拉开差距的地方。

---

## 12. `evaluateSCCPSelect`：把 `select` 当成一类受条件驱动的值合流

`select` 不是 `phi`，但它和条件有天然关系，所以源码给它单独开了 special case。

### 它的规则是什么

- 如果条件已经是常量
  - 直接返回被选中的那个分支值状态
- 如果条件还不是常量
  - 就把 true-value 和 false-value 的格状态做一次 `meet`

### `select` 评估流程图

```mermaid
flowchart TB
    A["进入 evaluateSCCPSelect"] --> B["取 conditionState"]
    B --> C{"conditionState 是 Constant 吗?"}
    C -- 是 --> D{"它真的是 ConstantInt 吗?"}
    D -- 否 --> E["返回 Overdefined"]
    D -- 是 --> F["根据 true/false 分支选其中一个值"]
    F --> Z["返回那个值的格状态"]
    C -- 否 --> G["取 trueState"]
    G --> H["取 falseState"]
    H --> I["返回 meet(trueState, falseState)"]
```

### 这里为什么没有显式看 executable edge

因为 `select` 本身不是 CFG 边，它是一个表达式级条件选择。

对它来说：

- 条件若已知
  - 就选一侧
- 条件未知
  - 就合流两侧

这和 `phi` 那种“真有控制流来边”的语义不同。

---

## 13. `evaluateSCCPInstruction`：普通指令怎么进入格

这段 helper 是值求解总入口。

它处理的是：

- `phi`
- `select`
- 普通纯指令
- 内存 / 副作用指令

### 13.1 它的大致分类

1. `void` 指令
   - 不返回可跟踪的 SSA 值
2. `phi`
   - 走 `evaluateSCCPPhi`
3. `select`
   - 走 `evaluateSCCPSelect`
4. 有内存读写或副作用
   - 直接 `Overdefined`
5. 其余纯指令
   - 若所有操作数都是已知常量，就交给 `ConstantFoldInstOperands`

### `evaluateSCCPInstruction` 流程图

```mermaid
flowchart TB
    A["进入 evaluateSCCPInstruction"] --> B{"结果类型是 void ?"}
    B -- 是 --> Z["返回 Unknown"]
    B -- 否 --> C{"是 PHI ?"}
    C -- 是 --> D["evaluateSCCPPhi"]
    C -- 否 --> E{"是 Select ?"}
    E -- 是 --> F["evaluateSCCPSelect"]
    E -- 否 --> G{"mayReadOrWriteMemory 或 mayHaveSideEffects ?"}
    G -- 是 --> H["返回 Overdefined"]
    G -- 否 --> I["遍历 operands，取每个 operandState"]
    I --> J{"有 operand 是 Overdefined ?"}
    J -- 是 --> H
    J -- 否 --> K{"有 operand 是 Unknown ?"}
    K -- 是 --> Z
    K -- 否 --> L["把常量 operands 交给 ConstantFoldInstOperands"]
    L --> M{"折叠成功 ?"}
    M -- 是 --> N["返回 Constant(folded)"]
    M -- 否 --> H
```

### 13.2 为什么内存 / 副作用指令直接判成 `Overdefined`

因为这版实现不打算建：

- memory lattice
- alias-aware memory SSA
- 调用效果建模

所以：

- `load`
- `store`
- 可能有副作用的 `call`

只要进入这里，基本都不会被当成“单一可证常量”。

这是一种明显保守但很稳的工程选择。

### 13.3 `ConstantFoldInstOperands` 在这里扮演什么角色

这版实现自己没有手写一大堆：

- 整数加减乘除求值
- 位运算求值
- cast 折叠
- icmp/fcmp 折叠

而是把“所有 operand 都已经是常量”的那一步，交给：

```cpp
ConstantFoldInstOperands(&instruction, constantOperands, state.dataLayout)
```

这意味着：

- SCCP 自己负责“哪些操作数现在算常量了”
- 具体“常量和常量算出来是什么”，更多是复用 LLVM 已有折叠器

---

## 14. `visitSCCPInstruction`：真正把值传播和边传播接起来

这可以说是整个 pass 的中枢。

因为它既会：

- 处理控制流终结指令
- 也会处理普通 SSA 值定义指令

### 14.1 它先做什么

一进来先检查：

- 这条指令所在块是不是 executable

如果块都还不可执行，那这条指令现在根本没有分析意义，直接跳过。

### 14.2 它对 `branch` 做什么

对于无条件 `br`：

- 直接把唯一后继边标记成 executable

对于条件 `br`：

- 条件是 `Constant`
  - 只标记被选中的那条边
- 条件是 `Overdefined`
  - 两条边都标记 executable
- 条件是 `Unknown`
  - 暂时一条边都不新增

### 14.3 它对 `switch` 做什么

逻辑和条件 `branch` 类似：

- 条件已知具体整型常量
  - 只标记命中的 case successor
- 条件 `Overdefined`
  - 所有 successor 都标记 executable
- 条件 `Unknown`
  - 暂时不扩张边

### 14.4 它对普通 SSA 指令做什么

如果这条指令本身是可跟踪值：

1. `evaluateSCCPInstruction`
2. 把结果送进 `mergeSCCPValueState`
3. 如果状态真的变了
   - 用 `enqueueSCCPUsers` 把它的用户指令重新入队

### `visitSCCPInstruction` 全流程图

```mermaid
flowchart TB
    A["进入 visitSCCPInstruction"] --> B{"parent block 可执行吗?"}
    B -- 否 --> Z["直接返回"]
    B -- 是 --> C{"是 BranchInst ?"}
    C -- 是 --> D{"无条件 branch ?"}
    D -- 是 --> E["mark 唯一后继边 executable"]
    D -- 否 --> F["取 conditionState"]
    F --> G{"conditionState 是 Constant ?"}
    G -- 是 --> H["只 mark 被选中的那条边"]
    G -- 否 --> I{"conditionState 是 Overdefined ?"}
    I -- 是 --> J["两条边都 mark executable"]
    I -- 否 --> Z
    C -- 否 --> K{"是 SwitchInst ?"}
    K -- 是 --> L["按 constant / overdefined / unknown 处理后继边"]
    K -- 否 --> M{"是其它 terminator ?"}
    M -- 是 --> N["所有后继边都 mark executable"]
    M -- 否 --> O{"是 tracked dataflow value ?"}
    O -- 否 --> Z
    O -- 是 --> P["evaluateSCCPInstruction"]
    P --> Q{"mergeSCCPValueState 真的更新了吗?"}
    Q -- 是 --> R["enqueueSCCPUsers"]
    Q -- 否 --> Z
```

### 14.5 为什么 block 已 executable、但边还要单独维护

这是很多人第一次看会疑惑的点。

原因是：

- “块可执行” 只能说明这个块会被进入
- 但 `phi` 合流需要知道的是：
  - “到底是哪几条前驱边会流进来”

所以只存 `executableBlocks` 还不够。

必须再存：

- `executablePredecessors[successor]`

这样 `phi` 才能只看真正活着的 incoming。

---

## 15. `markSCCPEdgeExecutable`：为什么块已执行时还要重唤醒 `phi`

这段 helper 很短，但非常关键。

逻辑是：

1. 先把 `predecessor -> successor` 这条边登记进 `executablePredecessors`
2. 如果 `successor` 这个块是第一次变 executable
   - 把整个块入 block worklist
3. 如果块之前就已经 executable
   - 只把块开头的 `phi` 指令重新入 instruction worklist

### 这段逻辑的核心直觉

假设某个 merge block 之前已经因为一条来边执行过了。

后来又新发现第二条来边也 executable。

这时：

- 整个块不需要当作“第一次出现的新块”
- 但它开头的 `phi` 结果可能要重新变

所以这时重新唤醒 `phi` 就够了。

### `markSCCPEdgeExecutable` 流程图

```mermaid
flowchart TB
    A["进入 markSCCPEdgeExecutable"] --> B["把 predecessor 登记到 executablePredecessors[successor]"]
    B --> C{"这条边之前已经登记过吗?"}
    C -- 是 --> Z["return false"]
    C -- 否 --> D{"successor 是第一次变 executable 吗?"}
    D -- 是 --> E["enqueueBlock(successor)"]
    E --> Y["return true"]
    D -- 否 --> F["只遍历 successor 开头连续的 PHI"]
    F --> G["把这些 PHI enqueueInstruction"]
    G --> Y
```

---

## 16. `getSCCPValueState` 为什么先查 `Constant` 再查 `valueStates`

这段 helper 逻辑看起来简单，但它决定了：

- IR 里字面常量
- pass 推导出来的常量

会被统一成同一种 lattice view。

它的顺序是：

1. `value == nullptr`
   - `Unknown`
2. `value` 本身就是 `Constant`
   - 直接包装成 `Constant` lattice
3. 否则去 `state.valueStates` 查
4. 查不到
   - `Unknown`

这意味着：

- `%x = add i32 3, 8`
  - 操作数 `3` 和 `8` 并不需要事先在 `valueStates` 里登记
  - 它们天然就能被视作 lattice 常量

这让传播逻辑简洁很多。

---

## 17. `isTrackedDataflowValue` 在这里起什么作用

SCCP 并没有试图给“所有 Value”建格。

它借了项目里已有的 helper：

```cpp
bool isTrackedDataflowValue(const Value& value) {
    if (isa<Argument>(value)) {
        return true;
    }

    auto* instruction = dyn_cast<Instruction>(&value);
    return instruction && !instruction->getType()->isVoidTy();
}
```

这意味着当前项目里 SCCP 真正关心的是：

- 参数
- 非 `void` 指令结果

它不关心：

- `store`
- `ret`
- `br`
- 纯控制流终结器的“结果值”

所以如果压成一句话：

**这版 SCCP 的值格空间，只覆盖“能在 SSA 图里继续被别人当作值使用”的那些节点。**

---

## 18. 最后为什么还要做两轮清理

固定点结束后，源码没有马上停。

它还做了：

1. 把 Constant 状态的 SSA 指令替换成真正 `Constant`
2. 删一轮 trivially dead 指令
3. 跑 `runCustomSimplifyCFGOnFunction`
4. 再删一轮 trivially dead 指令

### 18.1 第一轮死代码清理在清什么

当某些 SSA 指令被替换成常量后：

- 原来的算术指令
- 比较指令
- `phi`

可能已经没人用了。

这时先删一轮，能让后面的 CFG 更干净。

### 18.2 为什么还要专门跑 `runCustomSimplifyCFGOnFunction`

因为 SCCP 自己并不直接手写：

- 删除死块
- 合并线性块
- 折叠常量分支成无条件跳转
- 删 trivial `phi`

这些事情，它复用了项目已有的 `simplifycfg`。

也就是说，这版 SCCP 的职责分工是：

- 我负责把“值 + 边”的事实推导出来
- CFG 的具体清理手术，交给现成的 `runCustomSimplifyCFGOnFunction`

### 18.3 第二轮死代码清理为什么还需要

因为 `simplifycfg` 之后还会产生新的无用指令。

比如：

- 条件被删掉以后，原条件计算链可能没人用了
- merge block 合并后，一些中间值可能失去用户

所以再跑一次 `eraseTriviallyDeadInstructionsAfterSCCP` 很自然。

### 清理阶段关系图

```mermaid
flowchart LR
    A["固定点传播结束"] --> B["常量替换"]
    B --> C["第一次死代码清理"]
    C --> D["runCustomSimplifyCFGOnFunction"]
    D --> E["第二次死代码清理"]
```

---

## 19. 放到 `test_sccp_phi` 里看会更直观

这个项目里专门补了一个测试：

```c
int main() {
    int x = getint();
    int same = (x == x);
    int base = 3;
    int y;

    if (same) {
        y = base + 8;
    } else {
        y = base + 19;
    }

    int doubled = y + y;
    putint(doubled - y);
    return 0;
}
```

这个样例很适合讲这版 SCCP 的定位，因为它刻意制造了三层现象：

1. `x == x`
   - 前面的 `instcombine` / `gvn` 很容易看出它恒真
2. `if (same) ... else ...`
   - CFG 上仍然可能还保留两条边
3. `y` 在 merge 处本来是个二选一的值
   - 但如果只有一条来边可执行，它就应该塌成常量

### 19.1 `10_after_gvn` 的形状

在 `artifacts/test_sccp_phi/ir/10_after_gvn.txt` 里，IR 大意是：

- `br i1 true, label %then, label %else`
- `ifcont` 里已经只剩 `putint(11)`
- 但 `else` 块和 CFG 骨架还在

也就是说：

- 值层面的很多折叠其实已经发生了
- 但 CFG 还没完全收干净

### 19.2 `11_after_sccp` 的形状

到了 `artifacts/test_sccp_phi/ir/11_after_sccp.txt`：

- `else` 块不见了
- merge 结构不见了
- 整个函数变成直线代码

也就是：

```llvm
entry:
  %calltmp = call i32 @getint()
  %calltmp12 = call i32 @putint(i32 11)
  ret i32 0
```

### `10_after_gvn -> 11_after_sccp` 变化图

```mermaid
flowchart LR
    A["10_after_gvn\nentry -> then/else -> ifcont\nbranch 已经是 true\ncall 参数已经是 11"] --> B["11_after_sccp\nentry 直达 putint(11)\nelse 块与 merge 都消失"]
```

这正好说明：

**在这个项目当前的 pass 顺序里，SCCP 的一个非常实际的价值，是把“前面已经暴露出来、但还没真正吃掉的常量条件 CFG”收干净。**

---

## 20. 它和这个项目里别的分析基础设施是什么关系

这个项目里还有一些更“分析 bundle”式的 helper，比如：

- `FunctionAnalysisBundle`
- `buildBlockDataflow`
- `computeDominators`
- `computeLiveness`

但这版 SCCP 并没有走那条大 bundle 路线。

它更轻：

- 不建完整块级 use-def bundle
- 不算 dominator
- 不算 liveness
- 只维护自己需要的最小事实

也就是说，这版实现不是：

- “先做一整套通用分析，再在上面跑 SCCP”

而是：

- “直接围绕 SCCP 自己需要的状态，手写最小运行时结构”

这也让 `SCCPState` 显得特别直接。

---

## 21. 为什么这版实现故意保守

这版代码能工作的前提，是它刻意放弃了很多更复杂、但更强的传播来源。

比如：

- 参数不猜常量
- 内存读写不追踪
- 副作用指令直接 `Overdefined`
- 纯算术类指令只有在 operand 都已知常量时才折

这种保守带来的好处是：

- 代码短
- 不容易错
- 很适合教学阅读
- 它和前面的 `mem2reg / instcombine / gvn` 能自然衔接

代价则是：

- 传播能力明显弱于成熟 LLVM SCCP
- 很多本来理论上能推成常量的值，这里不会去碰

---

## 22. 如果按“传统编译器”的术语给它定性，它属于哪一类

如果你用经典教材的说法来给这版代码定性，它大概是：

- SSA-based
- sparse
- worklist-driven
- path-sensitive only through executable edges
- conservative on memory

也就是：

**一个教学风格、只覆盖 SSA 标量值的保守型 SCCP。**

它已经具备了 SCCP 最核心的骨架：

- 三值格
- 稀疏传播
- 条件可执行边
- `phi` 只看活前驱
- 固定点收敛
- 传播后再做 CFG 清理

---

## 23. 它当前支持的范围和刻意保守的边界

这版实现当前最擅长的是：

- `phi`
- `select`
- 纯算术/比较/转换类 SSA 指令
- 依赖常量条件的 `branch`
- 依赖常量条件的 `switch`

它当前明显不打算覆盖的是：

- `load` 的内存常量传播
- 过程间参数常量传播
- 调用返回值分析
- 更细的 `undef/poison` 语义传播
- 基于别名分析的内存值格

所以它更适合拿来做：

- 学 SCCP 的最小骨架
- 理解“值格”和“可执行边”的联动
- 看 pass 管线里为什么常常要把 SCCP 放在一些局部整理 pass 后面

而不是用来追求极限优化强度。

---

## 24. 最后把整件事压成一句话

`runCustomSCCPOnFunction` 的本质可以概括成一句话：

**它从入口块和参数出发，用“双工作表 + 三值格 + 可执行边集合”的方式，把函数当前 IR 上能在可执行路径里证明成常量的 SSA 值找出来；再把这些常量替换回 IR，并借助 `simplifycfg` 把因此暴露出来的死分支、死块和多余 `phi` 一起收掉。**

---

## 25. 你可以带着哪些问题回去重读源码

如果你准备回去对着 `CodeGen/CodeGen.cpp` 再读一遍，这几个问题会特别有帮助：

1. 为什么 `phi` 必须只看 `executablePredecessors`，而不是静态前驱表？
2. 为什么参数一开始就设成 `Overdefined`，而不是 `Unknown`？
3. 为什么 `Unknown` 和 `Overdefined` 都不是“常量”，但语义差别又那么大？
4. 为什么 `markSCCPEdgeExecutable` 在块已 executable 时只重唤醒 `phi`？
5. 为什么这版 pass 不直接自己删块，而是要借助 `runCustomSimplifyCFGOnFunction`？
6. `10_after_gvn` 已经把 `putint` 参数折成 11 了，为什么还要 `11_after_sccp`？
7. 如果以后想把这版实现继续增强，下一步最值得补的是：
   - 更细的 `icmp` / `select` 语义？
   - 更强的调用建模？
   - 还是内存值传播？

如果你能带着这些问题重新读一遍 `runCustomSCCPOnFunction` 以及它周围那几个 helper，这版手写 `SCCP` 的骨架就会非常清楚。
