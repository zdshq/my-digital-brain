# 自写 `runCustomMem2RegOnFunction` 实现详解

本文档专门解释项目里的自写 `mem2reg` 核心函数 `runCustomMem2RegOnFunction`。目标不是只说“它会把 `alloca` 提升成 SSA”，而是把这段实现真正做了什么、依赖哪些分析、每一步为什么这样写、它的边界在哪里，都对齐到当前仓库代码讲清楚。

核心代码位置：

- 函数本体：[`CodeGen/CodeGen.cpp`](../CodeGen/CodeGen.cpp#L2156)
- 可提升变量信息：[`CodeGen/CodeGen.cpp`](../CodeGen/CodeGen.cpp#L2071)
- 可达块收集：[`CodeGen/CodeGen.cpp`](../CodeGen/CodeGen.cpp#L2079)
- 可提升判定：[`CodeGen/CodeGen.cpp`](../CodeGen/CodeGen.cpp#L2102)
- `phi` 创建：[`CodeGen/CodeGen.cpp`](../CodeGen/CodeGen.cpp#L2148)
- 块级数据流构建：[`CodeGen/CodeGen.cpp`](../CodeGen/CodeGen.cpp#L1177)
- 支配关系分析：[`CodeGen/CodeGen.cpp`](../CodeGen/CodeGen.cpp#L1235)
- 模块级入口：[`CodeGen/CodeGen.cpp`](../CodeGen/CodeGen.cpp#L2356)
- 优化管线注册：[`CodeGen/CodeGen.cpp`](../CodeGen/CodeGen.cpp#L5676)

---

## 1. 先看它在整个优化管线里的位置

这个函数不是独立运行的。它通过 `runCustomMem2Reg(Module&, LLVMContext&, string&)` 被模块级调用，而模块级 `mem2reg` 又是 `optimizeModule` 里的第一步优化。

如果严格按**这个项目**的真实执行顺序来画，`mem2reg` 之后还会回到 `optimizeModule`，然后按需写一组快照；其中 analysis 快照又会重新走一遍 `analyzeFunction(...)`。这一点如果不单独画出来，确实很容易误以为 `analyzeFunction` 是 `runCustomMem2RegOnFunction` 的直接前置步骤。

```mermaid
flowchart TB
    A["CodeGen::optimizeModule"] --> B["当前 passSpec = mem2reg"]
    B --> C["runCustomMem2Reg(module, context, error)"]
    C --> D["遍历模块中的每个 Function"]
    D --> E["runCustomMem2RegOnFunction(function, context, error)"]
    E --> F["在函数可达子图上执行 mem2reg 转换"]
    F --> G["返回 optimizeModule"]
    G --> H["verifyModule"]
    H --> I{"开启快照输出?"}
    I -- 是 --> J["写 IR / use-def / CFG / analysis / memory 快照"]
    J --> K["writeAnalysisSnapshot('02_after_mem2reg')"]
    K --> L["buildAnalysisReport -> analyzeFunction"]
    L --> M["这里分析的是 mem2reg 之后的当前 IR"]
    I -- 否 --> N["后续 pass: instcombine / reassociate / gvn / simplifycfg / dce"]
    M --> N
```

这意味着它承担的是“中端第一轮规范化”的职责：

- 把标量局部变量从内存形式改成 SSA 形式
- 为后续 `instcombine`、`gvn` 等标量优化创造条件
- 如果开启快照输出，会在 `mem2reg` 结束后产出 `02_after_mem2reg.*` 这一组快照，便于和 LLVM 自带 `mem2reg` 对拍

---

## 2. 这个函数的输入、输出和语义契约

函数签名：

```cpp
bool runCustomMem2RegOnFunction(Function& function, LLVMContext& context, string& error)
```

从当前实现看，它的语义非常明确：

1. 只处理单个 `Function`
2. 如果函数是声明、空函数、没有可达块、没有可提升 `alloca`，直接返回 `true`
3. 对“满足条件的栈变量”完成 SSA 提升
4. 删除已被替代的 `load` / `store` / `alloca`
5. 当前版本几乎没有真正的失败路径

这里有一个很值得单独指出的实现事实：

- 一进入函数就执行 `error.clear()`
- 后续代码没有再往 `error` 写任何内容
- 因此当前版本的 `false` 基本不会出现

也就是说，这个签名保留了“可失败”的接口形态，但当前实现本质上是一个“保守跳过，不主动报错”的转换器。

---

## 3. 它依赖的辅助结构到底是什么

先看这几个核心支撑件。

### 3.1 `PromotableAllocaInfo`

```cpp
struct PromotableAllocaInfo {
    AllocaInst* alloca = nullptr;
    Type* valueType = nullptr;
    string name;
    unordered_set<const BasicBlock*> definitionBlocks;
    unordered_map<const BasicBlock*, PHINode*> phisByBlock;
};
```

它是“每个待提升栈变量”的总档案，保存：

- 原始 `alloca`
- 被分配的标量类型
- 变量名
- 哪些块里对它发生过 `store`
- 在哪些块已经插入了对应的 `phi`

可以把它理解成“某个局部变量从内存形态转成 SSA 形态所需的全部现场信息”。

### 3.2 `collectReachableBlocks`

这个 helper 从入口块出发做一次图遍历，只保留可达块。

它的作用不是装饰性的，而是这个实现的第一层保护：

- 后面的数据流和支配分析只在可达块上做
- 重命名只在可达块上做
- 不可达块里的使用会让某些 `alloca` 直接失去可提升资格

### 3.3 `isPromotableAlloca`

这是“能不能提升”的核心过滤器。一个 `alloca` 要被接受，必须同时满足：

1. `alloca.isStaticAlloca()`
2. `alloca.getAllocatedType()->isSingleValueType()`
3. 所有用户都只能是直接的 `load` 或 `store`
4. 所有这些 `load/store` 都必须：
   - 真正以该 `alloca` 作为指针操作数
   - 不是 `volatile`
   - 位于可达块中
5. 禁止 `store` 自己到自己
6. 一旦遇到其他类型的用户，直接拒绝提升

这说明当前实现只支持“非常干净的标量栈槽”，不打算处理更复杂的情况，比如：

- 聚合类型拆分
- `bitcast` / `gep` 后间接访问
- `volatile` 内存
- 生命周期标记
- 调试 intrinsic

### 3.4 `buildBlockDataflow` 和 `computeDominators`

这两个 helper 不是 mem2reg 专属的，但这个函数直接依赖它们来完成 `phi` 插入：

- `buildBlockDataflow` 先把块级前驱/后继整理出来
- `computeDominators` 再计算：
  - 每个块的支配集合
  - 直接支配者
  - 支配树子节点
  - `dominance frontier`

而 `phi` 的插入位置，正是从 `dominance frontier` 推出来的。

### 3.5 补一层背景：统一函数分析流水线 `analyzeFunction`

你这次特别提到的其实不是 `runCustomMem2RegOnFunction` 本体，而是仓库里另一条更通用的函数分析入口：

```cpp
FunctionAnalysisBundle analyzeFunction(Function& function, const DataLayout& dataLayout) {
    FunctionAnalysisBundle bundle;
    bundle.orderedBlocks = collectOrderedBlocks(function);
    bundle.orderedDataflowValues = collectOrderedDataflowValues(function);

    buildBlockDataflow(bundle);
    bundle.dominators = computeDominators(bundle);
    computeLiveness(bundle);
    computeInstructionLiveness(bundle);
    bundle.loops = computeLoops(bundle);
    bundle.memoryAccesses = collectMemoryAccesses(function, dataLayout);

    for (size_t leftIndex = 0; leftIndex < bundle.memoryAccesses.size(); ++leftIndex) {
        for (size_t rightIndex = leftIndex + 1; rightIndex < bundle.memoryAccesses.size(); ++rightIndex) {
            bundle.aliasResults.push_back(
                classifyAlias(bundle.memoryAccesses[leftIndex],
                              bundle.memoryAccesses[rightIndex],
                              leftIndex,
                              rightIndex)
            );
        }
    }

    return bundle;
}
```

它的位置在 [`CodeGen/CodeGen.cpp`](../CodeGen/CodeGen.cpp#L1887)。

先说最重要的结论：

- 它**不是** `runCustomMem2RegOnFunction` 里直接被调用的那条主路径
- 但它把 mem2reg 所依赖的若干基础分析封装成了一套“函数分析总包”
- 这套总包会被分析报告生成逻辑直接消费，也很适合拿来理解“本项目到底把一个函数分解成了哪些中端分析维度”

换句话说，`runCustomMem2RegOnFunction` 是“做转换”的，`analyzeFunction` 是“对函数当前 IR 生成分析快照”的。

##### 一个调试时特别容易混淆的现象

这里专门插一句调试结论，因为它很容易让人误判：

**同一个 `buildBlockDataflow(...)` 会被两条不同路径调用。**

第一条路径是 mem2reg 自己的前置分析：

```text
runCustomMem2RegOnFunction
  -> buildBlockDataflow
  -> computeDominators
  -> 插 phi
  -> rename
```

第二条路径是 pass 跑完之后，为了写分析快照再次分析“当前 IR”：

```text
optimizeModule
  -> runCustomMem2Reg
  -> runCustomMem2RegOnFunction
  -> mem2reg 完成
  -> writeAnalysisSnapshot("02_after_mem2reg")
      -> buildAnalysisReport
          -> analyzeFunction
              -> buildBlockDataflow
```

把这两条路径接回到 `optimizeModule` 的真实时序里，可以压成下面这张图：

```mermaid
flowchart TB
    A["optimizeModule"] --> B["runCustomMem2Reg"]
    B --> C["runCustomMem2RegOnFunction"]
    C --> D["buildBlockDataflow"]
    D --> E["computeDominators"]
    E --> F["phi placement + rename"]
    F --> G["mem2reg 完成"]
    G --> H["若开启 analysis snapshot: writeAnalysisSnapshot('02_after_mem2reg')"]
    H --> I["buildAnalysisReport"]
    I --> J["analyzeFunction"]
    J --> K["buildBlockDataflow"]
    K --> L["此时看到的是 mem2reg 后 IR"]
```

这意味着：

- 如果你在 `runCustomMem2RegOnFunction` 里面那次 `buildBlockDataflow` 打断点
  - 理论上看到的是当前 pass 输入的原始 IR
- 但如果断点第二次命中
  - 很可能已经是在 `analyzeFunction` 里
  - 此时 IR 已经是“mem2reg 之后”的版本
  - 当然会看到新插入的 `phi`

所以对 `test_if.c` 这类例子：

- `01_raw_ir`
  - 确实没有 `phi`
- `02_after_mem2reg`
  - 才会出现 `phi`

如果你在调试时看到了 `buildBlockDataflow` 处理 `PHINode`，不要立刻下结论说：

- “raw IR 已经被提前 mem2reg 了”

更大的可能是：

- 你命中的是第二条调用路径
- 也就是“pass 结束后写 analysis 快照时的那次分析”

判断这两种情况最稳的办法不是只看当前函数名，而是看调用栈：

- 如果栈上是
  - `runCustomMem2RegOnFunction -> buildBlockDataflow`
  - 那是 mem2reg 前置分析
- 如果栈上是
  - `writeAnalysisSnapshot -> buildAnalysisReport -> analyzeFunction -> buildBlockDataflow`
  - 那是 pass 后分析快照

#### 3.5.1 `FunctionAnalysisBundle` 里到底装了什么

从当前实现看，这个 bundle 的核心字段是：

- `orderedBlocks`
  - 函数里的基本块，按 `Function` 中的出现顺序保存
- `orderedDataflowValues`
  - 参与数据流跟踪的值，主要是：
    - 参数
    - 所有非 `void` 指令结果
- `blockData`
  - 每个块的局部数据流信息
  - 包括前驱/后继、块内 use-before-def、defs、phi use 等
- `instructionLiveInSets` / `instructionLiveOutSets`
  - 精确到每条指令粒度的活跃性结果
- `dominators`
  - 支配集合、直接支配者、支配树孩子、支配边界
- `loops`
  - 回边构造出的自然循环摘要
- `memoryAccesses`
  - 函数里每个 `load/store` 的访存摘要
- `aliasResults`
  - 对这些访存两两做的保守别名分类结果

所以你可以把 `FunctionAnalysisBundle` 理解成：

**“一个函数在当前时刻的静态中端分析快照。”**

##### 3.5.1.1 先看最底层：`BlockDataflowAnalysis`

这是整个 bundle 里最基础、也最容易被低估的一层。  
你可以把它理解成：

**“某个基本块在数据流意义上的局部画像。”**

当前结构大致是：

```cpp
struct BlockDataflowAnalysis {
    vector<const BasicBlock*> predecessors;
    vector<const BasicBlock*> successors;
    vector<const Value*> usesBeforeDef;
    vector<const Value*> defs;
    vector<const Value*> phiDefs;
    unordered_set<const Value*> useSet;
    unordered_set<const Value*> defSet;
    unordered_set<const Value*> phiDefSet;
    unordered_map<const BasicBlock*, vector<const Value*>> phiUsesFromPredecessor;
    unordered_map<const BasicBlock*, unordered_set<const Value*>> phiUsesFromPredecessorSet;
    unordered_set<const Value*> liveInSet;
    unordered_set<const Value*> liveOutSet;
};
```

这些字段最好分组理解。

- CFG 邻接关系
  - `predecessors`
  - `successors`
  - 作用：后面的支配分析、活跃性分析、循环识别都要先靠这两项走图
- 块内普通 use/def
  - `usesBeforeDef`
  - `defs`
  - 作用：
    - `usesBeforeDef` 表示“进入块之前就必须已经有值”的集合
    - `defs` 表示“这个块里新定义了哪些被跟踪值”
- `phi` 特化信息
  - `phiDefs`
  - `phiUsesFromPredecessor`
  - 作用：
    - `phiDefs` 表示“块入口就定义出来的值”
    - `phiUsesFromPredecessor` 表示“沿某条前驱边会消费哪些 incoming 值”
- set 镜像
  - `useSet`
  - `defSet`
  - `phiDefSet`
  - `phiUsesFromPredecessorSet`
  - 作用：让算法可以 O(1) 查集合关系，而不是反复在线性 vector 里扫
- 活跃性结果
  - `liveInSet`
  - `liveOutSet`
  - 作用：这是 `computeLiveness` 的输出，不是初始输入

这个结构里还有一个很值得特别指出的设计：

- 同一类信息经常同时有 `vector` 和 `set`
- `vector`
  - 负责稳定顺序，便于报告输出和可读性
- `set`
  - 负责快速 membership test，便于分析计算

也就是说，这个结构不是单纯“装分析结果”，而是同时兼顾了：

- 可读性
- 查询效率

##### 3.5.1.2 `DominatorAnalysis` 到底是“树”还是“集合”

答案是：它两者都存。

```cpp
struct DominatorAnalysis {
    unordered_map<const BasicBlock*, unordered_set<const BasicBlock*>> dominators;
    unordered_map<const BasicBlock*, const BasicBlock*> immediateDominators;
    unordered_map<const BasicBlock*, vector<const BasicBlock*>> treeChildren;
    unordered_map<const BasicBlock*, unordered_set<const BasicBlock*>> dominanceFrontier;
};
```

这四项分别回答四个不同问题：

- `dominators`
  - 问：**哪些块支配当前块？**
  - 这是完整支配集合 `Dom(B)`
- `immediateDominators`
  - 问：**当前块的直接支配者是谁？**
  - 这是支配树的父指针
- `treeChildren`
  - 问：**在支配树里，我有哪些孩子？**
  - 这是为了后面按支配树递归 rename
- `dominanceFrontier`
  - 问：**我的定义影响力在哪里开始需要汇合？**
  - 这是 mem2reg 放 `phi` 的关键输入

所以如果要用一句话概括它：

**`DominatorAnalysis` 不是单一的一棵树，而是一组围绕支配关系的互补视图。**

##### 3.5.1.3 `LoopSummary` 为什么不是只存 header 和 blocks

因为项目想要的不只是“识别出有循环”，而是让后续分析报告和潜在优化都能直接消费。

```cpp
struct LoopSummary {
    const BasicBlock* header = nullptr;
    vector<const BasicBlock*> latches;
    vector<const BasicBlock*> blocks;
    vector<const BasicBlock*> exitingBlocks;
    vector<const BasicBlock*> exitBlocks;
    const BasicBlock* preheader = nullptr;
    size_t nestingDepth = 1;
    vector<const Instruction*> invariantCandidates;
    unordered_set<const BasicBlock*> blockSet;
};
```

其中：

- `header`
  - 循环头
- `latches`
  - 形成回边的块
- `blocks`
  - 循环体里所有块，按稳定顺序排列
- `exitingBlocks`
  - 循环内部那些会跳到外面的块
- `exitBlocks`
  - 被跳到的循环外块
- `preheader`
  - 如果结构上能识别出唯一循环前置块，就记录下来
- `nestingDepth`
  - 用来区分当前循环是在第几层嵌套里
- `invariantCandidates`
  - 一批看起来像循环不变的候选指令
- `blockSet`
  - 为了快速判断“某块是否在该循环内部”

其中 `blocks` 和 `blockSet` 同时存在，也是典型的“顺序 + 集合”双表示。

##### 3.5.1.4 `PointerLocationInfo` 和 `MemoryAccessInfo`

这两个结构是内存分析部分的底座。

先看 `PointerLocationInfo`：

```cpp
struct PointerLocationInfo {
    const Value* pointerValue = nullptr;
    const Value* baseObject = nullptr;
    bool hasBaseObject = false;
    bool hasConstantOffset = false;
    int64_t constantOffset = 0;
};
```

它回答的是：

**“这个指针值，如果我尽量往底层追，最后能归一化到哪个 base object，上面又偏移了多少字节？”**

字段含义可以直接记成：

- `pointerValue`
  - 原始 SSA 指针值是谁
- `baseObject`
  - 如果能看出来，最底层存储对象是谁
  - 例如某个 `alloca`、`global`、pointer argument
- `hasBaseObject`
  - 是否成功找到底层对象
- `hasConstantOffset`
  - 偏移是不是常量
- `constantOffset`
  - 常量偏移具体是多少字节

再看 `MemoryAccessInfo`：

```cpp
struct MemoryAccessInfo {
    const Instruction* instruction = nullptr;
    const Value* pointerOperand = nullptr;
    PointerLocationInfo location;
    string accessKind;
    string accessedType;
    uint64_t accessSize = 0;
};
```

它是在说：

**“这条 load/store 到底访问了什么位置、访问类型是什么、访问宽度是多少。”**

字段作用是：

- `instruction`
  - 对应哪条 `load/store`
- `pointerOperand`
  - 原始指针操作数
- `location`
  - 上面那份归一化后的位置摘要
- `accessKind`
  - `load` 还是 `store`
- `accessedType`
  - 访问的 IR 类型字符串
- `accessSize`
  - 按 `DataLayout` 算出的字节宽度

这两个结构配合起来，才让后面的 alias 分类不至于只停留在“两个指针 SSA 名是否一样”这么粗糙。

##### 3.5.1.5 `AliasResult` 和 `FunctionAnalysisBundle` 本体

`AliasResult` 自己非常小：

```cpp
struct AliasResult {
    size_t leftIndex = 0;
    size_t rightIndex = 0;
    AliasResultKind kind = AliasResultKind::MayAlias;
    string reason;
};
```

它的意思很直接：

- `leftIndex` / `rightIndex`
  - 指向 `memoryAccesses` 里的哪两个访存
- `kind`
  - `NoAlias` / `MayAlias` / `MustAlias`
- `reason`
  - 为什么这么判

也就是说，这个结构不是“抽象 AA 结论”，而是：

**“面向报告输出的一条带理由的别名判断记录。”**

最后再回到 `FunctionAnalysisBundle` 本体：

```cpp
struct FunctionAnalysisBundle {
    vector<const BasicBlock*> orderedBlocks;
    vector<const Value*> orderedDataflowValues;
    unordered_map<const BasicBlock*, BlockDataflowAnalysis> blockData;
    unordered_map<const Instruction*, unordered_set<const Value*>> instructionLiveInSets;
    unordered_map<const Instruction*, unordered_set<const Value*>> instructionLiveOutSets;
    DominatorAnalysis dominators;
    vector<LoopSummary> loops;
    vector<MemoryAccessInfo> memoryAccesses;
    vector<AliasResult> aliasResults;
};
```

你可以把它按层次拆成：

- 顺序骨架
  - `orderedBlocks`
  - `orderedDataflowValues`
- 块级数据流
  - `blockData`
- 指令级数据流
  - `instructionLiveInSets`
  - `instructionLiveOutSets`
- CFG / 支配 / 循环
  - `dominators`
  - `loops`
- 内存和别名
  - `memoryAccesses`
  - `aliasResults`

所以 `FunctionAnalysisBundle` 的本质不是“某一个分析结果”，而是：

**“把一个函数按多种分析维度切开的总容器。”**

这一层如果先看清楚，后面再看 `analyzeFunction` 那条流水线，就会更容易把“哪个 helper 在填哪个字段”对上。

#### 3.5.2 整体流程图

```mermaid
flowchart TB
    A["analyzeFunction(function, dataLayout)"] --> B["collectOrderedBlocks"]
    B --> C["collectOrderedDataflowValues"]
    C --> D["buildBlockDataflow"]
    D --> E["computeDominators"]
    E --> F["computeLiveness"]
    F --> G["computeInstructionLiveness"]
    G --> H["computeLoops"]
    H --> I["collectMemoryAccesses"]
    I --> J["pairwise classifyAlias"]
    J --> K["返回 FunctionAnalysisBundle"]
```

这个顺序不是随便排的，而是有明显依赖关系：

- 活跃性依赖块级前驱/后继和局部 use/def
- 指令级活跃性依赖块级活跃性
- 循环识别依赖支配关系和 CFG
- 别名分类依赖已经收集好的访存位置摘要

#### 3.5.3 `collectOrderedBlocks(function)`

这个函数最简单，位置在 [`CodeGen/CodeGen.cpp`](../CodeGen/CodeGen.cpp#L1009)。

它做的事情只有一件：

- 按 `Function` 当前块顺序收集所有 `BasicBlock*`

注意这里有个和 mem2reg 主路径不同的点：

- `analyzeFunction`
  - 默认按函数当前块顺序分析**整函数**
- `runCustomMem2RegOnFunction`
  - 会先额外做一次 `collectReachableBlocks`
  - 然后只在可达子图上推进 mem2reg

也就是说，`analyzeFunction` 更像“通用分析入口”，而 mem2reg 自己会再加一层可达性过滤。

#### 3.5.4 `collectOrderedDataflowValues(function)`

位置在 [`CodeGen/CodeGen.cpp`](../CodeGen/CodeGen.cpp#L1017)。

它会按稳定顺序收集两类值：

1. 所有函数参数
2. 所有非 `void` 指令结果

这里用到的判定是 `isTrackedDataflowValue`：

- `Argument`
  - 永远跟踪
- `Instruction`
  - 只有结果类型不是 `void` 才跟踪

这意味着：

- `add`、`icmp`、`phi`、`call`（有返回值）会进入数据流值集合
- `store`、`br`、`ret` 这种 `void` 指令不会作为“被跟踪的定义值”出现

这一点很重要，因为后面的 use/def、活跃性报告本质上都是围绕“哪些值可能在 SSA 层面流动”来建模的。

#### 3.5.5 `buildBlockDataflow(bundle)`

位置在 [`CodeGen/CodeGen.cpp`](../CodeGen/CodeGen.cpp#L1167)。

这是整个分析 bundle 的第一块真正“有结构”的内容。  
它为每个基本块构造一个 `BlockDataflowAnalysis`，主要填下面这些字段：

- `predecessors`
- `successors`
- `usesBeforeDef`
- `defs`
- `phiDefs`
- `phiUsesFromPredecessor`

可以把它拆成三层来看。

##### 第一层：先把 CFG 邻接关系整理出来

它会遍历当前 bundle 里的块集合，然后对每个块收集：

- 前驱块列表
- 后继块列表

这一层是后面：

- 支配分析
- 活跃性分析
- 循环识别

的共同底座。

##### 第二层：把块里的普通 use/def 建起来

对非 `phi` 指令，它会：

- 顺序扫描 operands
- 找到所有“在本块当前定义之前就被使用”的值
- 填进 `usesBeforeDef`
- 同时把会产生 SSA 结果的指令记进 `defs`

这里特别用了 `localDefs` 去避免把“块里已经定义过的值”再次算成 use-before-def。

所以 `usesBeforeDef` 的语义不是“块里所有用到的值”，而是：

**“进入这个块之前就必须已经可用的那些值。”**

##### 第三层：单独处理 `phi`

`phi` 在数据流分析里和普通指令不一样，因为：

- `phi` 自己定义发生在当前块入口
- 但它的 incoming value 是沿前驱边使用的

所以代码会把它拆成两种信息：

- `phiDefs`
  - 表示“本块入口定义了哪些 `phi` 结果值”
- `phiUsesFromPredecessor`
  - 表示“从某个特定前驱边进入当前块时，会消费哪些 incoming value”

这一步是后面活跃性分析能正确处理 `phi` 边语义的关键。

##### 按代码执行顺序再走一遍

如果把 `buildBlockDataflow` 压成更贴近源码的伪代码，大致就是：

```text
trackedBlocks = orderedBlocks 转成集合

for each block in orderedBlocks:
    info = blockData[block]

    1. 收集前驱和后继，只保留 trackedBlocks 内的块
    2. localDefs = {}
    3. 顺序扫描 block 里的每条 instruction
       3.1 如果是 phi:
           - 如果 phi 自己是被跟踪值，就记到 defs / defSet / phiDefs / phiDefSet
           - 再把每条 incoming value 记到 phiUsesFromPredecessor[incomingBlock]
           - continue
       3.2 否则：
           - 扫 instruction 的 operands
           - 如果某个 operand 是被跟踪值，且当前块里还没定义过它
             就把它记到 usesBeforeDef / useSet
           - 如果 instruction 自己会产生被跟踪值
             就记到 defs / defSet / localDefs
```

这里最容易卡住的点有两个。

第一，为什么需要 `localDefs`？

- 因为 `usesBeforeDef` 想表达的是“块入口必须已经有的值”
- 如果某个值在本块前面已经定义过了
- 后面再次使用它，就不应该再算作 use-before-def

第二，为什么 `phi` 要单独处理？

- 因为 `phi` 的定义点在当前块入口
- 但 `phi` 的 incoming use 语义上属于前驱边
- 如果把它当普通指令统一处理，会把 use 所在位置算错

##### 一个最小块内例子

假设有块：

```llvm
merge:
  %x = phi i32 [ %a, %then ], [ %b, %else ]
  %y = add i32 %x, %c
  %z = mul i32 %y, %d
```

那么 `buildBlockDataflow` 处理后，大致会得到：

- `phiDefs = { %x }`
- `defs = { %x, %y, %z }`
- `phiUsesFromPredecessor[%then] = { %a }`
- `phiUsesFromPredecessor[%else] = { %b }`
- `usesBeforeDef = { %c, %d }`

注意：

- `%x` 不会出现在 `usesBeforeDef`
  - 因为它在本块入口就定义了
- `%a/%b` 也不会直接出现在本块的普通 `usesBeforeDef`
  - 因为它们属于 `phi` 的边 use，而不是块内普通 use

#### 3.5.6 `computeDominators(bundle)`

位置在 [`CodeGen/CodeGen.cpp`](../CodeGen/CodeGen.cpp#L1246)。

这一步会构造 `DominatorAnalysis`，核心产物有四类：

- `dominators`
  - 每个块被哪些块支配
- `immediateDominators`
  - 每个块的直接支配者
- `treeChildren`
  - 支配树子节点
- `dominanceFrontier`
  - 支配边界

它的实现逻辑分三段。

##### 第一段：迭代求支配集合

算法是最经典的集合迭代版：

- 入口块的支配集合初始化成 `{entry}`
- 其他块初始为“所有块都支配我”
- 然后不断做：
  - `Dom(B) = {B} U 所有前驱支配集合的交集`

直到收敛。

这一版实现没有直接调用 LLVM 自带 `DominatorTree`，而是自己在 bundle 上显式算了一次支配集合。

##### 第二段：从支配集合提炼直接支配者

有了每个块的完整支配集合之后，再把自己去掉，得到 strict dominators。

然后在这些候选里找“离当前块最近的那个”，作为 `immediateDominator`。

这一步产出的就是支配树骨架，后面：

- mem2reg 的 rename
- 一些层次化报告输出

都会直接依赖 `treeChildren`。

##### 第三段：计算 `dominance frontier`

这一步对 mem2reg 特别关键。

当前实现会对每个有多个前驱的块：

- 从每个前驱往上沿着 `idom` 链回走
- 一直走到当前块的 `idom`
- 路上经过的块都把当前块加入自己的 `dominanceFrontier`

所以它最后得到的就是：

**“定义影响力刚好结束，并开始需要考虑值汇合的那些边界块。”**

这正是 mem2reg 放 `phi` 的来源。

##### 按代码执行顺序再走一遍

如果把 `computeDominators` 的实现压成贴近源码的伪代码，大致是：

```text
if orderedBlocks 为空:
    return 空分析

entry = orderedBlocks.front()
allBlocks = 所有块集合

1. 初始化
   for each block:
       if block == entry:
           Dom(block) = { entry }
       else:
           Dom(block) = allBlocks
       treeChildren[block] = []
       dominanceFrontier[block] = {}

2. 迭代收敛
   changed = true
   while changed:
       changed = false
       for each non-entry block:
           if 没有前驱:
               newDom = { block }
           else:
               newDom = Dom(pred0) ∩ Dom(pred1) ∩ ...
               newDom += { block }
           if newDom != Dom(block):
               Dom(block) = newDom
               changed = true

3. 提炼 immediate dominator
   for each non-entry block:
       strictDoms = Dom(block) - { block }
       在 strictDoms 中找“最深的那个”作为 idom
       treeChildren[idom].push_back(block)

4. 计算 dominance frontier
   for each block with >= 2 predecessors:
       idom = immediateDominators[block]
       for each predecessor:
           runner = predecessor
           while runner != idom:
               DF(runner).insert(block)
               runner = immediateDominators[runner]
```

##### 为什么“候选被所有其他严格支配者支配”就等于 `idom`

这一段代码第一次看时很容易绕：

- 它不是在找“谁支配所有别人”
- 而是在找“谁被所有其他 strict dominators 支配”

如果一个块的 strict dominators 是：

```text
{ entry, cond, mid }
```

并且它们的层次是：

```text
entry -> cond -> mid -> block
```

那最接近 `block` 的那个就是 `mid`。  
而 `mid` 恰好会被 `entry` 和 `cond` 都支配。

所以当前实现实际上是在找：

**“strict dominators 里最深、离当前块最近的那个候选。”**

##### 一个最小 CFG 例子

考虑：

```text
entry -> cond
cond -> then
cond -> else
then -> merge
else -> merge
merge -> exit
```

最终支配集合会收敛成：

- `Dom(entry) = { entry }`
- `Dom(cond) = { entry, cond }`
- `Dom(then) = { entry, cond, then }`
- `Dom(else) = { entry, cond, else }`
- `Dom(merge) = { entry, cond, merge }`
- `Dom(exit) = { entry, cond, merge, exit }`

于是：

- `idom(cond) = entry`
- `idom(then) = cond`
- `idom(else) = cond`
- `idom(merge) = cond`
- `idom(exit) = merge`

而 `merge` 之所以会出现在 `then` 和 `else` 的 frontier 里，正是因为：

- `then -> merge`
- `else -> merge`
- `merge` 是一个多前驱汇合点

#### 3.5.7 `computeLiveness(bundle)`

位置在 [`CodeGen/CodeGen.cpp`](../CodeGen/CodeGen.cpp#L1358)。

这是块级活跃性分析，结果写回每个块的：

- `liveInSet`
- `liveOutSet`

它是一个标准的逆向数据流迭代，但因为项目自己显式建了 `phiUsesFromPredecessor`，所以这里对 `phi` 做了专门处理：

- 后继块的普通 `liveIn`
  - 不能直接把后继块自己的 `phiDefs` 算进来
- 但从当前块流向后继块这条边上的 `phi incoming uses`
  - 必须额外并进当前块的 `liveOut`

所以它不是简单地套书本公式，而是做了“`phi` 沿边使用”的修正。

##### 按代码执行顺序再走一遍

可以把 `computeLiveness` 直接看成下面这个逆向迭代：

```text
changed = true
while changed:
    changed = false

    for block in reverse(orderedBlocks):
        newLiveOut = {}

        for successor in successors(block):
            newLiveOut += successor.liveIn - successor.phiDefs
            newLiveOut += successor.phiUsesFromPredecessor[block]

        newLiveIn = useSet(block)
        for value in newLiveOut:
            if value 不在 defSet(block):
                newLiveIn += value

        if newLiveIn / newLiveOut 有变化:
            更新 block.liveInSet / block.liveOutSet
            changed = true
```

这里的两条公式可以直接记：

```text
liveOut(B) = 所有后继块的 liveIn
             去掉后继块自己定义的 phi
             再补上沿边使用的 phi incoming

liveIn(B) = use(B) U (liveOut(B) - def(B))
```

##### 为什么要“减掉后继块的 phiDefs，再补上边上的 phi incoming”

这是整个函数里最值得认真理解的一点。

假设有：

```llvm
then:
  br label %merge

else:
  br label %merge

merge:
  %x = phi i32 [ %a, %then ], [ %b, %else ]
  %y = add i32 %x, %c
```

如果你机械地把 `merge.liveIn` 整包并进 `then.liveOut`，会得到：

- `%x`
- `%c`

但这其实不对，因为：

- `%x` 是 `merge` 块入口自己定义出来的
- 在 `then -> merge` 这条边上，它还不存在

真正沿 `then -> merge` 这条边活跃的是：

- `%a`
- `%c`

所以代码必须拆成：

1. 先把 `merge.liveIn` 里属于 `phiDefs` 的 `%x` 去掉
2. 再把 `phiUsesFromPredecessor[%then]` 里的 `%a` 补回来

这就是这版实现为什么没有直接套最简活跃性公式，而是显式修正 `phi` 的原因。

##### 为什么按 `orderedBlocks` 逆序迭代

这里的逆序并不是语义要求，而是收敛加速策略：

- 活跃性本来就是逆向数据流问题
- 从块序列尾部往前扫，通常更容易更快接近稳定解

即使块顺序不是反后序，这种 reverse order 也仍然是合法的，只是收敛速度会受顺序影响。

#### 3.5.8 `computeInstructionLiveness(bundle)`

位置在 [`CodeGen/CodeGen.cpp`](../CodeGen/CodeGen.cpp#L1400)。

这一步是在块级 `liveOutSet` 的基础上，进一步逆序扫描每个块里的指令，得到：

- 每条指令的 `liveIn`
- 每条指令的 `liveOut`

它的实现逻辑也很标准：

1. 从块末尾初始 `liveOut` 开始
2. 逆序处理每条指令
3. 如果该指令自己定义了一个被跟踪值，就从当前 live 集里删掉它
4. 再把该指令使用的 operand 加进来

其中对 `phi` 的处理仍然是特殊的：

- `phi` 的 operand 不在本块内部计为普通 use
- 因为它们已经在上一阶段按前驱边语义处理过了

所以这一阶段的意义是：

**把块级活跃性细化到“每条指令之前/之后，到底哪些值还活着”。**

##### 按代码执行顺序再走一遍

这一步其实就是“把每个块再往里切细”：

```text
for each block:
    currentLiveSet = block.liveOutSet
    instructions = 按原顺序收集该块所有指令

    for instruction in reverse(instructions):
        instructionLiveOut[instruction] = currentLiveSet

        if instruction 自己定义了一个 tracked value:
            currentLiveSet.erase(instruction)

        if instruction 不是 phi:
            for operand in instruction.operands():
                if operand 是 tracked value:
                    currentLiveSet.insert(operand)

        instructionLiveIn[instruction] = currentLiveSet
```

所以它本质上是标准的“逆序一条一条回放 use/def”。

##### 为什么先记 `LiveOut`，再删定义、加 use

因为对一条指令 `I` 来说：

- `LiveOut(I)`
  - 指令执行**之后**还活着的值集合
- `LiveIn(I)`
  - 指令执行**之前**就必须活着的值集合

而从 `LiveOut(I)` 变到 `LiveIn(I)`，正好就是：

1. 如果 `I` 定义了一个值
   - 那执行前不需要它“已经活着”
   - 所以先删掉它
2. 如果 `I` 使用了某些 operand
   - 那这些值在执行前必须已经可用
   - 所以再把它们加回来

##### 一个最小指令级例子

块里有：

```llvm
%x = add i32 %a, %b
%y = mul i32 %x, %c
ret i32 %y
```

逆序看：

1. 处理 `ret %y`
   - `LiveOut(ret) = {}`
   - `ret` 不定义值
   - use 了 `%y`
   - 所以 `LiveIn(ret) = { %y }`
2. 处理 `%y = mul %x, %c`
   - `LiveOut(mul) = { %y }`
   - 先删掉 `%y`
   - 再加上 `%x`、`%c`
   - `LiveIn(mul) = { %x, %c }`
3. 处理 `%x = add %a, %b`
   - `LiveOut(add) = { %x, %c }`
   - 先删掉 `%x`
   - 再加上 `%a`、`%b`
   - `LiveIn(add) = { %a, %b, %c }`

这样你就能直观看到，这一步是在块级活跃性之上，把信息压到每条指令前后。

##### 为什么还要显式跳过 `phi`

因为这版实现已经在块级活跃性那里，把 `phi` 的 incoming use 按前驱边处理过了。  
如果这里再把 `phi` operands 当成本块普通 use 加一次，就会重复计算。

所以这一步对 `phi` 的策略很明确：

- `phi` 的定义
  - 仍然在本块入口计入 live 信息
- `phi` 的 incoming use
  - 不在这里算
  - 之前已经沿 CFG 边算过了

#### 3.5.9 `computeLoops(bundle)`

位置在 [`CodeGen/CodeGen.cpp`](../CodeGen/CodeGen.cpp#L1457)。

这一步并不是 mem2reg 所必需的，但它很能体现这套 bundle 的通用分析定位。

它大致做了下面几件事：

1. 找回边
   - 如果 `block -> successor`
   - 且 `successor` 支配 `block`
   - 那就把它当作一个 loop latch -> header 回边
2. 以 header 和 latch 为种子
   - 沿前驱反向扩张
   - 收集整个自然循环的块集合
3. 再补充循环摘要
   - `latches`
   - `blocks`
   - `exitingBlocks`
   - `exitBlocks`
   - `preheader`
   - `invariantCandidates`
   - `nestingDepth`

其中有两个点很值得注意：

- `preheader`
  - 只有在 header 恰好只有一个来自循环外的前驱
  - 并且该前驱又只有一个后继时才认定
- `invariantCandidates`
  - 是一版很保守的循环不变候选
  - 会排除 `phi`、`alloca`、`load/store`、`call`、terminator 和有副作用指令

所以这一步不是完整 LICM，而是“为后续可能的循环优化和分析报告准备结构化循环摘要”。

##### 按代码执行顺序再走一遍

`computeLoops` 可以分成三大阶段：

```text
阶段一：找回边，按 header 聚合 loopConstruction
阶段二：把 loopConstruction 整理成 LoopSummary
阶段三：按包含关系补 nestingDepth
```

##### 第一阶段：找回边

代码会枚举每条 CFG 边：

```text
for block in orderedBlocks:
    for successor in successors(block):
        if successor 支配 block:
            这是回边 block -> successor
```

这条判断很关键：

- 如果 `successor` 支配 `block`
- 说明从 `successor` 出发一定能走到 `block`
- 现在又有一条边 `block -> successor`
- 这就形成了自然循环的闭环

于是当前实现把：

- `successor`
  - 当作 loop header
- `block`
  - 当作一个 latch

##### 第二阶段：从 latch 逆着前驱把整个循环闭包收出来

一旦发现回边 `latch -> header`，代码会：

- 先把 `header` 和 `latch` 都放进 `blockSet`
- 再从 `latch` 开始沿前驱反向走
- 所有能回溯到的块都并进当前 loop 的 `blockSet`

伪代码可以记成：

```text
worklist = { latch }
loop.blockSet += { header, latch }

while worklist not empty:
    current = pop()
    for predecessor in predecessors(current):
        if predecessor 第一次进入 loop.blockSet:
            push predecessor
```

这一步的直觉是：

- 自然循环里的块，应该都能沿 CFG 走到 latch
- 再从 latch 通过回边回到 header

所以从 latch 反向收前驱，是一个很自然的闭包方式。

##### 第三阶段：把内部集合整理成更可读的循环摘要

收完 `blockSet` 后，代码会继续填：

- `blocks`
  - 按 `orderedBlocks` 稳定排序后的循环块列表
- `latches`
  - 所有形成回边的块
- `exitingBlocks`
  - 循环内有边指向循环外的块
- `exitBlocks`
  - 那些被跳到的循环外块
- `preheader`
  - 如果 header 恰好只有一个循环外前驱
  - 且该前驱只有一个后继
  - 就认定它是 preheader

所以这一步其实是在把“抽象的块集合”变成“更接近优化器会关心的循环接口信息”。

##### 第四阶段：在循环内部做一版很保守的 invariant 候选收集

这个实现不会真的把指令外提，但会尝试标出哪些指令“看起来像循环不变候选”。

步骤大致是：

1. 先过滤掉绝不考虑的指令
   - `void` 指令
   - terminator
   - `phi`
   - `alloca`
   - `load/store`
   - `call`
   - 有副作用的指令
2. 对剩余指令做一个小型固定点：
   - 如果所有 operand 都是：
     - 常量
     - 参数
     - 全局值
     - 循环外定义值
     - 已经被判定为 invariant 的循环内指令
   - 那当前指令就加入 invariant 集

这一步本质上是在做：

**“不动代码，只标出一批很可能适合 LICM 的候选。”**

##### 第五阶段：按集合包含关系补 `nestingDepth`

最后它会把每个 loop 的 `blockSet` 和其他 loop 的 `blockSet` 两两比较：

- 如果另一个 loop 更大
- 且它包含当前 loop 的所有块
- 那当前 loop 的嵌套深度就加一

所以这里的 `nestingDepth` 不是通过专门的 loop tree 算出来的，而是通过块集合包含关系保守推导出来的。

#### 3.5.10 `collectMemoryAccesses(function, dataLayout)`

位置在 [`CodeGen/CodeGen.cpp`](../CodeGen/CodeGen.cpp#L1776)。

这一步专门扫描函数里的：

- `load`
- `store`

并为每条访存生成 `MemoryAccessInfo`。

每条记录里至少会带这些信息：

- 对应的指令
- 指针操作数
- 访存种类：`load` / `store`
- 被访问的 IR 类型字符串
- 字节大小
- 指针位置摘要 `PointerLocationInfo`

而 `PointerLocationInfo` 又来自 `analyzePointerLocation(...)`，它会尝试把一个指针值解析成：

- base object 是谁
  - 例如 `alloca` / `global` / pointer argument
- 偏移是否是常量
- 常量偏移是多少

它能处理的模式包括：

- `alloca`
- `GlobalValue`
- pointer `Argument`
- `gep`
- `bitcast`
- `addrspacecast`
- `phi`
- `select`

所以这一层其实是在做一版“轻量地址归一化”，为别名分析准备输入。

#### 3.5.11 两两 `classifyAlias(...)`

位置在 [`CodeGen/CodeGen.cpp`](../CodeGen/CodeGen.cpp#L1811)。

最后 `analyzeFunction` 会把所有访存两两配对，生成 `aliasResults`。

这一步的复杂度是显式的：

- 如果有 `M` 个访存
- 就会做 `O(M^2)` 次两两比较

当前分类策略是保守但清楚的：

1. 如果两个访存的 SSA 指针操作数就是同一个
   - 且大小也一样
   - `MustAlias`
2. 如果 base object 相同、常量偏移可知
   - 且字节区间完全相同
   - `MustAlias`
3. 如果 base object 相同、常量区间不重叠
   - `NoAlias`
4. 如果 base object 不同，且都属于明显独立存储
   - 例如不同 `alloca` / 不同 `global`
   - `NoAlias`
5. 其他情况
   - 一律 `MayAlias`

所以这不是 LLVM 那套完整 AA 框架，而是一版面向教学和快照解释的保守别名分类器。

#### 3.5.12 它和 `runCustomMem2RegOnFunction` 的关系到底是什么

这是最容易混淆的地方，最后单独收束一下。

`runCustomMem2RegOnFunction` 真正直接依赖的是：

- `collectReachableBlocks`
- `buildBlockDataflow`
- `computeDominators`

而 `analyzeFunction` 在这基础上又额外补了：

- 全函数顺序化的值集合
- 块级和指令级活跃性
- 循环摘要
- 访存摘要
- 成对别名结果

所以你可以把两者关系记成：

```text
runCustomMem2RegOnFunction
    = 转换逻辑
    = 只取它真正需要的那部分分析

analyzeFunction
    = 通用函数分析快照
    = 把一整套中端分析结果一次性打包
```

也正因为如此，当前文档前面在解释 mem2reg 主流程时，会直接讲：

- `buildBlockDataflow`
- `computeDominators`

但不会强行让 `runCustomMem2RegOnFunction` 先绕一圈去调用完整的 `analyzeFunction`。

---

## 4. 先给出完整算法总览

如果把源码压缩成一张流程图，大概就是这样：

```mermaid
flowchart TB
    A["进入 runCustomMem2RegOnFunction"] --> B{"声明函数或空函数?"}
    B -- 是 --> Z["直接返回 true"]
    B -- 否 --> C["收集可达块"]
    C --> D{"可达块为空?"}
    D -- 是 --> Z
    D -- 否 --> E["按函数原顺序保留可达块"]
    E --> F["buildBlockDataflow"]
    F --> G["computeDominators"]
    G --> H["扫描入口块开头连续的 alloca"]
    H --> I["过滤出可提升 alloca，并记录 definitionBlocks"]
    I --> J{"没有可提升 alloca?"}
    J -- 是 --> Z
    J -- 否 --> K["为每个 alloca 在迭代支配边界上插入 phi"]
    K --> L["沿支配树执行 renameBlock"]
    L --> M["为仍缺失的 phi incoming 补 undef"]
    M --> N["统一删除被替换的 load/store 和原始 alloca"]
    N --> Z
```

这张图里最关键的是两步：

- `K`：决定哪些汇合点需要 `phi`
- `L`：把内存读写真正改写成 SSA 值流

这两步分别对应经典 SSA 构造里的：

- `phi` placement
- rename

---

## 5. 第一步：先把函数限制到“可达子图”

`runCustomMem2RegOnFunction` 一开始就调用 `collectReachableBlocks(function)`。

这么做的直接效果是：

- 后面的 `orderedReachableBlocks` 只包含从入口能走到的块
- `FunctionAnalysisBundle analysis` 只在这批块上建图和算支配信息
- `renameBlock` 也只会从入口沿支配树访问这批块

这一点非常重要，因为支配关系本来就是“相对于入口”的概念。对不可达块直接混算，很容易让结果变脏。

不过，这个实现对不可达块不是“忽略一切”，而是采取了更保守的策略：

- 如果一个 `alloca` 被不可达块里的 `load/store` 使用
- `isPromotableAlloca` 会直接返回 `false`

所以它不是“允许存在不可达使用，只是不处理”，而是“只要发现不可达使用，就整颗变量不提升”。

这个选择的好处是简单、稳妥；代价是会放弃一些本来仍可局部提升的情况。

---

## 6. 第二步：建立支配分析上下文

函数会把可达块按函数原始顺序放进 `analysis.orderedBlocks`，然后执行：

```cpp
buildBlockDataflow(analysis);
analysis.dominators = computeDominators(analysis);
```

这里有两个关键点。

### 6.1 为什么还要保留“函数中的原始顺序”

`orderedReachableBlocks` 不是随便收集成一个集合，而是按 `Function` 里的块顺序保存。这样做的用途有两个：

1. 保证分析输出和快照有稳定顺序，便于调试
2. 让支配分析的迭代过程和后续遍历更可预测

### 6.2 `computeDominators` 给 mem2reg 提供了什么

对于本函数来说，真正需要的是两样东西：

- `treeChildren`
  作用：后面按支配树做 rename 递归
- `dominanceFrontier`
  作用：给每个变量计算 `phi` 的候选插入点

也就是说，`mem2reg` 的控制流骨架其实是：

```text
CFG
  -> dominators
  -> dominance frontier
  -> dominator tree
  -> phi placement + rename
```

---

## 7. 第三步：只扫描入口块开头连续的 `alloca`

接下来源码执行：

```cpp
for (Instruction& instruction : function.getEntryBlock()) {
    auto* alloca = dyn_cast<AllocaInst>(&instruction);
    if (!alloca) {
        break;
    }
    ...
}
```

这段代码有一个很容易漏看的语义：

- 它不是“扫描整个函数里的所有 `alloca`”
- 也不是“扫描入口块里所有分散出现的 `alloca`”
- 它只扫描入口块最前面那一段连续的 `alloca`

也就是说，只要入口块里先出现了一个非 `alloca` 指令，扫描就立刻停止。

这和典型前端 IR 生成习惯是对齐的：

- 局部变量通常都在入口块头部统一 `alloca`
- 后续代码才开始计算、分支和调用

这样做的好处是简单，而且很贴近 `mem2reg` 的典型输入形态。  
但这也是一个明确的边界：

- 如果某个本可提升的 `alloca` 没有出现在入口块开头连续区域
- 当前实现不会考虑它

---

## 8. 第四步：筛出“可提升栈变量”

每个候选 `alloca` 都会进入 `isPromotableAlloca` 检查，并填充 `PromotableAllocaInfo`。

### 8.1 这一步到底收集了什么

除了判断“能不能提升”，它还顺手收集了一个非常关键的信息：

- `definitionBlocks`

也就是：哪些基本块里对该变量有 `store`。

这是后面插入 `phi` 的起点。  
换句话说，本实现用的是经典思路：

- 把“发生定义的块”作为种子
- 沿这些定义块的迭代支配边界寻找汇合点
- 在汇合点上插 `phi`

### 8.2 读多写少、只读不写、未初始化读取怎么处理

这版实现没有强制要求变量“必须先 store 再 load”。因此：

- 如果变量只被 `load`，但从未被 `store`
- 它仍可能通过 promotable 检查
- 只是后续 rename 时会把读到的值替换成 `undef`

这和 LLVM IR 层面对“未初始化栈变量读取”的处理方式是对齐的：

- 这不是一个确定常量
- 也不是运行时报错
- 而是未定义值语义

---

## 9. 第五步：在迭代支配边界上插入 `phi`

这是整段函数最关键的 SSA 构造步骤之一。

源码的逻辑可以概括成下面这个伪代码：

```text
for each promotable alloca A:
    worklist = definitionBlocks(A)
    while worklist not empty:
        X = pop(worklist)
        for each Y in DF(X):
            if Y 还没有为 A 放过 phi:
                在 Y 开头插入 phi
                记录 phisByBlock[Y] = phi
                记录 phiInfosByBlock[Y].push_back(A)
                if Y 第一次被加入 definitionBlocks(A):
                    push Y 到 worklist
```

### 9.1 为什么插完 `phi` 还要把该块重新当成“定义块”

这是“迭代支配边界”而不是“一层支配边界”的关键。

原因是：

- 一个 `phi` 本身也是新定义
- 新定义可能在更远的汇合点再次需要新的 `phi`

所以源码里这句非常关键：

```cpp
if (info.definitionBlocks.insert(frontierBlock).second) {
    worklist.push_back(frontierBlock);
}
```

它保证的是 `phi` 放置闭包，而不是只看原始 `store` 所在块。

### 9.2 这一步插入的是“最少 phi”吗

不是严格意义上的“最少”。

从当前实现能直接看出的事实是：

- 它只依据 `definitionBlocks`
- 再结合 `dominanceFrontier`
- 没有额外用活跃性信息剪枝

所以它得到的是一套正确、经典、实现简单的放置方案，但有可能比更成熟的“pruned SSA”多插少量 `phi`。

### 9.3 `phi` 的命名和元数据

创建 `phi` 时会调用 `createMem2RegPhi`：

- 插入点固定是块开头
- 名字是 `变量名 + ".phi"`，如果原名为空则用 `"promoted.phi"`
- 会附加源码变量元数据 `attachSourceVariableMetadata`

这使得后续 IR 快照和调试输出更容易读。

---

## 10. 第六步：沿支配树做 rename

如果说前一步是在“决定哪里需要 SSA 汇合点”，那这一步就是“真正把 load/store 变成 SSA 值引用”。

源码里定义了一个局部递归函数：

```cpp
std::function<void(const BasicBlock*)> renameBlock = ...
```

它依赖三个运行时数据结构：

- `currentValues`
  - `alloca -> 栈<Value*>`
  - 表示当前控制流位置上，每个变量“最新可见的 SSA 定义”
- `instructionsToErase`
  - 延迟删除旧 `load/store`
- `visitedBlocks`
  - 防止重复访问

### 10.1 rename 的核心不变量

当 `renameBlock(block)` 开始执行时，应该满足下面这条语义不变量：

> 对于任意待提升 `alloca A`，`currentValues[A].back()` 如果存在，就表示“到达 `block` 入口时，当前路径上最后一个支配该点的 SSA 定义”。

整个 rename 过程就是围绕这条不变量维持的。

### 10.2 `renameBlock` 的内部流程图

```mermaid
flowchart TB
    A["进入 renameBlock(block)"] --> B["标记 visited"]
    B --> C["把 block 头部已有 phi 压入各自 value stack"]
    C --> D["顺序扫描 block 内指令"]
    D --> E{"是 load from promotable alloca?"}
    E -- 是 --> F["用栈顶值替换；空栈则用 undef；记录待删除"]
    E -- 否 --> G{"是 store to promotable alloca?"}
    G -- 是 --> H["把 store 的 value 压栈；记录待删除"]
    G -- 否 --> I["忽略，继续扫描"]
    F --> I
    H --> I
    I --> J{"块内扫描结束?"}
    J -- 否 --> D
    J -- 是 --> K["给所有后继块中的 phi 添加来自当前 block 的 incoming"]
    K --> L["递归处理支配树子节点"]
    L --> M["按本块 push 次数逐个弹栈"]
    M --> N["返回上一层"]
```

### 10.3 为什么“先压 phi，再扫普通指令”

因为 `phi` 语义上定义的是“块入口的值”。  
一旦某个块被放了 `phi`，那么在这个块内部：

- 任何读取该变量的 `load`
- 都应该先看到这个 `phi`

因此源码一进块就先把本块 `phi` 压入 `currentValues`。

### 10.4 `load` 是怎么被改写的

当扫描到：

- `load`
- 且它的指针操作数是某个 promotable `alloca`

就执行：

1. 查该变量当前栈顶
2. 如果栈空，生成 `UndefValue::get(info.valueType)`
3. `load->replaceAllUsesWith(replacement)`
4. 把这条 `load` 加入 `instructionsToErase`

这意味着：

- 读内存动作本身被完全消掉
- 后续使用者直接改为引用 SSA 值

### 10.5 `store` 是怎么被改写的

当扫描到：

- `store`
- 且目标指针是某个 promotable `alloca`

就执行：

1. 取 `store->getValueOperand()`
2. 把这个 SSA 值压入该变量的栈
3. 记录本块对该变量 push 了几次
4. 把 `store` 加入 `instructionsToErase`

这表示：

- 写内存动作被改写成“更新当前可见定义”
- 之后同一路径下的读取，都会直接看到这个新值

### 10.6 为什么给后继 `phi` 补 incoming 要发生在“扫描完本块之后”

因为边上的值应该反映“该块结束时”的变量状态，而不是块开始时的状态。

例如：

```text
store 1 -> x
br label %merge
```

那从当前块流向 `%merge` 的 incoming 应该是 `1`，而不是进入块前的旧值。  
所以必须等本块所有 `store` 都处理完，再给后继 `phi` 填 incoming。

### 10.7 为什么要沿支配树递归，而不是沿 CFG 递归

因为 rename 依赖的是“支配定义”的栈语义，而不是“控制流遍历顺序”本身。

沿支配树递归有一个非常强的性质：

- 当你进入某个子节点时
- 栈上正好保留着所有支配它的定义
- 而不该支配它的定义，在回溯时会被弹出

这正是 SSA rename 最经典、最自然的实现方式。

### 10.8 为什么还要记录 `pushedValueCounts`

同一个块里可能对同一个变量发生多次压栈：

- 块头 `phi` 会压一次
- 块内每个 `store` 也会继续压

离开该块时，必须把“这个块引入的定义”全部弹掉，恢复到父支配块的状态。  
否则兄弟子树会看到不该看到的值。

`pushedValueCounts` 的作用就是精确回滚这部分局部状态。

---

## 11. 第七步：为缺失的 incoming 补 `undef`

执行完 `renameBlock(&function.getEntryBlock())` 后，源码还有一个补尾步骤：

```cpp
for (const auto& [block, infoIndices] : phiInfosByBlock) {
    ...
    for (const BasicBlock* predecessor : predecessors(block)) {
        if (phi 已经有来自 predecessor 的 incoming) {
            continue;
        }
        phi->addIncoming(undef, predecessor);
    }
}
```

这一步非常关键，但很容易被忽视。

它修补的是两类情况：

1. 前驱块不是从入口可达，因此 rename 没有走到它
2. 某条边在 rename 过程中没有实际填入 incoming

为什么这里选择补 `undef`？

- 因为从这个实现的语义看，“该边上没有已知到达定义”
- 最保守、又能保持 IR 结构合法的做法，就是给 `phi` 一个 `undef`

于是最后得到的是：

- 每个 `phi` 的前驱个数完整
- IR 结构保持合法
- 没有凭空编造具体值

---

## 12. 第八步：统一删除旧指令

最后两段循环分别删除：

1. 所有已被替换的 `load/store`
2. 所有已被提升的 `alloca`

之所以不在遍历过程中立刻删，是因为这样最安全：

- 避免边遍历边改 IR 造成迭代器失效
- 避免后续还需要依赖这些指令的位置和用户关系时出错

这是非常标准的“先记录，后统一清理”的 IR 改写方式。

---

## 13. 用一个最小例子走完整个过程

考虑下面这段源码：

```c
int f(int cond) {
    int x;
    if (cond) {
        x = 1;
    } else {
        x = 2;
    }
    return x;
}
```

### 13.1 简化后的原始 IR 形态

```llvm
entry:
  %x = alloca i32
  br i1 %cond, label %then, label %else

then:
  store i32 1, ptr %x
  br label %merge

else:
  store i32 2, ptr %x
  br label %merge

merge:
  %v = load i32, ptr %x
  ret i32 %v
```

### 13.2 它的 CFG

```mermaid
flowchart TB
    E["entry"] --> T["then: store 1 -> x"]
    E --> F["else: store 2 -> x"]
    T --> M["merge: load x"]
    F --> M
```

### 13.3 这版实现会怎么做

1. `%x` 是入口块头部的静态标量 `alloca`
2. 它的用户只有直接 `store/load`
3. `definitionBlocks = { then, else }`
4. `merge` 位于 `then` 和 `else` 的支配边界上，因此插入：

```llvm
%x.phi = phi i32 ...
```

5. rename 时：
   - 进入 `then`，遇到 `store 1`，把 `1` 压栈
   - 从 `then -> merge` 填一条 incoming：`[1, %then]`
   - 回溯后弹栈
   - 进入 `else`，遇到 `store 2`，把 `2` 压栈
   - 从 `else -> merge` 填一条 incoming：`[2, %else]`
6. 到 `merge` 时，块头先把 `%x.phi` 压栈
7. `load %x` 被替换成 `%x.phi`
8. 旧 `load/store/alloca` 被删除

### 13.4 最终得到的 SSA 形态

```llvm
entry:
  br i1 %cond, label %then, label %else

then:
  br label %merge

else:
  br label %merge

merge:
  %x.phi = phi i32 [ 1, %then ], [ 2, %else ]
  ret i32 %x.phi
```

这就是 `mem2reg` 最经典的结果。

---

## 14. 为什么这个实现是正确的

下面给出一个更严谨一点的解释。

### 14.1 `phi` 放置的正确性直觉

对某个变量 `A`：

- 原始 `store` 所在块就是原始定义点
- 若多个定义流在某块汇合，且没有单一支配定义覆盖所有路径
- 那么该汇合块必须产生一个新定义来表示“路径相关值的合并”

`dominance frontier` 恰好描述了这种“定义影响力刚好结束并开始需要合并”的边界，所以把 `phi` 放在迭代支配边界上是经典而正确的做法。

### 14.2 rename 的正确性直觉

对任意待提升变量：

- 压栈表示“出现了一个新的当前定义”
- 弹栈表示“离开了这个定义支配的区域”
- 沿支配树递归，保证子树只能看见真正支配它的定义

因此，任意一个被替换的 `load`：

- 如果栈顶是某个 `store` 的值，那它就是当前路径上最近、且支配该点的定义
- 如果栈顶是块头 `phi`，那它就是多路径汇合后的块入口定义
- 如果栈为空，就表示没有已知到达定义，因此应为 `undef`

### 14.3 为什么补 `undef` 不会破坏这套逻辑

补 `undef` 只发生在“没有现成 incoming”的前驱边上。  
这本质上是在说：

- 这条边没有被 rename 过程明确赋予一个可见定义
- 那就不要捏造具体值
- 用 `undef` 明确表达“此路径值未定义”

所以这是对“不完整路径信息”的保守封口，而不是破坏 SSA 语义。

---

## 15. 这版实现最值得记住的几个边界

如果你后面要扩展这段代码，这一节很重要。

### 15.1 它只处理非常标准的标量局部变量

不会处理：

- 聚合对象拆分
- 间接地址操作后的访问
- `volatile`
- 各种复杂 intrinsic 用户

### 15.2 它只看入口块开头连续的 `alloca`

这个限制非常实际，也非常强。  
如果前端以后改变了 IR 生成习惯，这里可能需要一起改。

### 15.3 它对不可达块上的用户很保守

只要不可达块中还挂着该 `alloca` 的 `load/store` 使用，当前实现就直接放弃提升该变量。

### 15.4 它没有活跃性剪枝来减少 `phi`

从当前代码看，`phi` 放置仅依赖：

- 定义块集合
- 迭代支配边界

没有显式检查该变量在目标块是否 live-in。  
这可能导致比更成熟实现略多的 `phi`。

### 15.5 它的 `error` 参数现在基本没有实际错误报告作用

如果后面要把这段逻辑做成真正健壮的 pass，这里可以补：

- IR 结构假设失败时的报错
- 验证器失败时的报错
- 统计信息或诊断输出

### 15.6 它只附加了非常轻量的源码变量元数据

`createMem2RegPhi` 会调用 `attachSourceVariableMetadata`，这对快照和调试友好。  
但这还不是完整的调试信息维护体系，只是本项目里的轻量辅助标记。

---

## 16. 和“成熟 mem2reg 实现”相比，这版代码的定位是什么

最准确的描述不是“玩具版”，而是：

**一版结构完整、思路标准、实现保守、教学可读性很高的 SSA 提升实现。**

它已经具备了 mem2reg 最核心的骨架：

1. 找 promotable allocas
2. 计算支配信息
3. 在迭代支配边界上放 `phi`
4. 沿支配树做 rename
5. 删除旧的内存操作

它没有追求的东西主要是：

- 更宽的输入覆盖面
- 更激进的 `phi` 剪枝
- 更完整的调试/生命周期配套
- 更丰富的快速路径和工程级优化

所以它特别适合：

- 学 mem2reg 的基本算法
- 对照自己仓库里的真实代码
- 和 LLVM 自带 `mem2reg` 做结果对拍

---

## 17. 推荐的阅读顺序

如果你准备边看代码边理解，建议按这个顺序读：

1. 先看 [`CodeGen/CodeGen.cpp`](../CodeGen/CodeGen.cpp#L2156) 的函数本体，建立全流程印象
2. 再看 [`CodeGen/CodeGen.cpp`](../CodeGen/CodeGen.cpp#L2102) 的 `isPromotableAlloca`，理解输入约束
3. 再看 [`CodeGen/CodeGen.cpp`](../CodeGen/CodeGen.cpp#L1235) 的 `computeDominators`，理解 `phi` 从哪里来
4. 最后回到 rename 过程，把 `currentValues` 当作“SSA 当前定义栈”去读

如果想验证这版实现和 LLVM 自带 `mem2reg` 是否一致，可以使用：

```bash
bash scripts/diff_mem2reg.sh --source tests/cases/test_while_loop.c
```

相关入口说明见项目 [`README.md`](../README.md)。

---

## 18. 一句话总结

`runCustomMem2RegOnFunction` 的本质可以概括成一句话：

**它先找出哪些栈变量可以安全地当作纯标量来理解，再用“支配边界插 phi + 支配树 rename”把这些变量从内存读写改写成真正的 SSA 值流。**

理解了这一句，再回头看源码里的：

- `definitionBlocks`
- `dominanceFrontier`
- `currentValues`
- `renameBlock`

整段逻辑就会非常顺。
