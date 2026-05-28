# test.cpp 运行流程与关键数据结构说明

  

本文档用于说明 `/home/zeke/data/project/temp/gvn/test.cpp` 这个示例程序的运行流程、核心算法路径，以及程序中最关键的数据结构。这个程序本质上是在一个单基本块里演示：

  

- GVN（Global Value Numbering，值编号）

- CSE（Common Subexpression Elimination，公共子表达式消除）

- Reassociation / Flattening（重结合与拍平）

  

## 1. 程序目标

  

程序先构造一个基本块 `block`，其中包含多条二元表达式指令，然后按顺序把这些指令交给 `Optimizer::process()` 处理。

  

优化器会对每条指令：

  

1. 读取操作数当前的值编号 `VN`

2. 将表达式规范化为可比较的签名 `Expression`

3. 查询 `gvnTable`

4. 如果命中，说明表达式之前已经计算过，当前指令是冗余的

5. 如果未命中，则为它分配新的值编号并登记到哈希表

  

这个示例重点展示了两件事：

  

- `a + b` 与 `b + a` 会被识别为同值

- `(a + b) + c` 与 `a + (b + c)` 会通过拍平和排序被识别为同值

  

## 2. 主流程总览

  

```mermaid

flowchart TD

A[main 开始] --> B[创建基础变量 a b c d]

B --> C[创建 Optimizer]

C --> D[assignInitialVN 给基础变量分配 VN1~VN4]

D --> E[构造测试指令 t1 ~ t9]

E --> F[输出优化前 IR]

F --> G[调用 Optimizer.process block]

G --> H[逐条处理指令]

H --> I[canonicalize 生成表达式签名]

I --> J{gvnTable 中是否已有该签名}

J -- 是 --> K[复用已有 VN<br/>标记 isRedundant=true<br/>replacedBy 指向代表值]

J -- 否 --> L[分配新 VN<br/>写入 gvnTable 和 vnToValue]

K --> M[继续下一条指令]

L --> M

M --> N{是否处理完所有指令}

N -- 否 --> H

N -- 是 --> O[输出优化后结果]

O --> P[main 结束]

```

  

## 3. 关键子流程

  

### 3.1 初始化子流程：基础变量先拿到值编号

  

程序先给 `a / b / c / d` 分配固定的基础值编号。这样后续所有表达式都能用整数编号来表示，而不是直接比较字符串名。

  

```mermaid

flowchart TD

A[assignInitialVN 处理一个 Value] --> B{valueNumber 是否为 -1}

B -- 是 --> C[分配 nextValueNumber]

C --> D[v.valueNumber = 新 VN]

D --> E[登记到 vnToValue 映射]

E --> F[nextValueNumber 自增]

B -- 否 --> G[保持原编号不变]

```

  

### 3.2 表达式规范化子流程：`canonicalize`

  

这一步决定“什么样的表达式会被认为相同”。

  

- `ADD`、`MUL`：满足交换律和结合律，会进入拍平和排序流程

- `SUB`、`DIV`：不满足交换律和结合律，严格保留原操作数顺序

  

```mermaid

flowchart TD

A[canonicalize inst] --> B[expr.op = inst.op]

B --> C{op 是否为 ADD 或 MUL}

C -- 是 --> D[调用 flattenOperands 递归拍平]

D --> E[对 operandVNs 排序]

E --> F[返回 Expression]

C -- 否 --> G[按原顺序收集两个操作数的 VN]

G --> F

```

  

### 3.3 拍平子流程：`flattenOperands`

  

这一步是识别 `(a + b) + c` 和 `a + (b + c)` 等价的关键。

  

```mermaid

flowchart TD

A[flattenOperands inst targetOp flatVNs] --> B[遍历 inst.operands]

B --> C{operand 是否为 Instruction}

C -- 否 --> D[直接把 operand.valueNumber 压入 flatVNs]

C -- 是 --> E{subInst.op 是否等于 targetOp}

E -- 是 --> F[递归展开 subInst 的操作数]

E -- 否 --> D

D --> G{还有下一个 operand}

F --> G

G -- 是 --> B

G -- 否 --> H[返回 flatVNs]

```

  

### 3.4 GVN/CSE 主处理子流程：`process`

  

```mermaid

flowchart TD

A[process basicBlock] --> B[for each inst in basicBlock]

B --> C[canonicalize 生成 sig]

C --> D{gvnTable 是否命中当前 sig}

D -- 命中 --> E[读取已有 VN]

E --> F[inst.valueNumber = existingVN]

F --> G[inst.isRedundant = true]

G --> H[replacedBy 指向代表值]

H --> I[处理下一条]

D -- 未命中 --> J[newVN = nextValueNumber++]

J --> K[inst.valueNumber = newVN]

K --> L[把 sig 写入 gvnTable]

L --> M[把新 VN 写入 vnToValue]

M --> I

I --> N{还有下一条指令}

N -- 是 --> B

N -- 否 --> O[结束]

```

  

