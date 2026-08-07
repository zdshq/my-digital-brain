# LLVM Phi 节点、SSA 与 Def-Use、UseList 数据结构详解

本文整理自本地导出的 AI Studio 对话：

- `/home/zeke/Downloads/Copy of LLVM Phi Node Explaine _ Google AI Studio.html`

但这里不是简单转抄原对话，而是做了两件事：

1. 把原来分散的问答收敛成一篇连续的技术笔记。
2. 对不够严谨、容易误导或表述不完整的地方做纠正。

这篇笔记主要回答 5 个问题：

1. `phi` 在 LLVM 里到底是什么？
2. SSA 为什么是 LLVM IR 的核心组织方式？
3. `Def-Use` / `Use-Def` 到底是什么关系？
4. LLVM 里 `Value`、`User`、`Use` 三者的真实关系是什么？
5. `UseList` 为什么能支持高效优化，尤其是删除、替换和 DCE？

---

## 1. `phi` 在 LLVM 里是什么意思

`phi` 是 LLVM IR 中专门用于**控制流汇合点取值**的指令。

一句话说清楚它的作用：

> 当多个前驱基本块汇入当前基本块时，`phi` 根据“控制流是从哪个前驱块进来的”，选择对应的那个值。

最典型的场景是 `if-else`：

```c
int x;
if (cond) {
  x = 1;
} else {
  x = 2;
}
return x;
```

如果把它转成 SSA 风格，就不能再写成同一个 `x` 被重复赋值，而要写成不同版本：

```llvm
then:
  br label %merge

else:
  br label %merge

merge:
  %x = phi i32 [ 1, %then ], [ 2, %else ]
  ret i32 %x
```

这条 `phi` 的含义是：

- 如果程序是从 `%then` 跳进 `%merge`，那么 `%x = 1`
- 如果程序是从 `%else` 跳进 `%merge`，那么 `%x = 2`

### 1.1 `phi` 的几个关键规则

- `phi` 必须放在基本块开头，且所有 `phi` 必须排在所有非 `phi` 指令之前。
- `phi` 的每一项都对应一个前驱基本块。
- `phi` 的所有 incoming value 类型必须一致，并且与 `phi` 结果类型一致。
- `phi` 不是“普通算术指令”，它本质上是**控制流与数据流交汇处的选择器**。

### 1.2 `phi` 在循环里同样重要

循环头经常会出现这样的“二选一”：

- 第一次进入循环时，取循环外的初值。
- 后续回边进入循环时，取上一轮迭代算出来的新值。

例如：

```llvm
loop.header:
  %i = phi i32 [ 0, %entry ], [ %i.next, %loop.body ]
  br label %loop.body

loop.body:
  %i.next = add i32 %i, 1
  ; ...
```

这里 `%i` 的值来源有两个：

- 从 `%entry` 来时是 `0`
- 从 `%loop.body` 回来时是 `%i.next`

这就是 `phi` 节点在循环中的基本模式。

---

## 2. SSA 到底解决了什么问题

SSA 是 `Static Single Assignment`，中文通常叫“静态单赋值形式”。

它最核心的约束只有一条：

> 每个 SSA 名字只定义一次。

例如普通三地址代码：

```text
x = 1
x = x + 1
x = x * 2
```

转成 SSA 后会写成：

```text
x1 = 1
x2 = x1 + 1
x3 = x2 * 2
```

### 2.1 SSA 最大的价值：让数据流变得显式

在非 SSA 形式里，编译器经常要问：

> 这里用到的 `x`，到底来自哪一次赋值？

而在 SSA 里，这个问题直接退化成：

> 这里用到的是 `x2`，那它就只可能来自 `x2 = ...` 这一处定义。

也就是说，SSA 把原来需要全局推理的“变量历史”，变成了**局部显式的数据依赖**。

### 2.2 SSA 对优化为什么这么友好

SSA 不是“为了好看”而存在，它直接服务于这些优化：

