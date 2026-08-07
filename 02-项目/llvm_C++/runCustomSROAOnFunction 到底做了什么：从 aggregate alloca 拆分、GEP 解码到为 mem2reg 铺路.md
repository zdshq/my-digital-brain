# runCustomSROAOnFunction 到底做了什么：从 aggregate alloca 拆分、GEP 解码到为 mem2reg 铺路

这篇文档讲的不是 LLVM 官方源码里的 `SROA`，而是这个项目自己手写的这套实现：

```cpp
bool runCustomSROAOnFunction(Function& function, string& error)
bool runCustomSROA(Module& module, LLVMContext&, string& error)
```

它们位于项目的 `CodeGen/CodeGen.cpp` 中，并且在 `CodeGen::optimizeModule()` 里作为优化流水线的第一步被调用。

如果只先记一句话，那就是：

**这个项目里的 `SROA`，本质上是在不改变内存语义的前提下，把一个聚合栈槽拆成多个更细的叶子栈槽，并把原先围绕 `alloca + gep + load/store` 的访问，重写成直接访问这些叶子栈槽。**

但它只做到这里为止。

它**不会**：

- 插 `phi`
- 做 rename
- 直接把变量提升成 SSA

这些事情会留给后面的 `mem2reg`。

相关源码位置可以先记这几处：

- `CodeGen/CodeGen.cpp`
  - `collectSROALeafSlices`
  - `resolveOnlySROALeaf`
  - `decodeSROAPathFromGEP`
  - `isSupportedSROAPointerTree`
  - `analyzeSROACandidate`
  - `buildAggregateValueFromSROALeaves`
  - `emitScalarStoresForSROA`
  - `rewriteSROAPointerTree`
  - `runCustomSROAOnFunction`
- `CodeGen/CodeGen.cpp` 中 `CodeGen::optimizeModule()` 里的 pass 顺序定义
- `tests/cases/test_member_access.c`
- `tests/cases/test_arrays_strings.c`
- `tests/cases/test_multidimensional_arrays.c`
- `artifacts/test_member_access/`
- `artifacts/test_arrays_strings/`
- `artifacts/test_multidimensional_arrays/`

---

## 0. 先记住三句话

如果你还没开始读源码，可以先把下面三句话记住：

1. 这版 `SROA` 的目标不是“把局部变量直接变成 SSA”，而是“把大栈槽拆小”。
2. 它不是靠前端符号表认字段，而是靠 LLVM IR 里的类型和 `gep` 索引路径认字段。
3. 它最大的工程边界不是“怎么拆”，而是“哪些用法足够干净，能安全拆；哪些一复杂就宁可跳过”。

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

也就是说，`sroa` 在这里是整条流水线最前面的“内存形状整理阶段”。

它的位置在：

- `mem2reg` 之前
- 而且是紧挨着 `mem2reg`

这样安排的含义是：

- `sroa` 先把 `%Point`、`[2 x [3 x i32]]` 这种聚合栈槽拆成多个叶子 `alloca`
- `mem2reg` 再只面对一堆简单的标量 `alloca`
- 后面的 `simplifycfg / instcombine / gvn` 就能在更干净的 IR 上工作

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

    style A fill:#ffe6b3,stroke:#c88719,stroke-width:2px
```

---

## 2. 先抓住它的主线

这个 pass 既不是：

- `mem2reg`
- 也不是 `instcombine`
- 更不是别名分析

它重点做的是两件事：

1. 把“一个大 aggregate 栈槽”拆成多个 leaf scalar 栈槽
2. 把基于原 aggregate 地址的访问路径，改写成对 leaf 栈槽的直接访问

所以它表面上看是在改：

- `alloca`
- `gep`
- `load`
- `store`

但本质上做的是：

**把内存对象的布局表达，从“一个大对象 + 地址偏移”改成“多个小对象 + 直接访问”。**

---

## 3. 它的整体流程是什么

按源码顺序看，如果把辅助 helper 也一起展开，`runCustomSROAOnFunction` 大概可以看成 7 个阶段：

1. 收集入口块里的连续 `alloca`
2. 做候选的静态形状检查
3. 为候选递归枚举所有叶子路径
4. 验证它的所有 uses 是否组成一棵“干净地址树”
5. 为每个叶子路径新建一个 leaf `alloca`
6. 递归重写原来的 `gep/load/store`
7. 删除旧指令和旧 aggregate `alloca`

如果画成流程图，就是：

```mermaid
flowchart TB
    A["进入 runCustomSROAOnFunction"] --> B{"声明函数 / 空函数?"}
    B -- 是 --> Z["直接返回 true"]
    B -- 否 --> C["扫描 entry 开头连续出现的 alloca"]
    C --> D["对每个 alloca 调 analyzeSROACandidate"]
    D --> D1{"static alloca 且类型是 struct/array ?"}
    D1 -- 否 --> D6["跳过这个 alloca"]
    D1 -- 是 --> D2["collectSROALeafSlices 枚举叶子路径"]
    D2 --> D3{"叶子路径枚举成功且非空 ?"}
    D3 -- 否 --> D6
    D3 -- 是 --> D4["isSupportedSROAPointerTree 检查干净地址树"]
    D4 --> D5{"地址树支持性检查通过 ?"}
    D5 -- 否 --> D6
    D5 -- 是 --> E["加入 candidates"]
    D6 --> E1{"还有下一个 entry alloca ?"}
    E --> E1
    E1 -- 是 --> D
    E1 -- 否 --> F{"有可拆候选吗?"}
    F -- 否 --> Z
    F -- 是 --> G["为每个候选的每个叶子新建 leaf alloca"]
    G --> H["rewriteSROAPointerTree 递归重写访问"]
    H --> I["删除被替代的 load/store"]
    I --> J["删除无用 gep"]
    J --> K["确认旧 aggregate alloca 已无用户"]
    K --> L["删除旧 alloca"]
    L --> M{"还有下一个 candidate ?"}
    M -- 是 --> G
    M -- 否 --> Z
```

这里特地把 `isSupportedSROAPointerTree` 展开到总流程图里，是因为它不是一个“顺手的小检查”，而是：

**候选分析真正的最后一道门。**

也就是说：

- 不是“叶子能枚举出来就一定能拆”
- 而是“叶子能枚举出来，并且整个地址使用树也足够干净，才真的能拆”

---

## 4. 它到底在操作哪些 LLVM 数据结构

这段代码表面上是在“拆栈槽”，但实际同时维护三层信息。

第一层是被拆的内存对象：

- `AllocaInst`
  - 原始 aggregate 栈槽
  - 新建的 leaf 栈槽
- `Type`
  - 这个栈槽分配的 LLVM 类型
- `StructType`
  - 结构体、类、union 底层最终落到的结构布局
- `ArrayType`
  - 定长数组、多维数组

第二层是地址路径：

- `GetElementPtrInst`
  - 从 aggregate 根地址走向字段 / 元素的地址计算
- `vector<unsigned>`
  - 代码里自己维护的“路径”
  - 例如：
    - `{0}` 表示第 0 个字段
    - `{1}` 表示第 1 个字段
    - `{1, 2}` 表示二维数组里先取第 1 行，再取第 2 列

第三层是实际读写：

- `LoadInst`
  - 从旧 aggregate 地址或其子地址取值
- `StoreInst`
  - 向旧 aggregate 地址或其子地址写值
- `insertvalue`
  - 把多个叶子值重新拼成 aggregate 值
- `extractvalue`
  - 把 aggregate 值拆成多个叶子值

如果压成一句话：

**这个 pass 真正维护的是“类型树 + 地址路径 + 访问指令”三者之间的对应关系。**

### 4.1 除了 LLVM 原生节点，这套 SROA 还自己定义了哪些数据结构

上面这一节讲的是 LLVM 本身提供的 IR 节点类型。

但如果你继续往源码里看，会发现这套 `SROA` 还专门定义了几份**项目自己的辅助数据结构**，把“路径”“候选 alloca”“叶子栈槽映射”这些信息固定下来。

对应源码大致是：

```cpp
struct AggregatePathHash {
    size_t operator()(const vector<unsigned>& path) const;
};

