# SimplifyCFG 到底做了什么：从常量分支折叠、空钻石到块合并

这篇文档讲的不是 LLVM 官方源码里的 `SimplifyCFGPass`，而是这个项目自己手写的这套实现：

```cpp
bool runCustomSimplifyCFGOnFunction(Function& function, string& error)
bool runCustomSimplifyCFG(Module& module, LLVMContext&, string& error)
```

它们位于项目的 `CodeGen/CodeGen.cpp` 中，并且在 `CodeGen::optimizeModule()` 里作为优化流水线的一环被调用。

如果只先记一句话，那就是：

**这个项目里的 `SimplifyCFG`，本质上是在不改变程序语义的前提下，把“多余的基本块、空跳转、恒真恒假的条件分支、只为喂 `phi` 而存在的空 diamond”压扁成更直接的控制流和值流。**

相关源码位置可以先记这几处：

- `CodeGen/CodeGen.cpp`
  - `simplifyTrivialPhiNodesInBlock`
  - `removeUnreachableBlocksFromFunction`
  - `foldConstantConditionalBranch`
  - `foldEmptyBranchDiamondToSelect`
  - `redirectTrampolineBlocks`
  - `mergeLinearBlocks`
  - `runCustomSimplifyCFGOnFunction`
- `CodeGen/CodeGen.cpp` 中 `CodeGen::optimizeModule()` 里的 pass 顺序定义
- `tests/cases/test_simplifycfg_constant_branch.c`
- `tests/cases/test_simplifycfg_diamond.c`
- `artifacts/test_simplifycfg_constant_branch/`
- `artifacts/test_simplifycfg_diamond/`

---

## 0. 先记住三句话

如果你还没开始读源码，可以先把下面三句话记住：

1. `SimplifyCFG` 的工作不是“发明新值”，而是把已经存在的值流和控制流换一种更简单的形状表达出来。
2. 它最典型的命中模式，就是常量条件分支、空跳转块、空 diamond 和 trivial `phi`。
3. 这版实现最大的工程难点，不是“删块”本身，而是删块、改边、合并块之后，如何始终维护好 `phi` 的合法性。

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

也就是说，`simplifycfg` 现在属于整条流水线里很靠前的“规范化与清理阶段”，位置是在：

- `mem2reg` 之后
- `instcombine` 之前

这样安排的含义是：

- `sroa + mem2reg` 先把局部变量值流尽量 SSA 化
- `simplifycfg` 紧接着把最显眼的空块、常量分支、空 diamond 先压平
- 后面的 `instcombine / inline / gvn / sccp / loop` 再在更干净的 CFG 上继续工作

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

    style C fill:#ffe6b3,stroke:#c88719,stroke-width:2px
```

---

## 2. 先抓住它的主线

这个 pass 不是做“值等价消除”，也不是做“代数化简”。

它重点处理的是两件事：

1. 把控制流结构变简单
2. 把仅由控制流形状带来的 `phi` 和中转块消掉

所以它看起来是在“改 CFG”，但本质上会连带影响：

- `phi`
- `select`
- 可达块集合
- basic block 数量
- 后续 `ADCE` / 其它 cleanup pass 能删掉多少东西

---

## 3. 它的整体流程是什么

`runCustomSimplifyCFGOnFunction` 的主循环不是“一次扫完就结束”，而是：

- 每轮做一批局部简化
- 如果这一轮有变化，就再来一轮
- 直到 CFG 稳定为止

但如果只记这三句，其实还不够。

因为 `runCustomSimplifyCFGOnFunction` 本身并不是某一个具体的优化规则，它更像是：

**这个项目里 `SimplifyCFG` 的函数级总调度器。**

也就是说：

- 真正执行局部变换的，是下面那些 helper
  - `simplifyTrivialPhiNodesInBlock`
  - `foldConstantConditionalBranch`
  - `foldEmptyBranchDiamondToSelect`
  - `removeUnreachableBlocksFromFunction`
  - `redirectTrampolineBlocks`
  - `mergeLinearBlocks`
- `runCustomSimplifyCFGOnFunction` 真正负责的是：
  - 按什么顺序调用这些 helper
  - 为什么某些 helper 做完后要立刻再清一次 `phi`
  - 为什么必须一轮一轮反复跑到稳定

可以先把它想成：

```text
helper = 具体手术动作
runCustomSimplifyCFGOnFunction = 手术流程编排器
```

---

### 3.1 它到底在操作哪些 LLVM 数据结构

这段代码表面上是在“改 CFG”，但实际同时维护两层结构。

第一层是控制流图本身：

- `Function`
  - 整个函数对象
  - 是所有 `BasicBlock` 的宿主
- `BasicBlock`
  - CFG 的节点
- `BranchInst`
  - 控制流边的主要来源
- `successors(block)` / `predecessors(block)`
  - 用来遍历 CFG 边关系

第二层是 SSA 值流：

- `Instruction`
  - 所有 IR 指令的公共基类
- `PHINode`
  - CFG 汇合点上的 SSA 值选择器
- `Value`
  - `phi` incoming、`select` 结果、普通 SSA 值都属于它
- `ConstantInt`
  - 判断条件分支是否已经是编译期常量
- `UndefValue`
  - 某些 trivial `phi` 被删掉时的兜底替代值

如果压成一句话：

**这个函数不是只在改 `BasicBlock` 和 `BranchInst`，而是在同时维护“CFG 边关系”和“`PHINode` incoming 关系”的一致性。**

---

### 3.2 为什么它不是一边遍历函数一边直接删块

源码里你会看到，每一轮它都会先做一次：

```cpp
vector<BasicBlock*> blocks;
for (BasicBlock& block : function) {
    blocks.push_back(&block);
}
```

这不是多余，而是很关键。

原因是下面这些 helper 都可能真的修改 IR：

- 删除 `BasicBlock`
- 合并 `BasicBlock`
- 改写 `BranchInst`
- 把一个块里的 `Instruction` 搬到另一个块里

如果直接写成：

```cpp
for (BasicBlock& block : function) {
    ...
}
```

然后循环体里把某个块删掉，当前遍历状态就很容易失效。

所以作者先拍一张“当前轮次的 block 名单快照”，再在这张快照上做操作。

但快照也不是绝对安全的，因为快照里的某个块可能在前一个 helper 里已经被删掉了。

因此后面又会紧跟这个判断：

```cpp
if (block->getParent() != &function) {
    continue;
}
```

它的意思是：

- 这个 `BasicBlock*` 曾经属于当前函数
- 但它现在可能已经被删除或并入别的块了
- 只有还挂在当前 `Function` 下面的块，才继续处理

所以这一整套写法的本质是：

**先拍一份块指针快照，再用 `getParent()` 过滤掉已经失效的块。**

---

### 3.3 它为什么要把 `phi` 清理插这么多次

这是整段函数最值得注意的地方。

你会发现它不是只在开头清一次 `phi`，而是：

- 一开始先清一次
- 删不可达块后再清一次
- 重定向 trampoline 块后再清一次
- 合并线性块后最后再清一次

这说明作者并不把 `phi` 清理当成一个独立阶段，而是把它当成：

**每次 CFG 改写之后都要顺手做的 SSA 修补和收尾动作。**

原因很简单：

- 一旦删了一条边
- 一旦删了一个块
- 一旦改了 predecessor / successor
- 一旦合并了两个块

某些 `PHINode` 就可能立刻退化成：

- 没有 incoming
- 只有一个 incoming
- 多个 incoming 其实都一样

这时候如果不立刻清掉这些 trivial `phi`，后面的 CFG 结构判断就会一直被“过时的 SSA 壳子”干扰。

所以 `runCustomSimplifyCFGOnFunction` 的一个核心设计思想其实是：

```text
每做一步结构性 CFG 变换
就立刻收一遍 SSA 表层垃圾
```

---

### 3.4 如果把它压成一段真正完整的话

可以把 `runCustomSimplifyCFGOnFunction` 记成下面这段话：

`runCustomSimplifyCFGOnFunction` 不是单个优化规则，而是这个项目里 `SimplifyCFG` 的函数级总调度器：它以 `llvm::Function` 为操作对象，先把当前函数中的 `BasicBlock` 拍成一份 `vector<BasicBlock*>` 快照，避免在遍历过程中删块、并块导致迭代状态失效；然后在一个 fixpoint 循环里，按顺序反复执行若干局部和全局 CFG 清理动作，包括 trivial `PHINode` 折叠、常量条件分支折叠、空 diamond 改写成 `select`、不可达块删除、纯跳板块重定向以及线性块合并；而每次只要 CFG 结构发生变化，它又会立刻再清理一轮 `phi`，因为在 LLVM 的 SSA IR 里，`PHINode` 的 incoming 列表必须始终和 CFG 的前驱边保持一致，否则 IR 会立刻变得不合法；所以这段代码本质上不是“只改控制流”，而是在同时维护 `Function` / `BasicBlock` / `BranchInst` 构成的控制流图和 `PHINode` / `Value` 构成的 SSA 值流，直到整张函数图不再发生新的局部变化为止。

---

### 3.5 把它整体画成“总调度器流程图”

如果不只看单轮 block 扫描，而是把它整个函数级 orchestration 画出来，大概是下面这样：

```mermaid
flowchart TD
    A["runCustomSimplifyCFGOnFunction(Function)"] --> B{"declaration / empty ?"}
    B -- 是 --> Z["直接返回 true"]
    B -- 否 --> C["进入 fixpoint 循环"]
    C --> D["拍一份 blocks 快照 vector<BasicBlock*>"]
    D --> E["逐块做局部简化: trivial phi / constant branch / empty diamond"]
    E --> F["函数级清理: removeUnreachableBlocks"]
    F --> G["再次逐块清理 trivial phi"]
    G --> H["函数级清理: redirectTrampolineBlocks"]
    H --> I["再次逐块清理 trivial phi"]
    I --> J["函数级清理: mergeLinearBlocks"]
    J --> K["再次 removeUnreachableBlocks"]
    K --> L["最后逐块清理 trivial phi"]
    L --> M{"本轮 localChange ?"}
    M -- 是 --> C
    M -- 否 --> N["CFG 稳定，返回 true"]
