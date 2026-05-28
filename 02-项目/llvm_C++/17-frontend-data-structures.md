```mermaid
classDiagram
    direction TB

    NodeAST <|-- ExprAST

    ExprAST <|-- NumberExprAST
    ExprAST <|-- StringExprAST
    ExprAST <|-- InitializerListExprAST
    ExprAST <|-- VariableExprAST
    ExprAST <|-- BinaryExprAST
    ExprAST <|-- UnaryExprAST
    ExprAST <|-- IfExprAST

    class NodeAST {
        <<abstract>>
        +getKind()
        +getKindName()
    }

    class ExprAST {
        <<abstract>>
        表达式基类
    }

    class NumberExprAST {
        +double Value
    }

    class StringExprAST {
        +string Value
    }

    class InitializerListExprAST {
        +vector~ExprAST~ Elements
    }

    class VariableExprAST {
        +string Name
    }

    class BinaryExprAST {
        +string Op
        +ExprAST LHS
        +ExprAST RHS
    }

    class UnaryExprAST {
        +string Op
        +ExprAST Operand
    }

    class IfExprAST {
        +ExprAST Cond
        +ExprAST Then
        +ExprAST Else
    }

```
```mermaid
classDiagram
    direction TB

    NodeAST <|-- ExprAST

    ExprAST <|-- MemberAccessExprAST
    ExprAST <|-- ArraySubscriptExprAST
    ExprAST <|-- CallExprAST
    ExprAST <|-- MemberCallExprAST
    ExprAST <|-- AssignmentExprAST
    ExprAST <|-- MemberAssignmentExprAST
    ExprAST <|-- ArrayAssignmentExprAST

    class NodeAST {
        <<abstract>>
        +getKind()
        +getKindName()
    }

    class ExprAST {
        <<abstract>>
        表达式基类
    }

    class MemberAccessExprAST {
        +ExprAST Base
        +string RecordType
        +string MemberName
        +string MemberType
    }

    class ArraySubscriptExprAST {
        +ExprAST Base
        +ExprAST Index
        +string ElementType
    }

    class CallExprAST {
        +string Callee
        +vector~ExprAST~ Args
    }

    class MemberCallExprAST {
        +ExprAST Object
        +string RecordType
        +string OwnerClass
        +string MethodName
        +string ReturnType
        +bool IsVirtual
        +vector~ExprAST~ Args
    }

    class AssignmentExprAST {
        +string VarName
        +ExprAST Value
    }

    class MemberAssignmentExprAST {
        +MemberAccessExprAST Target
        +ExprAST Value
    }

    class ArrayAssignmentExprAST {
        +ArraySubscriptExprAST Target
        +ExprAST Value
    }

```
```mermaid
classDiagram
    direction TB

    NodeAST <|-- StmtAST

    StmtAST <|-- ExprStmtAST
    StmtAST <|-- VarDeclStmtAST
    StmtAST <|-- DeclGroupStmtAST
    StmtAST <|-- IfStmtAST
    StmtAST <|-- ReturnStmtAST
    StmtAST <|-- BlockStmtAST
    StmtAST <|-- ForStmtAST
    StmtAST <|-- WhileStmtAST
    StmtAST <|-- BreakStmtAST
    StmtAST <|-- ContinueStmtAST

    class NodeAST {
        <<abstract>>
        +getKind()
        +getKindName()
    }

    class StmtAST {
        <<abstract>>
        语句基类
    }

    class ExprStmtAST {
        +ExprAST Expression
    }

    class VarDeclStmtAST {
        +string VarType
        +string VarName
        +ExprAST InitExpr
    }

    class DeclGroupStmtAST {
        +vector~StmtAST~ Declarations
    }

    class IfStmtAST {
        +ExprAST Cond
        +StmtAST Then
        +StmtAST Else
    }

    class ReturnStmtAST {
        +ExprAST ReturnValue
    }

    class BlockStmtAST {
        +vector~StmtAST~ Statements
    }

    class ForStmtAST {
        +StmtAST Init
        +ExprAST Cond
        +ExprAST Incr
        +StmtAST Body
    }

    class WhileStmtAST {
        +ExprAST Cond
        +StmtAST Body
    }

    class BreakStmtAST {
        无额外字段
    }

    class ContinueStmtAST {
        无额外字段
    }

```

前端阶段的核心路径在 `main.cpp` 的 `runFrontendPhase` 中：
```text
source string
  └─ Lexer(source)
       └─ Parser(lexer)
            ├─ ParseProgram()   -> unique_ptr<TranslationUnitAST>
            └─ SymbolTable      -> Parser 内部的作用域 / 类型 / 继承 / 函数签名状态
               ↓
             ast::dumpToString(ast) -> AST 文件 / AST inspection 输出
```
实际内存结果被聚合在 `FrontendResult` 中：

| 字段 | 类型 | 含义 |
| --- | --- | --- |
| `ast` | `unique_ptr<TranslationUnitAST>` | 完整源文件 AST 根节点，后续 CodeGen 主要消费它 |

前端的“真实结构”可以分成四层：

1. **词法层**：`Token` 枚举 + `Lexer` 游标状态。
2. **语法树层**：`ASTNodeKind` + `NodeAST` 继承体系。
3. **语义符号层**：`SymbolInfo`、`MethodInfo`、`ClassInheritanceInfo`、`SymbolTable`。
4. **解析状态层**：`Parser` 内部的 lookahead token、当前类型、当前函数/类上下文。

