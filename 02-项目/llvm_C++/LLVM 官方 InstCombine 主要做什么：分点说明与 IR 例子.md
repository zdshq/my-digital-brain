# LLVM 官方 `InstCombine` 主要做什么：分点说明与 IR 例子

> 这篇文档只讲 **LLVM 官方的 `InstCombine`**，不讲你项目里自写的 `runCustomInstCombineOnFunction`。  
> 如果你想看“官方思路”和“项目自写版本”的对照，可以继续读同目录下的 [[InstCombine 到底做了什么：从传统 worklist 规范化到项目自写 runCustomInstCombineOnFunction]]。

这次写这篇，是为了把一个很容易说混的话题说准：

很多人会把 `InstCombine` 简单记成“常量折叠 pass”或者“把指令变快的 pass”，但这两种说法都不够准确。

如果只先记一句话，我建议记成：

**`InstCombine` 是 LLVM 中最核心的、目标无关的局部 IR 规范化与合并 pass 之一。它主要把指令改写成更少、更简单、更统一的形式，让后续优化更容易继续工作；它通常不修改 CFG。**

---

## 0. 先给最准确的结论

结合 LLVM 官方文档、当前的 `InstCombine` contributor guide 和当前源码，可以把 `InstCombine` 的定位压成 4 句话：

1. 它是一个 **target-independent canonicalization pass**。
2. 它主要做的是 **局部指令合并、代数化简、类型转换折叠、布尔/比较整理、规范化重写**。
3. 它的目标不只是“让当前这条指令更快”，更重要的是 **把同一种语义尽量压成统一 IR 形态**。
4. 它是 **worklist 驱动并迭代到固定点** 的，因此一处局部化简经常会继续暴露出下一处化简机会。

换句话说：

- 它不是主要做全局优化
- 也不是主要改 CFG
- 更不是按某个具体 CPU 的成本模型来挑写法

它最核心的职责就是：

**把 LLVM IR 整理成“后续 pass 最喜欢看到的样子”。**

---

## 1. `InstCombine` 主要做什么

下面我按“功能点 + 例子”的方式来讲。

### 1.1 合并冗余指令，尽量变成更少的指令

这是 `InstCombine` 最直观的一类工作。

如果两条或多条局部指令表达的是同一种线性组合，`InstCombine` 会尽量把它们合成更少、更直接的形式。

例如：

```llvm
%y = add i32 %x, 1
%z = add i32 %y, 1
```

可以合成：

```llvm
%z = add i32 %x, 2
```

这个例子非常经典，因为它直接体现了 `InstCombine` 的名字含义：

- 不是重新发明算法
- 不是跨很多基本块做全局分析
- 而是看局部几条指令能不能 **combine**

这一类变换的价值在于：

- 指令数更少
- IR 更直接
- 后续别的 pass 更容易继续识别模式

---

### 1.2 做局部代数化简和强度削弱

`InstCombine` 会大量利用代数恒等式，把“语义一样但写法更笨重”的表达式改写掉。

例如：

```llvm
%r = mul i32 %x, 8
```

可以改成：

```llvm
%r = shl i32 %x, 3
```

再比如：

```llvm
%r = add i32 %x, 0
```

可以直接变成：

```llvm
%r = %x
```

这类变换常见于：

- `add x, 0`
- `sub x, 0`
- `mul x, 1`
- `mul x, 2^k`
- 某些按位与/或/异或恒等式

这里要注意一个准确说法：

`InstCombine` 做这些，不只是因为“位移通常比乘法便宜”，更因为 LLVM 希望把这类语义压成更统一的 canonical form。也就是说，它既是在优化，也是在规范化。

---

### 1.3 把不同写法统一成更规范的 canonical form

这是 `InstCombine` 最容易被低估、但实际上非常重要的一点。

它不只是“把代码变快”，还会主动把很多等价写法压成统一风格，减少后续 pass 需要处理的分支情况。

例如，二元运算如果带常量，LLVM 官方文档明确提到会尽量把常量移到右边：

```llvm
%r = add i32 1, %x
```

规范化后更倾向于：

```llvm
%r = add i32 %x, 1
```

再例如，非严格比较会被改写成更统一的严格比较：

```llvm
%c = icmp ule i8 %x, 7
```

会被规范化成：

```llvm
%c = icmp ult i8 %x, 8
```

这个例子非常关键，因为它说明：

**有些 `InstCombine` 变换并不是“优化”意义上的加速，而是“规范化”意义上的统一。**

