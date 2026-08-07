# InferExprType、ValidateTypeCompatibility 与 isTypeCompatible：轻量语义检查详解

> 这份文档专门解释当前 `llvm_C++` 项目里“类型检查和基础错误诊断”这条链路是怎么工作的。  
> 重点不是讲抽象概念，而是把 `InferExprType`、`ValidateTypeCompatibility`、`SymbolTable::isTypeCompatible` 三个函数在项目里的分工、调用关系、判断规则和典型场景串起来。

## 目录

1. [先给结论](#先给结论)
2. [这套机制解决什么问题](#这套机制解决什么问题)
3. [这些检查到底是不是发生在语法分析阶段](#这些检查到底是不是发生在语法分析阶段)
4. [整体调用链](#整体调用链)
5. [类型在这个项目里是怎么表示的](#类型在这个项目里是怎么表示的)
6. [`InferExprType` 是怎么推导表达式类型的](#inferexprtype-是怎么推导表达式类型的)
7. [`ValidateTypeCompatibility` 是怎么包装错误诊断的](#validatetypecompatibility-是怎么包装错误诊断的)
8. [`isTypeCompatible` 到底判断了哪些兼容规则](#istypecompatible-到底判断了哪些兼容规则)
9. [几个典型语义检查场景](#几个典型语义检查场景)
10. [几个真实例子顺着跑一遍](#几个真实例子顺着跑一遍)
11. [为什么说它是轻量语义检查](#为什么说它是轻量语义检查)
12. [一句话总结](#一句话总结)

---

## 先给结论

如果只记一句话，可以记住：

**这个项目的前端类型检查，本质上是“字符串化类型系统 + 递归表达式推导 + 统一兼容性判断 + 带上下文的错误输出”。**

它不是 Clang 那种完整类型系统，但已经足够覆盖：

- 变量初始化是否合法
- 函数/方法调用的参数个数和参数类型是否合法
- 成员访问是否合法
- 赋值是否合法
- `return` 是否和函数返回类型兼容
- 数组下标和数组初始化是否合法
- 基础继承指针兼容是否成立

整个调用关系可以压缩成这一句：

```text
AST 表达式
  -> InferExprType(expr) 得到实际类型
  -> ValidateTypeCompatibility(expected, actual, context)
  -> SymbolTable::isTypeCompatible(expected, actual)
  -> 通过 / 输出带上下文的错误信息
```

---

## 这套机制解决什么问题

Parser 在做的事情不只是“把 token 变成 AST”，还会顺手做一层基础语义检查。

也就是说，当前项目的前端要回答这些问题：

- 这个名字是不是已经声明了
- 这个字段或方法在当前类型上存不存在
- 这个参数能不能传给这个函数
- 这个表达式的结果类型是什么
- `lhs = rhs` 两边类型是否兼容
- `return expr` 能不能返回给当前函数

如果这些问题全都留到后端再处理，错误会太晚暴露，也很难给出接近源语言语义的提示。所以项目选择在 Parser 阶段就做一轮“够用的”语义校验。

---

## 这些检查到底是不是发生在语法分析阶段

严格说，这个问题要分成“编译原理上的分类”和“当前项目里的实现位置”两层来看。

### 先给结论

- 从**编译原理分类**上说：
  - 缺少 `)`、`;`、`}`、语句结构不完整，这些属于语法分析错误
  - 名字解析、作用域、类型兼容、参数匹配、成员查找，这些属于语义分析
- 从**当前项目的实现方式**上说：
  - 这两类检查大部分都发生在 `Parser::ParseProgram()` 及其递归子过程里
  - 也就是“边做递归下降解析，边做基础语义检查”
  - 另外还有一小部分语义约束放在 `CodeGen` 阶段兜底

所以更准确的说法不是：

> “这些检查都发生在语法分析的时候”

而是：

> “这些检查大多发生在前端解析阶段，但其中很多本质上属于语义分析，只是被实现成了和语法分析交织执行。”

### 分层理解图

```mermaid
flowchart TD
    A["前端 Parser 阶段"] --> B["纯语法检查<br/>括号、分号、关键字结构、声明形态"]
    A --> C["基础语义检查<br/>作用域、名字解析、类型兼容、参数检查、成员查找"]
    C --> D["生成 AST 时同步完成"]
    D --> E["若仍有遗漏或更适合在 IR 阶段判断"]
    E --> F["CodeGen 阶段继续兜底语义检查"]
```

### 1. 纯语法检查

这些检查本质上是：

- token 序列是否满足语法规则
- 某个结构是否完整
- 某个位置是否出现了合法的 token

例如：

- `if` 后面有没有 `(`
- `return expr` 后面有没有 `;`
- 数组声明里 `[` `]` 是否配对
- 类、结构体、代码块是否有对应的 `}`

这类错误通常都直接在各个 `Parse*` 函数里报出。

### 2. 基础语义检查，但实现上放在 Parser 阶段

这一类更值得单独区分，因为它们“不是纯语法”，但又不是在单独的 `Sema` 模块里完成，而是和递归下降解析揉在一起了。

典型包括：

- 变量、函数、类型是否重定义
- 变量或函数是否已声明
- 字段或方法是否存在
- 参数个数是否匹配
- 参数类型是否兼容
- 赋值左右侧类型是否兼容
- `return` 表达式类型是否与函数返回类型兼容
- 数组初始化器元素类型是否兼容

这一层其实就是“语义分析”，只是当前项目没有把它拆成一个独立阶段，而是在 Parser 里同步完成。

### 3. 为什么项目这么做

因为当前项目是教学型编译器，目标是：

- 代码路径清晰
- 容易顺着 AST 和符号表理解
- 在出错时尽量早报错

如果硬要把所有语义检查拆成“先纯 Parser，后独立 Sema”，架构会更标准，但实现成本和理解成本都更高。

所以这里采用的是一种工程上常见的小项目写法：

```text
递归下降解析
  + 符号表维护
  + 轻量表达式类型推导
  + 基础兼容性判断
```

### 4. 还有哪些检查不在 Parser，而在 CodeGen

虽然大多数基础语义检查都放在 Parser 阶段，但仍有一小部分更适合放在 CodeGen 阶段兜底，比如：

- 抽象类不能实例化
- 某些初始化值最终无法转换成 LLVM 侧目标类型
- `break` / `continue` 不能出现在循环外
- 某些 `return` 在 LLVM 生成时仍然发现类型不匹配

所以这条链路不是“Parser 一次做完所有语义”，而是：

```text
Parser 做大部分基础语义检查
CodeGen 再做一层 IR 生成相关的语义兜底
```

### 一句话概括这一节

**这些检查大多发生在前端解析阶段，但其中很多本质上属于语义分析，只是当前项目把语义分析和语法分析交织实现了。**

---

## 整体调用链

先看总流程图：

```mermaid
flowchart TD
    A["Parser 在具体上下文里遇到一个检查点<br/>例如变量初始化 / 参数传递 / return / 赋值"] --> B["InferExprType(expr)<br/>推导表达式实际类型"]
    B --> C{"实际类型是否推导成功"}
    C -- 否 --> D["ValidateTypeCompatibility 报错<br/>unable to determine type for context"]
    C -- 是 --> E["ValidateTypeCompatibility(expected, actual, context)"]
    E --> F["SymbolTable::isTypeCompatible(expected, actual)"]
    F --> G{"是否兼容"}
    G -- 是 --> H["语义检查通过"]
    G -- 否 --> I["报错<br/>type mismatch in context<br/>(expected T1, got T2)"]
```

这里有一个很重要的分层：

- `InferExprType`
  - 负责“这个表达式算出来是什么类型”
- `ValidateTypeCompatibility`
  - 负责“在当前业务上下文里校验，并生成统一格式错误信息”
- `isTypeCompatible`
  - 负责“真正定义哪些类型算兼容”

三者的职责是分开的。

---

## 类型在这个项目里是怎么表示的

这个项目没有建立一套特别重的 `Type` 类层次，而是直接用字符串表示类型。

常见形式包括：

- `int`
- `float`
- `double`
- `char`
- `char*`
- `const char*`
- `Base*`
- `int[4]`
- `int[3][5]`

也就是说，Parser 阶段的类型系统本质上是“字符串化类型系统”。

这带来两个直接后果：

1. 表达式类型推导会返回 `string`
2. 兼容性判断本质上是字符串规则匹配和拆解

项目里用于处理这些字符串类型的几个基础工具主要在 `Parser/SymbolTable.hpp`：

- `splitArrayTypeName`
- `hasConstQualifier`
- `stripConstQualifier`

例如：

- `const int` 会先拆出 `const` 和核心类型 `int`
- `int[3][5]` 会拆出外层大小 `3`，元素类型 `int[5]`
- `Base*` 会被识别成指针类型，其基类型是 `Base`

---

## `InferExprType` 是怎么推导表达式类型的

`InferExprType` 的核心思路是：

**根据 AST 节点的真实种类，递归地把表达式映射成一个类型字符串。**

它定义在项目的 `Parser/Parser.cpp` 中，对 `ExprAST*` 做一系列 `dynamic_cast`。

### 总体决策图

```mermaid
flowchart TD
    A["InferExprType(expr)"] --> B{"expr 是哪类 AST 节点"}
    B -- NumberExprAST --> C["整数值 -> int<br/>非整数值 -> double"]
    B -- StringExprAST --> D["char*"]
    B -- VariableExprAST --> E["查符号表，返回变量登记类型"]
    B -- MemberAccessExprAST --> F["返回节点里保存的 memberType"]
    B -- ArraySubscriptExprAST --> G["返回节点里保存的 elementType"]
    B -- MemberCallExprAST --> H["返回节点里保存的 returnType"]
    B -- UnaryExprAST --> I["递归推导 operand 类型，再按运算符修正"]
    B -- BinaryExprAST --> J["递归推导左右类型，再按运算符规则合并"]
    B -- CallExprAST --> K["查函数符号，返回函数返回类型"]
    B -- AssignmentExprAST --> L["返回左值变量类型"]
    B -- IfExprAST --> M["then/else 相同则直接返回，否则求公共数值类型"]
    B -- 其他 / 失败 --> N["返回空串"]
```

### 1. 字面量

- 数字字面量
  - 如果数值恰好是整数，返回 `int`
  - 否则返回 `double`
- 字符串字面量
  - 直接返回 `char*`

例如：

- `1` -> `int`
- `3.14` -> `double`
- `"hello"` -> `char*`

### 2. 变量和名字

如果是 `VariableExprAST`，就去符号表查这个变量名：

- 查到，返回变量声明时登记的类型
- 查不到，返回空串

所以：

```c
int x;
```

后续 `InferExprType(x)` 的结果就是 `int`。

### 3. 成员访问、下标访问、成员调用

这三类节点有一个很关键的特点：

**它们的类型并不是 `InferExprType` 临时算出来的，而是在构 AST 的时候就已经查好并写进节点了。**

也就是说：

- `obj.field`
  - 在构造 `MemberAccessExprAST` 之前，先查字段类型
  - AST 节点里直接保存 `memberType`
- `arr[i]`
  - 在构造 `ArraySubscriptExprAST` 时就计算元素类型
  - 节点里保存 `elementType`
- `obj.method(...)`
  - 在构造 `MemberCallExprAST` 时已经查到方法返回类型
  - 节点里保存 `returnType`

所以后面 `InferExprType` 只需要直接读取节点字段。

### 4. 一元运算

一元运算的规则比较直白：

- `!x` -> `int`
- `&x` -> 给操作数类型后面拼 `*`
- `*p` -> 如果操作数类型是指针，就去掉最后一个 `*`
- 其他前缀运算默认沿用操作数类型

例如：

- `x` 是 `int`
  - `&x` -> `int*`
- `p` 是 `char*`
  - `*p` -> `char`

### 5. 二元运算

二元运算分三类：

- 比较运算
  - `== != < > <= >=`
  - 统一返回 `int`
- 逻辑运算
  - `&& ||`
  - 统一返回 `int`
- 算术运算
  - `+ - * / %`
  - 调 `GetCommonNumericType(lhsType, rhsType)`

`GetCommonNumericType` 采用一个简单的数值优先级：

```text
double > float > int > char
```

所以：

- `int + int` -> `int`
- `int + double` -> `double`
- `char + int` -> `int`

### 6. 函数调用

普通函数调用 `foo(a, b)` 的类型推导方式是：

- 去符号表查 `foo`
- 查到函数符号后，返回它的返回类型
- 查不到则返回空串

### 7. 赋值表达式

赋值表达式整体的类型按左值目标类型算。

例如：

```c
int x;
x = 3.14;
```

即使右边是 `double`，`x = 3.14` 这个表达式本身在当前实现里仍按 `x` 的类型，也就是 `int` 看待。

### 8. `if` 表达式

对于 `if` 表达式：

- `then` 和 `else` 类型相同，直接返回那个类型
- 否则尝试求公共数值类型

这也是一个“轻量实现”，并没有做特别复杂的控制流合并语义。

---

## `ValidateTypeCompatibility` 是怎么包装错误诊断的

`ValidateTypeCompatibility` 的逻辑非常薄，但很关键，因为它是统一报错出口。

可以把它概括成：

**先检查类型是否能推导出来，再把兼容性判断委托给 `isTypeCompatible`，最后负责产出带上下文的错误信息。**

### 流程图

```mermaid
flowchart TD
    A["ValidateTypeCompatibility(expected, actual, context)"] --> B{"expected 或 actual 为空?"}
    B -- 是 --> C["报错<br/>unable to determine type for context"]
    B -- 否 --> D["调用 sym_table.isTypeCompatible(expected, actual)"]
    D --> E{"兼容?"}
    E -- 是 --> F["返回 true"]
    E -- 否 --> G["报错<br/>type mismatch in context<br/>(expected T1, got T2)"]
```

### 为什么这个函数重要

因为它把“兼容性判断”和“业务上下文”解耦了。

`isTypeCompatible` 只回答：

> 这两个类型兼不兼容？

但它不知道当前是在检查什么场景。

而 `ValidateTypeCompatibility` 额外接收一个 `context` 字符串，所以它能生成更具体的报错：

- `initializer for variable 'x'`
- `argument 1 of function 'foo'`
- `argument 2 of method 'A.bar'`
- `assignment to 'x'`
- `assignment to field 'age'`
- `return statement`
- `array index`

这就是为什么这个项目的错误信息虽然不复杂，但读起来还算直观。

---

## `isTypeCompatible` 到底判断了哪些兼容规则

真正的类型兼容规则都在 `SymbolTable::isTypeCompatible` 里。

这个函数不是随便 `expected == actual` 一比较就结束，而是按一定顺序处理了几类常见情况。

### 规则总图

```mermaid
flowchart TD
    A["isTypeCompatible(expected, actual)"] --> B{"任一类型为空?"}
    B -- 是 --> X["false"]
    B -- 否 --> C["拆 const，得到 expectedCore / actualCore"]
    C --> D{"expected == actual ?"}
    D -- 是 --> Y["true"]
    D -- 否 --> E["拆数组信息，判断是否是数组/指针"]
    E --> F{"核心类型相同?"}
    F -- 是 --> G["进一步检查 const 是否允许"]
    G --> H{"通过?"}
    H -- 是 --> Y
    H -- 否 --> X
    F -- 否 --> I{"数组 vs 数组?"}
    I -- 是 --> J["要求数组类型字符串完全一致"]
    J --> K{"一致?"}
    K -- 是 --> Y
    K -- 否 --> X
    I -- 否 --> L{"期望是 T* 且实际是 T[n] ?"}
    L -- 是 --> M["数组退化为指针比较元素类型"]
    M --> N{"元素类型一致?"}
    N -- 是 --> Y
    N -- 否 --> X
    L -- 否 --> O{"两边都是指针?"}
    O -- 是 --> P["比较基类型，或检查继承关系"]
    P --> Q{"同基类或 actualBase 是 expectedBase 的子类?"}
    Q -- 是 --> Y
    Q -- 否 --> X
    O -- 否 --> R{"两边都是基础数值类型?"}
    R -- 是 --> Y
    R -- 否 --> X
```

### 1. 空类型直接失败

如果有一边类型为空，说明前面推导阶段已经失败了，这里直接返回 `false`。

### 2. 完全相同类型直接通过

例如：

- `int` 对 `int`
- `const char*` 对 `const char*`
- `int[4]` 对 `int[4]`

### 3. 处理 `const`

这个函数会先把 `const` 拆掉：

- `const int` -> `int`
- `const char*` -> `char*`

然后单独记录：

- 期望类型是否带 `const`
- 实际类型是否带 `const`

如果是带间接层的类型，比如数组或指针，它会阻止“去 const”的情况。

也就是说：

- 允许“加 const”
- 不允许“把 `const T*` 当成 `T*`”

### 4. 数组与数组

如果两边都是数组，当前实现要求数组类型字符串完全一致。

例如：

- `int[4]` 对 `int[4]` -> 通过
- `int[4]` 对 `int[5]` -> 不通过

### 5. 数组退化为指针

如果期望类型是 `T*`，实际类型是 `T[n]`，则认为兼容。

也就是：

- `int*` 可以接 `int[4]`
- `char*` 可以接 `char[10]`

这是对 C 风格数组退化规则做的一层简化支持。

### 6. 指针继承兼容

如果两边都是指针：

- `Base*`
- `Derived*`

会先比较基类型：

- 一样就通过
- 不一样就调用 `isSubclassOf(actualBase, expectedBase)`

也就是说：

- 期望 `Base*`
- 实际 `Derived*`
- 如果 `Derived` 是 `Base` 的子类
- 那就判兼容

这正是基础面向对象多态里最常见的那条规则。

### 7. 基础数值类型宽松兼容

当前实现把这些都视为基础数值类型：

- `double`
- `float`
- `int`
- `char`

只要 expected 和 actual 都在这个集合里，就直接判兼容。

也就是说：

- `int <- double` 通过
- `char <- int` 通过
- `float <- char` 通过

这也是为什么说它是“轻量语义检查”，因为这里没有特别严格地区分窄化、提升和精确转换。

---

## 几个典型语义检查场景

### 1. 变量初始化

变量声明阶段会先推导初始化表达式类型，再检查是否能赋给声明类型。

```mermaid
flowchart TD
    A["解析变量声明<br/>int x = expr;"] --> B["InferExprType(expr)"]
    B --> C["ValidateTypeCompatibility('int', exprType, \"initializer for variable 'x'\")"]
    C --> D{"兼容?"}
    D -- 是 --> E["登记变量到符号表"]
    D -- 否 --> F["报初始化类型错误"]
```

这里还会顺手做：

- 变量重定义检查
- 数组初始化检查
- 无大小数组的大小推断

### 2. 函数调用参数检查

普通函数调用 `foo(a, b)` 的检查顺序是：

1. 先查 `foo` 是否存在
2. 再看参数个数是否一致
3. 然后逐个参数做类型推导和兼容性检查

```mermaid
sequenceDiagram
    participant P as ParseIdentifierExpr
    participant S as SymbolTable
    participant I as InferExprType
    participant V as ValidateTypeCompatibility

    P->>S: findSymbol("foo")
    S-->>P: function symbol
    P->>P: 检查参数个数
    loop 每个实参
        P->>I: InferExprType(arg_i)
        I-->>P: argType
        P->>V: ValidateTypeCompatibility(paramType_i, argType, context)
        V-->>P: true / false
    end
```

### 3. 方法调用参数检查

方法调用和普通函数类似，只是多了一层成员查找：

1. 先推导对象表达式类型
2. 在该类型上查方法
3. 再做参数个数和参数类型检查

### 4. 赋值检查

赋值语句里检查的东西更多：

- 左边是不是可赋值左值
- 左边是不是 `const`
- 右边类型能不能赋给左边

```mermaid
flowchart TD
    A["解析 lhs = rhs"] --> B{"lhs 是否是合法左值?"}
    B -- 否 --> C["报错<br/>assignment target must be an assignable lvalue"]
    B -- 是 --> D["InferExprType(rhs)"]
    D --> E{"lhs 是变量 / 字段 / 数组元素?"}
    E --> F["取出 lhs 目标类型"]
    F --> G{"lhs 是否 const?"}
    G -- 是 --> H["报错<br/>cannot assign to const ..."]
    G -- 否 --> I["ValidateTypeCompatibility(lhsType, rhsType, context)"]
    I --> J{"兼容?"}
    J -- 是 --> K["构造赋值 AST"]
    J -- 否 --> L["报类型不匹配"]
```

### 5. `return` 检查

`return` 语句的检查主要有两层：

- `void` / 非 `void` 语义是否合法
- 返回表达式类型是否和函数返回类型兼容

如果 Parser 阶段没拦住，CodeGen 阶段还会再兜底检查一次。

### 6. 数组初始化检查

数组初始化是这套逻辑里稍微复杂一点的部分，因为它会递归检查每一层元素。

它的思路是：

- 先拆出数组元素类型和数组长度
- 如果是字符串字面量，只允许给 `char` 数组初始化
- 如果是花括号初始化器，逐元素递归检查
- 每个叶子元素继续调用 `InferExprType + ValidateTypeCompatibility`

---

## 几个真实例子顺着跑一遍

### 例子 1：`int x = 1 + 2.0;`

流程：

1. `InferExprType(1)` -> `int`
2. `InferExprType(2.0)` -> `double`
3. 二元 `+` 调 `GetCommonNumericType(int, double)` -> `double`
4. 初始化检查调用：
   - `ValidateTypeCompatibility("int", "double", "initializer for variable 'x'")`
5. `isTypeCompatible` 发现两边都属于基础数值类型，判兼容

结论：

- 这条初始化在当前实现里通过

### 例子 2：`Base* p = d;`

假设 `d` 的类型是 `Derived*`，并且 `Derived : Base`。

流程：

1. `InferExprType(d)` -> `Derived*`
2. `ValidateTypeCompatibility("Base*", "Derived*", "initializer for variable 'p'")`
3. `isTypeCompatible`
   - 发现两边都是指针
   - 取出基类型 `Base` 和 `Derived`
   - 调 `isSubclassOf("Derived", "Base")`
4. 继承关系成立，所以兼容

结论：

- 这条初始化通过

### 例子 3：`arr["hi"]`

流程：

1. 下标表达式 `"hi"` 的类型由 `InferExprType` 推成 `char*`
2. 下标访问要求 index 类型兼容 `int`
3. 调用：
   - `ValidateTypeCompatibility("int", "char*", "array index")`
4. `isTypeCompatible` 发现：
   - 一边是数值类型
   - 一边是指针类型
   - 不兼容

结论：

- 报错：
  - `type mismatch in array index (expected int, got char*)`

### 例子 4：`obj.foo(1, "x")`

假设 `foo(int, int)`。

流程：

1. 先查到 `foo` 方法签名
2. 参数个数对上
3. 第一个参数：
   - `InferExprType(1)` -> `int`
   - 对 `int` 兼容，过
4. 第二个参数：
   - `InferExprType("x")` -> `char*`
   - `ValidateTypeCompatibility("int", "char*", "argument 2 of method 'Obj.foo'")`
   - 不兼容

结论：

- 报第二个参数类型错误

---

## 为什么说它是轻量语义检查

因为这套实现的目标不是“完整复刻 C/C++ 标准类型系统”，而是“在教学型编译器里提供一套够用、清晰、可扩展的基础语义检查”。

它的优点是：

- 实现简单直接
- 很容易和 AST 对上
- 错误信息比较接近源语言场景
- 足够覆盖当前项目里的大多数测试用例

它的边界也很明确：

- 类型本质上还是字符串，不是完整的类型对象系统
- 没有重载决议
- 没有模板
- 没有引用、右值类别等复杂语义
- 数值类型兼容规则比较宽松
- 某些更严格的语义约束仍然需要 CodeGen 阶段兜底

所以更准确的描述是：

**它是一套工程上实用的、面向当前项目需求的轻量语义检查机制。**

---

## 一句话总结

`InferExprType` 负责把表达式递归推成类型字符串，`ValidateTypeCompatibility` 负责在具体语义场景里统一报错，`isTypeCompatible` 负责定义实际的兼容规则；三者组合起来，就构成了当前 `llvm_C++` 项目前端“基础类型检查和错误诊断”的核心骨架。