struct SROALeafSlice {
    vector<unsigned> path;
    Type* type = nullptr;
};

struct SROACandidateAlloca {
    AllocaInst* alloca = nullptr;
    Type* aggregateType = nullptr;
    string name;
    string sourceVariableName;
    vector<SROALeafSlice> leaves;
};

using SROALeafAllocaMap =
    unordered_map<vector<unsigned>, AllocaInst*, AggregatePathHash>;
```

如果先用一句话压缩它们的分工，可以记成：

- `SROALeafSlice`
  - 描述“这个 aggregate 里有哪些叶子”
- `SROACandidateAlloca`
  - 描述“这个 alloca 是否值得拆，以及拆完长什么样”
- `SROALeafAllocaMap`
  - 描述“某条路径现在应该直接命中哪个新建的 leaf alloca”
- `AggregatePathHash`
  - 让“路径”能被拿来当哈希表 key

也就是说，LLVM 原生类型负责表达“IR 里实际有什么指令”，而这些项目内结构负责表达：

**当前这套 SROA 自己脑子里已经推导出来的中间结论。**

### 4.2 `AggregatePathHash`：让路径可以放进 `unordered_map`

先看最小、但很关键的那个：

```cpp
struct AggregatePathHash {
    size_t operator()(const vector<unsigned>& path) const {
        size_t hash = path.size();
        for (unsigned index : path) {
            hash = hash * 1315423911u + static_cast<size_t>(index) + 1;
        }
        return hash;
    }
};
```

它本身不携带什么业务语义，作用非常工程化：

- 代码里把“路径”表示成 `vector<unsigned>`
- 但 `unordered_map` 默认并不知道怎么给 `vector<unsigned>` 算 hash
- 所以这里手写了一个 hash functor

如果没有它，这句别名定义就没法成立：

```cpp
using SROALeafAllocaMap =
    unordered_map<vector<unsigned>, AllocaInst*, AggregatePathHash>;
```

它解决的问题不是“怎么理解路径”，而是：

**“既然路径是我们的核心索引，那就要让它能高效地查表。”**

这里你可以把它理解成“路径字典”的底层辅助件。

比如：

- 路径 `{0}` 可能对应 `%p.sroa.0`
- 路径 `{1, 2}` 可能对应 `%arr.sroa.1.2`

重写阶段每次解出一条路径之后，都要快速找到“这条路径对应的新叶子栈槽是谁”，这时就会依赖这个 hash。

### 4.3 `SROALeafSlice`：描述一个“叶子切片”

这是第一份真正带语义的数据结构：

```cpp
struct SROALeafSlice {
    vector<unsigned> path;
    Type* type = nullptr;
};
```

它表达的不是“一个 LLVM 指令”，而是：

**在某个 aggregate 类型树里，沿着 `path` 走到的那个叶子，最终类型是 `type`。**

字段含义非常直接：

- `path`
  - 从 aggregate 根出发，逐层走到某个叶子的索引路径
- `type`
  - 这条路径最终命中的叶子类型

比如有这样一个结构体：

```c
struct Point {
    int x;
    int y;
};
```

如果它在 LLVM IR 里对应一个两字段 aggregate，那么 `collectSROALeafSlices` 很可能枚举出两条 `SROALeafSlice`：

- `{ path = {0}, type = i32 }`
- `{ path = {1}, type = i32 }`

如果是二维数组：

```c
int a[2][3];
```

那它最后会被拆成 6 个叶子，大致会有：

- `{0, 0}`
- `{0, 1}`
- `{0, 2}`
- `{1, 0}`
- `{1, 1}`
- `{1, 2}`

每条都配上对应的叶子类型。

这份结构最重要的点在于：

- 它是**类型分解结果**
- 它还不是“新建出来的 alloca”
- 也还不是“某次具体的 load/store”

它只是先把“这个 aggregate 按类型树拆开以后，理论上有哪些叶子”列出来。

所以 `SROALeafSlice` 更像一张**静态拆分清单**。

### 4.4 `SROACandidateAlloca`：把一个候选 aggregate alloca 的分析结果打包

接下来这份结构，是整个候选筛选阶段的核心包装：

```cpp
struct SROACandidateAlloca {
    AllocaInst* alloca = nullptr;
    Type* aggregateType = nullptr;
    string name;
    string sourceVariableName;
    vector<SROALeafSlice> leaves;
};
```

它描述的是：

**“这个具体的 aggregate alloca，如果要做 SROA，我已经提前整理出了哪些信息？”**

每个字段分别在回答一个问题：

- `alloca`
  - 这次要处理的根对象是谁
- `aggregateType`
  - 它原来分配的聚合类型是什么
- `name`
  - IR 里这个 alloca 自己带的名字
- `sourceVariableName`
  - 从 metadata 里抽出来的源变量名，用于更友好的命名和保留可读性
- `leaves`
  - 这个 aggregate 类型递归拆开后，所有叶子切片的清单

你可以把它理解成“候选 aggregate 的档案袋”。

`analyzeSROACandidate` 之所以不只是返回一个 `bool`，而是把结果填进 `candidate`，就是因为后面真正开始重写时，需要的不只是“能不能拆”，还需要：

- 拆的是谁
- 原始类型是什么
- 总共有多少叶子
- 每个叶子的路径和类型是什么
- 新的 leaf alloca 该起什么名字

换句话说，`SROACandidateAlloca` 把“可不可以拆”与“拆的时候要用的材料”放在了同一个对象里。

这让 `runCustomSROAOnFunction` 的主循环可以很顺地分成两步：

1. 先收集 `candidates`
2. 再逐个 candidate 创建 leaf allocas 并重写地址树

这种写法的好处是：

- 前半段是“分析”
- 后半段是“改写”
- 两段之间通过 `SROACandidateAlloca` 交接

### 4.5 `SROALeafAllocaMap`：把“路径”映射到“新建的 leaf alloca”

前面两份结构更偏分析期。

到了真正改写 IR 时，最需要的一张表其实是：

```cpp
using SROALeafAllocaMap =
    unordered_map<vector<unsigned>, AllocaInst*, AggregatePathHash>;