## 2. 词法层数据结构
源码位置：`Lexer/Lexer.hpp`、`Lexer/Lexer.cpp`。

### 2.1 `Token` 枚举
`Token` 是前端最早形成的抽象。它把字符流中的关键字、标识符、字面量、运算符、分隔符编码成整型常量：

| 分类 | 代表 token | 作用 |
| --- | --- | --- |
| 文件边界 | `TOKEN_EOF` | 表示输入结束 |
| 控制流 | `TOKEN_RETURN`、`TOKEN_IF`、`TOKEN_ELSE`、`TOKEN_FOR`、`TOKEN_WHILE`、`TOKEN_BREAK`、`TOKEN_CONTINUE` | 驱动语句解析分支 |
| 类型关键字 | `TOKEN_INT`、`TOKEN_FLOAT`、`TOKEN_DOUBLE`、`TOKEN_CHAR`、`TOKEN_VOID`、`TOKEN_CONST` | 进入 `Parser::ParseType` |
| 用户类型 | `TOKEN_CLASS`、`TOKEN_STRUCT`、`TOKEN_UNION`、`TOKEN_ENUM` | 进入顶层类型声明解析 |
| 继承/访问控制 | `TOKEN_COLON`、`TOKEN_PUBLIC`、`TOKEN_PRIVATE`、`TOKEN_PROTECTED`、`TOKEN_VIRTUAL` | 支持类继承和虚函数声明 |
| 字面量/名字 | `TOKEN_IDENTIFIER`、`TOKEN_NUMBER`、`TOKEN_STRING` | 需要从 `Lexer` 缓存读取语义值 |
| 分隔符 | `TOKEN_SEMICOLON`、`TOKEN_LEFT_PAREN`、`TOKEN_RIGHT_PAREN`、`TOKEN_LEFT_BRACE`、`TOKEN_RIGHT_BRACE`、`TOKEN_COMMA`、`TOKEN_LEFT_BRACKET`、`TOKEN_RIGHT_BRACKET` | 控制语法结构边界 |
| 运算符 | `TOKEN_PLUS`、`TOKEN_MINUS`、`TOKEN_MULTIPLY`、`TOKEN_DIVIDE`、`TOKEN_EQUAL`、比较运算符、`TOKEN_DOT`、`TOKEN_ARROW` | 构建表达式 AST |

设计上所有专用 token 都使用负数，兜底情况下 `Lexer::gettok()` 会返回原始 ASCII 字符。这样即使以后有临时未枚举的简单符号，解析器也能看到一个稳定的整数值。

### 2.2 `Lexer` 状态机
`Lexer` 不是一次性生成 token 数组，而是一个“按需扫描”的游标对象。`Parser` 每调用一次 `gettok()`，它就从当前游标继续向后消费源码。

| 成员 | 类型 | 含义 |
| --- | --- | --- |
| `source_` | `string` | 完整源码缓冲区，词法分析只读取它 |
| `line_` | `string` | 当前行文本快照，主要为调试和报错预留 |
| `last_char_` | `char` | 当前尚未分类的字符，`gettok()` 围绕它做状态转移 |
| `pos_` | `size_t` | 下一个将被 `advance()` 读取的源码下标 |
| `line_no_` / `column_no_` | `size_t` | 当前扫描位置，用于定位 token |
| `token_line_` / `token_column_` | `size_t` | 最近一次返回 token 的起始位置 |
| `identifier_str_` | `string` | `TOKEN_IDENTIFIER` 或关键字的文本缓存 |
| `num_val_` | `double` | `TOKEN_NUMBER` 的数值缓存 |
| `string_val_` | `string` | `TOKEN_STRING` 的字符串内容缓存 |

核心接口：

| 接口 | 作用 |
| --- | --- |
| `advance()` | 消费一个字符，并同步维护行号、列号 |
| `peek(size_t index)` | 查看后续字符但不移动 `pos_` |
| `gettok()` | 跳过空白/注释，识别下一个 token，并更新语义值缓存 |
| `num_val()`、`identifier_str()`、`string_val()` | 解析器读取最近 token 附带值 |
| `token_line()`、`token_column()` | dump 或错误定位时读取 token 位置 |

### 2.3 token 的附带值模型
项目没有定义独立的 `TokenInfo` 结构，而是采用“`int token` + Lexer 缓存”的方式：
```text
gettok() 返回 TOKEN_IDENTIFIER -> Parser 通过 lexer.identifier_str() 读取名字
gettok() 返回 TOKEN_NUMBER     -> Parser 通过 lexer.num_val() 读取 double 值
gettok() 返回 TOKEN_STRING     -> Parser 通过 lexer.string_val() 读取字符串内容
```
优点是结构简单，不需要保存完整 token 流；代价是 `Parser` 必须在推进到下一个 token 前及时取走当前 token 的附带值。

### 2.4 注释和字符串处理
- `//` 单行注释和 `/* ... */` 多行注释都在 `Lexer::gettok()` 内部跳过，不产生 AST 或 token。
- 字符串字面量支持 `\n`、`\t`、`\\`、`\"`、`\0` 等常见转义，并直接写入 `string_val_`。
- 数字统一先存成 `double`，后续 `Parser::InferExprType` 根据是否能转成整数来区分 `int` / `double`。

## 3. AST 数据结构总览
源码位置：`AST.hpp`。

