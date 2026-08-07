# 编译器前端总览：数据结构、枚举与执行流程

这篇文档讲的是这个仓库里的编译器前端，不是 Web 前端。  
前端的职责很明确：把源码字符串变成 token 和 AST，符号表只作为 Parser 内部状态，再把 AST 交给后续 CodeGen。

当前主入口在 `main.cpp`，真实前端链路是：

```text
source
  -> Lexer(source)
  -> Parser(lexer)
  -> ParseProgram()
  -> TranslationUnitAST
  -> AST 文件 / AST inspection 输出
```

## 1. 前端到底产出什么

前端阶段对外主要留下 AST 这一类结果：

| 产物 | 说明 |
| --- | --- |
| AST 文本 | `ast::dumpToString()` 输出的树形结构 |
| AST 文件 | 写入 `artifacts/<source_stem>/ast/01_ast.txt` |

在 `main.cpp` 里，这些结果被装进 `FrontendResult`：

| 字段 | 含义 |
| --- | --- |
| `ast` | `unique_ptr<TranslationUnitAST>`，整份源文件的 AST 根 |

## 2. 枚举先讲清楚

### 2.1 `Token`

`Token` 定义在 `Lexer/Lexer.hpp`，它是前端最早的分类结果。  
这个项目把专用 token 都做成负数，避免和 ASCII 字符冲突；如果词法器遇到没专门枚举的单字符，会直接返回原始 ASCII 值。

按功能分组可以这样看。第三列是 `getTokenName()` 在 token dump 里输出的字符串；第二列是源码里对应的拼写，或这个 token 携带的语义值。