```

它表达的是：

**某条叶子路径，当前对应哪个新建出来的 `alloca`。**

比如原来有：

```llvm
%p = alloca %Point
```

拆完后可能变成：

```llvm
%p.sroa.0 = alloca i32
%p.sroa.1 = alloca i32
```

那这张表的大意就是：

- `{0}` -> `%p.sroa.0`
- `{1}` -> `%p.sroa.1`

如果是二维数组，也会是类似：

- `{0, 0}` -> `%a.sroa.0.0`
- `{0, 1}` -> `%a.sroa.0.1`
- `{1, 2}` -> `%a.sroa.1.2`

这张表是重写阶段真正的“跳转表”：

- `rewriteSROAPointerTree` 解出当前地址对应哪条路径
- 然后去 `leafAllocas` 里查，这条路径命中的 leaf alloca 是谁
- 再把原来的 `load/store` 改写到那个新栈槽上

它还会被另外两个 helper 使用：

- `buildAggregateValueFromSROALeaves`
  - 需要沿着所有路径把叶子 load 回来，再拼成 aggregate
- `emitScalarStoresForSROA`
  - 需要把一个 aggregate value 递归拆开，再分别 store 到每个叶子

所以 `SROALeafAllocaMap` 不是一个“顺手定义的映射”而已，它其实是：

**整套重写逻辑里，“路径语义”和“新 IR 对象”之间的连接点。**

### 4.6 把这几份结构串起来看

如果把这几个项目内数据结构连成一条线，大概就是：

1. `collectSROALeafSlices`
   - 先产出很多 `SROALeafSlice`
   - 说明这个 aggregate 理论上有哪些叶子
2. `analyzeSROACandidate`
   - 把根 `alloca`、原始类型、变量名、叶子清单一起装进 `SROACandidateAlloca`
3. `runCustomSROAOnFunction`
   - 根据 `candidate.leaves` 为每个叶子创建新的 `alloca`
4. 创建 leaf alloca 的同时
   - 把“路径 -> 新 alloca”登记进 `SROALeafAllocaMap`
5. `rewriteSROAPointerTree`
   - 沿着原地址树递归重写时，不断拿路径去查这张 map

所以如果再压成一句话：

**`SROALeafSlice` 负责描述“叶子长什么样”，`SROACandidateAlloca` 负责描述“这个候选对象的完整拆分方案”，`SROALeafAllocaMap` 负责在改写阶段把“路径”真正落到“新建的叶子栈槽”上，而 `AggregatePathHash` 只是为了让这套路径索引机制能高效工作。**

---

## 5. 它为什么不是靠前端符号表在拆

很多人第一次看这种代码时，会下意识觉得：

> 既然前端知道 `Point.x`、`Point.y`，那直接从符号表里拿字段信息不就行了吗？

但这版实现不是这么做的。

它真正依赖的是：

- `alloca` 的 LLVM 类型
- `gep` 的索引序列
- `struct` / `array` 的递归布局

也就是说，它工作的输入已经不是“源语言语义树”，而是：

**已经生成好的 LLVM IR。**

前端符号表在这里最多只起到两个很弱的辅助作用：

- 早先代码生成阶段决定类型布局
- `!codex.source.var` 这种 metadata 用来保留更好看的变量名

真正认路径的是：

- `collectSROALeafSlices`
- `decodeSROAPathFromGEP`

而不是 parser / symbol table。

所以更准确的说法应该是：

**这版 `SROA` 是“基于 IR 类型和 GEP 路径的重写”，不是“基于前端字段名的替换”。**

### 5.1 一个简短、准确的表述

可以把这版 `SROA` 直接记成：

> 从一个 aggregate `alloca` 出发，按 LLVM IR 的类型和 `gep` 路径定位子对象；如果这些访问路径都可解析、可重写，就为每个叶子创建新的 `alloca`，再把原来的 `gep + load/store` 改写成直接访问这些叶子栈槽。它不做 SSA promotion，那是后面的 `mem2reg` 的工作。

### 5.2 为什么它不是“查符号表然后替换字段”

因为它的工作单位不是“变量名”，而是：

- 一个根内存对象
- 一条从根走到叶子的路径
- 围绕这条路径发生的 `load/store`

所以它看的不是“源代码里的 `p.x`”，而是：

- 这个 `alloca` 的 LLVM 类型
- 后续 `gep` 的索引序列
- 这些索引能否递归落到某个叶子

这也是为什么：

- 多维数组可以处理
- “只有一个叶子的 aggregate”可以处理
- 但复杂别名、动态索引、地址逃逸会被直接跳过

### 5.3 这里反复说的“地址树”到底是什么

这里的“地址树”不是 LLVM 里的一个正式类名。

这份文档里说它是“树”，是在描述这版 `SROA` 观察地址使用方式时采用的一种**工作模型**：

- 根节点
  - 一个 aggregate `alloca`，或者递归过程中当前正在看的那个地址值
- 树边
  - 从这个地址继续出发的常量索引 `gep`
- 节点状态
  - “当前这个地址值代表的类型是什么”
  - “从根地址走到这里累计走过了哪条路径”
- 叶子处发生的事
  - 简单 `load`
  - 简单 `store`

如果用最朴素的 IR 例子看：

```llvm
%p = alloca %Point
%x.addr = getelementptr %Point, ptr %p, i32 0, i32 0
%y.addr = getelementptr %Point, ptr %p, i32 0, i32 1
store i32 1, ptr %x.addr
%v = load i32, ptr %y.addr
```

那这版 `SROA` 眼里的“地址树”大概就是：

```text
root: %p                  currentType = %Point, path = {}
├─ gep 0,0  -> %x.addr    currentType = i32,    path = {0}
│  └─ store i32 1
└─ gep 0,1  -> %y.addr    currentType = i32,    path = {1}
   └─ load i32