```

流程图如下：

```mermaid
flowchart TD
    A["进入 runCustomSimplifyCFGOnFunction"] --> B{"声明函数或空函数?"}
    B -- 是 --> Z["直接返回"]
    B -- 否 --> C["遍历当前所有 basic block"]
    C --> D["简化 trivial phi"]
    D --> E["折叠常量条件分支"]
    E --> F["把空 diamond 改写成 select"]
    F --> G["删除不可达块"]
    G --> H["再次清理 trivial phi"]
    H --> I["重定向 trampoline 空跳转块"]
    I --> J["再次清理 trivial phi"]
    J --> K["合并线性 block 链"]
    K --> L["再次删除不可达块"]
    L --> M["最后再清理一次 trivial phi"]
    M --> N{"这一轮是否发生变化?"}
    N -- 是 --> C
    N -- 否 --> O["函数 CFG 稳定，结束"]
```

这里最值得注意的是：

- `phi` 清理被插了很多次
- 删除块、重定向边、合并块之后，都会再次清理 `phi`

这说明作者的思路不是“先分析完再统一改”，而是：

**每做一步结构性变换，就顺手把新暴露出来的 trivial `phi` 再压一遍。**

---

## 4. 它具体做了哪些变换

这一节按源码里的 helper 函数一个个看。

如果你想先有一个全局地图，可以先看这张对照表：

| helper | 它识别什么结构 | 它做什么 | 最直接的收益 |
| --- | --- | --- | --- |
| `simplifyTrivialPhiNodesInBlock` | trivial `phi` | 用真实值或 `undef` 替换 `phi` | 去掉无意义汇合点 |
| `foldConstantConditionalBranch` | 条件已经是常量的 `br` | 条件跳转改成无条件跳转 | 删掉不会走的边 |
| `foldEmptyBranchDiamondToSelect` | 两个分支都是空跳转的 diamond | `phi` 改成 `select`，控制流改直连 | 从控制流选择改成数据流选择 |
| `removeUnreachableBlocksFromFunction` | 从入口不可达的块 | 修 `phi` 后删除死块 | CFG 更小、更干净 |
| `redirectTrampolineBlocks` | 纯跳板块 | 让前驱直接跳真实后继 | 消掉中转边 |
| `mergeLinearBlocks` | 1 对 1 线性块链 | 合并两个 block | 压平块链、减少 terminator |

### 4.1 `simplifyTrivialPhiNodesInBlock`

它会删除三类“平凡 `phi`”：

1. 没有 incoming 的 `phi`
   用 `undef` 替代
2. 只有 1 个 incoming 的 `phi`
   直接用那个 incoming 值替代
3. 虽然有多个 incoming，但所有有效 incoming 都相同
   直接用共同的那个值替代

这一步的直觉很简单：

如果一个 `phi` 最终并没有真的在“多路径值合流”，那它只是个语法壳子，不需要保留。

可以把它想成：

```text
phi 还像不像“分支汇合点的选择器”？
如果不像，就把它拆掉。
```

---

### 4.2 `foldConstantConditionalBranch`

它处理这种情况：

```llvm
br i1 true, label %then, label %else
```

或者：

```llvm
br i1 false, label %then, label %else
```

如果条件已经是 `ConstantInt`，那就没必要保留条件分支了，直接改成无条件跳到实际会走的那个后继。

同时它还会做一件非常关键的事：

- 从未被选中的后继块里，删掉来自当前块的 `phi` incoming

也就是先修 `phi`，再改边。

否则 CFG 虽然改了，但 `phi` 里还残留旧前驱，会立刻不合法。

### 4.2.1 把源码逻辑逐行压成 6 步

对应 `CodeGen.cpp` 里的实现，这个函数真正做的事情可以压成下面 6 步：

1. 取出当前块的 terminator，并确认它是 `BranchInst`
2. 确认它是条件分支，而不是无条件 `br`
3. 取出分支条件，并确认它是 `ConstantInt`
4. 根据常量真假，算出：
   - 哪个后继是 `takenSuccessor`
   - 哪个后继是 `untakenSuccessor`
5. 先从 `untakenSuccessor` 的所有 `phi` 里删掉“来自当前块”的 incoming
6. 再把原来的条件分支改写成跳向 `takenSuccessor` 的无条件分支

如果写成接近源码的伪代码，就是：

```cpp
bool foldConstantConditionalBranch(BasicBlock& block) {
    auto* branch = dyn_cast<BranchInst>(block.getTerminator());
    if (!branch || !branch->isConditional()) {
        return false;
    }

    auto* constantCondition = dyn_cast<ConstantInt>(branch->getCondition());
    if (!constantCondition) {
        return false;
    }

    BasicBlock* takenSuccessor = ...;
    BasicBlock* untakenSuccessor = ...;
    if (takenSuccessor == untakenSuccessor) {
        return false;
    }

    removeIncomingValuesForPredecessor(*untakenSuccessor, block);
    BranchInst::Create(takenSuccessor, branch);
    branch->eraseFromParent();
    return true;
}
```

这段代码虽然不长，但其实体现了 CFG 改写里一个非常重要的工程习惯：

**先把 IR 的“引用关系”修好，再改真正的控制流边。**

---

### 4.2.2 `takenSuccessor` 和 `untakenSuccessor` 是怎么选出来的

源码里这一段很值得单独看：

```cpp
BasicBlock* takenSuccessor = branch->getSuccessor(constantCondition->isZero() ? 1u : 0u);
BasicBlock* untakenSuccessor = branch->getSuccessor(constantCondition->isZero() ? 0u : 1u);
```

先记住 LLVM 条件分支的约定：

```llvm
br i1 %cond, label %then, label %else
```

这里：

- `getSuccessor(0)` 对应“条件为真时走的后继”
- `getSuccessor(1)` 对应“条件为假时走的后继”

于是：

- 如果 `constantCondition->isZero()` 为假，也就是条件不是 0
  - 说明条件为真
  - `takenSuccessor = successor(0)`
  - `untakenSuccessor = successor(1)`
- 如果 `constantCondition->isZero()` 为真
  - 说明条件为假
  - `takenSuccessor = successor(1)`
  - `untakenSuccessor = successor(0)`

可以画成下面这样：

```mermaid
flowchart TD
    A["br i1 cond, label S0, label S1"] --> B{"cond 是否为 0?"}
    B -- 否 --> C["taken = S0"]
    B -- 否 --> D["untaken = S1"]
    B -- 是 --> E["taken = S1"]
    B -- 是 --> F["untaken = S0"]