| 分类      | 枚举项                   | 源码拼写 / 语义值               | dump 字符串                |
| ------- | --------------------- | ------------------------ | ----------------------- |
| 文件边界    | `TOKEN_EOF`           | `<EOF>`                  | `"TOKEN_EOF"`           |
| 控制流     | `TOKEN_RETURN`        | `return`                 | `"TOKEN_RETURN"`        |
| 控制流     | `TOKEN_IF`            | `if`                     | `"TOKEN_IF"`            |
| 控制流     | `TOKEN_ELSE`          | `else`                   | `"TOKEN_ELSE"`          |
| 控制流     | `TOKEN_FOR`           | `for`                    | `"TOKEN_FOR"`           |
| 控制流     | `TOKEN_WHILE`         | `while`                  | `"TOKEN_WHILE"`         |
| 控制流     | `TOKEN_BREAK`         | `break`                  | `"TOKEN_BREAK"`         |
| 控制流     | `TOKEN_CONTINUE`      | `continue`               | `"TOKEN_CONTINUE"`      |
| 类型关键字   | `TOKEN_CONST`         | `const`                  | `"TOKEN_CONST"`         |
| 类型关键字   | `TOKEN_INT`           | `int`                    | `"TOKEN_INT"`           |
| 类型关键字   | `TOKEN_FLOAT`         | `float`                  | `"TOKEN_FLOAT"`         |
| 类型关键字   | `TOKEN_CHAR`          | `char`                   | `"TOKEN_CHAR"`          |
| 类型关键字   | `TOKEN_DOUBLE`        | `double`                 | `"TOKEN_DOUBLE"`        |
| 类型关键字   | `TOKEN_VOID`          | `void`                   | `"TOKEN_VOID"`          |
| 用户定义类型  | `TOKEN_CLASS`         | `class`                  | `"TOKEN_CLASS"`         |
| 用户定义类型  | `TOKEN_STRUCT`        | `struct`                 | `"TOKEN_STRUCT"`        |
| 用户定义类型  | `TOKEN_UNION`         | `union`                  | `"TOKEN_UNION"`         |
| 用户定义类型  | `TOKEN_ENUM`          | `enum`                   | `"TOKEN_ENUM"`          |
| 继承与访问控制 | `TOKEN_VIRTUAL`       | `virtual`                | `"TOKEN_VIRTUAL"`       |
| 继承与访问控制 | `TOKEN_COLON`         | `:`                      | `"TOKEN_COLON"`         |
| 继承与访问控制 | `TOKEN_PUBLIC`        | `public`                 | `"TOKEN_PUBLIC"`        |
| 继承与访问控制 | `TOKEN_PRIVATE`       | `private`                | `"TOKEN_PRIVATE"`       |
| 继承与访问控制 | `TOKEN_PROTECTED`     | `protected`              | `"TOKEN_PROTECTED"`     |
| 字面量和名字  | `TOKEN_IDENTIFIER`    | `lexer.identifier_str()` | `"TOKEN_IDENTIFIER"`    |
| 字面量和名字  | `TOKEN_NUMBER`        | `lexer.num_val()`        | `"TOKEN_NUMBER"`        |
| 字面量和名字  | `TOKEN_STRING`        | `lexer.string_val()`     | `"TOKEN_STRING"`        |
| 分隔符     | `TOKEN_SEMICOLON`     | `;`                      | `"TOKEN_SEMICOLON"`     |
| 分隔符     | `TOKEN_LEFT_PAREN`    | `(`                      | `"TOKEN_LEFT_PAREN"`    |
| 分隔符     | `TOKEN_RIGHT_PAREN`   | `)`                      | `"TOKEN_RIGHT_PAREN"`   |
| 分隔符     | `TOKEN_LEFT_BRACE`    | `{`                      | `"TOKEN_LEFT_BRACE"`    |
| 分隔符     | `TOKEN_RIGHT_BRACE`   | `}`                      | `"TOKEN_RIGHT_BRACE"`   |
| 分隔符     | `TOKEN_COMMA`         | `,`                      | `"TOKEN_COMMA"`         |
| 分隔符     | `TOKEN_LEFT_BRACKET`  | `[`                      | `"TOKEN_LEFT_BRACKET"`  |
| 分隔符     | `TOKEN_RIGHT_BRACKET` | `]`                      | `"TOKEN_RIGHT_BRACKET"` |
| 运算符     | `TOKEN_EQUAL`         | `=`                      | `"TOKEN_EQUAL"`         |
| 运算符     | `TOKEN_PLUS`          | `+`                      | `"TOKEN_PLUS"`          |
| 运算符     | `TOKEN_MINUS`         | `-`                      | `"TOKEN_MINUS"`         |
| 运算符     | `TOKEN_MULTIPLY`      | `*`                      | `"TOKEN_MULTIPLY"`      |
| 运算符     | `TOKEN_DIVIDE`        | `/`                      | `"TOKEN_DIVIDE"`        |
| 运算符     | `TOKEN_NOT`           | `!`                      | `"TOKEN_NOT"`           |
| 运算符     | `TOKEN_ADDRESS`       | `&`                      | `"TOKEN_ADDRESS"`       |
| 运算符     | `TOKEN_DEREFERENCE`   | `*`，当前定义了但词法器不直接返回       | `"TOKEN_DEREFERENCE"`   |
| 运算符     | `TOKEN_INCREMENT`     | `++`                     | `"TOKEN_INCREMENT"`     |
| 运算符     | `TOKEN_DECREMENT`     | `--`                     | `"TOKEN_DECREMENT"`     |
| 运算符     | `TOKEN_LESS`          | `<`                      | `"TOKEN_LESS"`          |
| 运算符     | `TOKEN_GREATER`       | `>`                      | `"TOKEN_GREATER"`       |
| 运算符     | `TOKEN_LESS_EQUAL`    | `<=`                     | `"TOKEN_LESS_EQUAL"`    |
| 运算符     | `TOKEN_GREATER_EQUAL` | `>=`                     | `"TOKEN_GREATER_EQUAL"` |
| 运算符     | `TOKEN_EQUAL_EQUAL`   | ==                       | `"TOKEN_EQUAL_EQUAL"`   |
| 运算符     | `TOKEN_NOT_EQUAL`     | `!=`                     | `"TOKEN_NOT_EQUAL"`     |
| 运算符     | `TOKEN_DOT`           | `.`                      | `"TOKEN_DOT"`           |
| 运算符     | `TOKEN_ARROW`         | `->`                     | `"TOKEN_ARROW"`         |

