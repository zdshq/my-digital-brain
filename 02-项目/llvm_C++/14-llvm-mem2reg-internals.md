# LLVM 官方 `mem2reg` 内部流程图

这份文档只做一件事：把 LLVM 官方 `mem2reg` 的主流程和 `RenamePass` 局部流程用两张 Mermaid 图固定下来，方便和本项目的自写 `mem2reg` 实现做对照阅读。

对应的 LLVM 官方源码入口主要是：

- `llvm/lib/Transforms/Utils/Mem2Reg.cpp`
- `llvm/lib/Transforms/Utils/PromoteMemoryToRegister.cpp`
- `llvm/include/llvm/Transforms/Utils/PromoteMemToReg.h`

---

## 1. 术语先读

如果你第一次看 LLVM 中端，这一节最好先读一遍。下面这些词会在后面的图里反复出现。

### `alloca`

`alloca` 可以先理解成：

- “在函数栈帧里给一个局部变量留一块内存”
- 后续对这个变量的访问，通常会表现成 `store` 写进去、`load` 读出来

例如：

```llvm
%x = alloca i32
store i32 1, i32* %x
%v = load i32, i32* %x
```

这里 `%x` 不是普通 SSA 值，而是“一个指向栈上槽位的地址”。

### `i32`、`i32*`、`ptr`

这一组符号如果没先讲，后面的 `alloca / load / store` 例子会很难读。

- `i32`
  - 表示一个 32 位整数值
- `i32*`
  - 表示“指向 `i32` 的指针”
  - 也可以先理解成“一个地址，这个地址指向一块存放 `i32` 的内存”
- `ptr`
  - 是 LLVM 新一些写法里更常见的“通用指针类型”记法
  - 老一些的 IR 或教学示例里经常直接写成 `i32*`

最关键的一点是：

- `i32` 是“值”
- `i32*` 是“指向这个值所在内存的地址”

例如：

```llvm
%x = alloca i32
```

这句的意思不是“`%x` 是一个 `i32` 整数”，而是：

- 在栈上分配一块能放 `i32` 的内存
- `%x` 拿到的是这块内存的地址
- 所以 `%x` 的类型其实是 `i32*`

这也是为什么后面会写：

```llvm
store i32 1, i32* %x
%v = load i32, i32* %x
```

它们分别表示：

- `store i32 1, i32* %x`
  - 把整数 `1` 写到 `%x` 指向的那块内存里
- `%v = load i32, i32* %x`
  - 从 `%x` 指向的那块内存里读出一个 `i32`，结果放到 `%v`

所以在直觉上你可以把它想成：

- `%x` 更像 C 里的“`&x`”
- `%v` 才像“读出来之后拿来计算的那个整数值”

如果用最粗糙但很好记的类比：

- `alloca` 产生的是“地址”
- `load` 产生的是“值”
- `store` 消费的是“值 + 地址”

### `promote`

这里的 `promote` 不是“真的变成硬件寄存器”，而是：

- 不再把这个局部变量当成一块内存看
- 改成把它当成 SSA 值在 IR 里直接传递

所以 `mem2reg` 的真实含义更接近：

- “把内存形式的局部变量提升成 SSA 寄存器值”

### SSA

SSA 是 `Static Single Assignment`，你可以先抓住最重要的一点：

- 每个 SSA 值只定义一次

所以像下面这种 `%a`、`%b`、`%c` 都是 SSA 值：

```llvm
%a = add i32 1, 2
%b = mul i32 %a, 3
%c = sub i32 %b, 4
```

而 `alloca` 对应的是“内存地址”，不是这种纯 SSA 值。

### `isAllocaPromotable`

这个名字可以直接翻译成：

- “这个 `alloca` 能不能安全提升？”

它判断的是：

- 这个栈变量是不是一个足够干净的标量局部变量
- 能不能把它从 `alloca + load + store` 改写成纯 SSA 值流

当它返回 `true` 时，大致说明这个 `alloca`：

- 主要只有直接的 `load` / `store` 使用
- 没有复杂地址逃逸
- 没有 `volatile` 这类不能随便改写的访问
- 读写类型是一致的

你可以把它记成一句话：

- `isAllocaPromotable(AI)` = “这个局部变量能不能不按内存处理，而按纯值处理？”

### `phi`

`phi` 是 SSA 里专门解决“控制流汇合”问题的指令。

它表达的是：