## 4. 关键数据结构解析

  

### 4.1 结构关系图

  

```mermaid

classDiagram

class Value {

+name : string

+valueNumber : int

+print()

}

  

class Variable

class Instruction {

+op : Opcode

+operands : Value list

+isRedundant : bool

+replacedBy : Value

+print()

}

  

class Expression {

+op : Opcode

+operandVNs : int list

+equals()

}

  

class ExpressionHasher {

+hash(Expression)

}

  

class Optimizer {

-nextValueNumber : int

-gvnTable : expression to vn

-vnToValue : vn to value

+assignInitialVN(Value)

+flattenOperands()

+canonicalize()

+process()

}

  

Value <|-- Variable

Value <|-- Instruction

Instruction --> Value : operands

Optimizer --> Expression : build / lookup

Optimizer --> Value : vnToValue

Optimizer --> Instruction : process

ExpressionHasher --> Expression

```

  

### 4.2 `Opcode`

  

`Opcode` 用于表示指令类型：

  

- `VAR`、`CONST`：叶子值

- `ADD`、`SUB`、`MUL`、`DIV`：四种二元运算

  

这个示例里实际参与运算的是 `ADD`、`SUB`、`MUL`。

  

### 4.3 `Value`

  

`Value` 是所有“可被引用对象”的基类。两个最重要字段是：

  

- `name`：名字，例如 `a`、`t1`

- `valueNumber`：值编号，GVN 的核心身份标识

  

只要两个值最终得到同一个 `valueNumber`，程序就认为它们代表同一个计算结果。

  

### 4.4 `Variable`

  

`Variable` 继承自 `Value`，表示输入变量或基础叶子节点。它本身不再拆分，只负责：

  

- 持有变量名

- 在初始化阶段拿到固定的 VN

  

### 4.5 `Instruction`

  

`Instruction` 也是 `Value`，但它表示“由其他值计算出来的新值”。它包含：

  

- `op`：当前指令操作符

- `operands`：两个输入操作数，类型统一为 `Value*`

- `isRedundant`：该指令是否被判定为冗余

- `replacedBy`：如果冗余，被哪个更早的值替代

  

这里最关键的设计是：`operands` 存的是 `Value*`，因此一条指令既可以引用变量，也可以引用另一条指令。

  

### 4.6 `Expression`

  

`Expression` 不是 IR 节点，而是“哈希查表时使用的规范化签名”。它只保留两类信息：

  

- `op`

- `operandVNs`

  

注意这里保存的不是操作数名字，而是操作数的值编号。这样比较的是“值等价性”，不是“文本长相”。

  

例子：

  

- `a + b` 的签名可以规范化为 `ADD [1, 2]`

- `b + a` 排序后也会变成 `ADD [1, 2]`

- 所以二者会命中同一项

  

### 4.7 `Optimizer`

  

`Optimizer` 是整个优化流程的控制中心，核心状态有三个：

  

- `nextValueNumber`

作用是给新值发号

- `gvnTable`

键是 `Expression`，值是该表达式对应的 `VN`

- `vnToValue`

从 `VN` 反查其代表值，主要用于在 CSE 命中时记录 `replacedBy`

  

可以把这两个表理解成：

  

- `gvnTable` 负责回答“这个表达式以前算过吗？”

- `vnToValue` 负责回答“如果算过，是谁最早代表了它？”

  

## 5. 运行时的数据流

  

### 5.1 基础变量编号

  

初始化后：

  

- `a = VN1`

- `b = VN2`

- `c = VN3`

- `d = VN4`

  

### 5.2 测试指令列表

  

程序构造了 9 条指令：

  

| 指令 | 表达式 | 目的 |

| --- | --- | --- |

| `t1` | `a + b` | 基准加法 |

| `t2` | `b + a` | 测试交换律 |

| `t3` | `a - b` | 基准减法 |

| `t4` | `b - a` | 验证减法不交换 |

| `t5` | `(a + b) + c` | 结合律样例 1 |

| `t6` | `b + c` | 为 `t7` 提供子表达式 |

| `t7` | `a + (b + c)` | 结合律样例 2 |

| `t8` | `c * d` | 基准乘法 |

| `t9` | `d * c` | 测试乘法交换律 |

  

### 5.3 指令处理结果

  

按程序实际运行结果，处理过程如下：

  

| 指令 | 规范化签名 | 结果 |

| --- | --- | --- |