- 常量传播
- 公共子表达式消除
- 死代码消除
- 全局值编号
- 稀疏数据流分析
- 更清晰的活跃区间分析

你可以把 SSA 理解成：

> 它把“这个值是谁算出来的、谁又在用它”这件事，从难推理的问题，变成了编译器内部的直接结构关系。

### 2.3 `phi` 是 SSA 的补丁，而不是附属品

SSA 的单赋值规则很强，但控制流汇合点会天然制造“一个逻辑变量有多个来源”的情况。

`phi` 节点的作用就是：

> 在不破坏 SSA 的前提下，把“多个控制流来源上的值”合并成一个新的 SSA 值。

所以更准确地说：

- SSA 负责“每个名字只定义一次”
- `phi` 负责“在控制流合流时生成新的统一名字”

---

## 3. Def-Use 和 Use-Def 到底是什么

先把术语说清楚：

- `Def`：某个值被定义出来的地方
- `Use`：某个值被拿去当操作数使用的地方
- `Def-Use`：从定义出发，看它被哪些地方使用
- `Use-Def`：从某次使用出发，看它使用的是谁定义出来的值

举个最小例子：

```llvm
%x = add i32 %a, %b
%y = mul i32 %x, 2
%z = sub i32 %x, 3
```

这里：

- `%x = add ...` 是 `%x` 的 `Def`
- `%y` 和 `%z` 两条指令里的 `%x` 是 `%x` 的 `Use`

所以：

- `%x` 的 `Def-Use` 关系是：`%x` 被 `%y` 和 `%z` 使用
- `%y` 里那个 `%x` 的 `Use-Def` 关系是：它来自 `%x = add ...`

在 SSA 里，这种关系特别干净：

- 一个 `Use` 只会指向一个唯一 `Def`
- 一个 `Def` 可以有 0 个、1 个或多个 `Use`

这正是 LLVM 很多优化能高效工作的基础。

---

## 4. 原对话里最需要纠正的一点：不是 `Value / Instruction / Use`，而是 `Value / User / Use`

原对话里最容易让人混淆的地方，是把 LLVM 里的核心结构讲得有点“口语化过头了”。

更准确的主干关系应该是：

```cpp
class Value;
class User : public Value;
class Instruction : public User;
class Use;
```

也就是：

- `Value`：能被别人当作值使用的东西
- `User`：会使用别的 `Value` 的东西
- `Instruction`：最常见的一类 `User`
- `Use`：连接“某个 User 的某个操作数位置”与“某个 Value”的边

### 4.1 `Instruction` 为什么既是生产者又是消费者

这点非常关键。

一条指令通常同时扮演两个角色：

1. 它读取别的值，作为输入
2. 它自己又产生一个新值，供后续使用

例如：

```llvm
%y = add i32 %x, 5
```

这里这条 `add` 指令：

- 作为 `User`，它使用了 `%x` 和常量 `5`
- 作为 `Value`，它定义了 `%y`

所以 `Instruction` 继承 `User`，而 `User` 又继承 `Value`，正是为了表达这种双重身份。

---

## 5. LLVM 里 `Value`、`User`、`Use` 的真实关系

下面给出一个**简化后的结构示意**。它不是源码逐字抄写，而是把关键字段抽出来，方便建立心智模型。

```cpp
class Value {
  Use *UseList;
};

class Use {
  Value *Val;
  Use *Next;
  Use **Prev;
  User *Parent;
};

class User : public Value {
  Use *getOperandList();
};

class Instruction : public User {
  // 省略大量指令相关信息
};
```

### 5.1 `Value`

`Value` 是“值”的基类。  
它最关键的字段之一是：

```cpp
Use *UseList;
```

它表示：

> 当前这个值，被哪些 `Use` 节点引用着。

注意，这里存的是 `Use` 链表头，不是直接存“用户列表”的数组。

### 5.2 `User`