- “如果我是从左边那个前驱块来的，就取值 A”
- “如果我是从右边那个前驱块来的，就取值 B”

最典型的场景是：

```text
if (...) x = 1;
else     x = 2;

use(x);
```

在汇合点，SSA 不能直接说“`x` 被重新赋值了”，所以要写成一个 `phi`：

```llvm
%x.merge = phi i32 [ 1, %then ], [ 2, %else ]
```

### `DefiningBlocks` 和 `UsingBlocks`

这两个名字其实就是“定义块”和“使用块”：

- `DefiningBlocks`：哪些基本块里对这个 `alloca` 发生过 `store`
- `UsingBlocks`：哪些基本块里对这个 `alloca` 发生过 `load`

也就是：

- `store` 可以粗略看成“定义新值”
- `load` 可以粗略看成“读取当前值”

### live-in

一个值对某个块是 `live-in`，意思是：

- 这个值在“进入这个块之前”就必须已经存在
- 因为这个块内部，或者它后面通向的路径，还会用到这个值

在 `mem2reg` 里，算 `LiveInBlocks` 的目的是：

- 不要把 `phi` 插到根本不会用到这个值的地方

### dominate / `DominatorTree`

“A 支配 B”可以先理解成：

- 从函数入口走到 `B`
- 无论怎么走，都一定会先经过 `A`

如果一个块支配另一个块，就说明：

- 后者的执行一定建立在前者已经执行过的前提上

`DominatorTree` 就是把这种支配关系整理成一棵树，方便后续查询：

- 某个定义是否支配某个使用
- 哪些汇合点可能需要 `phi`

在 LLVM 官方 `mem2reg` 里，支配树不是可有可无的辅助信息，而是核心分析基础之一。

### IDF

IDF 是 `Iterated Dominance Frontier`，中文常叫“迭代支配边界”。

你不必一开始就把定义背下来，可以先把它理解成：

- “根据定义块分布，找出哪些控制流汇合点可能需要插 `phi`”

LLVM 的 `mem2reg` 不是无脑到处插 `phi`，而是用 IDF 去找“真正可能需要汇合值”的位置。

### `RenamePass`

`RenamePass` 是 `mem2reg` 最核心的一步。它做的事情非常朴素：

- 遇到 `load`，就用“当前这个变量的 SSA 值”替换它
- 遇到 `store`，就把“当前这个变量的 SSA 值”更新成新值
- 进入汇合块时，给对应的 `phi` 补 incoming

也就是说，它是在把“内存变量读写”改写成“SSA 值流动”。

### `IncomingVals`

你可以把 `IncomingVals` 理解成一张“当前变量值表”：

- 对每个正在提升的 `alloca`
- 记录“沿当前这条控制流路径走到这里时，它最新的 SSA 值是什么”

所以：

- `load %a` 会被替换成 `IncomingVals[%a]`
- `store v, %a` 会把 `IncomingVals[%a]` 更新成 `v`

### `poison`

`poison` 可以先把它看成 LLVM IR 里的“一种非法/未定的危险值”。

在这份流程里，你只需要先知道：

- 如果某些不可达块没有被正常 rename 到
- 但那里的新插入 `phi` 又必须把 incoming 补齐
- LLVM 会用 `poison` 做保守补位

它的重点不是“这块路径上真的有一个正常值”，而是“IR 结构必须合法完整”。

---

## 2. 源码里的这些函数名到底在干什么

前面图里出现的很多名字，其实不是“概念术语”，而是 LLVM 源码里的真实函数名或辅助类名。下面把最常见的几个按“它解决什么问题”来解释。

### `promoteMemoryToRegister`

这是 `Mem2Reg.cpp` 里的外层包装函数。

它做的事情很简单：

- 扫描函数入口块里的指令
- 找出所有可提升的 `alloca`
- 把这些 `alloca` 收集进一个数组
- 调用真正干活的 `PromoteMemToReg(...)`

你可以把它理解成：

- “`-mem2reg` 这个 pass 的门面函数”
- “负责找人，不负责具体施工”

### `PromoteMemToReg`

这是对外暴露的真正入口函数，定义在 `PromoteMemoryToRegister.cpp` 里。

它接收：

- 一组已经确认可以提升的 `alloca`
- `DominatorTree`
- 可选的 `AssumptionCache`

然后把工作交给内部类 `PromoteMem2Reg` 去完成。