```

这里一定要注意：

**这棵树不是预先建好的显式数据结构，而是“沿着 IR 里真实的 use-def / user 链，在递归过程中临时走出来的隐式树”。**

也就是说，这个项目里并没有一个：

```cpp
struct AddressTreeNode { ... }
```

真正承载这棵“地址树”的，是下面这几样东西一起配合出来的。

### 5.4 地址树是由哪些数据结构和参数共同实现的

如果严格按源码来看，这个项目里的“地址树”主要不是靠某一个自定义 `struct` 表示，而是靠：

1. 一个“当前地址值”
2. 一个“当前类型”
3. 一条“累计路径”
4. 从当前地址值出发的用户列表
5. 一组把路径映射到叶子栈槽的表

下面把它们逐个拆开。

#### 5.4.1 `Value* pointer`：树上的“当前节点”

在下面两个函数里，第一参数都是：

```cpp
Value* pointer
```

- `isSupportedSROAPointerTree(Value* pointer, Type* currentType)`
- `rewriteSROAPointerTree(Value* pointer, Type* currentType, const vector<unsigned>& path, ...)`

它表示的就是：

**此刻正在看哪一个地址值。**

在根处它通常是原始的 aggregate `alloca`，例如 `%p = alloca %Point`。

往下递归后，它就可能变成某个中间 `gep` 结果，比如 `%x.addr`、`%row.addr`。

所以如果一定要在脑子里给“地址树节点”找一个最接近的落点，那么最接近的其实是：

- 一个地址型 `Value*`
- 配上它此刻对应的类型和路径

而不是某个单独的项目自定义结构体。

#### 5.4.2 `vector<User*> users(...)`：树的“孩子列表”

树的分叉并不是存在哪个 `children` 字段里，而是每次靠这句现场现算：

```cpp
vector<User*> users(pointer->user_begin(), pointer->user_end());
```

也就是说：

- 当前节点是谁
- 就去看这个地址值有哪些 users
- 如果 user 是 `gep`
  - 它就是地址树里继续往下的孩子
- 如果 user 是 `load/store`
  - 它就是这条路径上的终端访问
- 如果 user 不是当前实现支持的东西
  - 整棵树直接判失败

所以“树形结构”其实来自：

**一个地址值在 use-def 图里，继续派生出新的地址值或最终访问。**

换句话说，这里说的“树”本质上是：

- 以某个根地址为起点
- 沿着 user 链追踪出去
- 只保留当前实现认可的那一小类形状

#### 5.4.3 `Type* currentType`：每个节点的“语义类型标签”

光有地址值本身还不够，因为 `%gep` 只是“算出了一个地址”，并不会自动告诉你：

- 这个地址现在指向的是整个 `%Point`
- 还是其中某个字段 `i32`
- 还是数组中的某一行 `[3 x i32]`

所以递归函数会额外带着：

```cpp
Type* currentType
```

它的作用是：

- 告诉当前节点“这个地址在语义上代表什么对象类型”
- 让 `decodeSROAPathFromGEP` 知道后续索引该怎么解释
- 让 `load/store` 校验知道当前读写是否合法

例如：

- 根 `%p` 可能对应 `%Point`
- 走一个 `gep 0, 1` 之后，子节点对应 `i32`
- 走到数组子对象之后，子节点也可能还是一个更小的 aggregate type

所以 `currentType` 很像地址树节点上的“类型注释”。

#### 5.4.4 `vector<unsigned> path`：每个节点的“根到当前节点的路径”

这份路径是这版实现最核心的抽象之一。

它并不是 CFG 路径，也不是支配路径，而是：

**从根 aggregate 地址一路走到当前子对象的结构化索引路径。**

例如：

- `{}` 表示根对象本身
- `{0}` 表示第 0 个字段
- `{1,2}` 表示先取第 1 个元素，再取里面的第 2 个元素

在源码里，路径是通过两层东西拼出来的：

- 当前递归帧已有的 `path`
- 当前 `gep` 解出的 `pathExtension`

也就是：

```cpp
vector<unsigned> childPath = path;
childPath.insert(childPath.end(), pathExtension.begin(), pathExtension.end());
```

所以如果把树上的一个节点完整描述出来，最关键的三元组其实是：

- 当前地址值 `pointer`
- 当前类型 `currentType`
- 当前路径 `path`

#### 5.4.5 `decodeSROAPathFromGEP`：把树边从“GEP 指令”翻译成“路径增量”

树边表面上是 `GetElementPtrInst`，但真正被递归逻辑消费的并不是 GEP 指令本身，而是它对应的：

- `pathExtension`
- `childType`

也就是这句 helper 的输出：

```cpp
decodeSROAPathFromGEP(*gep, currentType, pathExtension, childType)
```

它做完之后，相当于把：

- “IR 里这条 `gep`”

翻译成：

- “路径上再往下走这几步”
- “走完之后当前节点的类型变成什么”

所以它其实是在完成一件很关键的事：

**把 IR 级的地址计算，翻译成地址树里的边标签和子节点类型。**

#### 5.4.6 `LoadInst` / `StoreInst`：树上真正发生读写的终端

在这棵树里，`load/store` 一般不再继续往下派生子地址。

所以它们更像是：

- 叶子上的读操作
- 叶子上的写操作

也正因为如此，这版实现只接受：

- 简单 `load`
- 简单 `store`
- 常量索引 `gep`

它其实就是在要求整棵地址树必须保持下面这种形状：

```text
地址节点
-> 继续派生子地址（gep）
-> 或在这里终止并读写（load/store）
```

一旦混入：

- `bitcast`
- 动态索引
- 调用传参
- 存地址到别处

这棵树就不再是它能稳定理解的形状了。

#### 5.4.7 `SROALeafAllocaMap`：地址树重写后的“落点表”

前面这些东西更多是在描述“原来的地址树长什么样”。

真正开始重写之后，还需要一张表把：

- 地址树上的某个路径节点

对应到：

- 拆分后新建的某个 leaf alloca

这就是：

```cpp
using SROALeafAllocaMap =
    unordered_map<vector<unsigned>, AllocaInst*, AggregatePathHash>;
```

它不是拿来“表示原树结构”的，而是拿来做：

**原树路径 -> 新 IR 落点**

的映射。

所以如果你问“地址树是由哪些数据结构完成的”，更准确的回答不是“只有 `SROALeafAllocaMap`”，而是：

- 原树节点靠 `Value* pointer`
- 节点类型靠 `Type* currentType`
- 根到节点的定位靠 `vector<unsigned> path`
- 孩子关系靠 `pointer->users()`
- 树边解码靠 `decodeSROAPathFromGEP`
- 重写后的命中目标靠 `SROALeafAllocaMap`

### 5.5 为什么文档里要把它叫“地址树”，而不是别的

因为对这版实现来说，“树”这个说法正好同时点出了三件事：

1. 有一个根
   - 原始 aggregate `alloca`
2. 有逐层向下的结构化派生
   - 常量索引 `gep`
3. 有终端访问
   - `load/store`

而且最关键的是：

**这版代码会先用 `isSupportedSROAPointerTree` 递归证明“这棵树是干净的”，再用 `rewriteSROAPointerTree` 递归把同一棵树改写掉。**

所以这里的“地址树”不是修辞性的空话，而是这份实现的真正工作视角：

- 先把地址 uses 看成树
- 再验证这棵树是否足够规整
- 最后沿着同一棵树递归重写

---

## 6. 第一阶段：先只看入口块开头那串 `alloca`

函数一进来，会先扫描入口块里开头连续出现的 `alloca`：

```cpp
for (Instruction& instruction : function.getEntryBlock()) {
    auto* alloca = dyn_cast<AllocaInst>(&instruction);
    if (!alloca) {
        break;
    }
    entryAllocas.push_back(alloca);
}
```

这里的含义是：

- 只考虑 entry block 头部那批静态栈分配
- 一旦遇到不是 `alloca` 的指令，就不再往后找了

这和很多实际工程里的约定是一致的：

- 局部变量的 `alloca` 通常集中放在 entry
- 这样后续优化 pass 更容易分析

所以这一步不是“扫描整函数所有地址对象”，而是：

**只盯住最像“真正局部变量”的那批 entry allocas。**

---

## 7. 第二阶段：哪些 `alloca` 才算 `SROA` 候选

对每个 entry alloca，代码会调用：

```cpp
analyzeSROACandidate(*alloca, candidate)
```

它大体上要求这个 `alloca` 满足：

1. `alloca` 必须是静态的
2. 分配类型必须是 `struct` 或 `array`
3. 必须能递归枚举出叶子路径
4. 它的所有用户必须组成一个“干净的地址树”

### 7.1 `analyzeSROACandidate` 到底具体做了什么

如果你想把“第二阶段”真正落实到源码，那最值得盯住的就是这段函数本体：

```cpp
bool analyzeSROACandidate(const AllocaInst& alloca, SROACandidateAlloca& candidate) {
    if (!alloca.isStaticAlloca()) {
        return false;
    }

    Type* allocatedType = alloca.getAllocatedType();
    if (!allocatedType || (!allocatedType->isStructTy() && !allocatedType->isArrayTy())) {
        return false;
    }

    candidate = {};
    candidate.alloca = const_cast<AllocaInst*>(&alloca);
    candidate.aggregateType = allocatedType;
    candidate.name = alloca.getName().str();
    candidate.sourceVariableName = extractSourceVariableMetadata(alloca);

    vector<unsigned> rootPath;
    if (!collectSROALeafSlices(allocatedType, rootPath, candidate.leaves) ||
        candidate.leaves.empty()) {
        return false;
    }

    return isSupportedSROAPointerTree(candidate.alloca, allocatedType);
}
```

如果先把它压成一句话，它做的不是“开始拆分”，而是：

**判断某个 entry alloca 是否值得进入 SROA 主流程，并顺手把后续重写要用的候选信息先整理好。**

也就是说，这个函数的定位更接近：

- 候选筛选器
- 预分析入口
- 候选信息打包器

而不是实际改写 IR 的地方。

### 7.1.1 它的输入和输出分别是什么

它有两个参数：

- `const AllocaInst& alloca`
  - 当前正在检查的那个 entry alloca
- `SROACandidateAlloca& candidate`
  - 如果检查通过，就把分析结果写进这里

返回值是一个 `bool`：

- `true`
  - 说明这个 alloca 可以被当前这版 SROA 接受
- `false`
  - 说明它不适合当前实现，调用方应该直接跳过

这里一个容易忽略、但很重要的点是：

**它不是“返回 candidate 或抛错”，而是“能处理就填充 candidate 并返回 true；不能处理就安静地返回 false”。**

这正好符合当前 pass 的风格：

- 它追求的是“保守但稳定”
- 不是“尽量处理所有情况”

### 7.1.2 它的执行流程图

如果把这段函数本身单独画成流程图，大概就是这样：

```mermaid
flowchart TD
    A["输入: 一个 entry alloca"] --> B{"isStaticAlloca() ?"}
    B -- 否 --> X["return false"]
    B -- 是 --> C["allocatedType = alloca.getAllocatedType()"]
    C --> D{"allocatedType 存在且是 struct/array ?"}
    D -- 否 --> X
    D -- 是 --> E["candidate = {}"]
    E --> F["填充 candidate.alloca / aggregateType / name / sourceVariableName"]
    F --> G["rootPath = {}"]
    G --> H{"collectSROALeafSlices(...) 成功且 leaves 非空 ?"}
    H -- 否 --> X
    H -- 是 --> I{"isSupportedSROAPointerTree(candidate.alloca, allocatedType) ?"}
    I -- 否 --> X
    I -- 是 --> Y["return true"]