AST 是前端交给后端的主数据结构。项目采用“继承 + `unique_ptr` 所有权树”的方式表达语法结构。

### 3.1 节点 kind：`ASTNodeKind`
每个具体 AST 节点都有一个稳定的 `ASTNodeKind`：
```cpp
enum class ASTNodeKind {
    NumberExpr,
    StringExpr,
    InitializerListExpr,
    VariableExpr,
    ...,
    FunctionDef,
    TranslationUnit
};
```
它主要用于三件事：

1. `getKindName()` 生成可读节点名。
2. `ast::summarizeNode()` 根据 kind 打印节点摘要。
3. `ast::forEachChild()` 根据 kind 遍历子节点。

项目用 `AST_NODE_KIND(kind_value)` 宏给每个节点注入统一的 `getKind()` 实现，减少重复样板代码。

### 3.2 基类层次
```text
NodeAST
  ├─ ExprAST
  │   ├─ NumberExprAST
  │   ├─ StringExprAST
  │   ├─ InitializerListExprAST
  │   ├─ VariableExprAST
  │   ├─ MemberAccessExprAST
  │   ├─ ArraySubscriptExprAST
  │   ├─ BinaryExprAST
  │   ├─ UnaryExprAST
  │   ├─ CallExprAST
  │   ├─ MemberCallExprAST
  │   ├─ IfExprAST
  │   ├─ AssignmentExprAST
  │   ├─ MemberAssignmentExprAST
  │   └─ ArrayAssignmentExprAST
  ├─ StmtAST
  │   ├─ ExprStmtAST
  │   ├─ VarDeclStmtAST
  │   ├─ DeclGroupStmtAST
  │   ├─ IfStmtAST
  │   ├─ ReturnStmtAST
  │   ├─ BlockStmtAST
  │   ├─ ForStmtAST
  │   ├─ WhileStmtAST
  │   ├─ BreakStmtAST
  │   └─ ContinueStmtAST
  ├─ FieldDeclAST
  ├─ MethodDeclAST
  ├─ ClassDeclAST
  ├─ StructDeclAST
  ├─ UnionDeclAST
  ├─ EnumItemAST
  ├─ EnumDeclAST
  ├─ PrototypeAST
  ├─ FunctionDefAST
  └─ TranslationUnitAST
```
`NodeAST` 只提供虚析构、`getKind()`、`getKindName()`；`ExprAST` 表示“能产生值的节点”；`StmtAST` 表示“执行动作的节点”。声明类节点直接继承 `NodeAST`，因为它们既不是普通表达式，也不是普通语句。

### 3.3 所有权模型
AST 使用 `unique_ptr` 表达父节点对子节点的独占所有权：

| 结构 | 所有权关系 |
| --- | --- |
| `BinaryExprAST` | 拥有 `LHS` 和 `RHS` 两个 `unique_ptr<ExprAST>` |
| `UnaryExprAST` | 拥有一个 `Operand` |
| `CallExprAST` | 拥有 `vector<unique_ptr<ExprAST>> Args` |
| `BlockStmtAST` | 拥有 `vector<unique_ptr<StmtAST>> Statements` |
| `ClassDeclAST` | 拥有字段列表和方法列表 |
| `FunctionDefAST` | 拥有 `PrototypeAST` 和函数体 `BlockStmtAST` |
| `TranslationUnitAST` | 拥有所有顶层节点 `vector<unique_ptr<NodeAST>>` |

这个模型保证：
- AST 根节点销毁时，整棵树自动释放。
- 解析阶段通过 `std::move` 转移节点所有权，不需要手动 `delete`。
- 父节点的 getter 通常返回裸指针或 `const vector<unique_ptr<...>>&`，表示“只借用，不转移所有权”。

## 4. 表达式 AST
表达式节点都继承自 `ExprAST`，用于描述能被求值的结构。

### 4.1 字面量和变量

| 节点 | 核心字段 | 含义 |
| --- | --- | --- |
| `NumberExprAST` | `double Value` | 数字字面量，词法阶段统一转成 `double` |
| `StringExprAST` | `string Value` | 字符串字面量，已处理转义字符 |
| `VariableExprAST` | `string Name` | 变量引用，类型需要查 `SymbolTable` |

`NumberExprAST` 本身不记录是 `int` 还是 `double`。当前项目在 `Parser::InferExprType` 中用 `value == static_cast<int>(value)` 推导整数，否则推导 `double`。

### 4.2 初始化列表
`InitializerListExprAST` 用于 `{ ... }`：
```text
InitializerListExprAST
  └─ Elements: vector<unique_ptr<ExprAST>>
```
它可以递归嵌套，因此多维数组初始化会形成树：
```c
int a[2][2] = {{1, 2}, {3, 4}};
```
对应结构大致是：
```text
InitializerListExprAST
  elements[0]: InitializerListExprAST -> 1, 2
  elements[1]: InitializerListExprAST -> 3, 4
```
数组初始化合法性由 `Parser::ValidateArrayInitializer` 递归检查，包括元素数量、嵌套维度、标量初始化类型兼容等。

### 4.3 成员访问和数组下标
`MemberAccessExprAST` 记录的不只是语法上的 `object.field`，还带有解析阶段推导出的语义信息：

| 字段 | 含义 |
| --- | --- |
| `Base` | 被访问的对象表达式 |
| `RecordType` | 宿主记录类型，例如 `Point` |
| `MemberName` | 成员名，例如 `x` |
| `MemberType` | 成员类型，例如 `int` |