它的角色更像：

- “正式开工的入口”

### `AnalyzeAlloca`

这个函数是对“单个待提升变量”做体检。

它会收集很多后面要用的信息，例如：

- 这个 `alloca` 在哪些块里被 `store` 过
- 在哪些块里被 `load` 过
- 是否只有一个 `store`
- 所有 use 是否都落在同一个基本块里
- 它被读写的值类型到底是什么

所以它不是在“做变换”，而是在回答：

- “这个变量长什么样？”
- “它更适合走哪条优化路径？”

你可以把它理解成：

- “给某个 `alloca` 建档案”

### `removeIntrinsicUsers`

这个函数名字比较容易让人误会。它不是在处理普通 `load/store`，而是在清理那些和这个 `alloca` 相关、但对提升本身没有实质影响的附属 use。

典型包括：

- lifetime marker
- 某些 droppable instruction
- 只服务于这些 marker 的简单 bitcast / GEP

它的目的很工程化：

- 在正式提升前，把这些杂项 use 先清掉
- 让后面的逻辑只需要专心处理真正的 `load/store`

你可以把它理解成：

- “先把不影响主流程的边角料 use 收拾掉”

### `rewriteSingleStoreAlloca`

这个名字可以翻译成：

- “如果这个变量只有一次 `store`，尝试直接改写它”

它解决的是这样一类特别简单的情况：

- 某个 `alloca` 整个函数里只被写过一次
- 那么很多 `load` 其实都不需要走完整的 `phi + rename`
- 只要那次 `store` 支配这些 `load`
- 这些 `load` 就可以直接替换成那个被存进去的值

例如：

```llvm
%x = alloca i32
store i32 42, i32* %x
%v = load i32, i32* %x
```

如果中间没有破坏条件的控制流关系，那么：

- `%v` 可以直接改成 `42`
- `load` 删除
- 最后 `store` 和 `alloca` 也删除

它本质上是在说：

- “既然只写过一次，而且这次写一定先发生，那后面的读就别装作还要去内存里取了，直接用这个值就行”

这个函数为什么重要：

- 它是一条很便宜的快速路径
- 很多简单局部变量根本不需要进入完整 SSA 构造

### `promoteSingleBlockAlloca`

这个名字可以翻译成：

- “如果这个变量只在一个基本块里使用，就在这个块里线性完成提升”

它解决的是另一类简单情况：

- 一个 `alloca` 虽然不止一次 `store`
- 但所有 `load/store` 都发生在同一个基本块里
- 那就没必要跑整张 CFG，也没必要算 `phi`

LLVM 在这里会做的事是：

- 按块内顺序给这些 `store` 排序
- 对每个 `load`，找到它前面最近的那个 `store`
- 直接用那个值替换 `load`

你可以把它理解成：

- “在单块里做一次局部版的 mem2reg”

它的直觉是：

- 既然控制流根本没分叉，就不需要 SSA 汇合
- 只需要按程序顺序找“最近一次赋值”

### `ComputeLiveInBlocks`

这个函数名字可以翻译成：

- “算出这个变量真正活着流入哪些块”

为什么要算这个？

- 因为不是所有控制流汇合点都真的需要 `phi`
- 只有那些后续真的会用到这个值的区域，插 `phi` 才有意义

它做的事情大致是：

- 从所有 `UsingBlocks` 出发
- 逆着前驱边往回走
- 看这个值是在哪些块入口处必须已经存在

所以它解决的问题是：

- “这个变量到底在哪些地方是 live-in 的？”
- “哪些块值得考虑插 `phi`，哪些块根本不用管？”

它的作用可以概括成：

- 给后面的 IDF 计算做剪枝
- 避免产生一堆根本不会被用到的死 `phi`

### `ForwardIDFCalculator` 和 `IDF.calculate(PHIBlocks)`

这两个名字可以一起看。

它们做的是：

- 根据 `DefiningBlocks`
- 再结合 `LiveInBlocks`
- 计算出哪些控制流汇合块需要放 `phi`

你可以把它理解成：

- “正式算 `phi` 插入点的那台机器”

前面的 `ComputeLiveInBlocks` 更像是在回答：

- “哪些地方值得考虑？”

而这里则是在回答：

- “具体到底在哪些块插 `phi`？”

### `QueuePhiNode`

这个名字可以翻译成：

- “给某个块排队/登记一个要插入的 `phi`”