一个容易误解的点：`TOKEN_DEREFERENCE` 已经定义了，但当前词法器仍然把 `*` 统一吐成 `TOKEN_MULTIPLY`，再由解析器在一元上下文里把它当成解引用处理。也就是说，`*` 的语义是后置分流的。

### 2.2 `ASTNodeKind`

`ASTNodeKind` 定义在 `AST.hpp`，它给每个 AST 节点一个稳定身份。  
这个枚举主要被三处使用：

1. `getKindName()` 输出可读名字。
2. `ast::summarizeNode()` 生成单行摘要。
3. `ast::forEachChild()` 定义树的边关系。

它的节点可以按类别理解。右侧字符串是 `getASTNodeKindName()` 输出到 AST dump 里的名字。

| 类别 | 枚举项 | dump 字符串 |
| --- | --- | --- |
| 表达式 | `NumberExpr` | `"NumberExprAST"` |
| 表达式 | `StringExpr` | `"StringExprAST"` |
| 表达式 | `InitializerListExpr` | `"InitializerListExprAST"` |
| 表达式 | `VariableExpr` | `"VariableExprAST"` |
| 表达式 | `MemberAccessExpr` | `"MemberAccessExprAST"` |
| 表达式 | `ArraySubscriptExpr` | `"ArraySubscriptExprAST"` |
| 表达式 | `BinaryExpr` | `"BinaryExprAST"` |
| 表达式 | `UnaryExpr` | `"UnaryExprAST"` |
| 表达式 | `CallExpr` | `"CallExprAST"` |
| 表达式 | `MemberCallExpr` | `"MemberCallExprAST"` |
| 表达式 | `IfExpr` | `"IfExprAST"` |
| 表达式 | `AssignmentExpr` | `"AssignmentExprAST"` |
| 表达式 | `MemberAssignmentExpr` | `"MemberAssignmentExprAST"` |
| 表达式 | `ArrayAssignmentExpr` | `"ArrayAssignmentExprAST"` |
| 语句 | `ExprStmt` | `"ExprStmtAST"` |
| 语句 | `VarDeclStmt` | `"VarDeclStmtAST"` |
| 语句 | `DeclGroupStmt` | `"DeclGroupStmtAST"` |
| 语句 | `IfStmt` | `"IfStmtAST"` |
| 语句 | `ReturnStmt` | `"ReturnStmtAST"` |
| 语句 | `BlockStmt` | `"BlockStmtAST"` |
| 语句 | `ForStmt` | `"ForStmtAST"` |
| 语句 | `WhileStmt` | `"WhileStmtAST"` |
| 语句 | `BreakStmt` | `"BreakStmtAST"` |
| 语句 | `ContinueStmt` | `"ContinueStmtAST"` |
| 声明 | `FieldDecl` | `"FieldDeclAST"` |
| 声明 | `MethodDecl` | `"MethodDeclAST"` |
| 声明 | `ClassDecl` | `"ClassDeclAST"` |
| 声明 | `StructDecl` | `"StructDeclAST"` |
| 声明 | `UnionDecl` | `"UnionDeclAST"` |
| 声明 | `EnumItem` | `"EnumItemAST"` |
| 声明 | `EnumDecl` | `"EnumDeclAST"` |
| 声明 | `Prototype` | `"PrototypeAST"` |
| 声明 | `FunctionDef` | `"FunctionDefAST"` |
| 声明 | `TranslationUnit` | `"TranslationUnitAST"` |

这里的 AST 不是纯语法树，而是带语义信息的树。比如：

- `MemberAccessExprAST` 里会直接存 `RecordType` 和 `MemberType`
- `MemberCallExprAST` 里会直接存 `OwnerClass`、`MangledName`、`ReturnType`
- `ArraySubscriptExprAST` 会存 `ElementType`

这让后续代码生成不用再回头做一遍完整名字解析。

### 2.3 `AccessLevel`

`AccessLevel` 表示类继承时的访问控制：