`ArraySubscriptExprAST` 也会缓存元素类型：

| 字段 | 含义 |
| --- | --- |
| `Base` | 数组或指针表达式 |
| `Index` | 下标表达式 |
| `ElementType` | 下标后得到的元素类型 |

这些类型缓存很重要：CodeGen 不必重新做完整名字查找，就能知道成员或元素的 IR 类型。

### 4.4 运算表达式

| 节点 | 字段 | 说明 |
| --- | --- | --- |
| `BinaryExprAST` | `string Op`、`LHS`、`RHS` | 支持 `+ - * / == != < > <= >=` 等，`Op` 用字符串兼容多字符运算符 |
| `UnaryExprAST` | `string Op`、`Operand` | 支持 `+ - ! & * ++ --` 等前缀运算 |

二元表达式由 `Parser::ParseBinaryOpRHS` 使用 precedence climbing 构建。赋值运算符虽然也出现在优先级表里，但最终不会生成普通 `BinaryExprAST`，而是被重写为专门的赋值节点。

### 4.5 函数调用和成员函数调用
普通函数调用：
```text
CallExprAST
  ├─ Callee: string
  └─ Args: vector<unique_ptr<ExprAST>>
```
成员函数调用 `MemberCallExprAST` 带有更多语义字段：

| 字段 | 含义 |
| --- | --- |
| `Object` | 调用对象表达式 |
| `RecordType` | 调用点看到的静态类型 |
| `OwnerClass` | 实际定义该方法实现的类 |
| `MethodName` | 源码中的方法名 |
| `MangledName` | 非虚调用时直接调用的目标符号名，格式为 `Class_method` |
| `ReturnType` | 返回类型 |
| `IsVirtual` | 是否虚调用相关方法 |
| `Args` | 实参表达式列表 |

`RecordType` 和 `OwnerClass` 不一定相同。例如派生类通过继承得到基类方法时，调用点静态类型可能是派生类，但方法实现来自基类。

### 4.6 条件表达式和赋值表达式

| 节点 | 形态 | 核心含义 |
| --- | --- | --- |
| `IfExprAST` | `cond ? then : else` | 当前类名叫 IfExpr，但注释语义是三元表达式 |
| `AssignmentExprAST` | `variable = value` | 普通变量赋值 |
| `MemberAssignmentExprAST` | `object.field = value` | 成员赋值，目标是 `MemberAccessExprAST` |
| `ArrayAssignmentExprAST` | `array[index] = value` | 数组元素赋值，目标是 `ArraySubscriptExprAST` |

赋值节点是解析器对普通二元 `=` 的语义化结果。它会检查左侧是否是可写左值，并检查 `const`、成员类型、数组元素类型、变量类型兼容性。

## 5. 语句 AST
语句节点继承自 `StmtAST`，用于描述程序执行流程。

### 5.1 基础语句

| 节点 | 核心字段 | 说明 |
| --- | --- | --- |
| `ExprStmtAST` | `Expression` | 表达式后加分号，例如 `foo();` |
| `VarDeclStmtAST` | `VarType`、`VarName`、`InitExpr` | 变量声明，初始化表达式可为空 |
| `DeclGroupStmtAST` | `Declarations` | 表示 `int a, b, c;` 这种同一条声明产生的多个声明节点 |
| `ReturnStmtAST` | `ReturnValue` | `return;` 时可为空 |

`VarDeclStmtAST` 的 `VarType` 是字符串类型名，例如：
- `int`
- `double`
- `char*`
- `const char*`
- `int[4]`
- `int[2][3]`
- `MyClass*`

### 5.2 控制流语句

| 节点 | 核心字段 | 说明 |
| --- | --- | --- |
| `IfStmtAST` | `Cond`、`Then`、`Else` | `Else` 可为空，`else if` 会递归成为 `Else` 下的另一个 `IfStmtAST` |
| `BlockStmtAST` | `Statements` | `{ ... }` 语句块 |
| `ForStmtAST` | `Init`、`Cond`、`Incr`、`Body` | `Init`、`Cond`、`Incr` 均可表达空位 |
| `WhileStmtAST` | `Cond`、`Body` | while 循环 |
| `BreakStmtAST` | 无字段 | 跳出循环 |
| `ContinueStmtAST` | 无字段 | 继续下一轮循环 |

`ForStmtAST` 的 `Init` 被设计成 `StmtAST`，所以它既能是变量声明，也能是表达式语句。`Cond` 和 `Incr` 是 `ExprAST`，符合 `for(init; cond; incr)` 的语法含义。

## 6. 顶层和类型声明 AST
### 6.1 字段、方法、类
`FieldDeclAST`：

| 字段 | 含义 |
| --- | --- |
| `FieldType` | 字段类型字符串 |
| `FieldName` | 字段名 |

`MethodDeclAST`：

| 字段 | 含义 |
| --- | --- |
| `ReturnType` | 返回类型 |
| `MethodName` | 方法名 |
| `Parameters` | `vector<pair<string, string>>`，元素为 `<type, name>` |
| `IsVirtual` | 是否声明为 `virtual` |
| `IsPureVirtual` | 是否是 `= 0` 纯虚函数 |
| `Body` | 方法体，纯虚函数或仅声明方法为空 |

`ClassDeclAST`：