`User` 是“会使用别人的值”的对象。  
它最重要的不是“有一个 `Value*` 数组”，而是：

> 它有一组 `Use` 对象，每个操作数槽位对应一个 `Use`

这是原对话里最值得纠正的点之一。

因为如果 `User` 只保存 `Value*`，那么改操作数时就没法自动维护 use-list。  
LLVM 之所以专门设计 `Use` 这一层，就是为了让“操作数槽位”和“被引用值的 use-list”自动保持同步。

### 5.3 `Use`

`Use` 是整个机制里最关键、也最容易被忽视的结构。

它不是“一个单纯的指针”，而是：

> 一条精确表示“某个 User 的某个操作数位置，当前绑定到哪个 Value”的边对象。

它同时提供三种信息：

- `Val`：我现在引用的是哪个 `Value`
- `Parent`：我是哪个 `User` 的操作数槽位
- `Next/Prev`：我在这个 `Value` 的 use-list 里如何与其他 use 节点串起来

所以它本质上把两件事捆在一起了：

1. “我是某个 User 的第几个输入”
2. “我同时出现在某个 Value 的使用链上”

---

## 6. `OperandList` 和 `UseList` 不是一回事

这是理解 LLVM 底层 IR 结构时最重要的区分之一。

### 6.1 `OperandList`

站在消费者 `User` 的角度看：

> 我有哪些输入操作数？

这对应的是 `OperandList`，也就是一组 `Use` 槽位。

例如：

```llvm
%y = add i32 %x, 5
```

这条 `add` 指令可以理解为有两个操作数槽位：

- 槽位 0：引用 `%x`
- 槽位 1：引用常量 `5`

这两个槽位在 LLVM 里不是两个裸 `Value*`，而是两个 `Use`。

### 6.2 `UseList`

站在生产者 `Value` 的角度看：

> 现在全世界有哪些地方正在用我？

这对应的是 `UseList`。

如果 `%x` 被两条指令使用：

```llvm
%y = add i32 %x, 5
%z = mul i32 %x, 2
```

那么 `%x` 的 `UseList` 里就会有两个 `Use` 节点：

- 一个属于 `%y` 这条指令的某个操作数槽位
- 一个属于 `%z` 这条指令的某个操作数槽位

### 6.3 一句话区分

- `OperandList`：从 `User` 往外看，我依赖谁
- `UseList`：从 `Value` 往外看，谁依赖我

这两者通过 `Use` 连接在一起。

---

## 7. 为什么 `UseList` 能支持高效删除和替换

原对话里反复强调“O(1) 删除”，这个方向是对的，但需要讲得更准确一点。

关键不是“LLVM 发明了神奇链表”，而是：

> 当你已经拿到某个 `Use*` 时，这个 `Use` 自己就携带了把自己从当前 `Value` 的 use-list 中摘掉所需的全部链接信息。

`Use` 的核心字段是：

```cpp
Value *Val;
Use *Next;
Use **Prev;
User *Parent;
```

其中最有意思的是：

```cpp
Use **Prev;
```

它不是“前一个节点指针”，而是：

> 指向“前驱位置里那个 next 槽位”的指针

这让摘链操作可以非常直接地写成：

```cpp
*Prev = Next;
if (Next)
  Next->Prev = Prev;
```

这意味着：

- 不需要从头遍历 use-list 去找前驱
- 不需要搬运数组元素
- 只要手里有这个 `Use*`，就能直接完成解绑

### 7.1 为什么这对优化器很重要

下面这些操作在优化器里都极其常见：

- 删除死指令
- 改写某条指令的某个操作数
- `RAUW`：`replaceAllUsesWith`
- 把某个值替换为常量、别名或更简洁的表达式

这些操作不是偶尔发生，而是大量发生。  
因此，`Use` 自带可摘链能力，能显著降低 IR 维护成本。

### 7.2 这里不要理解成“只有双向链表才可能实现”

更准确的说法是：