| 枚举项 | `accessLevelName()` 字符串 | 含义 |
| --- | --- | --- |
| `PUBLIC` | `"public"` | 公有继承 |
| `PRIVATE` | `"private"` | 私有继承 |
| `PROTECTED` | `"protected"` | 保护继承 |

它出现在 `BaseClassInfo` 里，用来记录 `class Derived : public Base` 这种关系。

### 2.4 `SymbolType`

`SymbolType` 在 `Parser/SymbolTable.hpp` 中定义，表示一个名字到底是啥：

| 枚举项 | `getSymbolTypeName()` 字符串 | 含义 |
| --- | --- | --- |
| `VARIABLE` | `"variable"` | 变量 |
| `FUNCTION` | `"function"` | 函数 |
| `CLASS` | `"class"` | 类名 |
| `STRUCT` | `"struct"` | 结构体名 |
| `UNION` | `"union"` | 联合体名 |
| `ENUM` | `"enum"` | 枚举名 |

`SymbolTable` 用它决定查找、插入和类型兼容规则。

### 2.5 `PhaseOutcome`

`PhaseOutcome` 在 `main.cpp` 中用来控制流水线：

`PhaseOutcome` 目前没有专门的 stringify 函数，下面的字符串是文档和阅读代码时使用的直接对应名。

| 枚举项 | 对应字符串 | 含义 |
| --- | --- | --- |
| `Continue` | `"Continue"` | 继续下一阶段 |
| `Stop` | `"Stop"` | 当前阶段正常提前结束 |
| `Error` | `"Error"` | 当前阶段失败 |

它主要服务于 `--dump-ast-only`、`--dump-ir-only` 这类 inspection 模式。

## 3. 核心数据结构

### 3.1 `Lexer`

`Lexer` 是一个按需扫描的游标对象，不是一次性吐出完整 token 数组。

| 成员 | 作用 |
| --- | --- |
| `source_` | 完整源码缓冲区 |
| `line_` | 当前行快照，便于报错和调试 |
| `last_char_` | 当前尚未分类的字符 |
| `pos_` | 下一个要读取的位置 |
| `line_no_` / `column_no_` | 当前扫描位置 |
| `token_line_` / `token_column_` | 最近 token 的起始位置 |
| `identifier_str_` | 标识符/关键字文本缓存 |
| `num_val_` | 数字 token 的值缓存 |
| `string_val_` | 字符串 token 的值缓存 |

核心接口很少：

- `gettok()` 取下一个 token
- `peek(index)` 前瞻字符
- `advance()` 消费字符并维护行列号
- `identifier_str()`、`num_val()`、`string_val()` 读取最近 token 的附带值

`gettok()` 的顺序也很固定：

1. 跳过空白并更新行信息
2. 识别标识符和关键字
3. 识别数字和单独的 `.`
4. 识别字符串字面量和转义
5. 识别注释、分隔符、运算符
6. 兜底返回原始 ASCII 字符

### 3.2 AST 的骨架

所有节点都继承自 `NodeAST`。

```text
NodeAST
  -> ExprAST
  -> StmtAST
  -> FieldDeclAST
  -> MethodDeclAST
  -> ClassDeclAST
  -> StructDeclAST
  -> UnionDeclAST
  -> EnumItemAST
  -> EnumDeclAST
  -> PrototypeAST
  -> FunctionDefAST
  -> TranslationUnitAST
```

#### 表达式节点