| 字段 | 含义 |
| --- | --- |
| `ClassName` | 类名 |
| `BaseClasses` | `vector<BaseClassInfo>`，支持多重继承 |
| `Fields` | 字段声明列表 |
| `Methods` | 方法声明列表 |

### 6.2 继承和访问控制：`AccessLevel` / `BaseClassInfo`
继承列表使用两个小结构表达：
```text
AccessLevel = PUBLIC | PRIVATE | PROTECTED

BaseClassInfo
  ├─ BaseClassName: string
  └─ Access: AccessLevel
```
示例：
```cpp
class Derived : public Base, private Impl { ... };
```
在 AST 中会记录两个 `BaseClassInfo`：
- `{ BaseClassName = "Base", Access = PUBLIC }`
- `{ BaseClassName = "Impl", Access = PRIVATE }`

同时，`Parser` 还会把派生关系写入 `SymbolTable` 的 `ClassInheritanceInfo`，供成员查找、虚函数查找和类型兼容性判断使用。

### 6.3 struct / union / enum

| 节点 | 核心字段 | 说明 |
| --- | --- | --- |
| `StructDeclAST` | `StructName`、`Fields` | 结构体字段列表 |
| `UnionDeclAST` | `UnionName`、`Fields` | 联合体字段列表，内存布局由 CodeGen 处理 |
| `EnumItemAST` | `Name`、`Value`、`HasValue` | 单个枚举项，记录是否显式赋值 |
| `EnumDeclAST` | `EnumName`、`Items` | 枚举声明 |

### 6.4 函数和翻译单元
`PrototypeAST` 保存函数签名：
```text
PrototypeAST
  ├─ Name: string
  ├─ ReturnType: string
  └─ Args: vector<pair<string, string>>  // <type, name>
```
`FunctionDefAST` 保存一个完整函数定义：
```text
FunctionDefAST
  ├─ Proto: unique_ptr<PrototypeAST>
  └─ Body: unique_ptr<BlockStmtAST>
```
`TranslationUnitAST` 是整份源文件的根：
```text
TranslationUnitAST
  └─ TopLevelNodes: vector<unique_ptr<NodeAST>>
```
顶层节点可以是函数定义、全局变量声明、类/结构体/联合体/枚举声明。CodeGen 后续顺序遍历 `TopLevelNodes`。

## 7. 符号表数据结构
源码位置：`Parser/SymbolTable.hpp`。

符号表是解析阶段的语义数据库。AST 表达“程序长什么样”，符号表表达“名字代表什么、在哪里可见、类型是什么”。

### 7.1 `SymbolType`
```text
SymbolType
  ├─ VARIABLE
  ├─ FUNCTION
  ├─ CLASS
  ├─ STRUCT
  ├─ UNION
  └─ ENUM
```
所有名字都在同一套作用域栈里管理：变量、函数、类名、结构体名、联合体名、枚举名都通过 `map<string, SymbolInfo>` 进入当前作用域。

### 7.2 类型字符串约定
项目当前没有独立的 `Type` 类，而是用 `string` 表示类型。常见形式如下：

| 类型字符串 | 含义 |
| --- | --- |
| `int`、`float`、`double`、`char`、`void` | 基础类型 |
| `const int`、`const char*` | const 限定类型 |
| `int*`、`MyClass*` | 指针类型 |
| `int[4]` | 一维数组 |
| `int[2][3]` | 多维数组 |
| `int[4]*` | 数组形参退化后的指针形式，例如 `int a[][4]` |
| `MyClass` | 用户定义类型 |

相关辅助函数：

| 函数 | 作用 |
| --- | --- |
| `hasConstQualifier(typeName)` | 判断是否以 `const ` 开头 |
| `stripConstQualifier(typeName)` | 去掉最外层 `const ` |
| `splitArrayTypeName(typeName, elementType, arraySize)` | 拆出一层数组的元素类型和大小 |
| `Parser::ParseOptionalArraySpecifier` | 在声明中把 `[]`、`[N]` 拼进类型字符串 |
| `Parser::GetSubscriptElementType` | 对数组/指针下标后的元素类型做推导 |

### 7.3 函数和方法元信息
`ParameterInfo`：

| 字段 | 含义 |
| --- | --- |
| `type` | 参数类型字符串 |
| `name` | 参数名 |

`MethodInfo`：

| 字段 | 含义 |
| --- | --- |
| `ownerClass` | 实际定义该方法的类 |
| `methodName` | 方法名 |
| `returnType` | 返回类型 |
| `parameters` | `vector<ParameterInfo>` |
| `mangledName` | CodeGen 可直接使用的符号名，例如 `Point_move` |
| `isVirtual` | 是否虚函数 |
| `isPureVirtual` | 是否纯虚函数 |

`VirtualMethodInfo`：

| 字段 | 含义 |
| --- | --- |
| `methodName` | 虚函数名 |
| `returnType` | 返回类型 |
| `parameters` | 参数列表 |
| `vtableIndex` | 语义层虚表槽位号，默认 `-1`，后续 CodeGen 可据此构造 vtable |
| `isPureVirtual` | 是否纯虚函数 |

`MethodInfo` 更偏“成员函数调用目标”；`VirtualMethodInfo` 更偏“类的逻辑虚表信息”。