它的具体动作其实很直接：

- 看这个块针对这个 `alloca` 的 `phi` 是否已经创建过
- 如果还没有，就在块头插入一个新的 `PHINode`
- 同时记录“这个 `phi` 属于哪个 `alloca`”

它不是在“填写 `phi` 的 incoming”，只是先把 `phi` 的骨架立起来。

所以你可以把它理解成：

- “先把汇合点的接收器装上”

### `RenamePass`

这个就是整个 `mem2reg` 最核心的改写阶段。

它做三件最关键的事：

- 遇到 `store`，更新当前变量值表
- 遇到 `load`，直接用当前变量值表替换它
- 到达有新 `phi` 的块时，把来自前驱块的值填进 `phi`

前面那句“把内存变量读写改写成 SSA 值流动”，主要就是这一步完成的。

所以它本质上是在做：

- “把变量从内存模型切换到值模型”

### `VectorWithUndo`

这个名字很工程化，可以翻译成：

- “带撤销能力的数组”

为什么需要它？

- `RenamePass` 在 CFG 上前进时，`IncomingVals` 会不断更新
- 但走完一条分支回到另一条分支时，又要恢复成之前的状态

如果每次都整张表复制一份，会很浪费。

所以 `VectorWithUndo` 的做法是：

- 只记录“哪个槽位被改过、改之前是什么”
- 当 worklist 回退时，再把这些改动撤销

它解决的是：

- “如何高效保存和回滚当前 SSA 状态”

### `LargeBlockInfo`

这个辅助类的作用是：

- 给大基本块里的相关 `load/store` 编号
- 避免在同一个大块里反复从头扫描指令顺序

它主要服务于：

- `rewriteSingleStoreAlloca`
- `promoteSingleBlockAlloca`

因为这两条快速路径都很关心：

- “同一个基本块里，到底是这个 `store` 在前，还是那个 `load` 在前？”

所以你可以把它理解成：

- “块内指令顺序查询缓存”

### 把这些名字串起来看

如果把这些名字按真正执行顺序连起来，逻辑大概是：

1. `promoteMemoryToRegister`
   - 在入口块里挑出可提升的 `alloca`
2. `PromoteMemToReg`
   - 正式进入 mem2reg 实现
3. `AnalyzeAlloca`
   - 先给单个变量建档案
4. `rewriteSingleStoreAlloca` / `promoteSingleBlockAlloca`
   - 先尝试走便宜快速路径
5. `ComputeLiveInBlocks`
   - 如果走完整路径，先算 live-in
6. `ForwardIDFCalculator`
   - 计算 `phi` 应该放哪
7. `QueuePhiNode`
   - 先把 `phi` 骨架插进去
8. `RenamePass`
   - 真正把 `load/store` 改写成 SSA 值流

这样再回头看这些名字，就不容易觉得它们只是“陌生英文函数名”了。

---

## 3. LLVM `mem2reg` 主流程

```mermaid
flowchart TD
    A["-mem2reg / PromotePass"] --> B["扫描函数入口块里的 alloca"]
    B --> C{"isAllocaPromotable?"}

    C -- "否" --> Z["跳过这个 alloca"]
    C -- "是" --> D["AnalyzeAlloca<br/>收集 DefiningBlocks / UsingBlocks / OnlyStore / OnlyUsedInOneBlock"]

    D --> E{"没有任何 use?"}
    E -- "是" --> E1["删除 dead alloca"]
    E -- "否" --> F{"只有一个 store?"}

    F -- "是" --> F1["rewriteSingleStoreAlloca<br/>若 store 支配 load，就直接替换 load"]
    F1 --> F2{"全部改写成功?"}
    F2 -- "是" --> F3["删除 store 和 alloca"]
    F2 -- "否" --> G["进入完整 SSA 构造路径"]

    F -- "否" --> H{"只在一个 basic block 中使用?"}
    H -- "是" --> H1["promoteSingleBlockAlloca<br/>按块内顺序线性替换 load/store"]
    H1 --> H2{"成功?"}
    H2 -- "是" --> H3["删除 store 和 alloca"]
    H2 -- "否" --> G
    H -- "否" --> G

    G --> G1["ComputeLiveInBlocks<br/>从 UsingBlocks 反向传播 live-in"]
    G1 --> G2["IDF.calculate(PHIBlocks)<br/>基于 DefBlocks + LiveInBlocks 求插 PHI 的块"]
    G2 --> G3["QueuePhiNode<br/>在目标块开头插入 PHI"]
    G3 --> I["RenamePass<br/>沿 CFG / DFS 改写"]

    I --> I1["进入块时<br/>给新插入的 PHI 补 incoming"]
    I1 --> I2["遇到 load alloca<br/>用 IncomingVals[alloca] 替换并删除 load"]
    I2 --> I3["遇到 store v -> alloca<br/>IncomingVals[alloca] = v，并删除 store"]
    I3 --> I4["把当前状态传给后继块<br/>用 VectorWithUndo 做回滚"]

    I4 --> J["删除原始 alloca"]
    J --> K["迭代简化新插入的 PHI"]
    K --> L["给不可达块里缺失 incoming 的 PHI 补 poison"]
    L --> M["mem2reg 完成"]
```