```

这个判断很朴素，但要是这里想反了，整个后继方向就会反，程序语义会直接错掉。

---

### 4.2.3 为什么 `takenSuccessor == untakenSuccessor` 时直接返回

源码里还有这个判断：

```cpp
if (takenSuccessor == untakenSuccessor) {
    return false;
}
```

它的意思是：

- 虽然这是一个“条件分支”
- 但真分支和假分支其实都跳到同一个块

例如：

```llvm
br i1 true, label %merge, label %merge
```

这种结构当然也可以进一步简化，但这里作者没有在这个 helper 里处理，而是选择：

- 如果两个后继一样，就不在这里改
- 让后续别的 CFG 清理步骤去收这种情况

这样做的好处是，这个 helper 的语义边界非常清楚：

**它只处理“二选一中，已经知道哪条边永远不会走”的情况。**

---

### 4.2.4 为什么一定要先修 `phi`

这是这个函数最关键、也最容易被忽略的一点。

先看一个带 `phi` 的例子：

```llvm
entry:
  br i1 true, label %then, label %else

then:
  br label %merge

else:
  br label %merge

merge:
  %x = phi i32 [ 1, %then ], [ 2, %else ], [ 3, %entry ]
  ret i32 %x
```

这里只是为了说明问题，假设 `merge` 的 `phi` 里恰好还记录了来自 `%entry` 的 incoming。

当 `entry` 里的条件分支被折叠后，真实 CFG 会变成：

```text
entry -> then
else  -> merge
then  -> merge
```

如果你**先改边**，不先修 `phi`，那就会出现一个不一致：

- CFG 里 `entry` 已经不再指向 `%else`
- 但 `%else` 或其后续活块里的 `phi` 还可能保留“来自 `%entry` 的 incoming”

这时候 IR 的“图结构”和 `phi` 的“前驱声明”就对不上了。

而作者现在的做法是：

1. 先调用 `removeIncomingValuesForPredecessor(*untakenSuccessor, block)`
2. 把 `untakenSuccessor` 开头所有 `phi` 中来自当前 `block` 的 incoming 全删掉
3. 然后再改掉 `block` 的 terminator

这样能保证：

- 一旦 CFG 边消失
- 相关 `phi` incoming 也已经同步消失

换句话说：

**`phi` 不是“附带信息”，它本身就是 CFG 的一部分逻辑约束。**

---

### 4.2.5 `removeIncomingValuesForPredecessor` 到底做了什么

`foldConstantConditionalBranch` 真正依赖的，不只是“知道要删哪条边”，还依赖这个 helper：

```cpp
void removeIncomingValuesForPredecessor(BasicBlock& successor, BasicBlock& predecessor)
```

它的工作方式是：

1. 从 `successor` 开头开始遍历指令
2. 只处理开头连续出现的 `PHINode`
3. 对每个 `phi`，反复查找：
   - 有没有来自 `predecessor` 的 incoming
4. 只要有，就删掉
5. 一直删到这个 `phi` 不再包含该前驱为止

这个“反复删到没有为止”很重要，因为理论上一个 `phi` 里可能出现多个来自同一前驱的 incoming。

可以把这个 helper 的局部流程画成：

```mermaid
flowchart TD
    A["进入 successor 块"] --> B["从块头开始遍历指令"]
    B --> C{"当前指令是 phi 吗?"}
    C -- 否 --> Z["停止，后面不再是 phi 区"]
    C -- 是 --> D["查找来自 predecessor 的 incoming"]
    D --> E{"找到了吗?"}
    E -- 是 --> F["removeIncomingValue"]
    F --> D
    E -- 否 --> G["处理下一个 phi"]
    G --> C
```

所以在 `foldConstantConditionalBranch` 里，它其实承担的是：

**先把“这条边存在过”的所有 `phi` 痕迹擦掉。**

---

### 4.2.6 一个完整的前后对照例子

假设原始 IR 是：

```llvm
entry:
  br i1 false, label %then, label %else

then:
  br label %merge

else:
  br label %merge

merge:
  %v = phi i32 [ 10, %then ], [ 20, %else ]
  ret i32 %v
```

因为条件恒为 `false`，所以：

- `takenSuccessor = %else`
- `untakenSuccessor = %then`

这个 helper 做完后，逻辑上会得到：

```llvm
entry:
  br label %else

then:
  br label %merge