| 节点 | 核心字段 | 含义 |
| --- | --- | --- |
| `NumberExprAST` | `double Value` | 数字字面量 |
| `StringExprAST` | `string Value` | 字符串字面量 |
| `InitializerListExprAST` | `vector<unique_ptr<ExprAST>> Elements` | `{...}` 初始化列表 |
| `VariableExprAST` | `string Name` | 变量引用 |
| `MemberAccessExprAST` | `Base`、`RecordType`、`MemberName`、`MemberType` | 成员访问 |
| `ArraySubscriptExprAST` | `Base`、`Index`、`ElementType` | 数组/指针下标 |
| `BinaryExprAST` | `Op`、`LHS`、`RHS` | 二元表达式 |
| `UnaryExprAST` | `Op`、`Operand` | 一元表达式 |
| `CallExprAST` | `Callee`、`Args` | 普通函数调用 |
| `MemberCallExprAST` | `Object`、`RecordType`、`OwnerClass`、`MethodName`、`MangledName`、`ReturnType`、`IsVirtual`、`Args` | 成员函数调用 |
| `IfExprAST` | `Cond`、`Then`、`Else` | 三元表达式风格节点 |
| `AssignmentExprAST` | `VarName`、`Value` | 普通变量赋值 |
| `MemberAssignmentExprAST` | `Target`、`Value` | 成员赋值 |
| `ArrayAssignmentExprAST` | `Target`、`Value` | 数组元素赋值 |

#### 语句节点

| 节点 | 核心字段 | 含义 |
| --- | --- | --- |
| `ExprStmtAST` | `Expression` | 表达式语句 |
| `VarDeclStmtAST` | `VarType`、`VarName`、`InitExpr` | 变量声明 |
| `DeclGroupStmtAST` | `Declarations` | 同一条声明拆成多个节点，例如 `int a, b, c;` |
| `IfStmtAST` | `Cond`、`Then`、`Else` | if/else 语句 |
| `ReturnStmtAST` | `ReturnValue` | return 语句 |
| `BlockStmtAST` | `Statements` | 代码块 |
| `ForStmtAST` | `Init`、`Cond`、`Incr`、`Body` | for 循环 |
| `WhileStmtAST` | `Cond`、`Body` | while 循环 |
| `BreakStmtAST` | 无 | break |
| `ContinueStmtAST` | 无 | continue |

#### 顶层声明节点

| 节点 | 核心字段 | 含义 |
| --- | --- | --- |
| `FieldDeclAST` | `FieldType`、`FieldName` | 记录字段 |
| `MethodDeclAST` | `ReturnType`、`MethodName`、`Parameters`、`IsVirtual`、`IsPureVirtual`、`Body` | 记录方法 |
| `ClassDeclAST` | `ClassName`、`BaseClasses`、`Fields`、`Methods` | 类声明 |
| `StructDeclAST` | `StructName`、`Fields` | 结构体声明 |
| `UnionDeclAST` | `UnionName`、`Fields` | 联合体声明 |
| `EnumItemAST` | `Name`、`Value`、`HasValue` | 枚举项 |
| `EnumDeclAST` | `EnumName`、`Items` | 枚举声明 |
| `PrototypeAST` | `Name`、`ReturnType`、`Args` | 函数原型 |
| `FunctionDefAST` | `Proto`、`Body` | 函数定义 |
| `TranslationUnitAST` | `TopLevelNodes` | 整个源文件的根节点 |

### 3.3 `BaseClassInfo`

`BaseClassInfo` 用来记录类继承关系：

| 字段 | 含义 |
| --- | --- |
| `BaseClassName` | 基类名 |
| `Access` | 继承访问级别 |

例如：

```cpp
class Derived : public Base, private Impl { ... };
```

会对应两个 `BaseClassInfo`。

### 3.4 `ParameterInfo`

函数和方法参数统一用：

| 字段 | 含义 |
| --- | --- |
| `type` | 参数类型字符串 |
| `name` | 参数名 |

这里的类型字符串不是单独的 `Type` 类，而是项目里最重要的约定之一。  
常见写法有：

- `int`
- `const char*`
- `MyClass*`
- `int[4]`
- `int[2][3]`
- `int[4]*` 这种“数组参数退化后的指针形式”

### 3.5 `MethodInfo`

`MethodInfo` 更偏“调用目标”：

| 字段 | 含义 |
| --- | --- |
| `ownerClass` | 真正定义该方法实现的类 |
| `methodName` | 方法名 |
| `returnType` | 返回类型 |
| `parameters` | 参数列表 |
| `mangledName` | 供 CodeGen 使用的重命名结果 |
| `isVirtual` | 是否虚函数 |
| `isPureVirtual` | 是否纯虚函数 |