### 7.4 类继承信息：`ClassInheritanceInfo`
```text
ClassInheritanceInfo
  ├─ baseClasses: vector<string>
  └─ virtualMethods: map<string, VirtualMethodInfo>
```
它挂在 `SymbolInfo::inheritanceInfo` 上，只对 `CLASS` 类型符号有效。当前项目用它支持：
- `class Derived : public Base` 的基类记录。
- `getFieldType` 沿继承链查找字段。
- `getMethodInfo` 沿继承链查找方法。
- `isSubclassOf` 判断派生类和基类关系。
- `findVirtualMethod` 在当前类和基类中查虚函数。
- `isTypeCompatible` 支持派生类指针到基类指针的兼容性。

### 7.5 核心符号：`SymbolInfo`
`SymbolInfo` 是符号表里每个名字对应的值：

| 字段 | 适用对象 | 含义 |
| --- | --- | --- |
| `symbolType` | 所有符号 | 表示变量、函数、类、结构体、联合体、枚举 |
| `type` | 所有符号 | 变量类型、函数返回类型、类型符号自身名字 |
| `fields` | class/struct/union | 字段名到字段类型的映射 |
| `methods` | class | 方法名到 `MethodInfo` 的映射 |
| `parameters` | function | 函数参数列表 |
| `inheritanceInfo` | class | 类继承和虚函数信息 |

因为 `inheritanceInfo` 是 `unique_ptr<ClassInheritanceInfo>`，`SymbolInfo` 显式实现了拷贝构造、移动构造、拷贝赋值、移动赋值，避免 `unique_ptr` 默认不可拷贝导致 `map` 存储和赋值困难。

### 7.6 作用域帧：`ScopeFrame`
`ScopeFrame` 是 `SymbolTable` 的私有结构：
```text
ScopeFrame
  ├─ symbols: map<string, SymbolInfo>
  ├─ label: string
  └─ id: size_t
```

| 字段 | 含义 |
| --- | --- |
| `symbols` | 当前词法作用域内的名字表 |
| `label` | 调试标签，例如 `global`、`function:main`、`block`、`class:Point` |
| `id` | 稳定作用域编号，用于事件日志定位 |

`SymbolTable` 内部维护：
```text
vector<ScopeFrame> Scopes
```
约定是：
- `Scopes.front()` 是全局作用域。
- `Scopes.back()` 是当前作用域。
- 查找时从 `rbegin()` 到 `rend()`，即从内层向外层找。
- 当前作用域内重名会失败，外层同名允许被遮蔽。

### 7.7 符号表事件：`SymbolTableEvent`
`SymbolTableEvent` 用于调试，不参与语义判断：

| 字段 | 含义 |
| --- | --- |
| `index` | 事件序号 |
| `action` | 事件类型，例如 `declare_variable`、`enter_scope`、`exit_scope` |
| `scopePath` | 事件发生时的作用域栈路径 |
| `name` | 相关名字，可为空 |
| `detail` | 额外说明，例如类型、参数、字段列表 |

每次 `enterScope`、`exitScope`、`addVariable`、`addFunction`、`addUserDefinedType`、`addFieldToType`、`addMethodToType`、`addClassInheritance`、`addVirtualMethodToClass` 等操作都会记录事件。

## 8. Parser 内部状态
源码位置：`Parser/Parser.hpp`、`Parser/Parser.cpp`。

`Parser` 是前端数据结构的组装器，它持有 `Lexer` 引用，并在递归下降过程中持续更新 AST 和符号表。

| 成员 | 类型 | 含义 |
| --- | --- | --- |
| `lexer` | `Lexer&` | token 来源 |
| `current_token` | `int` | 当前 lookahead token |
| `current_type` | `string` | `ParseType()` 最近解析出的类型字符串 |
| `sym_table` | `SymbolTable` | 解析阶段的符号表 |
| `current_function_return_type` | `string` | 当前函数/方法返回类型，用于检查 `return` |
| `current_class_name` | `string` | 当前正在解析的类名，用于方法、继承字段、隐式 `this` |
| `had_error` | `bool` | `ParseProgram()` 聚合错误标记 |

### 8.1 顶层解析输出
`Parser::ParseProgram()` 返回：
```cpp
unique_ptr<TranslationUnitAST>
```
顶层分派规则：

1. `class` -> `ParseClassDeclaration()`
2. `struct` -> `ParseStructDeclaration()`
3. `union` -> `ParseUnionDeclaration()`
4. `enum` -> `ParseEnumDeclaration()`
5. 能解析出类型 -> 再看后面是不是 `(`：
   - 是 `(`：`ParseFunctionSuffix()`
   - 否则：`ParseVarDeclSuffix()`

### 8.2 表达式解析输出
表达式解析主要函数：

| 函数 | 输出 | 作用 |
| --- | --- | --- |
| `ParseExpression()` | `unique_ptr<ExprAST>` | 表达式入口 |
| `ParsePrimary()` | `unique_ptr<ExprAST>` | 字面量、标识符、括号、一元表达式入口 |
| `ParseIdentifierExpr()` | `unique_ptr<ExprAST>` | 区分变量引用和函数调用 |
| `ParsePostfixExpr()` | `unique_ptr<ExprAST>` | 处理 `.`, `->`, `[]`，不断包裹已有表达式 |
| `ParseBinaryOpRHS()` | `unique_ptr<ExprAST>` | 按优先级构建二元表达式或赋值表达式 |
| `ParseInitializerListExpr()` | `unique_ptr<InitializerListExprAST>` | 递归构建初始化列表 |