else:
  br label %merge

merge:
  %v = phi i32 [ 20, %else ]
  ret i32 %v
```

此时 `phi` 还没被这个 helper 自己消掉，但已经变成：

- 只有一个 incoming 的 trivial `phi`

接下来在同一轮或下一轮里：

- `simplifyTrivialPhiNodesInBlock`
  会把它继续折叠成普通值

于是你就能看到，这个函数虽然只做了一小步，但它会“解锁”后面的更多简化。

---

### 4.2.7 这个 helper 的完整流程图

把 `foldConstantConditionalBranch` 本身压成一张流程图，大概就是：

```mermaid
flowchart TD
    A["foldConstantConditionalBranch(block)"] --> B["取 terminator"]
    B --> C{"是 BranchInst 吗?"}
    C -- 否 --> Z["return false"]
    C -- 是 --> D{"是条件分支吗?"}
    D -- 否 --> Z
    D -- 是 --> E["取 branch->getCondition()"]
    E --> F{"是 ConstantInt 吗?"}
    F -- 否 --> Z
    F -- 是 --> G["根据真假计算 taken / untaken successor"]
    G --> H{"taken == untaken ?"}
    H -- 是 --> Z
    H -- 否 --> I["removeIncomingValuesForPredecessor(untaken, block)"]
    I --> J["创建 br takenSuccessor"]
    J --> K["删除旧 conditional branch"]
    K --> L["return true"]
```

如果你想用一句更工程的话总结它，可以这么记：

**`foldConstantConditionalBranch` 做的不是“把 if(true) 变简单”这么一句空话，而是“在保证 `phi` 一致性的前提下，把一个已知结果的二路分支收缩成单路跳转”。**

---

### 4.3 `foldEmptyBranchDiamondToSelect`

这是这个项目里最有代表性的 `SimplifyCFG` 变换之一。

它专门识别下面这种“空 diamond”：

```text
        entry
       /     \
    then     else
       \     /
       ifcont