```

如果再换成更口语化的顺序，就是：

1. 先看这是不是“标准的静态局部栈槽”
2. 再看它是不是“聚合类型”
3. 如果是，就先把候选对象的基本档案填好
4. 然后递归枚举它理论上的所有叶子
5. 最后再检查它现实中的 users 是否仍然是一棵干净地址树
6. 全部通过，才算真正候选

### 7.1.3 第一关：为什么先卡 `isStaticAlloca()`

第一句判断是：

```cpp
if (!alloca.isStaticAlloca()) {
    return false;
}
```

它在问的是：

**这是不是一个“编译期就知道大小、位于入口块、形态稳定”的静态栈分配？**

这样做的含义是：

- 只处理最典型的局部变量栈槽
- 不碰更动态、更难分析的 alloca 形态

因为这版 SROA 后面要做的事情是：

- 递归按类型枚举叶子
- 创建一组新的 leaf alloca
- 把旧地址树稳定地重定向过去

如果原始 alloca 自己就不是一个稳定、标准的静态对象，那整个分析前提都会松掉。

所以这句并不是随手的过滤，而是在先保证：

**根对象本身必须足够规整。**

### 7.1.4 第二关：为什么只接受 `struct` / `array`

接着它会拿到：

```cpp
Type* allocatedType = alloca.getAllocatedType();
```

然后检查：

```cpp
if (!allocatedType || (!allocatedType->isStructTy() && !allocatedType->isArrayTy())) {
    return false;
}
```

这一步其实是在确认：

**这个 alloca 是不是“值得做 SROA 的 aggregate 对象”。**

因为当前这版实现的目标不是：

- 处理所有标量 alloca

而是：

- 把聚合对象拆小

所以：

- 如果它本来就是 `i32` 这种单值类型
  - 那它不是 SROA 的活，更像后面 `mem2reg` 的活
- 如果它是 `struct` / `array`
  - 才有“沿类型树继续向下拆”的意义

也就是说，这里是在把 `SROA` 和 `mem2reg` 的职责边界先划清楚。

### 7.1.5 为什么这里会先把 `candidate` 填一部分

通过前两关之后，代码会做：

```cpp
candidate = {};
candidate.alloca = const_cast<AllocaInst*>(&alloca);
candidate.aggregateType = allocatedType;
candidate.name = alloca.getName().str();
candidate.sourceVariableName = extractSourceVariableMetadata(alloca);
```

这一步很值得讲，因为它体现了这个函数不是纯“判定器”，而是“判定 + 打包”一起做。

先说 `candidate = {}`：

- 把输出对象清空
- 避免调用方复用旧内容时留下脏状态

再说后面填的几个字段：

- `alloca`
  - 记住根对象是谁
- `aggregateType`
  - 记住后面拆分和重写都要依赖的原始聚合类型
- `name`
  - 记住 IR 名字，后面给 leaf alloca 起名会用到
- `sourceVariableName`
  - 从 metadata 恢复更接近源变量的命名信息，主要是为了可读性

你可以把这一步理解成：

**既然这个 alloca 初步看起来像个候选，那就先把它的“身份信息”建档。**

它还没有被最终批准，但已经先整理出“如果后面真要拆，需要先记住什么”。

### 7.1.6 第三关：为什么要先枚举叶子路径

接着是这句：

```cpp
vector<unsigned> rootPath;
if (!collectSROALeafSlices(allocatedType, rootPath, candidate.leaves) ||
    candidate.leaves.empty()) {
    return false;
}
```

这一步的含义不是“真的去改 IR 了”，而是：

**先验证这个 aggregate 类型能不能被当前实现递归拆到底。**

这里做了两件事：

1. 从空路径 `{}` 出发
2. 调 `collectSROALeafSlices` 把所有理论叶子枚举进 `candidate.leaves`

如果这一步失败，说明至少有一种情况成立：

- 类型树里有当前实现不支持的形态
- 递归过程中没法稳定落到一组单值叶子
- 或者最终根本没有得到可用叶子

所以它本质上是在做一个“类型可拆性证明”：

- 不是看用户怎么访问它
- 而是先看“从类型结构本身出发，它能不能被拆成一组明确叶子”

这也是为什么 `analyzeSROACandidate` 先做：

- 类型树拆分验证

再做：

- 地址树支持性验证

因为如果连“理论上的叶子清单”都列不出来，后面根本没资格谈重写。

### 7.1.7 第四关：为什么最后才检查地址树

函数最后一行是：

```cpp
return isSupportedSROAPointerTree(candidate.alloca, allocatedType);
```

它在问的是：

**现实中的 uses，是否仍然保持在当前实现可控的“干净地址树”范围内。**

到这里其实已经具备两样东西了：

- 这个对象的类型上可拆
- 这个对象的候选档案已经建好

现在差的只剩最后一关：

- 它在 IR 里到底是不是被“规规矩矩地用”

如果 users 里只有：

- 简单 `load`
- 简单 `store`
- 常量索引 `gep`

那就通过。

但如果出现：

- `bitcast`
- 动态索引
- 调用把地址传走
- 存地址到别的内存
- 或其他这套递归看不懂的用户

它就直接返回 `false`。

这一步很像是在做：

**“理论上可拆”之后的“现实可改写性证明”。**

所以整个函数其实由两类检查组成：

1. 形状检查
   - 它是不是静态的 aggregate alloca
2. 可实施性检查
   - 类型树能不能拆出叶子
   - 地址树能不能安全重写

### 7.1.8 为什么它明明填了 `candidate`，最后还是可能返回 `false`

这是这个函数最容易被忽略的一个工程细节。

注意顺序：

1. 先清空并填一部分 `candidate`
2. 再尝试填 `candidate.leaves`
3. 最后才做地址树检查

所以是完全可能发生这种情况的：

- `candidate.alloca` 已经填好了
- `candidate.aggregateType` 也填好了
- `candidate.leaves` 甚至也已经枚举出来了
- 但最后 `isSupportedSROAPointerTree(...)` 失败
- 整个函数仍然返回 `false`

这并不矛盾，因为调用方真正认的是：

```cpp
if (analyzeSROACandidate(*alloca, candidate)) {
    candidates.push_back(std::move(candidate));
}
```

也就是说：

- 只有返回 `true`
  - 这个 `candidate` 才会进入后续 `candidates`
- 返回 `false`
  - 即使中间做过一些临时填充，调用方也会直接丢弃

这是一种很典型的写法：

- 先边分析边构建候选对象
- 最后用一个总判定决定是否提交结果

### 7.1.9 把它的职责边界压成一句话

如果你读完整个函数，最后只想记一句话，我会建议记成：

**`analyzeSROACandidate` 不负责改写 IR，它负责证明“这个 alloca 既是一个可拆的 aggregate，又真的被用成了一棵当前实现看得懂的地址树”，并把后续改写要用的候选信息先整理出来。**

### 7.2 为什么这里故意保守

`SROA` 这种 pass 最大的风险不是“漏拆一点”，而是“误拆后把语义拆坏了”。

所以这版实现的策略是：

- 能百分百认清地址关系，就拆
- 一旦看到复杂用法，就直接放过

比如下面这些情况，它就宁可不碰：

- 指针逃逸
- 调用把地址传走
- `bitcast`
- 动态索引的 `gep`
- 复杂别名

所以这一阶段的核心不是“尽可能多拆”，而是：

**先确定：这个 aggregate 的所有访问，是否足够像一棵结构清楚的地址树。**

---

## 8. 第三阶段：先把 aggregate 类型递归拆成叶子路径

一旦某个 `alloca` 被认为是候选，代码会调用：

```cpp
collectSROALeafSlices(allocatedType, rootPath, candidate.leaves)
```

这一步不是在改 IR，而是在做一个很重要的预计算：

**先把“这个聚合对象理论上可以拆成哪些最小叶子”全部枚举出来。**

### 8.1 什么叫“叶子”

这里的叶子不是 AST 意义上的字段名，而是：

- 递归穿过 `struct`
- 递归穿过 `array`
- 最后落到 `isSingleValueType()` 的类型

也就是像下面这些真正不可再拆的值：

- `i32`
- `i8`
- `float`
- `ptr`

### 8.2 例子一：结构体

如果有：

```llvm
%Point = type { i32, i32 }
%p = alloca %Point
```

那它会枚举出两条叶子路径：

```text
{0} -> i32
{1} -> i32
```

### 8.3 例子二：二维数组

如果有：

```llvm
%matrix = alloca [2 x [3 x i32]]
```

那会枚举出：

```text
{0,0} -> i32
{0,1} -> i32
{0,2} -> i32
{1,0} -> i32
{1,1} -> i32
{1,2} -> i32
```

也就是说，它不是只拆一层，而是：

**一直递归拆到叶子标量为止。**

---

## 9. `resolveOnlySROALeaf` 是在处理什么边角

源码里还有一个很容易忽略的 helper：

```cpp
resolveOnlySROALeaf(Type* type, vector<unsigned>& leafPath, Type*& leafType)
```

它处理的是一种很常见但容易被漏掉的情况：

**某个 aggregate 外面虽然包了一层 `struct` / `array`，但里面其实只有一个真正的叶子值。**

例如：

```llvm
%Data = type { i32 }
%d = alloca %Data
store i32 5, ptr %d
%v = load i32, ptr %d
```

这里虽然 `%d` 的 allocated type 是 `%Data`，但实际访问时可能并没有显式写出：

```llvm
%field = gep 0, 0
```

而是直接拿 `%d` 这个地址做 `load/store i32`。

所以 `resolveOnlySROALeaf` 的作用就是：

- 如果整个 aggregate 递归到底只有一个叶子
- 那么允许把“直接对 aggregate 地址的标量读写”也视作对那个叶子的读写

这一步不是主干逻辑，但工程上很关键。

---

## 10. 第四阶段：它怎么从 `gep` 里解出路径

真正把“地址计算”翻译成“叶子路径”的，是：

```cpp
decodeSROAPathFromGEP(const GetElementPtrInst& gep, Type* baseType,
                      vector<unsigned>& pathExtension, Type*& resultType)