### 3.6 `VirtualMethodInfo`

`VirtualMethodInfo` 更偏“虚函数槽位信息”：

| 字段 | 含义 |
| --- | --- |
| `methodName` | 方法名 |
| `returnType` | 返回类型 |
| `parameters` | 参数列表 |
| `vtableIndex` | 逻辑虚表槽位，当前默认先记成 `-1` |
| `isPureVirtual` | 是否纯虚函数 |

### 3.7 `ClassInheritanceInfo`

```text
ClassInheritanceInfo
  ├─ baseClasses: vector<string>
  └─ virtualMethods: map<string, VirtualMethodInfo>
```

它挂在 `SymbolInfo::inheritanceInfo` 上，只对 `CLASS` 类型符号有效。  
它负责记录：

- 直接基类列表
- 逻辑虚函数表

### 3.8 `SymbolInfo`

`SymbolInfo` 是符号表里最核心的数据块。

| 字段 | 适用对象 | 说明 |
| --- | --- | --- |
| `symbolType` | 所有符号 | 变量、函数、类、结构体、联合体、枚举 |
| `type` | 所有符号 | 变量类型、函数返回类型、类型名本身 |
| `fields` | class/struct/union | 字段表 |
| `methods` | class | 方法表 |
| `parameters` | function | 函数参数 |
| `inheritanceInfo` | class | 继承和虚函数信息 |

这个结构显式实现了拷贝和移动语义，因为里面有 `unique_ptr<ClassInheritanceInfo>`，但 `map` 里的值又需要可以复制。

### 3.9 `ScopeFrame`

`SymbolTable` 内部不是直接放一张总表，而是放作用域栈：

| 字段 | 含义 |
| --- | --- |
| `symbols` | 当前作用域的名字表 |
| `label` | 调试标签，例如 `global`、`function:main`、`class:Point`、`block` |
| `id` | 稳定编号，便于事件日志引用 |

### 3.10 `SymbolTableEvent`

这个结构只服务调试和快照，不参与语义判断。

| 字段 | 含义 |
| --- | --- |
| `index` | 事件序号 |
| `action` | 动作名，例如 `enter_scope`、`declare_variable` |
| `scopePath` | 事件发生时的作用域栈路径 |
| `name` | 相关名字 |
| `detail` | 额外说明 |

## 4. Parser 自己记住了什么

`Parser` 的状态不多，但都很关键：

| 成员 | 含义 |
| --- | --- |
| `lexer` | 词法器引用 |
| `current_token` | 当前前瞻 token |
| `current_type` | `ParseType()` 解析出来的类型名 |
| `sym_table` | 解析期符号表 |
| `current_function_return_type` | 当前函数返回类型，用于 `return` 校验 |
| `current_class_name` | 当前正在解析的类名，用于方法体里的 `this` 和成员查找 |
| `had_error` | `ParseProgram()` 的聚合错误标志 |

这里有个很重要的设计：类型不是单独对象，而是字符串。  
所以 `Parser`、`SymbolTable`、AST、CodeGen 之间都共享一套约定好的类型文本，例如 `const char*`、`int[4]`、`MyClass*`。

## 5. 执行流程，按代码走

### 5.1 入口在 `main.cpp`

真正跑前端的函数是 `runFrontendPhase()`，不是单独的 `Parser::Run()`。  
`main.cpp` 的顺序大概是：

```text
readSourceFile
  -> buildArtifactLayout
  -> runFrontendPhase
      -> source 快照
      -> token 快照
      -> Lexer / Parser / ParseProgram
      -> AST 快照
      -> SymbolTable 快照
      -> inspection-only 时提前结束
```

`runFrontendPhase()` 里会先把源码和 token dump 写到 `artifacts/<源文件名>/...`，然后再真正解析。

### 5.2 `Lexer::gettok()` 的执行顺序

词法器不是把整份源码一次性切好，而是边读边吐 token。

1. 跳过空白
2. 识别关键字和标识符
3. 识别数字和字符串
4. 识别注释
5. 识别符号和运算符
6. 兜底返回 ASCII 字符