```

并且要求：

- `then` 和 `else` 都是纯跳转块
- 它们不是入口块
- 没有地址被取走
- 不是异常处理块
- 两个分支都只有一个前驱
- 两个分支都跳到同一个 merge block
- merge block 恰好有两个前驱
- merge block 里的 `phi` 类型必须是 first-class type，且不能是 `token`

### 4.3.1 这里的类型检查到底是什么意思

这一句很容易让人卡住：

```cpp
if (!phi->getType()->isFirstClassType() || phi->getType()->isTokenTy()) {
    return false;
}
```

先说结论：

**这里不是在说“只有普通标量才行”，而是在说“这个 `phi` 的结果类型必须能合法参与值流改写，而且还不能是特殊的 `token`”。**

不过如果要把这件事说严谨，必须把：

- 官方文档里的“语义定义”
- LLVM 18 头文件里的“实现判断”

分开看。

#### 先看官方 LangRef 的定义

根据 LLVM 官方 LangRef：

- `First Class Types`
  - 指的是：**可以由 instruction 产生出来的值类型**
- `Single Value Types`
  - 指的是：**从 CodeGen 角度看，能够作为寄存器值处理的类型**
- `select`
  - 要求两个候选值具有 **相同的 first-class type**
- `phi`
  - 它的 value incoming 也要求是 **first-class type**
- `token`
  - 官方文档又单独强调：**`token` 类型不适合出现在 `phi` 或 `select` 里**

所以如果你问：

> `isFirstClassType()` 的定义到底是不是“能不能被寄存器直接加载”？

严谨答案是：

**不是。**

更接近“能不能当寄存器单值”的，是：

- `Single Value Types`

而不是：

- `First Class Types`

---

#### 再看 LLVM 18 头文件里的实现判断

你本机 LLVM 18 的 `llvm/IR/Type.h` 里，和这件事最相关的是这三个判断：

- `isFirstClassType()`
  - 在实现层面，大体等于：
    - 只要不是 `FunctionTy`
    - 也不是 `VoidTy`
    - 就算 first-class
- `isSingleValueType()`
  - 实现层面只把下面这些当成“寄存器单值”：
    - 整数
    - 浮点
    - 指针
    - 向量
    - 少数目标特殊类型
- `isAggregateType()`
  - 只把下面这些当成聚合体：
    - `array`
    - `struct`
  - 注意：
    - `vector` 不算 aggregate

也就是说，在 **当前这个项目实际使用的 LLVM 18** 里：

- 数组和结构体其实也是 `first-class type`
- 但它们 **不是** `single-value type`

这正是最容易让人混的地方。

---

#### 把三个概念放到一张表里看

为了不把这几个词混起来，最好把 LLVM 里三个很容易混的概念一起分清楚：

1. `isFirstClassType()`
2. `isSingleValueType()`
3. `isAggregateType()`

| 概念 | 更严谨的含义 | 你可以先怎么理解 |
| --- | --- | --- |
| `first-class type` | 指令能产出的值类型 | 合法的 IR 值类型 |
| `single-value type` | CodeGen 视角下可作为寄存器值处理的类型 | 更接近“寄存器单值” |
| `aggregate type` | 聚合体类型 | 数组/结构体对象 |

所以你要特别注意一件事：

**在 LLVM 18 里，数组和结构体其实也是 first-class type。**

这和很多人最开始的直觉不一样。

也正因为如此，这里的“`isFirstClassType()`”不能被粗暴理解成：

- “是不是普通标量”
- “是不是能直接被寄存器加载”

更准确的理解应该是：

- “这个类型至少是一个合法的 IR 值类型”

但这还不够，所以代码里又额外排除了：

- `token`

---

#### 这句代码为什么严谨上是说得通的

现在再回头看这句：

```cpp
if (!phi->getType()->isFirstClassType() || phi->getType()->isTokenTy()) {
    return false;
}
```

它并不是在表达：

- “这个 `phi` 一定得是最典型的寄存器单值”

它更接近在表达：

1. 先确保这至少是一个合法值类型
2. 再单独排除官方文档明确说过“不适合做 `phi` / `select`”的 `token`

所以从 **官方 LangRef + LLVM 18 实现** 两边一起看，这段判断的意思可以严谨地压成：

**先用 `isFirstClassType()` 确保 `phi` 的结果类型属于合法值类型范围，再用 `isTokenTy()` 排除 `select` 不能安全承接的特殊类型。**

---

#### 这一节的官方参考

- LLVM LangRef: First Class Types
  - https://llvm.org/docs/LangRef.html
- LLVM LangRef: Single Value Types
  - https://llvm.org/docs/LangRef.html
- LLVM LangRef: `phi`
  - https://llvm.org/docs/LangRef.html
- LLVM LangRef: `select`
  - https://llvm.org/docs/LangRef.html
- LLVM LangRef: Token Type
  - https://llvm.org/docs/LangRef.html
- LLVM doxygen / Type.h
  - https://llvm.org/doxygen/classllvm_1_1Type.html
- 本机 LLVM 18 头文件
  - `/usr/lib/llvm-18/include/llvm/IR/Type.h`

---

### 4.3.2 为什么还要单独排除 `token`

因为 `token` 非常特殊。

`token` 不是普通程序数据值，它更像 LLVM 内部某些特殊语义的“控制/同步凭证”。

例如：

- 某些 intrinsic 返回 `token`
- 某些异常、同步、bundle 相关机制会涉及 `token`

关键点在于：

**`select` 不能拿 `token` 当候选值类型。**

而 `foldEmptyBranchDiamondToSelect` 这个 helper 最终要做的事情恰好是：

```llvm
%v = phi ty [ a, %then ], [ b, %else ]
```

改成：

```llvm
%v.select = select i1 %cond, ty a, ty b
```

所以这里真正的约束是：

- 这个 `phi` 的类型不仅要是合法 `Value`
- 还必须是那种能安全搬到 `select` 上的值类型

于是作者才写成：

```cpp
isFirstClassType() && !isTokenTy()
```

而不是只写：

```cpp
isFirstClassType()
```

如果只写 `isFirstClassType()`，那 `token` 这种特殊值就会漏进来。

---

### 4.3.3 为什么 `<4 x i32>` 可以，而 `[4 x i32]` 看起来就别扭

这也是最容易问出来的地方。

很多人第一次看到：

- `<4 x i32>`
- `[4 x i32]`

会觉得：

- “不都是 4 个 `i32` 吗？”

但在 LLVM 里它们语义完全不同。

#### `<4 x i32>`：向量值

它更像：

- 一个 SIMD 寄存器值
- 一个整体 SSA 值
- 一个可以直接整体参与运算的对象

例如：

```llvm
%sum = add <4 x i32> %a, %b
```

这在 LLVM 里完全自然。

#### `[4 x i32]`：数组对象

它更像：

- 一个聚合体
- 一段布局好的对象
- 一个“装了 4 个元素”的容器

它的典型操作更接近：

- `extractvalue`
- `insertvalue`
- `alloca`
- `load/store`
- `getelementptr`

而不是：

- 直接做 `add`
- 直接做向量算术

所以虽然：

- 向量和数组都“看起来像多个元素组成”

但 LLVM 对它们的理解是：

- 向量：一个整体值
- 数组：一个聚合对象

可以压成这张小表：

| 类型 | 在 LLVM 里的直觉 | 更像什么 |
| --- | --- | --- |
| `i32` | 普通 SSA 值 | 标量寄存器值 |
| `ptr` | 普通 SSA 值 | 地址值 |
| `<4 x i32>` | 一个整体向量值 | SIMD 寄存器 |
| `[4 x i32]` | 一个聚合对象 | 数组对象 |
| `{i32, i32}` | 一个聚合对象 | 结构体对象 |
| `token` | 特殊控制语义值 | 语义凭证，不是普通数据 |

---

### 4.3.4 常见疑惑 FAQ

#### Q1. 我能不能把 “first-class type” 理解成“通过指针传进来的变量”？

不能。

这两个概念没有直接关系。

例如：

```llvm
define void @foo(ptr %p)
```

这里：

- `%p` 是一个指针参数
- 它的类型是 `ptr`
- `ptr` 本身就是 first-class type

所以“通过指针传进来”不等于“不是 first-class”，反而：

- 指针 `ptr` 恰恰是最典型的 first-class type 之一

---

#### Q2. `<4 x i32>` 为什么能算 first-class？它难道不是数组吗？

不是数组语义。

它是：

- 向量值
- 一个整体 SSA 值
- 可以直接参与向量算术和 `select`

也就是说：

```llvm
%c = add <4 x i32> %a, %b
```

这是正常的。

但：

```llvm
%c = add [4 x i32] %a, %b
```

这种数组加法在语义上就不成立。

所以真正的区别不是“都有 4 个元素”，而是：

- 向量是一个可整体运算的值
- 数组是一个聚合对象

---

#### Q3. 数组能不能变成向量？

可以，但这里也要分清楚两层意思。

第一层：

- `[4 x i32]` 和 `<4 x i32>` 不是同一个 LLVM 类型

第二层：

- 某些数组访问模式是可以被编译器向量化的

例如 C 代码：

```c
for (int i = 0; i < 4; i++) {
    c[i] = a[i] + b[i];
}
```

优化器可能把它识别成：

- 一次向量加载
- 一次向量加法
- 一次向量写回

所以更准确地说是：

**数组本身不是向量类型，但数组上的规则访问模式经常可以被优化器改写成向量操作。**

---

#### Q4. 那为什么这里不直接写 `isSingleValueType()`？

这是一个很好的问题。

从工程直觉上，你可能会觉得：

- 既然 `select` 更像在选一个“普通寄存器值”
- 那是不是直接检查 `isSingleValueType()` 更自然？

但作者这里写的是：

- `isFirstClassType() && !isTokenTy()`

这说明这版实现在类型边界上采取的是一种更宽、但仍然保守的策略：

- 先排除明显不该进来的类型
- 再单独排除 `token`

也就是说，这段代码并不是在精确表达：

- “只允许最典型的寄存器单值”

而是在表达：

- “至少得是合法值类型，而且绝不能是 token”

对这份教学实现来说，这样写比较直接，也比较贴近它真正需要防住的非法情况。

---

#### Q5. 这句检查最该怎么记？

你可以把它直接记成：

**这里是在确认：merge block 里的 `phi` 结果，必须是那种能够被安全改写成 `select` 结果的值；`token` 这种特殊语义值绝对不能参与这次改写。**

---

如果满足这些条件，它就会把：

```llvm
%v = phi i32 [ 1, %then ], [ 2, %else ]
```

改成：

```llvm
%v.select = select i1 %cond, i32 1, i32 2
```

然后：

- 把原来的条件分支改成直接跳 merge block
- 删除 merge block 里对应的 `phi`
- 让 `then/else` 两个空块后续变成可删状态

这个变换的本质是：

**把“控制流选择值”改写成“数据流选择值”。**

也就是从：

```text
先分叉控制流
再在 merge 点用 phi 选值
```

变成：

```text
不再真的分叉
直接用 select 产出结果值
```

---

### 4.4 `removeUnreachableBlocksFromFunction`

这一步会：

1. 从函数入口重新做一次可达性收集
2. 找出所有不可达块
3. 先把这些死块从外部活块的 `phi` incoming 里摘掉
4. 再真正删除这些块

这里有两个细节很重要：

- 它不是盲删，而是先修补活块里的 `phi`
- 它分两阶段删块：先 `dropAllReferences()`，再 `eraseFromParent()`

这样做是为了避免在 IR 结构仍然互相引用时直接擦除，导致悬空引用或不一致状态。

---

### 4.5 `redirectTrampolineBlocks`

这里的 trampoline block 可以理解成“纯中转跳板块”。

识别条件很严格：

- 只能有一条无条件 `br`
- 不能是入口块
- 不能被取地址
- 不能是 EH pad
- 块里除了 terminator 不能有任何别的指令

如果有：

```text
pred -> trampoline -> succ
```

它会直接把所有前驱改成：

```text
pred -> succ
```

同时，如果 `succ` 开头有 `phi`，它还会把原来来自 `trampoline` 的 incoming 拆成“来自每个真实前驱”的 incoming。

所以这一步干的其实不是“单纯删空块”，而是：

**把一层假的 CFG 中转边，重新映射回真实来源边。**

---

### 4.6 `mergeLinearBlocks`

这一步处理的是更“实”的一对线性块：

- `block` 只有一个前驱
- `predecessor` 只有一个后继
- 两者形成一条 1 对 1 链

也就是：

```text
predecessor -> block
```

并且没有别的分叉或汇合。

在这种情况下，它会：

1. 处理 `block` 开头的 `phi`
2. 把 `block` 的后继块中，所有来自 `block` 的 `phi` incoming 改成来自 `predecessor`
3. 删除 `predecessor` 原来的 terminator
4. 把 `block` 的指令整体搬进 `predecessor`
5. 删除 `block`

这一招的效果是：

- basic block 数量变少
- 层层跳转的链条被压平
- 后续分析和 `ADCE` / 其它 cleanup pass 都更简单

---

## 5. 为什么它要一轮一轮反复跑

因为这些变换彼此会“解锁”。

一个很常见的链式反应是：

1. 常量分支折叠后，一个分支块变不可达
2. 不可达块删除后，merge 点的 `phi` 变成 trivial `phi`
3. `phi` 删除后，一个块可能只剩空跳转
4. 空跳转块被重定向后，两块形成 1 对 1 线性关系
5. 最终触发 block merge

也就是说，它不是几个互相独立的小优化，而是一串能连续传播的结构化压缩。

### 连锁反应图

```mermaid
flowchart LR
    A["常量条件分支"] --> B["一条边消失"]
    B --> C["某些块不可达"]
    C --> D["删除不可达块"]
    D --> E["phi incoming 变少"]
    E --> F["trivial phi 被删"]
    F --> G["空跳转块暴露出来"]
    G --> H["redirect trampoline"]
    H --> I["形成线性块链"]
    I --> J["merge linear blocks"]