```

它会要求：

1. `gep` 的 source element type 必须和当前类型一致
2. 第一个 index 必须是常量 `0`
3. 后面的每个 index 都必须是非负常量
4. 每走一步都必须能在当前 `struct` / `array` 上解释得通

### 10.1 为什么第一个 index 必须是 0

这是因为当前实现只想处理：

- “从这个 aggregate 对象本体往里钻”

而不想处理：

- “把这个指针当成数组基址再偏移到别的对象”

所以它只接受：

```llvm
gep %Point, ptr %p, 0, 1
```

而不会接受类似：

```llvm
gep %Point, ptr %p, 1, 0
```

### 10.2 它解出来的不是字节偏移，而是结构路径

这一点也很关键。

它记录的不是：

- “偏移 4 字节”

而是：

- “先取第 1 个字段”
- “再取第 2 个元素”

所以它维护的是一种**语义路径**，不是物理字节地址。

这也是后面能直接用这条路径去找 leaf alloca 的原因。

---

## 11. 第五阶段：为什么要先验证整棵地址树是“干净的”

代码里还有一步很重要的预检查：

```cpp
isSupportedSROAPointerTree(pointer, currentType)
```

它会递归看这个地址值的所有用户。

如果用户是：

- 简单 `load`
- 简单 `store`
- 继续往下钻的常量索引 `gep`

那就继续接受。

但如果出现：

- 不是当前指针操作数的 `load/store`
- `volatile`
- 把地址自己存回内存
- 非 `gep` 的奇怪用户
- 看不懂的地址变形

就直接返回 `false`。

这一步的本质是：

**先证明这个地址对象的所有使用方式，都还在当前实现的可控范围里。**

只有这样，后面的重写才不会“拆了一半，剩一半认不出来”。

### 11.1 `isSupportedSROAPointerTree` 自己的流程图

如果把这个子函数单独拿出来画，它的控制流大概就是下面这样：

```mermaid
flowchart TD
    A["进入 isSupportedSROAPointerTree(pointer, currentType)"] --> B["resolveOnlySROALeaf(currentType, ...)"]
    B --> C["收集当前 pointer 的 users 快照"]
    C --> D{"还有下一个 user ?"}
    D -- 否 --> Z["全部用户都合法, return true"]
    D -- 是 --> E{"user 是 LoadInst ?"}
    E -- 是 --> F{"pointerOperand == pointer 且 load 是 simple ?"}
    F -- 否 --> X["return false"]
    F -- 是 --> G{"load type == currentType 或 onlyLeafType ?"}
    G -- 否 --> X
    G -- 是 --> D
    E -- 否 --> H{"user 是 StoreInst ?"}
    H -- 是 --> I{"pointerOperand == pointer 且 store 是 simple ?"}
    I -- 否 --> X
    I -- 是 --> J{"store 的 valueOperand 不是 pointer 自己 ?"}
    J -- 否 --> X
    J -- 是 --> K{"store value type == currentType 或 onlyLeafType ?"}
    K -- 否 --> X
    K -- 是 --> D
    H -- 否 --> L{"user 是 GetElementPtrInst ?"}
    L -- 否 --> X
    L -- 是 --> M{"gep->getPointerOperand() == pointer ?"}
    M -- 否 --> X
    M -- 是 --> N["decodeSROAPathFromGEP(*gep, currentType, childPath, childType)"]
    N --> O{"GEP 能解出常量路径 ?"}
    O -- 否 --> X
    O -- 是 --> P["递归检查 isSupportedSROAPointerTree(gep, childType)"]
    P --> Q{"子树也干净 ?"}
    Q -- 否 --> X
    Q -- 是 --> D