这张图对应的是 LLVM 官方实现的完整框架：先走几条便宜的快速路径，只有必要时才进入“活跃性剪枝 + IDF 插 `phi` + rename”的标准 SSA 构造流程。

---

## 4. 支配树、IDF 和 PHI 的关系

如果你刚好卡在“LLVM 官方 `mem2reg` 到底有没有用支配树”，这张图就是专门回答这个问题的。

```mermaid
flowchart TD
    A["函数 CFG"] --> B["构建 DominatorTree"]
    B --> C["得到支配关系<br/>谁支配谁"]

    D["DefiningBlocks<br/>哪些块里有 store"] --> G["ForwardIDFCalculator"]
    E["LiveInBlocks<br/>哪些块真的需要这个值"] --> G
    C --> G

    G --> H["IDF.calculate(PHIBlocks)"]
    H --> I["得到需要插 PHI 的块"]
    I --> J["QueuePhiNode"]
    J --> K["在汇合块开头插入 PHI"]

    B --> L["rewriteSingleStoreAlloca"]
    L --> M["用 DT.dominates(...) 判断<br/>单个 store 是否支配某个 load"]
```

你可以这样理解这张图：

- 支配树先告诉 LLVM “控制流上的先后必经关系”。
- IDF 再利用这些支配关系，结合 `DefiningBlocks` 和 `LiveInBlocks`，算出真正需要放 `phi` 的汇合点。
- 除了完整 SSA 路径，单 `store` 快速路径也会直接用 `DT.dominates(...)` 来判断能不能安全替换某个 `load`。

所以更准确的说法是：

- LLVM 官方 `mem2reg` 当然用了支配树。
- 它不是“按支配树显式递归 rename”，但 `phi` 放置和若干关键正确性判断都建立在 `DominatorTree` 之上。

---

## 5. `RenamePass` 局部流程

```mermaid
flowchart LR
    P["前驱块 Pred 的当前状态<br/>IncomingVals"] --> A["进入 BB"]
    A --> B["先给 BB 头部新插入的 PHI<br/>addIncoming(IncomingVals, Pred)"]
    B --> C["扫描 BB 内指令"]

    C --> D{"load %a ?"}
    D -- "是" --> D1["用 IncomingVals[%a] 替换 load<br/>然后删除 load"]
    D -- "否" --> E

    D1 --> E{"store v -> %a ?"}
    E -- "是" --> E1["更新 IncomingVals[%a] = v<br/>然后删除 store"]
    E -- "否" --> F["继续扫描下一条"]

    E1 --> F
    F --> G["把当前 IncomingVals 传给后继块"]
```

这张图对应的是 `mem2reg` 最核心的改写动作。它并不真的“保留内存变量”，而是把“当前路径上这个变量的最新值”保存在 `IncomingVals` 里，再把 `load/store` 全部替换成 SSA 值流。

### 5.1 用一个最小例子看 `RenamePass`

下面这个例子很适合手推，因为它同时包含：

- 两次 `store`
- 一个汇合块
- 一个最终的 `load`

先看 `mem2reg` 之前的 IR：

```llvm
define i32 @foo(i1 %cond) {
entry:
  %x = alloca i32
  br i1 %cond, label %then, label %else

then:
  store i32 1, i32* %x
  br label %merge

else:
  store i32 2, i32* %x
  br label %merge

merge:
  %v = load i32, i32* %x
  %r = add i32 %v, 10
  ret i32 %r
}
```

这段 IR 的直觉含义是：