> LLVM 选择了一种以 `Use` 为节点、支持持有节点即 O(1) 解绑的侵入式链式结构。

这样设计非常适合编译器这种“频繁删边、换边、迁移边”的工作负载。

---

## 8. 侵入式数据结构：为什么说 `Use` 物理上长在消费者那边，但逻辑上挂在生产者那边

这是原对话里解释得最接近重点、但也最容易绕晕人的一块。

一句话概括：

> `Use` 节点通常物理上属于 `User` 的操作数存储，但逻辑上又被串进它所引用的 `Value` 的 use-list 中。

换句话说：

- 从“物理归属”看，`Use` 更像消费者的一部分
- 从“逻辑关系”看，`Use` 又是生产者 use-list 上的一个节点

这就是典型的**侵入式数据结构**思路：

> 链表节点不是额外单独分配的一层包装，而是直接嵌入业务对象的内部存储之中。

### 8.1 用一个例子来看

假设有：

```llvm
%x = phi i32 [ 1, %then ], [ 2, %else ]
%y = add i32 %x, 5
%z = mul i32 %x, 2
```

那么：

- `%y` 的第一个操作数槽位里，有一个 `Use`，它的 `Val = %x`
- `%z` 的第一个操作数槽位里，也有一个 `Use`，它的 `Val = %x`

而 `%x` 的 `UseList` 会把这两个 `Use` 串起来。

所以你可以把它想成：

- `%y` / `%z` 各自“身体里”长着引用 `%x` 的 `Use`
- `%x` 把所有引用自己的 `Use` 节点收集成一条使用链

这两个描述并不矛盾，它们只是站在不同视角看同一批对象。

---

## 9. `PHINode` 在 LLVM 里的特殊之处

`PHINode` 不只是语义特殊，它在底层存储上也有自己的特殊处理。

从 LLVM 头文件可以看到，`PHINode` 有一个：

```cpp
unsigned ReservedSpace;
```

并且它会用“hung-off uses”的方式为 incoming values 分配空间。

更关键的是，`PHINode` 的 incoming block 列表不是放在普通 `Use` 里，而是和 incoming value 平行存储。

可以把它抽象理解成这样：

```text
PHINode
  incoming_values: [Use, Use, Use, ...]
  incoming_blocks: [BasicBlock*, BasicBlock*, BasicBlock*, ...]
```

也就是说，一条 `phi` 的每个 incoming edge，本质上是一个配对：

```text
(incoming value, predecessor block)
```

其中：

- incoming value 这一侧走 `Use`
- predecessor block 这一侧走平行的 `BasicBlock*` 数组

这也是为什么 `PHINode` 会有这样的接口：

- `getIncomingValue(i)`
- `getIncomingBlock(i)`
- `addIncoming(V, BB)`

### 9.1 为什么 `PHINode` 不能只存值不存块

因为 `phi` 的语义不是“从几个值里随便挑一个”，而是：

> 根据控制流来自哪个前驱块，选择对应的那个值

因此 `phi` 的每个 incoming 项天生就是 `(Value, BasicBlock)` 的二元组。

---

## 10. 用一个完整例子把 `phi`、SSA、Def-Use、UseList 串起来

看下面这个 SSA 片段：

```llvm
then:
  br label %merge

else:
  br label %merge

merge:
  %x = phi i32 [ 1, %then ], [ 2, %else ]
  %y = add i32 %x, 5
  %z = mul i32 %x, 2
  ret i32 %y
```

现在从几个层次来看它：

### 10.1 语义层

- `%x` 不是普通赋值，而是控制流汇合处的新 SSA 值
- `%y` 和 `%z` 都使用 `%x`

### 10.2 Def-Use 层

- `%x` 的 `Def` 是那条 `phi`
- `%x` 的 `Use` 有两个：`%y` 和 `%z`

### 10.3 数据结构层

- `%y` 的某个操作数槽位里有一个 `Use`，指向 `%x`
- `%z` 的某个操作数槽位里也有一个 `Use`，指向 `%x`
- `%x.UseList` 把这两个 `Use` 串起来