```

---

## 6. 用测试样例看它到底改了什么

这个项目已经准备了两个专门的测试：

- `tests/cases/test_simplifycfg_constant_branch.c`
- `tests/cases/test_simplifycfg_diamond.c`

这两个例子正好对应这个 pass 最核心的两个能力。

---

## 7. 例子一：常量条件分支折叠

源程序：

```c
int main() {
    if (1) {
        putint(7);
    } else {
        putint(9);
    }

    return 0;
}
```

### 7.1 `simplifycfg` 之前

来自：

- `artifacts/test_simplifycfg_constant_branch/ir/03_after_mem2reg.txt`

关键 IR 形态是：

```llvm
define i32 @main() {
entry:
  br i1 true, label %then, label %else

then:
  %calltmp = call i32 @putint(i32 7)
  br label %ifcont

ifcont:
  ret i32 0

else:
  br label %ifcont
}
```

对应的 CFG 可以画成：

```mermaid
flowchart TD
    A["entry: br true"] --> B["then: putint(7)"]
    A --> C["else: 空跳转"]
    B --> D["ifcont: ret 0"]
    C --> D
```

---

### 7.2 `simplifycfg` 之后

来自：

- `artifacts/test_simplifycfg_constant_branch/ir/04_after_simplifycfg.txt`

IR 变成：

```llvm
define i32 @main() {
entry:
  %calltmp = call i32 @putint(i32 7)
  ret i32 0
}
```

对应 CFG：

```mermaid
flowchart TD
    A["entry: putint(7); ret 0"] --> B["exit"]
```

---

### 7.3 它经历了哪些源码级步骤

这个例子很适合看连锁反应：

1. `foldConstantConditionalBranch`
   把 `br i1 true` 改成直接跳 `then`
2. `removeUnreachableBlocksFromFunction`
   把 `else` 删掉
3. `redirectTrampolineBlocks`
   如果 `ifcont` 或某个块只剩空中转，就把边绕过去
4. `mergeLinearBlocks`
   把剩下的线性块合成一个块

最终，整个函数只剩一个 `entry` 块。

---

## 8. 例子二：空 diamond 折叠成 `select`

源程序：

```c
int main() {
    int x = getint();
    int y = 0;

    if (x > 0) {
        y = 1;
    } else {
        y = 2;
    }

    putint(y);
    return 0;
}
```

### 8.1 `simplifycfg` 之前

来自：

- `artifacts/test_simplifycfg_diamond/ir/03_after_mem2reg.txt`

关键 IR：

```llvm
define i32 @main() {
entry:
  %calltmp = call i32 @getint(), !codex.source.var !0
  %cmptmp = icmp sgt i32 %calltmp, 0
  br i1 %cmptmp, label %then, label %else

then:
  br label %ifcont

ifcont:
  %y.phi = phi i32 [ 1, %then ], [ 2, %else ], !codex.source.var !1
  %calltmp3 = call i32 @putint(i32 %y.phi)
  ret i32 0

else:
  br label %ifcont
}
```

这里你会发现：

- `then` 没有真正计算
- `else` 也没有真正计算
- 两个分支块存在的唯一意义，就是给 `phi` 提供“来自哪条边”的信息

对应 CFG：

```mermaid
flowchart TD
    A["entry: 计算 %cmptmp"] --> B["then: 空跳转"]
    A --> C["else: 空跳转"]
    B --> D["ifcont: phi(1,2) -> putint"]
    C --> D
```

---

### 8.2 `simplifycfg` 之后

来自：

- `artifacts/test_simplifycfg_diamond/ir/04_after_simplifycfg.txt`

IR 变成：

```llvm
define i32 @main() {
entry:
  %calltmp = call i32 @getint(), !codex.source.var !0
  %cmptmp = icmp sgt i32 %calltmp, 0
  %y.phi.select = select i1 %cmptmp, i32 1, i32 2
  %calltmp3 = call i32 @putint(i32 %y.phi.select)
  ret i32 0
}
```

对应 CFG：

```mermaid
flowchart TD
    A["entry: getint -> icmp -> select -> putint -> ret"] --> B["exit"]