`ParsePostfixExpr()` 的“包裹模型”非常关键：
```c
a.b()[i]
```
会从左到右逐步变成：
```text
VariableExprAST("a")
  -> MemberAccessExprAST(base=a, member=b)
  -> MemberCallExprAST(object=a.b, method=...)
  -> ArraySubscriptExprAST(base=a.b(), index=i)
```

### 8.3 语句解析输出
语句解析主要函数：

| 函数 | 输出 | 作用 |
| --- | --- | --- |
| `ParseStatement()` | `unique_ptr<StmtAST>` | 语句入口，先匹配关键字，再尝试声明，否则表达式语句 |
| `ParseVarDecl()` / `ParseVarDeclSuffix()` | `unique_ptr<StmtAST>` | 变量声明，可能返回 `VarDeclStmtAST` 或 `DeclGroupStmtAST` |
| `ParseReturn()` | `unique_ptr<ReturnStmtAST>` | 检查 void / 非 void 返回匹配 |
| `ParseIfStatement()` | `unique_ptr<IfStmtAST>` | 构建 then/else 分支并维护作用域 |
| `ParseForStatement()` | `unique_ptr<ForStmtAST>` | 为整个 for 建一个作用域，使 init 声明在 body 可见 |
| `ParseWhileStatement()` | `unique_ptr<WhileStmtAST>` | while 循环 |
| `ParseBlockStatement()` | `unique_ptr<BlockStmtAST>` | 构建语句列表并做简单错误恢复 |

### 8.4 类型推导和类型检查
`Parser::InferExprType(ExprAST*)` 是解析阶段的轻量类型推导器。它通过 `dynamic_cast` 判断具体 AST 节点，并结合符号表返回类型字符串：

| 节点 | 推导方式 |
| --- | --- |
| `NumberExprAST` | 整数值推 `int`，否则 `double` |
| `StringExprAST` | 推 `char*` |
| `VariableExprAST` | 查符号表变量类型 |
| `MemberAccessExprAST` | 返回节点缓存的 `MemberType` |
| `ArraySubscriptExprAST` | 返回节点缓存的 `ElementType` |
| `MemberCallExprAST` | 返回节点缓存的 `ReturnType` |
| `UnaryExprAST` | `!` 返回 `int`，`&` 追加 `*`，`*` 去掉一层指针 |
| `BinaryExprAST` | 比较返回 `int`，算术返回公共数值类型 |
| `CallExprAST` | 查函数符号返回类型 |
| 赋值节点 | 返回被赋值目标类型 |
| `IfExprAST` | then/else 相同则返回该类型，否则尝试公共数值类型 |

`ValidateTypeCompatibility(expected, actual, context)` 再调用 `SymbolTable::isTypeCompatible` 做兼容性判断。当前兼容规则包括：
- 完全相同类型兼容。
- 基础数值类型 `char/int/float/double` 之间宽松兼容。
- `const` 对指针/数组的赋值方向有限制。
- 数组可以向相同元素类型的指针退化。
- 派生类指针可赋给基类指针。

## 9. 类、成员和继承如何协同
以类声明为例，前端会同时写 AST 和符号表：
```cpp
class Derived : public Base {
    int x;
    virtual int f(int a) { return a; }
};
```
解析过程中的关键数据更新：

1. `addUserDefinedType("Derived", SymbolType::CLASS)`：把类名放进当前作用域。
2. `ClassDeclAST("Derived")`：创建 AST 类声明节点。
3. 遇到 `: public Base`：
   - `classAST->addBaseClass("Base", AccessLevel::PUBLIC)` 写 AST。
   - `sym_table.addClassInheritance("Derived", "Base")` 写符号表。
4. 进入 `class:Derived` 作用域检查成员名重复。
5. 字段 `int x;`：
   - 先在类作用域里 `addVariable("x", "int")` 做成员重名检查。
   - 最后 `addFieldToType("Derived", "x", "int")` 写入类型符号的 `fields`。
   - AST 上追加 `FieldDeclAST("int", "x")`。
6. 方法 `f`：
   - `MethodDeclAST` 记录返回类型、参数、虚函数标记、方法体。
   - `addMethodToType` 写入 `SymbolInfo::methods`。
   - 如果是虚函数，再 `addVirtualMethodToClass` 写入 `inheritanceInfo->virtualMethods`。

方法体解析时会建立 `method:Derived::f` 作用域，并注入：
- `this`，类型为当前类名。
- 继承字段，通过 `getInheritedFields(current_class_name)` 获取。
- 方法形参。

这样方法体内的变量查找可以复用普通 `findSymbol`。

## 10. 数组数据结构表示
项目没有单独的数组类型节点，而是在类型字符串和 AST 节点中联合表达数组。

### 10.1 声明端
```c
int a[4];
int b[2][3];
char s[] = "hi";
```
会形成类似类型字符串：

| 源码 | 内部类型字符串 |
| --- | --- |
| `int a[4]` | `int[4]` |
| `int b[2][3]` | `int[2][3]` |
| `char s[] = "hi"` | `char[3]`，最外层大小由字符串长度加 `\0` 推导 |

`ParseVarDeclSuffix` 支持同一声明组里每个变量有不同数组后缀：
```c
int a[4], b = 1, c[][2] = {{1, 2}};
```
如果有多个声明，会返回 `DeclGroupStmtAST`，每个元素仍是单独的 `VarDeclStmtAST`。