### 10.4 优化层

如果后续优化发现 `%z` 从未被使用，并且这条 `mul` 没有副作用：

- `%z` 这条指令可删
- 删除时，对应的 `Use` 会从 `%x.UseList` 中摘掉
- `%x` 的 use-list 因此少一个节点

如果接下来 `%y` 也变成死代码，那么 `%x` 也可能进一步变成无人使用的死值。

这就是 SSA + Def-Use + UseList 在优化器里协同工作的方式。

---

## 11. 原对话里最值得修正的几个点

这里把原对话里最容易误导的地方集中列一下。

### 11.1 `phi` 不是“普通计算指令”

它虽然长得像一条赋值语句，但语义上更像“按前驱边选择 incoming value”。

### 11.2 核心三角不是 `Value / Instruction / Use`

更准确的是：

- `Value`
- `User`
- `Use`

而 `Instruction` 是 `User` 的最常见子类。

### 11.3 `User` 不是简单保存一个 `Value*` 数组

更准确的说法是：

> `User` 的操作数槽位底层是 `Use` 对象，这样修改操作数时就能自动维护 def-use 关系。

### 11.4 `UseList` 不是“消费者内部那个链表”

更准确地说：

- 生产者 `Value` 持有 use-list 头指针
- 组成 use-list 的节点是 `Use`
- 这些 `Use` 节点通常物理上属于各个消费者的操作数存储

### 11.5 DCE 不是只看 “UseCount == 0”

高层直觉可以这么想，但真实优化里还必须考虑：

- 指令是否有副作用
- 是否是 terminator
- 是否涉及内存写、异常、volatile、原子语义等
- 某些调试/元数据相关约束

所以“没人用就删”只是入门心智模型，不是完整规则。

### 11.6 `Use **Prev` 不是普通意义上的“前一个节点”

它更接近“前一个链接位置”的地址，因此能让当前 `Use` 在持有自身指针时直接完成摘链。

---

## 12. 如果你要继续读 LLVM 源码，最值得先看的文件

这次整理里，我主要对照了本机 LLVM 14 的这些头文件：

- `llvm/IR/Value.h`
- `llvm/IR/User.h`
- `llvm/IR/Use.h`
- `llvm/IR/Instruction.h`
- `llvm/IR/Instructions.h`

推荐阅读顺序：

1. 先看 `Value.h`
2. 再看 `Use.h`
3. 再看 `User.h`
4. 再看 `Instruction.h`
5. 最后看 `Instructions.h` 里的 `PHINode`

按这个顺序读，心智模型会比较稳：

- `Value`：谁被使用
- `Use`：一条使用边长什么样
- `User`：谁在使用别人
- `Instruction`：最常见的用户类型
- `PHINode`：特殊但非常重要的一类指令

---

## 最后总结

如果把整篇再压缩成几句话：

1. `phi` 是 SSA 在控制流汇合点的取值机制。
2. SSA 的价值在于把数据流关系显式化，让优化更容易做。
3. LLVM 的核心关系不是“变量被字符串名引用”，而是 `Value`、`User`、`Use` 三者通过对象和指针明确连接。
4. `User` 的操作数不是简单的 `Value*` 数组，而是一组 `Use`。
5. `Value` 维护 `UseList`，`Use` 同时知道“我引用谁”和“我属于谁”，因此 LLVM 能高效维护 Def-Use 关系。
6. `PHINode` 既是理解 SSA 的关键节点，也是理解 LLVM IR 底层存储模型的一个非常好的切入点。

如果你后面继续沿这条线往下看，最自然的下一步是：

- `RAUW` 是如何实现的
- `dropAllReferences()` 为什么能打破循环引用
- `PHINode` 在优化和 CFG 变换里如何被更新
- `BasicBlock` / `Instruction` 的插入、删除与 use-list 维护是如何联动的