```

### 11.2 “干净地址树”的正式定义

给定一个地址值 `p` 和它当前代表的对象类型 `T`，如果满足下面的递归条件，就称“以 `p` 为根的地址使用树”是**干净的地址树**：

1. `p` 的每个 user 都必须属于下面三类之一：
   - 一个被接受的 `load`
   - 一个被接受的 `store`
   - 一个被接受的 `gep`
2. 被接受的 `load` 必须同时满足：
   - `load->getPointerOperand() == p`
   - `load->isSimple()`
   - `load` 的结果类型等于 `T`  
     或者当 `T` 递归到底只有一个叶子时，结果类型等于那个唯一叶子的类型
3. 被接受的 `store` 必须同时满足：
   - `store->getPointerOperand() == p`
   - `store->isSimple()`
   - `store->getValueOperand() != p`
   - 被写入值的类型等于 `T`  
     或者当 `T` 递归到底只有一个叶子时，被写入值的类型等于那个唯一叶子的类型
4. 被接受的 `gep` 必须同时满足：
   - `gep->getPointerOperand() == p`
   - `decodeSROAPathFromGEP(*gep, T, ..., childType)` 成功
   - 以这个 `gep` 结果为根、以 `childType` 为当前类型的子树，也递归满足同样定义
5. 只要出现其他任何 user，整棵树立即判定为不干净

这就是这版实现真正使用的定义。压成形状就是：

```text
根地址
-> 常量索引 gep
   -> 常量索引 gep
      -> simple load/store
```

所以“干净”不是一句泛泛的“看起来没问题”，而是一个**递归可判定的结构条件**：

- 路径必须可解码
- 访问必须局部、直接、简单
- 整棵子树都不能出现当前实现认不出的用法

### 11.3 如何评判：必要条件总结

更实用地说，一个地址树要被判定为干净，至少要同时满足：

- 地址没有被以当前实现看不懂的方式变形
  - 例如 `bitcast`、`phi`、`select`
- 地址没有通过用户链逃逸出去
  - 例如传给调用、存进别的内存
- 所有派生寻址都必须是可静态解码的常量索引 `gep`
- 所有最终访问都必须是 simple `load/store`
- 每个 `gep` 派生出来的子地址，还得继续满足同样条件

因此，“地址没有外泄”只是必要条件之一，不是完整定义。

### 11.4 反例：哪些情况不是干净地址树

下面这些例子都应该直接判失败。

#### 反例 1：地址逃逸到其他内存

```llvm
%p = alloca %Point
store ptr %p, ptr %slot
```

这会失败，因为：

- `store` 的 pointer operand 不是当前被检查的 `%p`
- 而且 `%p` 被当作普通指针值存进了别的内存

也就是说，地址已经逃逸，后续可能通过别名从别处再访问它。

#### 反例 2：地址作为参数传给调用

```llvm
%p = alloca %Point
call void @foo(ptr %p)
```

这会失败，因为：

- `call` 不是 `load/store/gep`
- 当前实现无法证明被调用者不会保存、转发或重新解释这个地址

所以这类用法超出了“局部可控的地址树”范围。

#### 反例 3：动态索引 `gep`

```llvm
%p = alloca [4 x i32]
%elem = getelementptr [4 x i32], ptr %p, i32 0, i32 %i
%v = load i32, ptr %elem
```

这会失败，因为：

- `decodeSROAPathFromGEP` 要求索引是非负常量
- `%i` 是运行时值，无法静态解成固定路径

所以这不是“路径清晰的地址树”，而是“运行时决定路径的地址计算”。

#### 反例 4：地址变形为 `bitcast`

```llvm
%p = alloca %Point
%q = bitcast ptr %p to ptr
%v = load i64, ptr %q
```

这会失败，因为：

- `bitcast` 不是当前实现接受的 user 类型
- 类型语义已经脱离了“按原 aggregate 结构路径逐层解释”的模型

即使后面只有一个 `load`，这棵树也已经不干净。

#### 反例 5：不是 simple `load/store`

```llvm
%p = alloca %Point
%x = getelementptr %Point, ptr %p, i32 0, i32 0
%v = load volatile i32, ptr %x
```

这会失败，因为：

- `isSupportedSROAPointerTree` 明确要求 `load/store` 必须是 simple
- `volatile` 访问不能随便按这套局部规则重写

#### 反例 6：把地址自己存回去

```llvm
%p = alloca %Point
store ptr %p, ptr %p
```

这会失败，因为：

- `store->getValueOperand() == pointer`
- 代码里专门把这种情况当作非法形态

这说明它不仅在防“外泄”，也在防“地址对象被自己当普通值来操作”。

### 11.5 为什么这个定义很重要

因为这版 `SROA` 的正确性前提就是：

- 先证明这棵地址树完全落在当前实现支持的结构里
- 再沿着同一棵树递归重写

一旦这个前提不成立，就不能安全地把：

- 原来的根对象 + 路径访问

改写成：

- 新的 leaf alloca 直接访问

所以 `isSupportedSROAPointerTree` 不是附属细节，而是：

**这版 SROA 的安全阀。**

---

## 12. 第六阶段：为每个叶子真的创建一个新的 `alloca`

候选通过后，才会进入真正的拆分动作。

代码会对 `candidate.leaves` 里的每个叶子做：

```cpp
AllocaInst* leafAlloca = builder.CreateAlloca(...)
```

并且：

- 名字会带上 `.sroa`
- 路径也会编码进名字里

例如：

```text
%p.sroa.0
%p.sroa.1
%matrix.sroa.1.2
```

### 12.1 为什么名字里要编码路径

这当然不是语义必须，但非常有工程价值：

- 你一眼就知道这是 `SROA` 产物
- 你一眼就知道它对应原 aggregate 的哪个叶子
- 对着 `artifacts/.../02_after_sroa.txt` 看 IR 时特别直观

### 12.2 metadata 也会保留

它还会把 `!codex.source.var` 这种源变量 metadata 继续挂在新的 leaf alloca 上。

所以这一步不只是“新建一堆栈槽”，而是：

**新建一堆仍然能追溯回原变量来源的叶子栈槽。**

---

## 13. 第七阶段：真正的核心是 `rewriteSROAPointerTree`

真正把旧访问重写到新 leaf alloca 上的，是：

```cpp
rewriteSROAPointerTree(pointer, currentType, path, leafAllocas, ...)
```

这段函数是整个 `custom sroa` 的核心。

它会递归遍历：

- 当前地址值的所有用户
- 对用户分类处理

也就是说，它并不是“遍历整函数搜字符串替换”，而是：

**沿着原 aggregate 地址出发的 use tree，一层一层往下改。**

---

## 14. 如果是叶子上的 `load/store`，它怎么改

最简单的情况是：

- 当前地址已经对应某个叶子路径
- 用户是对这个叶子的直接 `load/store`

那就不需要删掉整条指令，只需要把它的 pointer operand 改掉：

```text
原来: load i32, ptr %field.addr
现在: load i32, ptr %p.sroa.0
```

或者：

```text
原来: store i32 1, ptr %field.addr
现在: store i32 1, ptr %p.sroa.0
```

所以这里并不是：

- 一看到 `load/store` 就全部删掉

而是：

- 如果它本来就是叶子读写，就直接“改指针，不改语义”

这也正是为什么它没有越权去做 `mem2reg`。

因为这里保留的依然是：

- `alloca`
- `load`
- `store`

只不过换成了更小的 leaf 对象。

---

## 15. 如果是 aggregate `load`，它怎么改

还有一种情况是：

- 当前地址不是叶子地址
- 但用户直接对整个 aggregate 做 `load`

例如概念上像这样：

```llvm
%v = load %Point, ptr %p
```

这时候不能简单地把指针改成某一个 leaf alloca，因为：

- `%v` 需要的是一个完整 `%Point`

于是代码会调用：

```cpp
buildAggregateValueFromSROALeaves(...)
```

它会：

1. 从每个 leaf alloca `load` 出叶子值
2. 先得到 `undef` aggregate
3. 用 `insertvalue` 一层一层把这些叶子拼回去
4. 用这个新拼出来的 aggregate 值替换原 `load`

所以这里真正发生的是：

**“原来从内存里整块读出一个 aggregate”，被改写成“从多个 leaf 栈槽里读出标量，再在 SSA 层拼回 aggregate 值”。**

原来的 aggregate `load` 本身就会被记录到 `instructionsToErase`，最后删掉。

---

## 16. 如果是 aggregate `store`，它怎么改

和 aggregate `load` 对偶的，是 aggregate `store`。

例如概念上像这样：

```llvm
store %Point %v, ptr %p
```

这时候代码会调用：

```cpp
emitScalarStoresForSROA(...)
```

它会：

1. 对 aggregate 值逐层做 `extractvalue`
2. 把每个叶子元素取出来
3. 分别 `store` 到对应的 leaf alloca

所以这一步的本质是：

**把一次整块聚合写入，拆成多次逐叶子的标量写入。**

原来的 aggregate `store` 自己会被标记，最后统一删掉。

---

## 17. 如果用户是 `gep`，它怎么处理

如果当前用户是继续往里钻的 `gep`，那它不会立刻删，而是：

1. 先用 `decodeSROAPathFromGEP` 解出这段新路径
2. 把它拼到当前路径后面，得到 `childPath`
3. 递归进入 `rewriteSROAPointerTree(gep, childType, childPath, ...)`
4. 等它的子树都改写完以后，再把这个 `gep` 放进 `gepsToErase`

也就是说：

- `gep` 本身不是最终目的
- 它只是“通向更深层叶子的路径节点”

所以它会被最后删掉，但前提是：

**所有下游用户都已经不再依赖这条旧路径。**

这也是为什么代码里删 `gep` 时会先判断：

```cpp
if (gep->use_empty())
```

不是无脑删，而是只删已经真正无用的旧 `gep`。

---

## 18. 最后阶段：统一清理旧指令

重写完成后，代码会统一做三类清理：

1. 删除已经被替代的旧 `load/store`
2. 删除已经没有用户的旧 `gep`
3. 删除旧 aggregate `alloca`

但删除旧 `alloca` 之前，还会做一个很关键的检查：

```cpp
if (!candidate.alloca->use_empty()) {
    error = ...
    return false;
}
```

这说明作者并不信任“应该已经改干净了”这种模糊直觉，而是强制要求：

**原始 aggregate alloca 必须真的已经彻底脱离所有用户，才允许删。**

否则就直接报错退出。

这个检查很像一个 pass 内部的断言。

---

## 19. 放到 `test_member_access` 里看会更直观

测试源码里有这种结构：

```c
struct Point {
    int x;
    int y;
};