它还会记录每个 token 的位置，因此 token dump 里能看到 `@line:column`。

### 5.3 `ParseProgram()` 是真正的 AST 构建入口

`ParseProgram()` 会先 `getNextToken()`，然后循环到 `TOKEN_EOF`。

顶层分派顺序是固定的：

```text
class / struct / union / enum
  -> ParseClassDeclaration / ParseStructDeclaration / ParseUnionDeclaration / ParseEnumDeclaration
类型名
  -> 继续看下一个 token
  -> '(' 说明是函数定义
  -> 其他情况说明是全局变量声明
```

如果解析成功，就把节点塞进 `TranslationUnitAST::TopLevelNodes`。  
如果某个顶层节点失败，`had_error` 会被置位，最后 `ParseProgram()` 返回 `nullptr`。

### 5.4 语句是怎么分流的

`ParseStatement()` 先吃关键字，再做回溯判定。

顺序如下：

1. `return` -> `ParseReturn()`
2. `if` -> `ParseIfStatement()`
3. `for` -> `ParseForStatement()`
4. `while` -> `ParseWhileStatement()`
5. `break` / `continue`
6. `{ ... }` -> `ParseBlockStatement()`
7. 尝试把当前开头当成类型，若成功则是局部变量声明
8. 否则恢复现场，按表达式语句处理

这一步的关键点是“先试声明，再退回表达式”。  
这也是为什么 `current_token` 和 `current_type` 都要被保存和恢复。

### 5.5 表达式怎么组出来

表达式路径是：

```text
ParseExpression
  -> ParsePrimary
  -> ParseBinaryOpRHS
```

`ParsePrimary()` 先抓最小单元：

- 一元运算
- 标识符
- 数字
- 字符串
- 括号表达式

然后 `ParseBinaryOpRHS()` 用 precedence climbing 把二元表达式拼起来。

优先级大致是：

| 运算符 | 优先级 |
| --- | --- |
| `=` | 5 |
| `==`、`!=` | 10 |
| `<`、`>`、`<=`、`>=` | 15 |
| `+`、`-` | 20 |
| `*`、`/` | 40 |

赋值是右结合，所以 `a = b = c` 会被正确归成链式赋值。

### 5.6 `ParsePostfixExpr()` 负责“后缀链”

这个函数会在已有表达式外面不断套壳，所以：

- `a.b`
- `a->b`
- `a[i]`
- `a.b()[i]`

都可以从左到右自然长出来。

它做的事也很语义化：

- `.` 或 `->` 先查字段或方法
- `->` 会先重写成 `(*p).x` 的思路
- `[...]` 只允许数组或指针类型
- 成员函数调用和字段访问会分成两个不同节点

### 5.7 类型解析怎么跑

`ParseType()` 的顺序是：

1. 先看有没有 `const`
2. 再识别基础类型 `int`、`float`、`double`、`char`、`void`
3. 再识别 `struct`、`class`、`union`、`enum` 这类 tagged 类型
4. 再识别普通用户定义类型
5. 最后吃掉一个或多个 `*`

最终结果会回写成字符串，比如：

- `int`
- `const char*`
- `MyClass**`

这套设计让 AST 和符号表都能直接拿同一个类型串做判断。

### 5.8 数组和初始化器怎么处理

数组不是单独的类型对象，而是直接编码进字符串：

- `int[4]`
- `int[2][3]`
- `char[]`

`ParseOptionalArraySpecifier()` 会把维度接到类型后面。  
`ParseVarDeclSuffix()` 还支持：

- 多声明：`int a, b, c;`
- 初始化：`int a = 1;`
- 数组初始化：`int a[3] = {1, 2, 3};`
- 字符串初始化：`char s[] = "abc";`

如果是参数里的数组，`ParseArgumentList()` 会把它规范成“数组退化后的指针”形式，保留内层维度，去掉最外层 unsized 维度，再补一个 `*`。

### 5.9 类、结构体、联合体和枚举怎么进来

#### `class`