```

---

### 8.3 这里发生了什么

这正是 `foldEmptyBranchDiamondToSelect` 的典型命中：

1. 看到 `entry` 是条件分支
2. 发现 `then/else` 都是纯跳转块
3. 发现二者都流向同一个 merge block
4. merge block 里有合法的 `phi`
5. 把 `phi` 改写成 `select`
6. 把原来的条件 `br` 改成直接跳 merge block
7. 再把两个中转空块删掉

从“执行模型”的角度看，这一步把：

```text
控制流分支
-> 到 merge 点做 phi 选择
```

改成了：

```text
直接在当前块里做 select 选择
```

这会让：

- CFG 更平
- basic block 更少
- `phi` 更少
- 后续 `ADCE` 更容易看出有没有死值

---

## 9. 这个项目里的 `SimplifyCFG` 和 LLVM 官方完整版有什么不同

从这份源码本身看，这个实现是一个很适合教学和实验的“精简版”。

它当前明确覆盖的重点是：

- trivial `phi` 清理
- 常量条件分支折叠
- 空 diamond 转 `select`
- 纯跳转 trampoline 重定向
- 线性块合并
- 不可达块删除

但它没有表现出 LLVM 官方 `SimplifyCFG` 那种特别庞杂的规则库，比如更复杂的：

- `switch` 变换
- 更激进的条件合并
- 带指令搬移/投机执行的复杂重写
- 与更多分析结果联动的 CFG 改写

所以可以把它理解成：

**这个项目不是在“复刻 LLVM 全量 SimplifyCFG”，而是在自己编译器最需要的那几个高价值点上，手工实现了一版够用、可读、便于教学的 CFG 简化器。**

---

## 10. LLVM 官方版 `SimplifyCFG` 在做什么

如果把视角从这个项目切回 LLVM 官方源码，最重要的一点是：

**LLVM 官方版不是“几个 helper 手工串起来”的小 pass，而是一套分成 driver 层和 worker 层、会反复迭代、规则库很大的 CFG 简化框架。**

可以先分成两层来看。

### 10.1 第一层：pass driver 怎么驱动

LLVM 官方 pass 的外层入口在：

- `llvm/lib/Transforms/Scalar/SimplifyCFGPass.cpp`

它做的事情可以概括成：

1. 先删不可达块
2. 先做一次“相似函数终结块尾部合并”
3. 再进入 `iterativelySimplifyCFG(...)`
4. 如果迭代过程中又制造出新的不可达块，就在“继续简化 CFG”和“继续删不可达块”之间反复切换，直到稳定

它不是简单“一轮扫过去”，而是：

```mermaid
flowchart TD
    A["SimplifyCFGPass::run(Function)"] --> B["simplifyFunctionCFGImpl"]
    B --> C["removeUnreachableBlocks"]
    C --> D["tailMergeBlocksWithSimilarFunctionTerminators"]
    D --> E["iterativelySimplifyCFG"]
    E --> F{"是否产生新的不可达块?"}
    F -- 否 --> G["结束"]
    F -- 是 --> H["removeUnreachableBlocks"]
    H --> I{"本轮是否还有变化?"}
    I -- 是 --> E
    I -- 否 --> G
```

这和你项目里的 `runCustomSimplifyCFGOnFunction` 很像的一点是：

- 都是“反复迭代直到 CFG 稳定”

但 LLVM 官方版比项目版多了两层更重的东西：

- 外层会显式穿插 `removeUnreachableBlocks`
- 还会在一开始做 `tailMergeBlocksWithSimilarFunctionTerminators`

也就是说，LLVM 一上来就不只是在简化局部 branch，它还会顺手做一类“函数末尾结构合并”。

---

### 10.2 第二层：per-block worker 真正在改什么

LLVM 官方真正的大头在：

- `llvm/lib/Transforms/Utils/SimplifyCFG.cpp`

这里的核心入口可以理解成：

- `simplifyCFG(BasicBlock*, ...)`
- `SimplifyCFGOpt::run(BasicBlock*)`
- `SimplifyCFGOpt::simplifyOnce(BasicBlock*)`

它的基本风格是：

- 对单个 basic block 做一轮结构匹配
- 命中一个规则就可能请求“重新简化”
- 直到这个 block 层面也稳定

如果把主要骨架压成流程图，大概是：

```mermaid
flowchart TD
    A["simplifyOnce(BasicBlock)"] --> B["删不可达块 / 自环死块"]
    B --> C["ConstantFoldTerminator"]
    C --> D["EliminateDuplicatePHINodes"]
    D --> E["removeUndefIntroducingPredecessor"]
    E --> F["MergeBlockIntoPredecessor"]
    F --> G["可选: sink / duplicate-pred / foldTwoEntryPHINode"]
    G --> H{"terminator 类型"}
    H --> I["UncondBr -> simplifyUncondBranch"]
    H --> J["CondBr -> simplifyCondBranch"]
    H --> K["Switch -> simplifySwitch"]
    H --> L["IndirectBr -> simplifyIndirectBr"]
    H --> M["Resume/CleanupRet/Unreachable -> 对应简化"]
```

这比你项目里那 6 个 helper 明显要大得多，而且 terminator 粒度更细。

---

### 10.3 它和这个项目最像的几处

如果把 LLVM 官方规则库投影到这个项目，你会发现下面这些大体是能对上的：

| 这个项目 | LLVM 官方里大体对应的做法 |
| --- | --- |
| `foldConstantConditionalBranch` | `ConstantFoldTerminator` 加上一部分条件分支简化 |
| `foldEmptyBranchDiamondToSelect` | `foldTwoEntryPHINode` |
| `redirectTrampolineBlocks` | `TryToSimplifyUncondBranchFromEmptyBlock` 一类空块/空跳转收缩 |
| `mergeLinearBlocks` | `MergeBlockIntoPredecessor` |
| `simplifyTrivialPhiNodesInBlock` | `EliminateDuplicatePHINodes`、`foldTwoEntryPHINode` 以及其它 `phi` 清理逻辑的一小部分 |
| `removeUnreachableBlocksFromFunction` | 官方 driver 和 worker 中都存在的不可达块清理 |

所以你可以把这个项目理解成：

**它手工摘出了 LLVM 官方 `SimplifyCFG` 里最适合教学的那几类高频规则。**

---

### 10.4 LLVM 官方版还多做了哪些事

这里才是“完整版”和教学版差异真正拉开的地方。

LLVM 官方版除了你项目里已经实现的这些，还会做很多更重的事，例如：

- 条件分支之间的进一步归并
  - 比如 `foldCondBranchOnValueKnownInPredecessor`
  - 比如 `SimplifyCondBranchToCondBranch`
- 条件存储合并
  - `mergeConditionalStores`
- 嵌套条件分支归并
  - `mergeNestedCondBranch`
- 更复杂的 switch 简化
  - `simplifySwitchLookup`
  - `simplifySwitchOfPowersOfTwo`
  - `reduceSwitchRange`
- 从多个 successor hoist 公共代码
  - `hoistCommonCodeFromSuccessors`
- 从多个 predecessor sink 公共代码
  - `sinkCommonCodeFromPredecessors`
- `indirectbr`、`resume`、`cleanupret` 等 terminator 的专门简化
- 处理“某个前驱会把值导向未定义行为”的情况
  - `removeUndefIntroducingPredecessor`

这说明 LLVM 官方版不只是“删空块、合并边”。

它还在做两类更强的事：

1. 利用更多语义信息重写控制流
2. 在 CFG 改写的同时搬移或合并指令

而这两类能力，当前项目的自写版基本都还没有展开。

---

### 10.5 官方版为什么比项目版复杂这么多

一个很关键的原因，是 LLVM 官方版不是只服务一个教学样例集合。

它必须同时面对：

- `switch`
- 异常相关 terminator
- profile / branch weight 元数据
- canonical loop 约束
- target cost / `TargetTransformInfo`
- speculation 是否值得
- hoist / sink 之后分析和 CFG 是否还能保持一致

所以它有一整套 `SimplifyCFGOptions` 去控制行为，例如：

- 是否把 `switch` 变成 lookup table
- 是否把 `switch range` 改写成 `icmp`
- 是否 hoist common insts
- 是否 sink common insts
- 是否必须维持 canonical loop
- 是否允许 speculate blocks

LLVM 官方文档里还特别强调了一点：

**默认构造的 `SimplifyCFGPass` 更偏向生成 canonical IR，而不是“最激进、最性能导向”的 IR。**

也就是说，官方版的默认目标其实也是：

- 先把 CFG 整理成后续 pass 更喜欢的形状

这一点和你现在这个项目把 `simplifycfg` 放在 cleanup 阶段，其实很一致。

---

### 10.6 用这个项目的两个样例看 LLVM 官方输出

我直接用这个项目现成的快照跑了：

```bash
opt-18 -passes=simplifycfg -S \
  artifacts/test_simplifycfg_constant_branch/ir/03_after_mem2reg.txt