int main() {
    struct Point p;
    p.x = 1;
    p.y = 2;
    return p.x + p.y;
}
```

### 19.1 原始 IR 的形状

原始 IR 大概像这样：

```llvm
%p = alloca %Point
%field.addr = getelementptr inbounds %Point, ptr %p, i32 0, i32 0
store i32 1, ptr %field.addr
%field.addr1 = getelementptr inbounds %Point, ptr %p, i32 0, i32 1
store i32 2, ptr %field.addr1
...
```

这里的含义是：

- `%p` 是整个结构体对象
- 每次访问字段时，再通过 `gep` 算出字段地址

### 19.2 `SROA` 之后的形状

`02_after_sroa.txt` 里会变成更像这样：

```llvm
%p.sroa.0 = alloca i32
%p.sroa.1 = alloca i32
store i32 1, ptr %p.sroa.0
store i32 2, ptr %p.sroa.1
%x = load i32, ptr %p.sroa.0
%y = load i32, ptr %p.sroa.1
```

这时候发生的变化是：

- `%Point` 这个 aggregate 栈槽不见了
- `gep 0,0` 和 `gep 0,1` 也不见了
- 但 `load/store` 还在

所以这个结果特别能说明：

**它拆掉的是“聚合地址计算”，不是“内存语义本身”。**

---

## 20. 再看 `test_multidimensional_arrays`

如果源码是：

```c
int matrix[2][3] = {{1, 2, 3}, {4, 5, 6}};
putint(matrix[1][2]);
```

原始 IR 会是：

- 一个 `[2 x [3 x i32]]` 的大 `alloca`
- 多层 `gep`
- 多次对行和元素的初始化

`SROA` 之后会变成：

```llvm
%matrix.sroa.0.0 = alloca i32
%matrix.sroa.0.1 = alloca i32
%matrix.sroa.0.2 = alloca i32
%matrix.sroa.1.0 = alloca i32
%matrix.sroa.1.1 = alloca i32
%matrix.sroa.1.2 = alloca i32
```

然后对 `matrix[1][2]` 的读取就直接变成：

```llvm
%elem = load i32, ptr %matrix.sroa.1.2
```

所以这版实现不仅能拆一层字段，也能递归拆多维数组。

---

## 21. 为什么它不是 `mem2reg`

这是这篇文档最值得强调的一点。

这版 `SROA` 和 `mem2reg` 的分工边界非常明确：

### `SROA` 做的事

- 把 aggregate alloca 拆成 leaf allocas
- 把 `gep` 路径改写成对 leaf alloca 的直接访问
- 必要时用 `insertvalue/extractvalue` 处理整块 aggregate `load/store`

### `SROA` 不做的事

- 不判断 dominance frontier
- 不插 `phi`
- 不维护值栈
- 不把 `load/store` 改成纯 SSA 值流

### `mem2reg` 接着做的事

- 只面对这些更简单的 leaf 标量 `alloca`
- 再把它们提升成真正的 SSA

所以更准确地说：

**`SROA` 是在给 `mem2reg` 铺路，而不是抢 `mem2reg` 的活。**

---

## 22. 它当前支持的范围和刻意保守的边界

这版实现现在的支持面大致是：

- entry block 开头连续出现的静态 `alloca`
- `struct` / `array` 递归拆分
- 常量索引的 `gep`
- 简单 `load/store`
- 整块 aggregate `load/store`

而下面这些情况，它会偏保守：

- 地址逃逸
- 复杂别名
- 动态索引 `gep`
- 不是 `load/store/gep` 的奇怪用户
- 明显超出这套递归地址树模型的用法

这并不是“不完整”，而是一种很工程化的取舍：

**先把最常见、最稳定、最容易验证正确的一大类聚合栈槽拆干净。**

这样一来：

- `mem2reg` 变简单了
- 调试也更可控
- `artifacts/.../02_after_sroa.txt` 也更容易肉眼验证

---

## 23. 最后把整件事压成一句话

如果你读完整篇文档，最后只想把这版 `runCustomSROAOnFunction` 记成一句话，那我建议记成下面这句：

**它会先确认某个 aggregate alloca 的所有访问都是“干净的结构化地址树”，然后把这个大对象递归拆成多个叶子栈槽，再把原先经由 `gep` 到达叶子的 `load/store` 全部改写成对这些叶子栈槽的直接访问；至于 SSA promotion，则明确留给后面的 `mem2reg`。**

---

## 24. 你可以带着哪些问题回去重读源码

如果你准备接下来对着 `CodeGen/CodeGen.cpp` 再读一遍，可以重点盯这几个问题：

1. `collectSROALeafSlices` 为什么记录的是路径，而不是字节偏移？
2. `decodeSROAPathFromGEP` 为什么强制第一个索引必须是 0？
3. 为什么 `isSupportedSROAPointerTree` 先做一轮“可支持性证明”再开始重写？
4. 为什么叶子 `load/store` 只改指针操作数，而不直接删除？
5. 为什么 aggregate `load/store` 必须借助 `insertvalue/extractvalue`？
6. 为什么删 `gep` 前还要检查 `use_empty()`？
7. 为什么这个 pass 明明已经把对象拆小了，却还不能算 `mem2reg`？

如果这几个问题你都能顺着源码回答出来，那这版 `custom sroa` 的主干就已经真正吃透了。