| `t1` | `+[VN1, VN2]` | 新值，分配 `VN5` |

| `t2` | `+[VN1, VN2]` | 命中 `t1`，标记冗余，复用 `VN5` |

| `t3` | `-[VN1, VN2]` | 新值，分配 `VN6` |

| `t4` | `-[VN2, VN1]` | 新值，分配 `VN7` |

| `t5` | `+[VN1, VN2, VN3]` | 新值，分配 `VN8` |

| `t6` | `+[VN2, VN3]` | 新值，分配 `VN9` |

| `t7` | `+[VN1, VN2, VN3]` | 命中 `t5`，标记冗余，复用 `VN8` |

| `t8` | `*[VN3, VN4]` | 新值，分配 `VN10` |

| `t9` | `*[VN3, VN4]` | 命中 `t8`，标记冗余，复用 `VN10` |

  

## 6. 为什么 `t5` 和 `t7` 会相等

  

这是本程序最重要的一个点。

  

### `t5`

  

`t5 = (a + b) + c`

  

- 外层是 `ADD`

- 左操作数 `t1` 也是 `ADD`

- `flattenOperands()` 会递归展开成 `a, b, c`

- 再按 VN 排序，得到 `[1, 2, 3]`

  

### `t7`

  

`t7 = a + (b + c)`

  

- 外层也是 `ADD`

- 右操作数 `t6` 也是 `ADD`

- 同样会被递归展开成 `a, b, c`

- 排序后也是 `[1, 2, 3]`

  

因此：

  

- `t5` 的签名是 `ADD [1, 2, 3]`

- `t7` 的签名也是 `ADD [1, 2, 3]`

  

所以 `t7` 会被判定为冗余，并被 `t5` 替换。

  

## 7. 为什么 `t3` 和 `t4` 不会相等

  

虽然 `t3` 和 `t4` 看起来只交换了左右操作数，但运算符是 `SUB`。

  

- `t3 = a - b` 的签名是 `-[VN1, VN2]`

- `t4 = b - a` 的签名是 `-[VN2, VN1]`

  

由于减法不满足交换律，程序不会排序它们的操作数，因此这两个签名不同，必须保留为两个独立计算。

  

## 8. 结果输出流程

  

程序最后不是直接修改原指令，而是根据 `isRedundant` 决定输出什么：

  

- 如果 `isRedundant == false`，正常打印原指令

- 如果 `isRedundant == true`，输出“删除了该指令，全部替换为某代表值”

  

```mermaid

flowchart TD

A[遍历 block 输出最终结果] --> B{inst.isRedundant 是否为 true}

B -- 是 --> C[输出删除说明<br/>引用 replacedBy 的名字]

B -- 否 --> D[调用 inst.print 输出指令]

C --> E[继续下一条]

D --> E

```

  

最终保留下来的有效计算是：

  

- `t1 = a + b`

- `t3 = a - b`

- `t4 = b - a`

- `t5 = (a + b) + c`

- `t6 = b + c`

- `t8 = c * d`

  

被消除的冗余计算是：

  

- `t2`，替换为 `t1`

- `t7`，替换为 `t5`

- `t9`，替换为 `t8`

  

## 9. 这个示例成立的前提

  

这个程序是一个教学示例，它默认满足以下前提：

  

1. 所有被引用的子表达式都会先于使用者被处理

例如 `t5` 依赖 `t1`，`t7` 依赖 `t6`，而它们都排在前面

2. 这里只处理单基本块

没有跨基本块的数据流合并，也没有 Phi 节点

3. 没有副作用和内存别名问题

只讨论纯算术表达式

  

## 10. 一个值得注意的小现象

  

`Instruction::print()` 会递归调用操作数自己的 `print()`。因此当操作数本身还是一条 `Instruction` 时，输出会出现：

  

- `t5 = t1 = a + b + c`

- `t7 = a + t6 = b + c`

  

这不是优化逻辑出错，而是打印格式比较“直出递归结构”，没有对嵌套表达式做额外括号和格式化处理。

  

## 11. 总结

  

这份程序可以概括为一句话：

  

> 先把表达式转换成“可比对的规范签名”，再通过哈希表判断是否已经计算过，从而实现值编号和公共子表达式消除。

  

它最关键的设计点有三个：

  

- 用 `Value` 统一变量和指令

- 用 `Expression(op + operandVNs)` 统一表达式签名

- 用 `flatten + sort` 处理加法、乘法的结合律与交换律

  

如果后续你要继续扩展这个示例，最自然的方向通常是：

  

- 支持常量折叠

- 支持更多运算符

- 支持基本块之间的 GVN

- 为打印逻辑补上括号和更清晰的 IR 格式化