统一之后的好处是：

- 后续 pass 只需要认更少的 IR 形态
- 匹配规则更少
- 优化链更稳定

---

### 1.4 整理比较、布尔表达式和 `select`

`InstCombine` 还会处理很多“值流层面的小控制逻辑”，尤其是：

- `icmp`
- 布尔值运算
- `select`

例如：

```llvm
%r = select i1 true, i32 %a, i32 %b
```

可以直接化简成：

```llvm
%r = %a
```

再例如：

```llvm
%r = select i1 %cond, i1 true, i1 false
```

可以直接变成：

```llvm
%r = %cond
```

这类变换的本质是：

- 把“控制逻辑长相”压缩成“更直接的值逻辑”
- 去掉明显多余的条件包装

很多时候，`InstCombine` 会把“比较 + 布尔 + `select`”之间来回改写，直到变成更紧凑、更统一的表达。

---

### 1.5 折叠多余的 `cast` 链和类型往返转换

LLVM IR 里很容易出现很多中间转换，比如：

- `zext`
- `sext`
- `trunc`
- `bitcast`

这些转换如果形成“绕一圈又回来”的链，就非常适合交给 `InstCombine` 清理。

例如：

```llvm
%1 = zext i8 %x to i32
%2 = trunc i32 %1 to i8
```

可以直接化简成：

```llvm
%2 = %x
```

因为这段 IR 的净效果其实什么都没改变，只是中间绕了一次类型转换。

这类折叠很重要，因为前端、内联、SROA、其他规范化 pass 都可能制造出大量中间 cast，`InstCombine` 正是负责把这些“值流噪音”收干净的重要角色之一。

---

### 1.6 简化一部分已知语义的库函数/内建调用

`InstCombine` 不只处理普通算术指令，它还会利用 LLVM 已知的库函数语义，去简化某些调用。

LLVM 官方 `Passes` 文档给过一个很典型的例子：

```llvm
define i32 @main() {
entry:
  call void @exit(i32 3)
  unreachable
}
```

在已知语义条件满足时，可以简化为：

```llvm
define i32 @main() {
entry:
  ret i32 3
}
```

这一类变换不是“随便猜测函数行为”，而是依赖：

- LLVM 已知的库函数语义
- `TargetLibraryInfo`
- 相关属性推导结果

所以更准确的说法是：

**`InstCombine` 能简化一部分“它已经知道语义”的调用，而不是任意函数调用。**

---

### 1.7 顺手清理一些已经暴露出来的 trivial dead instructions

严格来说，`InstCombine` 的主定位不是专门的 DCE pass，但在工作过程中，它会顺手删除一些已经 trivially dead 的指令。

例如：

```llvm
%1 = add i32 %x, 0
%2 = mul i32 %1, 8
ret i32 %2
```

第一步先把：

```llvm
%1 = add i32 %x, 0
```

化简成 `%x` 之后，旧的 `%1` 对应指令就可能变成无用；接着：

```llvm
%2 = mul i32 %x, 8
```

又能继续化简成：

```llvm
%2 = shl i32 %x, 3
```

这说明 `InstCombine` 经常不是只做“一次替换”，而是：

1. 改写一条指令
2. 暴露出新的机会
3. 顺手删掉已经无用的旧指令
4. 继续迭代

所以它常常会表现出一种“边化简、边清扫现场”的效果。

---

## 2. 它是怎么工作的

从当前 LLVM 源码看，`InstCombine` 仍然保留着非常鲜明的经典风格：

- 先 `prepareWorklist()`
- 再 `run()`
- 如果这一轮有变化，就继续下一轮
- 直到没有变化，达到固定点

所以它不是那种“扫函数一遍就结束”的 pass，而更像：

**局部重写器 + worklist 调度器 + 固定点迭代器**

这点可以用一个简单例子看得更清楚：

```llvm
%1 = add i32 %x, 0
%2 = mul i32 %1, 8
```

第一轮先看到：

```llvm
%1 = add i32 %x, 0
```

于是化简为 `%x`。

这会让第二条立刻暴露成：

```llvm
%2 = mul i32 %x, 8
```

然后又能继续变成：

```llvm
%2 = shl i32 %x, 3
```

这就是为什么官方文档一直强调它是 **worklist driven algorithm**。

---

## 3. 它不主要做什么

把边界搞清楚，反而更容易真正理解 `InstCombine`。

### 3.1 它通常不修改 CFG

LLVM 官方 `Passes` 文档直接把这一点说得很明确：