`ParseClassDeclaration()` 会：

1. 先把类名注册到符号表
2. 解析继承列表和访问控制
3. 进入类作用域
4. 解析字段和方法
5. 退出类作用域
6. 把字段和方法挂到 `ClassDeclAST`

方法体在更晚的时候单独解析，会进入自己的方法作用域，并注入：

- `this`
- 继承来的字段
- 形参

#### `struct` / `union`

流程更简单：

1. 注册类型名
2. 进入成员作用域
3. 解析字段
4. 退出作用域
5. 把字段挂到 AST 和符号表

#### `enum`

`ParseEnumDeclaration()` 会顺着花括号读每一项，支持显式赋值：

```cpp
enum Color { Red = 1, Green, Blue };
```

默认值会自动递增。  
枚举名会在解析完主体后再注册进符号表。

### 5.10 符号表在执行流里扮演什么角色

`SymbolTable` 不只是“记名字”，它在前端里还负责：

- 词法作用域管理
- 函数签名记录
- 类字段和方法记录
- 继承链查找
- 虚函数信息记录
- 类型兼容性判断

它的查找策略是从内到外找：

```text
当前作用域 -> 父作用域 -> 全局作用域
```

`findSymbol()` 就是这么做的。  
而 `addVariable()`、`addFunction()`、`addUserDefinedType()` 都只检查“当前作用域”是否重名，因此外层同名变量可以被内层遮蔽。

### 5.11 `return`、`if`、`for`、`while` 的语义检查

- `return` 会检查当前函数返回类型
- `if` 会先解析条件，再解析 then/else
- `for` 会把初始化语句所在的作用域延续到循环体
- `while` 先解析条件，再解析循环体

这些语义都不是只看 token 完事，而是会结合符号表和 `InferExprType()` 做检查。

## 6. 这套前端最值得记住的几条约定

1. **类型用字符串表示**，不是单独的 `Type` 类。
2. **AST 是语法树，也是语义树**，很多节点已经带了解析结果。
3. **作用域由 Parser 显式管理**，不是 AST 自动推出来的。
4. **符号表既管名字也管关系**，包括继承、虚函数、类型兼容。
5. **真正的前端入口是 `ParseProgram()`**，不是 `Parser::Run()`。
6. **inspection 模式会提前停**，但前端阶段仍然会把快照写出来。

## 7. 一个小例子，顺着执行看

```cpp
class Point {
    int x;
    int y;
    int sum() { return x + y; }
};

int main() {
    Point p;
    return p.sum();
}
```

它在前端里的大致过程是：

1. `Lexer` 把 `class`、`Point`、`int`、`return`、`p`、`.`、`sum`、`(`、`)` 等 token 一个个吐出来。
2. `ParseProgram()` 先看到 `class`，进入 `ParseClassDeclaration()`。
3. 类名 `Point` 先登记进符号表，再进入类作用域解析字段和方法。
4. `sum()` 的方法体进入独立方法作用域，`this` 和字段 `x`、`y` 都能直接查到。
5. 回到顶层后，`main()` 被解析成 `FunctionDefAST`。
6. `return p.sum();` 会先走 `ParsePostfixExpr()`，识别为成员函数调用，再从符号表里查方法信息，最后生成带返回类型和 mangled 名的 `MemberCallExprAST`。
7. `TranslationUnitAST` 里最终会装下这个文件的所有顶层节点。

## 8. 调试时最有用的几个输出

- `dumpTokensToString()`：看 token 是否切对了
- `ast::dumpToString()`：看 AST 是否长对了
- `SymbolTable::dumpActiveScopesToString()`：看当前仍然活着的名字
- `SymbolTable::dumpEventLogToString()`：看作用域和声明的历史轨迹

如果你想顺着代码读，最建议先看这四个文件：

- `Lexer/Lexer.hpp`
- `Lexer/Lexer.cpp`
- `Parser/Parser.hpp`
- `Parser/Parser.cpp`

然后再回头看 `AST.hpp` 和 `Parser/SymbolTable.hpp`，会很顺。