- 如果走 `then`，就把 `x` 设成 `1`
- 如果走 `else`，就把 `x` 设成 `2`
- 到 `merge` 时再读出 `x`

`mem2reg` 之后会变成：

```llvm
define i32 @foo(i1 %cond) {
entry:
  br i1 %cond, label %then, label %else

then:
  br label %merge

else:
  br label %merge

merge:
  %x.0 = phi i32 [ 1, %then ], [ 2, %else ]
  %r = add i32 %x.0, 10
  ret i32 %r
}
```

你会看到三件事：

- 原来的 `alloca %x` 没了
- `then` 和 `else` 里的 `store` 没了
- `merge` 里的 `load` 没了，变成直接使用 `phi`

### 5.2 `RenamePass` 是怎么一步一步做成这件事的

可以把 `IncomingVals[%x]` 想成“当前路径上，变量 `x` 的最新 SSA 值”。

#### 第 1 步：刚开始时

在进入 rename 之前，LLVM 会先给每个待提升变量一个初始值：

- `IncomingVals[%x] = undef`

这表示：

- 如果某条路径上还没有任何 `store`
- 那这个变量当前就还是“未初始化值”

#### 第 2 步：走 `then` 分支

在 `then` 块里遇到：

```llvm
store i32 1, i32* %x
```

`RenamePass` 不会再把它当“写内存”处理，而是直接更新当前值表：

- `IncomingVals[%x] = 1`

然后这条 `store` 会被删除。

接着控制流从 `then` 走到 `merge`，于是 LLVM 给 `merge` 头上的 `phi` 补一条 incoming：

```llvm
[ 1, %then ]
```

意思是：

- 如果我是从 `then` 进来的，那 `x` 的值就是 `1`

#### 第 3 步：走 `else` 分支

在 `else` 块里遇到：

```llvm
store i32 2, i32* %x
```

同理，`RenamePass` 会把当前值表更新成：

- `IncomingVals[%x] = 2`

然后删除这条 `store`。

接着从 `else` 进入 `merge` 时，再给同一个 `phi` 补另一条 incoming：

```llvm
[ 2, %else ]
```

此时这个 `phi` 就完整了：

```llvm
%x.0 = phi i32 [ 1, %then ], [ 2, %else ]
```

#### 第 4 步：处理 `merge` 里的 `load`

在 `merge` 块里原来有：

```llvm
%v = load i32, i32* %x
```

但对 `RenamePass` 来说，这时候 `%x` 已经不需要再“去内存里读”了，因为：

- 从 `then` 来时，对应的当前值是 `1`
- 从 `else` 来时，对应的当前值是 `2`
- 这两个路径值已经被块头的 `phi` 汇总成 `%x.0`

所以这个 `load` 会被直接替换成：

```llvm
%x.0
```

于是：

```llvm
%r = add i32 %v, 10
```

会等价改写成：

```llvm
%r = add i32 %x.0, 10
```

然后原来的 `load` 就会被删除。

### 5.3 把这个例子和那三句话一一对上

前面那句总结：

- 遇到 `load`，就用“当前这个变量的 SSA 值”替换它
- 遇到 `store`，就把“当前这个变量的 SSA 值”更新成新值
- 进入汇合块时，给对应的 `phi` 补 incoming

在这个例子里就分别对应：

- `store i32 1, i32* %x` 和 `store i32 2, i32* %x`
  - 更新 `IncomingVals[%x]`
- 进入 `merge`
  - 给 `phi` 分别补 `[1, %then]` 和 `[2, %else]`
- `%v = load i32, i32* %x`
  - 被直接替换成 `%x.0`

所以你可以把 `RenamePass` 的本质再压缩成一句更直白的话：

- 它不是在“优化内存读写”。
- 它是在“证明这块内存根本不必存在，然后把变量改写成纯 SSA 值传递”。

---

## 6. 阅读建议

如果你是按本仓库来学习，建议把这份文档和下面这份对照着看：

- [自写 mem2reg 实现详解](13-custom-mem2reg-implementation.md)

一个适合的阅读顺序是：

1. 先看这份图，把 LLVM 官方 `mem2reg` 的骨架记住。
2. 再看项目自写版文档，比较两边在 `phi` 放置、rename、不可达块处理上的差异。
3. 最后结合 `scripts/diff_mem2reg.sh` 看自写实现和 LLVM 基准输出是否一致。