**`InstCombine` does not modify the CFG.**

当前源码也能交叉验证这一点：

- New PassManager 里它返回时 `preserveSet<CFGAnalyses>()`
- 旧 PassManager 里它 `setPreservesCFG()`

所以更准确地说：

- 它会整理指令
- 也可能整理分支条件里用到的值
- 但它通常不负责把整个控制流图结构大改一遍

如果你看到的是：

- 常量条件分支折叠
- 空块删除
- block merge
- diamond 结构压平

那更像是 `SimplifyCFG` 的主战场。

---

### 3.2 它不是主要做全局公共子表达式消除

例如下面这种“跨块冗余表达式”：

```text
entry:
  %a = add %x, %y
  br ...

bb2:
  %b = add %x, %y
```

这类问题更像：

- `GVN`
- `CSE`
- 其它全局值编号 / 冗余消除 pass

`InstCombine` 更关心的是：

- 一条指令本身能不能化简
- 两三条相邻局部指令能不能合并
- 同一种语义能不能换成更统一的写法

也就是：

**它偏局部重写，不偏全局等价发现。**

---

### 3.3 它不是按目标成本模型来选写法

LLVM 当前的 contributor guide 对这一点强调得非常清楚：

`InstCombine` 是 **target-independent** 的。

这意味着：

- 它不会因为某个目标机器更喜欢 signed 指令，就把 canonical form 改成 target-specific 版本
- 它不会因为某个平台上某种写法更省，就随意改掉全局统一的 canonical form

如果某个变换需要：

- 更复杂的成本判断
- 更昂贵的匹配
- 明显依赖目标特性

那通常更适合去：

- `AggressiveInstCombine`
- `VectorCombine`
- 后端的反向变换

所以，`InstCombine` 的第一原则不是“每台机器都当前最便宜”，而是：

**中端先统一表达，再让后续阶段按目标需要去调整。**

---

## 4. 为什么它这么重要

`InstCombine` 在 LLVM 里重要，不是因为它单独解决了所有优化问题，而是因为它几乎像一个“IR 整理中枢”。

它的重要性来自 3 点：

1. 它非常常用，可以反复跑很多次。
2. 它能把很多“不够规范的 IR”快速整理干净。
3. 它让后续 pass 看到的输入更统一，因此后面的优化规则更容易写，也更容易命中。

所以你可以把它理解成：

**LLVM 中端里最核心的“局部整理工”之一。**

不是最重的全局优化器，但往往是整条流水线里最常出现、最能持续制造后续机会的 pass 之一。

---

## 5. 一句话总结

如果你只想背一个最准确、面试里也不容易说错的答案，可以直接背这句：

**LLVM 的 `InstCombine` 主要负责对 LLVM IR 做目标无关的局部指令合并、代数化简和规范化重写，把代码变成更少、更简单、更统一的 canonical form；它通常不改 CFG，并通过 worklist 反复迭代到固定点。**

---

## 6. 资料来源与交叉核对

这篇文档的结论不是只靠记忆写的，而是交叉核对了下面几类官方材料：

1. LLVM 官方 `Passes` 文档  
   这里明确写到 `-instcombine` 会把指令合并成更少、更简单的形式，说明它不修改 CFG，说明它是 worklist 驱动，并给出了经典 `add` 合并例子以及库函数简化例子。  
   链接：<https://releases.llvm.org/9.0.1/docs/Passes.html#instcombine-combine-redundant-instructions>

2. LLVM 当前 `InstCombine contributor guide`  
   这里明确写到 `InstCombine` 是 **target-independent canonicalization pass**，并解释了为什么 `x * 2 -> x << 1` 既是优化也是规范化，还举了 `icmp ule i8 %x, 7 -> icmp ult i8 %x, 8` 这种“主要是规范化而不是加速”的例子。  
   链接：<https://llvm.org/docs/InstCombineContributorGuide.html>

3. LLVM 当前 doxygen 源码  
   这里可以看到当前实现仍然有 `prepareWorklist()`、`run()` 和“多轮直到没有变化”的固定点结构；同时 `InstCombinePass::run()` 返回时保留 `CFGAnalyses`，旧 PM 版本也显式 `setPreservesCFG()`。  
   链接：<https://llvm.org/doxygen/InstructionCombining_8cpp_source.html>

如果把这些资料压成一句最终结论，那就是：

**`InstCombine` 的核心身份不是“一个零散的小优化集合”，而是 LLVM 中端里负责局部规范化与指令合并的关键基础 pass。**