### 10.2 形参端
C 风格数组形参会退化成指针：
```c
int sum(int a[][4]);
```
内部记录为：
```text
int[4]*
```
也就是最外层数组维度消失，剩余维度保留，然后追加 `*`。

### 10.3 使用端
数组下标表达式使用 `ArraySubscriptExprAST`：
```text
ArraySubscriptExprAST
  ├─ Base
  ├─ Index
  └─ ElementType
```
解析时会检查：
- `Base` 必须是数组或指针类型。
- `Index` 必须兼容 `int`。
- `ElementType` 由 `GetSubscriptElementType` 推导并缓存到节点中。

## 11. AST dump 相关结构
`AST.hpp` 中 `namespace ast` 提供了一套轻量遍历和 dump 工具：

| 工具 | 作用 |
| --- | --- |
| `accessLevelName` | 把访问控制枚举转成字符串 |
| `quoteString` | dump 字符串时处理转义 |
| `formatParameters` | 格式化函数/方法参数 |
| `formatBaseClasses` | 格式化基类列表 |
| `summarizeNode` | 为节点生成单行摘要 |
| `forEachChild` | 根据 `ASTNodeKind` 枚举所有子节点 |
| `ASTDumper` | 输出带缩进和边标签的树形文本 |
| `dumpToString` | 返回 AST dump 字符串 |

`forEachChild` 相当于把“每种节点有哪些子边”集中定义了一遍，后面如果要实现 visitor、检查器或 AST 可视化，可以复用这份结构知识。

## 12. 数据结构之间的关系图
```mermaid
classDiagram
    class Lexer {
        string source_
        char last_char_
        size_t pos_
        string identifier_str_
        double num_val_
        string string_val_
        int gettok()
    }

    class Parser {
        Lexer& lexer
        int current_token
        string current_type
        SymbolTable sym_table
        string current_function_return_type
        string current_class_name
        unique_ptr~TranslationUnitAST~ ParseProgram()
    }

    class SymbolTable {
        vector~ScopeFrame~ Scopes
        vector~SymbolTableEvent~ EventLog
    }

    class ScopeFrame {
        map~string, SymbolInfo~ symbols
        string label
        size_t id
    }

    class SymbolInfo {
        SymbolType symbolType
        string type
        map~string,string~ fields
        map~string,MethodInfo~ methods
        vector~ParameterInfo~ parameters
        unique_ptr~ClassInheritanceInfo~ inheritanceInfo
    }

    class TranslationUnitAST {
        vector~unique_ptr~NodeAST~~ TopLevelNodes
    }

    class NodeAST {
        ASTNodeKind getKind()
    }

    Parser --> Lexer
    Parser --> SymbolTable
    SymbolTable --> ScopeFrame
    ScopeFrame --> SymbolInfo
    Parser --> TranslationUnitAST
    TranslationUnitAST --> NodeAST
```

## 13. 设计特点和注意点
### 13.1 优点
- **所有权清晰**：AST 由 `unique_ptr` 形成树，根节点控制整棵树生命周期。
- **前端语义缓存充分**：成员访问、成员调用、数组下标等节点会缓存类型和目标信息，降低 CodeGen 重新分析成本。
- **符号表可追踪**：`SymbolTableEvent` 记录了完整作用域事件，方便排查解析和遮蔽问题。
- **用户类型支持集中**：class/struct/union/enum 都通过 `SymbolInfo` 管理，字段、方法和继承也挂在类型符号上。
- **数组和指针兼容 C 风格**：形参数组退化、字符串推导 char 数组大小、多维数组初始化都有专门逻辑。

### 13.2 需要注意的地方
- **类型目前是字符串**：简单直观，但复杂类型会依赖字符串拼接/拆解；未来可考虑引入独立 `Type` AST 或语义类型系统。
- **Parser 使用 Lexer 缓存值**：读取 `identifier_str()` / `num_val()` / `string_val()` 必须发生在下一次 `gettok()` 前。
- **`IfExprAST` 名称容易误解**：它表示三元表达式，不是 `if` 语句；`if` 语句对应 `IfStmtAST`。
- **方法名在类作用域也用 `addFunction` 检查重名**：这是当前实现的成员重名检查策略，真正的方法元数据仍存到类符号的 `methods` 中。
- **访问控制目前主要记录在 AST**：`BaseClassInfo::Access` 会保留 public/private/protected，但成员访问控制的完整语义检查还没有形成独立系统。

## 14. 阅读源码建议
按理解成本从低到高，建议这样阅读：

1. `Lexer/Lexer.hpp`：先看 `Token` 和 `Lexer` 成员，理解 token 如何携带附加值。
2. `AST.hpp`：看 `ASTNodeKind`、`NodeAST`、表达式/语句/声明节点的字段。
3. `Parser/SymbolTable.hpp`：看 `SymbolInfo`、`ClassInheritanceInfo`、`SymbolTable::findSymbol`、`isTypeCompatible`。
4. `Parser/Parser.hpp`：看解析器持有什么状态。
5. `Parser/Parser.cpp`：按 `ParseProgram -> ParseStatement -> ParseExpression -> ParseClassDeclaration` 的顺序追数据如何被填入 AST 和符号表。
6. `main.cpp`：看 `runFrontendPhase` 如何把 token dump、AST dump、符号表快照落盘。