opt-18 -passes=simplifycfg -S \
  artifacts/test_simplifycfg_diamond/ir/03_after_mem2reg.txt
```

结果很有意思：

- 对 `test_simplifycfg_constant_branch`
  - LLVM 官方版和项目自写版都把 CFG 压成了单个 `entry` 块
- 对 `test_simplifycfg_diamond`
  - LLVM 官方版和项目自写版也都把 `phi` 改成了 `select`
  - 主要差异只在临时值命名，例如项目里叫 `%y.0.select`，LLVM 官方版可能命名成一个更短的临时值

也就是说，这两个教学样例上：

**项目自写版虽然是精简实现，但命中的核心变换方向，和 LLVM 官方版是对齐的。**

这也是为什么这两个测试样例特别适合教学：

- 它们刚好落在“项目版和官方版都很稳定命中”的那一小块交集上

---

### 10.7 一句话把 LLVM 官方版讲清楚

如果把 LLVM 官方 `SimplifyCFG` 压成一句话，可以这样记：

**LLVM 官方版是一套以“canonicalization 优先、局部结构匹配驱动、反复迭代到稳定”为核心风格的 CFG 简化框架；项目里的实现，则是它的一个教学型高频子集。**

如果你后面想继续深挖，最值得直接去读的官方文件是：

- [LLVM 官方 `SimplifyCFGPass.cpp`](https://raw.githubusercontent.com/llvm/llvm-project/main/llvm/lib/Transforms/Scalar/SimplifyCFGPass.cpp)
- [LLVM 官方 `SimplifyCFG.cpp`](https://raw.githubusercontent.com/llvm/llvm-project/main/llvm/lib/Transforms/Utils/SimplifyCFG.cpp)
- [LLVM 官方 `SimplifyCFGOptions.h`](https://raw.githubusercontent.com/llvm/llvm-project/main/llvm/include/llvm/Transforms/Utils/SimplifyCFGOptions.h)
- [LLVM doxygen: `SimplifyCFGPass`](https://llvm.org/doxygen/classllvm_1_1SimplifyCFGPass.html)

---

## 11. 为什么它现在放在 cleanup 阶段更合适

这个顺序背后的直觉是：

### 11.1 为什么放在 `mem2reg` 后面

因为 `mem2reg` 之后：

- 变量已经尽量转成 SSA 值流
- merge 点上的 `phi` 更明确
- 分支结构里的“空块 + phi” 模式更容易被看出来

这时再跑 `simplifycfg`，像空 diamond 转 `select` 这种规则就很容易命中。

### 11.2 为什么放在 `instcombine` 前面

因为作者现在把它放进了“先把 CFG 压平，再做局部值化简”的思路里：

- 先删掉空块、无效边和 trivial `phi`
- 再让 `instcombine`、`cse`、`gvn`、`sccp` 在更干净的 CFG 上继续推进

这样做的好处是，后面的值优化不用老是先跨过一层“纯结构性噪音”。

---

## 12. 阅读这段实现时最值得盯住的三个点

如果你是想真正把源码吃透，而不是只记结论，建议重点盯这三个点：

### 12.1 它几乎每一步都在维护 `phi` 的合法性

不管是：

- 删除块
- 改 predecessor/successor
- 重定向边
- 合并块

都会伴随 `phi` incoming 的更新。

这说明：

**CFG 变换里最脆弱的地方，往往不是“边怎么改”，而是“边改完以后 `phi` 还能不能成立”。**

---

### 12.2 它偏向“结构匹配后直接改写”

这套实现没有搞特别重的分析框架，而是：

- 先识别一个局部结构
- 命中就直接改
- 改完后再做一次清理

这是一种非常典型、也非常实用的中端工程写法。

---

### 12.3 它体现了一个重要思想：把控制流复杂度转移成数据流表达

空 diamond 变 `select` 就是最好的例子。

很多时候：

- CFG 上多一个分支
- 并不代表语义真的更复杂

如果分支只是为了“选一个值”，那与其维持两条边，不如直接产生一个 `select`。

这也是很多中端优化喜欢做的事：

**尽量减少纯结构性的 CFG 噪音，让真正的值流暴露出来。**

---

## 13. 一句话总结

在这个项目里，`SimplifyCFG` 的作用可以压成一句话：

**它把前面几轮优化留下来的“空控制流骨架”继续压平，让条件分支、跳板块、汇合点和 `phi` 更接近程序真正需要的最小形态。**

如果你后面继续读：

- `runCustomMem2RegOnFunction`
- `runCustomCSE`
- `SCCP`
- `ADCE`

会发现它们和 `SimplifyCFG` 其实是连起来的：

- `sroa + mem2reg` 先把变量值流 SSA 化
- `simplifycfg` 先把控制流壳子压平
- `instcombine / cse / gvn / sccp` 再继续做值级收缩
- `loop` 相关 pass 最后在更干净的数据流上工作

这就是这个项目中端优化链条里很清晰的一条主线。

---

## 14. 如果你准备自己读源码

如果你准备从这篇笔记走回源码，最省力的顺序通常是：

1. 先看 `runCustomSimplifyCFGOnFunction`
   先把“主循环一轮到底做了哪几步”记住。
2. 再按执行顺序看 6 个 helper
   不要一上来就逐行抠细节，先看每个 helper 各自负责哪一种结构。
3. 然后对照 `03_after_mem2reg` 和 `04_after_simplifycfg`
   先从快照上确认“它究竟把什么变没了”。
4. 最后再回来看 `phi` 维护细节
   包括删块、改 predecessor、合并块时 incoming 是怎么改的。

如果你读到一半有点乱，可以反过来问自己三个问题：

- 当前这个 block 是不是已经没有存在价值了？
- 当前这个 `phi` 还在不在真正做“多路径汇合”？
- 当前这个结构，能不能从“控制流选择”改写成“数据流选择”？

只要这三个问题始终能答清楚，这段实现就不会太容易丢主线。
