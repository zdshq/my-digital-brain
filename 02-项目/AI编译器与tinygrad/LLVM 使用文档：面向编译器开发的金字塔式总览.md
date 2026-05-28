# LLVM 使用文档：面向编译器开发的金字塔式总览

这篇文档不是“LLVM 命令速查”，而是**站在“我要用 LLVM 开发一个编译器”这个目标上**，从上到下建立一套稳定、严谨、可落地的心智模型。

如果只用一句话概括本文的核心观点，那就是：

> LLVM 最适合承担你编译器的中后端。你真正要做的，不是背几条命令，而是先搞清楚源语言语义该如何分层、如何降低到 LLVM IR、如何保证 IR 正确，再谈优化和代码生成。

如果按“金字塔”来读，可以这样理解：

```mermaid
flowchart TD
    L1["第 1 层：LLVM 在整个编译器中的位置"]
    L2["第 2 层：编译器边界与职责划分"]
    L3["第 3 层：LLVM 的核心对象模型"]
    L4["第 4 层：LLVM IR 的语义地基"]
    L5["第 5 层：源语言到 LLVM IR 的 lowering"]
    L6["第 6 层：Pass、Verifier 与后端"]
    L7["第 7 层：开发一个编译器的推荐路线"]
    L1 --> L2 --> L3 --> L4 --> L5 --> L6 --> L7
```

你可以按自己的目标来读：

1. 如果你还在判断“我的编译器该不该用 LLVM”，重点看第 1 层和第 2 层。
2. 如果你准备开始写 IR 生成器，重点看第 3 层到第 5 层。
3. 如果你已经能生成 IR，开始关心优化、验证和目标代码，重点看第 6 层。
4. 如果你准备真的做一个 toy compiler 或中小型语言实现，直接看第 7 层。

> 注：本文会保留少量必要命令，但命令不再是主线。主线是“面向编译器开发的结构化理解”。

---

## 第 1 层：LLVM 在整个编译器中的位置

先把最重要的边界说清楚：

> LLVM 不是“整个编译器”，而是一套非常强的中后端基础设施。

一个完整编译器通常至少包含这些阶段：

```mermaid
flowchart LR
    A["源码"] --> B["词法/语法分析"]
    B --> C["AST"]
    C --> D["语义分析 / 类型检查 / 名字解析"]
    D --> E["语言内部表示"]
    E --> F["LLVM IR"]
    F --> G["优化"]
    G --> H["目标代码生成"]
    H --> I["链接 / 可执行文件"]
```

其中：

- `词法分析 / 语法分析`：通常不是 LLVM 负责。
- `AST`：通常不是 LLVM 负责。
- `名字解析 / 符号表 / 类型系统 / 泛型实例化 / 闭包捕获 / 生命周期规则`：通常不是 LLVM 负责。
- `LLVM IR 构建 / IR 优化 / 目标机器代码生成`：这是 LLVM 的强项。

### 1.1 LLVM 最擅长什么

LLVM 最擅长的，不是帮你“理解你的语言”，而是帮你：

- 表达低到中层的程序语义
- 在 SSA IR 上做分析和优化
- 为多种目标架构生成高质量机器码
- 复用成熟的寄存器分配、指令选择、调度、目标 ABI 处理能力

### 1.2 LLVM 不替你决定什么

如果你要开发一个编译器，下面这些事情通常还是你自己决定：

- 你的语言有哪些语义规则
- 变量是值语义还是引用语义
- 是否有 GC、RC、borrow checking 或手动内存管理
- 异常、协程、闭包、泛型、多态如何实现
- 运行时边界是什么
- ABI、对象模型、名称修饰规则是什么

### 1.3 什么时候 LLVM 很合适

LLVM 很适合这些场景：

- 你的语言最终能稳定地降低为命令式、显式控制流、显式内存行为的 IR
- 你希望快速获得多平台代码生成能力
- 你不想自己从零写寄存器分配器和后端
- 你的语言最终要落到 CPU 机器码

### 1.4 什么时候不要一上来就把全部语义塞进 LLVM IR

如果你的语言语义非常高层，比如：

- 高层张量图
- 复杂多阶段宏系统
- 强依赖所有权 / 借用 / 区域分析的语义
- 大量高级代数结构或 DSL 结构

那通常更合理的做法是：

> 先有你自己的高层 IR，再把它 lowering 到 LLVM IR。

LLVM IR 很强，但它不是“万能高层 IR”。

---

## 第 2 层：编译器开发时，先划清三个边界

在真正写代码之前，建议你先把三个边界画清楚：

1. 源语言语义边界
2. LLVM IR 边界
3. 运行时边界

### 2.1 源语言语义边界

这一层回答的问题是：

- 这个语法结构在语言层面到底是什么意思？
- 变量作用域、可变性、类型规则是什么？
- `if`、`while`、函数、闭包、对象、异常这些构造在语言里到底承诺了什么行为？

如果这层没定义清楚，你后面生成出来的 LLVM IR 只能是“碰巧能跑”的代码，而不是“语义稳定”的编译器。

### 2.2 LLVM IR 边界

这一层回答的问题是：

- 语言语义在 lowering 后，应该如何变成 LLVM 可表达的结构？
- 哪些信息保留在 IR 里，哪些提前消解？
- 哪些高层语义要拆成控制流、内存对象和运行时调用？

例如：

- 可变局部变量，通常会变成 `alloca + load/store` 或 SSA 值 + `phi`
- 数组边界检查，可能变成分支 + trap / runtime 调用
- 闭包，可能变成环境对象 + 函数指针
- 动态派发，可能变成 vtable 加间接调用

### 2.3 运行时边界

这一层回答的问题是：

- 堆分配谁负责
- 引用计数 / 垃圾回收谁负责
- 异常展开谁负责
- 字符串、数组、对象、map 这些高层对象的实际布局是什么
- 线程、协程、调度器、栈切换在哪里做

很多新手在这里会踩一个大坑：

> 误以为“LLVM 能生成机器码”就等于“LLVM 能直接承接我的全部语言运行时”。

其实不是。  
LLVM 更像一台高质量“代码生成发动机”，不是你语言的完整操作系统。

---

## 第 3 层：LLVM 的核心对象模型

如果你打算真的写前端、写 IR 生成器，下面这几个对象必须非常熟：

- `LLVMContext`
- `Module`
- `Function`
- `BasicBlock`
- `Instruction`
- `Type`
- `Value`
- `User`
- `Use`

### 3.1 先看层级关系

```mermaid
flowchart TD
    M["Module"]
    F["Function"]
    B["BasicBlock"]
    I["Instruction"]
    V["Value"]
    U["User"]
    Use["Use"]
    M --> F --> B --> I
    I --> U --> V
    U --> Use
    Use --> V
```

这张图的核心意思是：

- 一个 `Module` 里有很多 `Function`
- 一个 `Function` 里有很多 `BasicBlock`
- 一个 `BasicBlock` 里有很多 `Instruction`
- `Instruction` 既是 `User`，也是 `Value`
- `Use` 用来连接“某个 User 的某个操作数位置”和“某个 Value”

### 3.2 `Module`

`Module` 是顶层容器。你可以把它理解成“一个编译单元的 LLVM IR 世界”。

它通常承载：

- 函数定义与声明
- 全局变量
- 全局常量
- 目标相关信息，如 `target triple`
- 数据布局信息，如 `datalayout`

### 3.3 `Function`

`Function` 表示函数。

它包含：

- 返回类型
- 参数列表
- 调用约定
- 属性
- 函数体中的 basic blocks

### 3.4 `BasicBlock`

`BasicBlock` 是 LLVM 控制流图里的基本节点。

一个 basic block 里：

- 指令线性排列
- 中间不能从外部跳进来
- 中间不能无条件“裂开”出去
- 最后必须以 terminator 结束，例如 `ret`、`br`、`switch`

这是一个非常关键的不变量：

> 每个基本块都必须以 terminator 结束。

### 3.5 `Instruction`

`Instruction` 是 IR 中最具体的执行单元。

例如：

- `add`
- `sub`
- `icmp`
- `load`
- `store`
- `call`
- `br`
- `ret`
- `phi`

站在编译器实现者角度，一条指令通常同时扮演两个角色：

1. 它使用别的值作为输入
2. 它自己又产生一个新的值供别人使用

### 3.6 `Value`、`User`、`Use`

这三个概念是 LLVM IR 数据流维护的核心。

更准确的关系是：

```cpp
class Value;
class User : public Value;
class Instruction : public User;
class Use;
```

含义如下：

- `Value`：可被当作值使用的东西
- `User`：会使用别的值的东西
- `Instruction`：最常见的一类 `User`
- `Use`：连接“某个 User 的某个操作数槽位”和“某个 Value”的边

如果你想更细地看这层结构，可以继续读：

- [[LLVM Phi 节点、SSA 与 Def-Use、UseList 数据结构详解]]

### 3.7 `Type`

LLVM IR 是强类型的。

常见类型有：

- `i1`、`i8`、`i32`、`i64`
- `float`、`double`
- `ptr`
- 数组、结构体、向量类型

这意味着你在 lowering 时要时刻明确：

- 这个值的类型是什么
- 这次操作期望的类型是什么
- 是不是需要显式的转换或扩展

很多前端 bug，本质上不是“逻辑写错”，而是 lowering 时把类型边界处理得不严谨。

### 3.8 `IRBuilder`：真正把语义落成 IR 的工具

如果你开始实现前端，最常用的 LLVM API 之一通常不是优化器，而是 `IRBuilder`。

你可以把它理解成：

> 一个带着“当前插入点”的 IR 构造器。

它的职责通常是：

- 在当前 basic block 中追加指令
- 构造算术、比较、调用、分支、返回等常见指令
- 管理当前 insertion point

对编译器开发者来说，这里有三个实践上非常关键的点：

1. `IRBuilder` 只负责“落笔写 IR”，不负责替你做语义决策。
2. 你必须时刻知道 builder 当前在给哪个 basic block 写指令。
3. 一个 block 一旦已经有 terminator，就不能继续往后追加普通指令。

### 3.9 再往下一层：常用 LLVM 类的“内部结构”和“运行机制”

上面第 3 层讲的是“对象模型的名字和层级关系”。  
但如果你真的要长期写编译器，仅仅知道 `Module -> Function -> BasicBlock -> Instruction` 还不够。

你还需要知道两件事：

1. 这些类内部大致装了什么。
2. 它们在“构建 IR、维护引用、替换值、维护名字、组织 CFG”时到底怎么协作。

先说一个阅读原则：

> 不同 LLVM 版本的私有字段、位域细节和辅助类会有变化，但核心组织方式非常稳定。下面介绍的是“长期稳定的结构骨架”，而不是死记某个版本的每个私有成员名。

如果从实现视角看，LLVM IR 这一层其实可以拆成三套同时运转的系统：

1. **容器系统**：`Module -> Function -> BasicBlock -> Instruction`
2. **数据流系统**：`Value <- Use -> User`
3. **唯一化与上下文系统**：`LLVMContext -> Type / Constant / Metadata kind / Diagnostic`

这三套系统一起工作，才构成了真正可维护的 LLVM IR 世界。

### 3.10 `LLVMContext`：不是“可选背景板”，而是整套 IR 的全局宿主

很多人第一次使用 LLVM 时，只把 `LLVMContext` 当成“构造函数要传的一个对象”。  
但从内部结构看，它承担的角色远比这个重。

概念上，`LLVMContext` 是下面这些“全局共享状态”的宿主：

- 类型唯一化表
- 常量唯一化表
- metadata kind ID
- operand bundle tag
- 同步域（sync scope）ID
- 诊断处理器
- remark streamer
- 一部分调试信息和上下文级缓存

从实现风格上，它通常长这样：

```cpp
class LLVMContext {
    LLVMContextImpl *pImpl;
};
```

也就是说，公开类本身很薄，真正复杂的数据大多藏在 `LLVMContextImpl` 里。

这带来几个非常重要的运行机制结论：

1. **类型和常量不是“随便 new 一个”**  
   你调用 `Type::getInt32Ty(Ctx)`、`ConstantInt::get(...)` 这类工厂接口时，本质上是在向这个 context 请求一个已经唯一化的对象。

2. **同一个 context 内，很多对象可以直接用指针判等**  
   因为相同语义的类型/常量通常被唯一化复用，所以“相等”常常退化成“地址相同”。

3. **context 是线程边界的重要单位**  
   LLVM 明确强调 `LLVMContext` 本身不提供通用锁语义。实践上，通常是一条编译线程对应一个 context，避免跨线程并发改同一套 IR 状态。

4. **诊断和 remark 也是 context 级别配置**  
   这就是为什么很多错误、优化备注、调试输出最终会经过 context 挂接的 handler 体系。

从编译器前端的角度，你可以把 `LLVMContext` 理解成：

> “一个 LLVM IR 世界的总后台”，类型系统、常量池、metadata 命名空间和诊断总线都挂在这里。

### 3.11 `Type`、`FunctionType`、`StructType`：LLVM 类型系统为什么能高效

LLVM 的 `Type` 有几个非常关键的内部性质：

- **不可变**
- **上下文内唯一化**
- **很多比较可以退化为指针比较**

`Type` 这个基类内部并不大，但非常关键：

- 它持有 `LLVMContext &`
- 持有一个 `TypeID`
- 持有一小段 `SubclassData`
- 持有 `NumContainedTys`
- 持有 `ContainedTys`

这说明 LLVM 类型系统的设计重点不是“运行时多态很花哨”，而是：

> 用一个紧凑的公共头部，承载所有派生类型的公共查询逻辑，再让派生类复用 `ContainedTys` 表达子类型关系。

例如：

- `FunctionType` 的 `ContainedTys[0]` 通常是返回类型，后面跟参数类型
- `StructType` 的 `ContainedTys` 是字段类型列表
- `ArrayType` 的 `ContainedTys` 记录元素类型
- `PointerType` 也属于派生类型体系的一部分

#### 为什么 `Type` 设计成不可变

这是 LLVM 中极其关键的一个设计决策。

如果类型对象可变，会出现很多灾难：

- 已经挂到成千上万个 `Value` 上的类型可能被中途改坏
- 哈希唯一化表无法稳定工作
- 优化和分析缓存会瞬间失效

因此 LLVM 的做法是：

> 类型一旦创建，就不再修改；需要“另一个类型”，就再请求一个新类型对象。

#### `FunctionType` 的运行机制

`FunctionType` 的职责只是描述“函数签名”，并不等于函数本体。

它关心的是：

- 返回类型
- 参数类型数组
- 是否 `vararg`

真正的 `Function` 是一个 `GlobalObject`，而它本身这个 `Value` 的类型，实际上是“指向 `FunctionType` 所描述函数实体的指针语义”。

这也是为什么在理解 LLVM 时要把这两层分开：

- `FunctionType`：签名
- `Function`：模块级全局对象，带链接属性、函数体、属性、名字等

#### `StructType` 的运行机制

`StructType` 还有一个经常被忽视但非常关键的区分：

- **literal struct**
- **identified struct**

这背后的运行机制是：

- literal struct 按结构唯一化
- identified struct 通过 context 里的名字系统管理，可以先声明成 opaque，再补 body

这对前端做递归类型、前置声明、对象布局设计都非常重要。

### 3.12 `Value` / `User` / `Use`：LLVM IR 数据流图的核心机械结构

如果只学 API，不看这三者的内部关系，就很难真正理解 LLVM 为什么能够高效支持：

- def-use 遍历
- RAUW（`replaceAllUsesWith`）
- DCE
- SSA 变换
- 常量传播
- 指令重写

先看最重要的一句话：

> `Value` 是“被使用的对象”，`User` 是“使用别人的对象”，`Use` 是“连接两者的边”。

#### `Value` 的内部关注点

`Value` 内部通常至少管理这些核心状态：

- `Type *VTy`
- `Use *UseList`
- 子类 ID
- 名字与 metadata 相关标志
- 一部分给派生类复用的位域空间

这说明 `Value` 的核心职责不是“保存计算逻辑”，而是：

1. 记住自己的类型
2. 记住“谁在使用我”
3. 为上层提供统一的名字、metadata、RAUW、遍历能力

这也是为什么 `Instruction`、`Argument`、`BasicBlock`、`Function`、`Constant` 都是 `Value`。

#### `User` 的内部关注点

`User` 继承自 `Value`，重点增加的是“操作数管理能力”。

它关心的是：

- 操作数个数
- 操作数数组在哪里
- 是内联 co-allocate 还是 hung-off uses

换句话说，`User` 的本质是：

> 一个“带操作数槽位的 Value”。

例如：

- `add %a, %b` 是 `User`
- `call @foo(x, y)` 是 `User`
- 常量数组、常量结构体也可能是 `User`

LLVM 在这里用了非常重视内存布局的设计：

- 固定操作数数量的对象，很多时候把 `Use` 数组和对象本体一起分配
- 可变数量操作数的对象，可以把 `Use` 挂到外部区域

这能显著降低频繁小对象分配带来的成本。

#### `Use` 的内部关注点

`Use` 是 LLVM IR 里最值得反复体会的结构之一。

从常见实现看，它至少会维护：

- 当前指向的 `Value *Val`
- 指向下一条 use 的 `Next`
- 维护 use-list 链接的 `Prev`
- 所属 `User *Parent`

因此 `Use` 不是“一个普通指针”，而是：

> 一个双向可导航的边对象。

你既可以从 `User` 这边顺着操作数槽位走到 `Value`，也可以从 `Value` 这边顺着 use-list 找到所有用户。

#### 为什么 LLVM 不直接用 `Value*` 数组当操作数

因为那样虽然“看起来简单”，但会失去两个关键能力：

1. 很难高效维护反向 use-list
2. 很难把“替换一个值的所有使用点”做成底层原语

而有了 `Use`，很多经典变换就变得机械而稳定：

```cpp
oldValue->replaceAllUsesWith(newValue);
```

这句看起来简单，但底层本质上是在遍历 `oldValue` 的 use-list，把每条边改接到 `newValue` 上。

#### RAUW 为什么是 LLVM 的基础设施级能力

`replaceAllUsesWith` 之所以如此核心，是因为 LLVM 的大量优化和规范化变换都在做类似动作：

- 用常量替换表达式结果
- 用更简洁的指令替换旧指令
- 用折叠后的地址替换旧地址计算
- 删除中间层包装值

如果没有稳定的 use-list 机制，这些操作会变得又慢又脆弱。

所以从编译器实现者角度，真正应该记住的不是某个 API 名字，而是：

> LLVM 把“值的拥有关系”和“值的使用关系”分开建模，并把“使用关系”显式化成 `Use`。

### 3.13 `Module`：顶层容器其实比“装函数的袋子”复杂得多

`Module` 是 IR 的顶层容器，但它并不只是一个 `vector<Function*>`。

从内部组织看，`Module` 通常同时维护：

- `LLVMContext &Context`
- 全局变量列表
- 函数列表
- alias 列表
- ifunc 列表
- named metadata 列表
- `ValueSymbolTable`
- `Comdat` 符号表
- `ModuleID`
- `SourceFileName`
- `TargetTriple`
- `DataLayout`
- 可选的 `Materializer`

这意味着 `Module` 真正承担的是：

1. IR 顶层命名空间
2. 目标相关全局配置容器
3. 所有全局对象的父节点
4. 某些延迟加载 / materialization 的边界

#### `Module` 为什么需要自己的符号表

因为模块级名字空间里会放这些东西：

- 函数名
- 全局变量名
- alias 名
- ifunc 名

这些对象不仅需要可查找，还必须维护命名唯一性。  
这就是 `ValueSymbolTable` 和 `SymbolTableListTraits` 发挥作用的地方。

#### `Module` 的运行机制

`Module` 最值得理解的运行机制有三个：

1. **插入即挂接父子关系**  
   当 `Function` / `GlobalVariable` 插入 module 的相应列表时，父指针、符号表、名字唯一性都会一起被维护。

2. **目标信息在 module 级别统一设置**  
   `target triple` 和 `DataLayout` 不属于某条指令，而属于整个模块。  
   这决定了类型大小、对齐、ABI、地址空间等很多后续行为。

3. **可能支持懒 materialization**  
   一些 bitcode 读取场景下，模块里的某些全局对象并不是一开始就完全展开，只有访问时才 materialize。

这也是为什么 `Value` 相关接口里会出现 `materialized_use_*` 这一类 API 语义。

### 3.14 `Function`：函数对象内部真正装的是什么

`Function` 不是“函数体字符串”，也不是“AST 节点”。

它是一个模块级全局对象，因此它继承链大致是：

```cpp
Value
  -> Constant
    -> GlobalValue
      -> GlobalObject
        -> Function
```

这个继承链非常值得品，因为它揭示了 LLVM 的一个重要设计选择：

> 函数在 IR 里首先是“一个可被引用的全局地址常量”，其次才是“带 body 的可执行实体”。

从内部结构看，`Function` 往往会维护：

- `BasicBlockList`
- `Argument *Arguments`
- `NumArgs`
- 函数级 `ValueSymbolTable`
- `AttributeList`
- 调用约定等位域信息

#### 为什么 `Function` 自己还要有符号表

因为函数内部也有一个独立命名空间，需要为这些对象维护名字：

- 参数
- basic block
- 有名字的 instruction

所以 LLVM 不是只在 `Module` 级别有符号表，而是：

- `Module` 管全局名字
- `Function` 管函数内部名字

#### 参数为什么可能是 lazy 的

现代 LLVM 的 `Function` 对参数列表会做按需构建优化。  
也就是说，参数数组不一定在函数对象创建时就立刻完全构建。

这样做的原因很现实：

- 很多场景只需要函数声明，不需要逐个操作参数对象
- 节省内存和初始化成本

所以你在头文件里会看到类似 `BuildLazyArguments()` 这样的机制。

#### `Function` 的运行机制

从运行角度，它至少有四条关键机制：

1. **签名来自 `FunctionType`**  
   返回类型、参数类型、可变参数信息都在类型对象里，而不散落在函数体中。

2. **函数体是 basic block 的 intrusive list**
   这意味着 block 的插入、移动、删除都能保持较低开销，同时自动联动函数级符号表与父指针关系。

3. **函数属性是独立结构**
   例如 `noreturn`、`readonly`、参数属性、返回属性，不是“糊在字符串里”，而是结构化属性系统。

4. **函数本身仍然是一个 `Value`**
   所以它可以作为 `call` 的 callee，也能被常量表达式或全局初始化器引用。

### 3.15 `BasicBlock`：CFG 节点，同时也是一个 `label` 值

`BasicBlock` 有一个很容易被忽视但非常重要的特点：

> 它既是 CFG 节点，也是 `Value`。

这是因为分支指令、`switch`、`indirectbr` 等都要“引用一个块”。  
在 LLVM 里，这种“被引用的块”并不是裸标签字符串，而是一个真正的 `Value`，其类型是 `label`。

从内部结构看，`BasicBlock` 典型上会维护：

- `InstList`
- `Function *Parent`

注意这里有一个很关键的点：

> `BasicBlock` 自己通常不显式维护完整的 predecessor 数组。

它的前驱和后继关系主要来自 terminator 指令里的操作数引用关系。

这意味着：

- 后继信息存在于 block 末尾 terminator 中
- 前驱信息往往通过扫描 use / CFG helper 推导

这正是 LLVM 风格：  
**尽量不重复存一份容易失真的结构，而是让 CFG 关系由 IR 本身推导出来。**

#### `BasicBlock` 为什么允许暂时不合法

`BasicBlock` 的头文件会明确说明：

> LLVM 允许在“构造或编辑中间态”存在暂时不完美的 block，但 verifier 会要求最终 IR 必须合法。

例如这些中间状态在构建期可能短暂出现：

- 还没补 terminator
- `phi` 还没补齐 incoming
- 还没把某条指令插入最终位置

这给前端和优化器带来了很大灵活性，但前提是你最后要调用 verifier。

#### `BasicBlock` 的运行机制

从前端 lowering 视角，它最重要的运行机制有三个：

1. **它是指令链表容器**
   插入点、遍历顺序、终结点检查都在这里发生。

2. **它是 CFG 的节点**
   条件跳转、循环、异常边都是通过块与 terminator 连接。

3. **它是 `phi` 语义的坐标系**
   `phi` 不是说“从 then 来就取 x”，而是说“从某个前驱 basic block 来就取对应值”。

### 3.16 `Instruction`：既是值、又是用户、还是链表节点

`Instruction` 是 LLVM IR 最有代表性的“多重身份对象”。

它同时是：

- `Value`
- `User`
- `ilist_node_with_parent<Instruction, BasicBlock>`

从内部结构看，常见成员包括：

- `BasicBlock *Parent`
- `DebugLoc`
- 用于局部顺序比较的 `Order`
- 从 `User` 继承来的操作数数组机制

这带来一个非常漂亮的设计结果：

1. 它可以产生结果值  
   例如 `%x = add ...`

2. 它可以引用别的值  
   例如 `add` 使用 `%a` 和 `%b`

3. 它可以稳定地挂在 block 里按顺序排列  
   于是就有了“程序顺序”和“数据流”两套结构同时存在

#### `PHINode` 为什么特别能体现 LLVM 的内部设计

`PHINode` 是理解 LLVM 内部结构时非常值得单独点出来的一类 `Instruction`。

它特殊在于：

- 它仍然是 `Instruction`
- 它仍然是 `User`
- 但它除了 incoming value 之外，还要并行维护 incoming block

也就是说，`phi` 节点内部不是单纯“有几个值操作数”这么简单，而是：

> 它要同时维护“值列表”和“前驱块列表”的对应关系。

这也解释了几个现象为什么在 LLVM 中如此重要：

- `phi` 必须位于 basic block 顶部
- `phi` 的 incoming block 数量必须和 incoming value 数量对应
- CFG 改写之后，经常要同步修补 `phi`

从编译器实现角度看，`PHINode` 是一个非常典型的例子：

> LLVM 不是把 SSA 当成“打印时的语法糖”，而是真的把控制流汇合关系编码进了 IR 节点内部结构。

#### 为什么 `Instruction` 要缓存顺序

LLVM 里像“同一个 basic block 内谁在谁前面”这种问题非常常见。  
如果每次都线性扫描，代价会很高。

所以你会看到诸如 `comesBefore()` 和局部顺序缓存机制。  
这本质上是在为：

- 局部支配判断
- 指令移动
- peephole 优化
- 调试与验证

提供低成本支持。

#### `Instruction` 的运行机制

理解 `Instruction`，最重要的是同时记住两条边：

1. **容器边**：它属于哪个 `BasicBlock`
2. **数据流边**：它使用哪些 `Value`，又被谁使用

例如一条 `icmp`：

- 在块内顺序上，它位于某条 `br` 前
- 在数据流上，它的结果会被 `br` 使用

LLVM 的很多分析与优化，正是在同时利用这两套关系。

### 3.17 `Constant` / `GlobalValue` / `GlobalObject` / `GlobalVariable`

这一组类非常容易被初学者混在一起，但它们分层其实很清楚。

#### `Constant`

`Constant` 的关键性质是：

- 运行时不可变
- 结构等价时通常共享同一个对象
- 也是 `User`

最后这一点很容易被忽略。  
例如常量数组、常量结构体、常量表达式本身也会“使用”别的常量，所以它们同样需要 operand 机制。

因此 `Constant` 不是“一个字面量小盒子”，而是 LLVM 常量图的一部分。

#### `GlobalValue`

`GlobalValue` 的角色是：

> 所有“可定义在模块顶层、可被全局命名和链接”的对象基类。

它通常维护这些关键信息：

- `ValueType`
- linkage
- visibility
- DLL storage class
- thread local 模式
- `Module *Parent`
- 一部分全局对象公共位域

也就是说，`GlobalValue` 这一层主要关心的不是“内容”，而是：

- 这个东西怎么参与链接
- 对外可见性如何
- 在模块里归谁管

#### `GlobalObject`

`GlobalObject` 再往下一层，增加的是“独立可布局对象”的共同属性，例如：

- 对齐
- section
- comdat
- metadata

它统一了：

- 函数
- 全局变量

这正好对应目标文件层面真正会落地成对象的那类实体。

#### `GlobalVariable`

`GlobalVariable` 最值得掌握的内部事实是：

> 它把 initializer 当成操作数管理。

也就是说，全局变量不是“单独有个 initializer 字段随便放着”，而是沿用了 `User` 的 operand 机制。  
典型实现里，它为 initializer 预留一个 operand 槽位。

这带来几个很好的性质：

- 初始化器仍然进入统一的 use-def 体系
- 可以统一做替换、遍历、删除引用
- 全局对象与常量图保持一致的组织方式

因此这些接口才会成立：

- `hasInitializer()`
- `getInitializer()`
- `setInitializer()`

#### 全局变量的运行机制

全局变量从 IR 到目标文件的大致过程是：

1. `Module` 持有 `GlobalVariable`
2. `GlobalVariable` 持有类型、链接信息、可选 initializer
3. initializer 必须是 `Constant`
4. 后端依据 linkage、section、alignment、TLS 模式等信息，把它放进目标文件的合适区段

这也是为什么你做前端时必须提前想清楚：

- 这个全局对象是不是常量
- 初始化器是不是编译期常量
- 它是否需要运行时初始化逻辑

### 3.18 `IRBuilder`：它内部真正保存的不是“聪明”，而是“位置”

上面第 3.8 节说 `IRBuilder` 是最常用工具。  
如果再往内部看，它真正的核心状态其实很少：

- 当前 `BasicBlock *BB`
- 当前插入迭代器 `InsertPt`
- `LLVMContext &`
- 一个常量折叠器 `Folder`
- 一个插入策略 `Inserter`
- 待复制 metadata
- fast math / constrained FP 配置
- 默认 operand bundles

这说明 `IRBuilder` 的本质并不是“替你理解语义”，而是：

> “在某个位置，按一套当前配置，构造并插入 IR 节点。”

#### `IRBuilder` 的几个常被低估的运行机制

1. **插入点是 builder 的灵魂**
   `SetInsertPoint` 决定新指令挂到哪里。  
   如果插入点不对，IR 语义往往整体错位。

2. **常量可能不会真的生成 instruction**
   `IRBuilder::Insert(Constant*)` 是 no-op。  
   也就是说，有些“创建结果”其实只是常量折叠后的 `Constant`，并没有新指令落地。

3. **builder 会复制一部分元数据和调试位置信息**
   所以 builder 不只是“new 一条指令”，它还承担一部分“让新 IR 保持上下文属性”的职责。

4. **builder 本身不做 CFG 合法性承诺**
   它能帮你插指令，但不会替你保证：
   - block 最终一定有 terminator
   - `phi` incoming 一定补齐
   - 支配关系一定成立

这些仍然是前端/优化器和 verifier 的责任。

### 3.19 `SymbolTableList` 和 `ValueSymbolTable`：LLVM 名字系统是怎么自动维护的

很多人会觉得 LLVM 的命名系统“好像挺自动的”，比如：

- 给 instruction 设置名字后，函数里就能查到
- 把 basic block 插入函数后，名字冲突会自动调整
- 把全局对象插入模块后，模块级符号表会同步更新

这背后靠的不是魔法，而是两套基础设施：

- `ValueSymbolTable`
- `SymbolTableListTraits`

`ValueSymbolTable` 本质上就是名字到 `Value*` 的映射，但它额外负责：

- 保证名字唯一
- 冲突时自动重命名
- 配合 `Value::setName()` 更新表项

而 `SymbolTableList` / `SymbolTableListTraits` 则负责：

> 当节点插入或移出链表时，自动同步父指针和对应作用域内的符号表。

所以当你做这些动作时：

- 把 `Instruction` 插入 `BasicBlock`
- 把 `BasicBlock` 插入 `Function`
- 把 `Function` 插入 `Module`

不仅链表顺序变了，名字系统也在同步更新。

这正是 LLVM “对象结构”和“命名系统”紧耦合但又不混乱的关键。

### 3.20 一张图把这些类的内部协作串起来

你可以把 LLVM IR 常用类的运行方式压缩成下面这张图：

```mermaid
flowchart TD
    Ctx["LLVMContext\n唯一化表 / metadata / diagnostic"]
    Ty["Type / FunctionType / StructType\n不可变、context 内唯一化"]
    Mod["Module\n全局容器 + target triple + datalayout + symtab"]
    Fn["Function\n参数/属性/基本块/函数级符号表"]
    BB["BasicBlock\n指令链表容器 + CFG 节点"]
    Inst["Instruction\nValue + User + block 内节点"]
    Val["Value\n类型 + use-list"]
    Use["Use\n连接 User 与 Value"]
    GV["GlobalVariable\nGlobalObject + initializer"]
    B["IRBuilder\n插入点驱动构造器"]

    Ctx --> Ty
    Ctx --> Mod
    Ty --> Val
    Mod --> Fn
    Mod --> GV
    Fn --> BB
    BB --> Inst
    Inst --> Use
    Use --> Val
    B --> BB
    B --> Inst
```

如果把它翻译成一句更适合编译器开发者记忆的话，就是：

> `LLVMContext` 提供全局唯一化和上下文；`Module/Function/BasicBlock/Instruction` 提供程序结构；`Value/User/Use` 提供 def-use 图；`IRBuilder` 负责在正确的位置把这些对象连起来。

当你真正理解了这一层，再去看：

- 为什么 verifier 能发现那么多错误
- 为什么 RAUW 如此重要
- 为什么 LLVM 喜欢 intrusive list
- 为什么类型和常量总是工厂创建

很多设计就会突然变得非常自然。

---

## 第 4 层：LLVM IR 的语义地基

真正开始写编译器前，你要先接受一个事实：

> LLVM IR 不是“长得像汇编”的文本，它有自己非常严格的语义不变量。

### 4.1 SSA：每个名字只定义一次

LLVM IR 的局部值遵循 SSA。

例如：

```llvm
%x = add i32 %a, %b
%y = mul i32 %x, 2
```

SSA 的好处不是“好看”，而是：

- 定义唯一
- 数据依赖显式
- 许多分析和优化更容易做

### 4.2 `phi`：控制流汇合点的值选择

如果一个逻辑变量来自多个前驱路径，就需要 `phi`：

```llvm
merge:
  %v = phi i32 [ 1, %then ], [ 2, %else ]
```

### 4.3 显式控制流

LLVM IR 不会替你“脑补”控制流。

你必须显式创建：

- 条件分支
- 无条件跳转
- 循环头
- 循环体
- 退出块

### 4.4 显式内存语义

LLVM IR 里的变量不是自动分成“源码变量”和“寄存器变量”的。

你需要主动决定：

- 这个东西是 SSA 值
- 还是内存对象
- 如果是内存对象，在哪里 `alloca`
- 什么时候 `load`
- 什么时候 `store`

这里其实有两条路线：

1. 直接生成 SSA 风格的 IR
2. 先生成 `alloca/load/store` 风格 IR，再让 `mem2reg` 做提升

### 4.5 一个严谨前端必须维护的 IR 不变量

你写前端时，至少要确保这些事始终成立：

- 每个值的类型正确。
- 每个 basic block 最终都有 terminator。
- 分支目标 basic block 属于当前函数。
- 一个值在使用前必须可达且定义有效。
- `phi` 的 incoming value 类型与结果类型一致。
- `phi` 的 incoming block 应与前驱边语义一致。
- `load/store/call` 的操作数类型和地址空间正确。

### 4.6 一个需要提前知道的严谨性提醒

如果你要真正开发编译器，迟早会遇到这些 LLVM 语义细节：

- `undef`
- `poison`
- UB
- `nuw/nsw`
- `inbounds`
- `volatile`
- 原子语义

写前端时，宁可保守，也不要轻易给自己并不完全确定的语义承诺。

---

## 第 5 层：源语言构造如何一步一步 lowering 到 LLVM IR

这一层才是真正面向“我要写编译器”的核心。

### 5.1 字面量与纯表达式

最简单的 lowering 是纯表达式：

```text
1 + 2 * 3
```

IR 思路：

1. 先构造子表达式值
2. 再把子表达式作为父表达式操作数
3. 每一步都产生新 SSA 值

### 5.2 局部变量：先决定你走哪条路线

#### 路线 A：Memory-first

先把可变局部变量降成：

- `alloca`
- `store`
- `load`

例如：

```text
let mut x = 1;
x = x + 1;
return x;
```

初始 lowering 可以是：

```llvm
%x.addr = alloca i32
store i32 1, ptr %x.addr
%x0 = load i32, ptr %x.addr
%x1 = add i32 %x0, 1
store i32 %x1, ptr %x.addr
%x2 = load i32, ptr %x.addr
ret i32 %x2
```

然后再让 `mem2reg` 帮你提升成更干净的 SSA。

> 局部栈变量对应的 `alloca` 通常尽量放在函数入口块。

#### 路线 B：SSA-first

前端直接自己维护版本和 `phi`，一步到位构造 SSA IR。

这条路线更“正宗”，但实现难度明显更高，尤其是：

- 分支
- 循环
- 作用域合流
- 可变变量版本跟踪

两条路线在“局部环境”的实现方式上通常也会不同：

- `memory-first`：局部环境更适合维护“变量名 -> 地址（alloca）”
- `SSA-first`：局部环境更适合维护“变量名 -> 当前 SSA 值”

### 5.3 对第一次写编译器的人，我更推荐哪条路线

> 第一个可工作的编译器，优先走 `memory-first`，把语义做对，再用 `mem2reg` 获得 SSA。

### 5.4 `if / else` 的 lowering

源语言：

```text
fn abs_plus_one(x: i32) -> i32 {
  let y;
  if x < 0 {
    y = -x;
  } else {
    y = x;
  }
  return y + 1;
}
```

先不要急着想 `phi`，先看 CFG：

```mermaid
flowchart TD
    Entry --> Cond
    Cond -->|true| Then
    Cond -->|false| Else
    Then --> Merge
    Else --> Merge
    Merge --> Ret
```

#### Memory-first lowering 思路

1. 入口块里给 `y` 分配栈槽。
2. 计算条件 `x < 0`。
3. 根据条件跳到 `then` 或 `else`。
4. `then` 里把 `-x` 存到 `y`。
5. `else` 里把 `x` 存到 `y`。
6. 在 `merge` 里 `load y`，再 `+ 1`，最后返回。

#### SSA-first lowering 思路

1. 入口块计算条件。
2. 分别在 `then` 和 `else` 中得到两个 SSA 值。
3. 在 `merge` 块创建 `phi` 合并两个值。
4. 用合并后的 SSA 值继续计算。

核心 IR 大致像这样：

```llvm
entry:
  %cond = icmp slt i32 %x, 0
  br i1 %cond, label %then, label %else

then:
  %neg = sub i32 0, %x
  br label %merge

else:
  br label %merge

merge:
  %y = phi i32 [ %neg, %then ], [ %x, %else ]
  %retv = add i32 %y, 1
  ret i32 %retv
```

从实现角度看，这通常对应四个步骤：

1. 先创建 `then`、`else`、`merge` 三个 basic block。
2. 在条件块末尾显式创建条件跳转。
3. 在两个分支块末尾都跳回 `merge`。
4. 把 builder 的插入点切到 `merge`，再创建 `phi` 和后续指令。

### 5.5 `while` / `for` 的 lowering

循环一般至少要拆出三个块：

- `loop.header`
- `loop.body`
- `loop.exit`

如果是 SSA-first，循环变量往往在 header 上用 `phi` 表达：

```llvm
loop.header:
  %i = phi i32 [ 0, %entry ], [ %i.next, %loop.body ]
  %cond = icmp slt i32 %i, 10
  br i1 %cond, label %loop.body, label %loop.exit

loop.body:
  %i.next = add i32 %i, 1
  br label %loop.header
```

### 5.6 函数调用的 lowering

函数调用要决定的不是“能不能 call”，而是：

- 被调函数签名是什么
- 参数怎么转换
- 返回值怎么接
- 调用约定是什么
- 是否需要 runtime 包装

### 5.7 高层构造不要直接“想当然映射”

例如这些构造都不该一上来就“一条 LLVM 指令解决”：

- 对象系统
- 闭包
- 泛型
- 异常
- GC 对象
- 协程

更稳的做法通常是：

1. 先做语言内部降级
2. 变成更接近显式控制流 / 显式数据布局 / 显式 runtime 调用的形式
3. 再 lowering 到 LLVM IR

---

## 第 6 层：Pass、Verifier 与后端到底扮演什么角色

### 6.1 Verifier：它不是可选工具，而是前端开发的护栏

> 每次关键 lowering 完成都验证 IR。

Verifier 会帮你抓这些问题：

- 类型不匹配
- `phi` 不合法
- block 缺 terminator
- use/def 关系不合法
- CFG 结构错误

### 6.2 Pass：优化器不是魔法，是一组阶段化变换

你要非常明确地区分三件事：

1. 语义正确性
2. IR 规范化
3. 性能优化

其中优先级永远是：

> 正确性 > 可验证性 > 可优化性

### 6.3 `mem2reg` 的真正意义

对编译器开发者来说，`mem2reg` 是一个非常重要的桥。

它的价值不只是“去掉 alloca”，而是：

- 让你可以先用更容易实现的 memory-style 前端
- 再自动得到更接近 SSA 的形式

### 6.4 后端并不关心你的 AST，它只关心合法 IR

后端真正关心的是：

- 操作类型
- 控制流
- 数据布局
- target triple
- ABI
- 调用约定

### 6.5 `target triple` 和 `datalayout`

你在 IR 顶部经常会看到：

```llvm
target triple = "x86_64-pc-linux-gnu"
target datalayout = "..."
```

这两者分别决定：

- 目标平台是谁
- 数据如何布局和对齐

---

## 第 7 层：开发一个编译器的推荐路线

### 7.1 第一步：先冻结语言语义

在写任何 LLVM 代码之前，先明确：

- 有哪些类型
- 有哪些表达式
- 有哪些语句
- 变量是否可变
- 作用域规则是什么
- 返回值规则是什么

### 7.2 第二步：做 AST 和语义分析闭环

先把这些做好：

- AST
- 作用域
- 符号表
- 类型检查
- 名字解析

> 在进入 LLVM lowering 之前，语言语义已经基本闭合。

这一步最好至少有两类测试：

- 语义正确的程序，应该顺利通过分析。
- 语义错误的程序，应该在进入 LLVM 之前就被拒绝。

### 7.3 第三步：先实现 memory-first 的 IR 生成器

对于第一个版本，建议策略非常明确：

1. 局部可变变量先生成 `alloca`
2. 读变量时 `load`
3. 写变量时 `store`
4. `if / while` 先正确拆 block
5. 所有 block 保证 terminator 正确
6. 每个函数生成后立刻 verifier

> 先生成语义正确、结构合法、可持续调试的 IR。

这一阶段建议你同时维护两张最小环境表：

- `全局环境`：函数声明、全局符号、运行时入口
- `局部环境`：当前作用域的局部绑定

其中：

- `memory-first` 的局部环境通常记录“名字到地址”
- `SSA-first` 的局部环境通常记录“名字到当前值版本”

### 7.4 第四步：再引入 `mem2reg`

当 memory-first 路线稳定后，再引入：

- `mem2reg`
- `instcombine`
- 简单的优化 pipeline

### 7.5 第五步：再考虑 SSA-first

只有当你下面这些都稳定之后，再考虑手工直接生成 SSA：

- `if / else` 正确
- 循环 CFG 正确
- 作用域合流规则清楚
- 变量生命周期模型清楚

### 7.6 第六步：建立“每层都有可观察产物”的调试链

建议你让每一层都可 dump：

- AST
- 语义分析结果
- 你的高层 IR（如果有）
- 初始 LLVM IR
- `mem2reg` 之后的 IR
- 优化后的 IR
- 最终汇编

### 7.7 第七步：把测试重心放在“语义例子”而不是“命令能跑”

真正有价值的测试，不是某条命令成功执行，而是：

- `if/else` 是否正确
- 嵌套作用域是否正确
- 循环是否正确
- 递归函数是否正确
- 边界情况是否正确

---

## 一个完整例子：从源语言到 CFG，再到 `phi`

### 例子源码

```text
fn max_plus_one(a: i32, b: i32) -> i32 {
  let m;
  if a > b {
    m = a;
  } else {
    m = b;
  }
  return m + 1;
}
```

### 第一步：语言层语义

- 比较 `a` 和 `b`
- 取较大者赋给 `m`
- 返回 `m + 1`

### 第二步：CFG 结构

```mermaid
flowchart TD
    Entry --> Cond
    Cond -->|a > b| Then
    Cond -->|else| Else
    Then --> Merge
    Else --> Merge
    Merge --> Ret
```

### 第三步：memory-first lowering

```llvm
define i32 @max_plus_one(i32 %a, i32 %b) {
entry:
  %m.addr = alloca i32
  %cond = icmp sgt i32 %a, %b
  br i1 %cond, label %then, label %else

then:
  store i32 %a, ptr %m.addr
  br label %merge

else:
  store i32 %b, ptr %m.addr
  br label %merge

merge:
  %m = load i32, ptr %m.addr
  %retv = add i32 %m, 1
  ret i32 %retv
}
```

### 第四步：理解它为什么还能变成 SSA

```llvm
define i32 @max_plus_one(i32 %a, i32 %b) {
entry:
  %cond = icmp sgt i32 %a, %b
  br i1 %cond, label %then, label %else

then:
  br label %merge

else:
  br label %merge

merge:
  %m = phi i32 [ %a, %then ], [ %b, %else ]
  %retv = add i32 %m, 1
  ret i32 %retv
}
```

这也是为什么我建议：

> 第一个编译器版本先 memory-first，再逐步理解 SSA-first。

---

## 常见误区

- LLVM IR 不等于你的语言 IR。
- 优化器不会帮你修语义错误。
- 只要 IR 能打印出来，不等于 lowering 正确。
- LLVM 不负责你语言的全部运行时。
- 会敲命令不等于会用 LLVM 开发编译器。

---

## 附录：面向前端开发最常用的 LLVM API

前面的正文主要在建立心智模型。  
但如果你真的开始写一个 LLVM 前端，很快就会遇到另一个问题：

> “概念我懂了，但真正下手写代码时，到底最常用哪些函数？”

这一节就是补这块短板。  
它不是 LLVM 全量 API 手册，而是**面向编译器前端 / lowering / IR 生成**时最常用、最值得优先掌握的一组函数。

建议你把这一节当成：

- 第一次写代码时的“路线图”
- 忘记某个 API 时的“速查表”
- 理解对象模型之后的“落地接口层”

### A. 先记住一条最小闭环

如果把一个最小 LLVM IR 生成过程压缩成几步，通常会是：

1. 创建 `LLVMContext`
2. 创建 `Module`
3. 准备常用 `Type`
4. 构造 `FunctionType`
5. 创建 `Function`
6. 创建入口 `BasicBlock`
7. 让 `IRBuilder` 指向入口块
8. 生成若干 `Instruction`
9. 调用 `verifyFunction` / `verifyModule`
10. `print` 出 IR

最小示意代码通常长这样：

```cpp
llvm::LLVMContext ctx;
llvm::Module module("demo", ctx);
llvm::IRBuilder<> builder(ctx);

llvm::Type *i32 = llvm::Type::getInt32Ty(ctx);
llvm::FunctionType *fnTy =
    llvm::FunctionType::get(i32, {i32, i32}, false);

llvm::Function *fn = llvm::Function::Create(
    fnTy,
    llvm::GlobalValue::ExternalLinkage,
    "add2",
    module
);

llvm::BasicBlock *entry = llvm::BasicBlock::Create(ctx, "entry", fn);
builder.SetInsertPoint(entry);

llvm::Value *a = fn->getArg(0);
llvm::Value *b = fn->getArg(1);
llvm::Value *sum = builder.CreateAdd(a, b, "sum");
builder.CreateRet(sum);

llvm::verifyFunction(*fn);
llvm::verifyModule(module);
module.print(llvm::outs(), nullptr);
```

如果你只想先掌握“一条能走通的主线”，就先把上面这几类 API 学会。

### B. `LLVMContext` / `Module`：建世界、挂顶层对象、查全局名字

这一组函数回答的是：

> “这个 IR 世界怎么创建？函数和全局对象挂在哪里？怎么声明运行时函数？”

#### 最常用函数

- `LLVMContext ctx;`
  创建 LLVM IR 的上下文宿主。类型唯一化、常量唯一化、metadata kind 等都挂在这里。

- `Module module("name", ctx);`
  创建一个顶层模块容器。

- `module.setTargetTriple("x86_64-pc-linux-gnu");`
  设定目标平台。

- `module.setDataLayout(dl);`
  设定数据布局。通常来自 `TargetMachine`。

- `module.getOrInsertFunction(name, functionType);`
  这是写前端时非常常用的函数。  
  典型用途：
  - 声明运行时函数
  - 声明内建函数
  - 声明稍后会由别的模块提供实现的外部函数

- `module.getFunction("foo");`
  按名字查找已经存在的函数。

- `module.getGlobalVariable("g");`
  按名字查找全局变量。

- `module.getNamedValue("name");`
  泛型地按名字查找一个全局级 `GlobalValue`。

- `module.print(outs(), nullptr);`
  把整个 module 打印成文本 IR。

- `module.dump();`
  调试时直接打印到标准错误。

#### 什么时候最常用

- 编译单元启动时创建 `Module`
- 初始化运行时函数声明时调用 `getOrInsertFunction`
- 生成结束后调用 `print`
- 调试“我到底生成了什么 IR”时调用 `dump`

#### 最常见搭配

```cpp
auto callee = module.getOrInsertFunction("putint", putintTy);
builder.CreateCall(callee, {value});
```

这个模式几乎是“前端调用运行时函数”的标准写法。

### C. `Type` / `FunctionType` / `StructType` / 常量：把语义变成 LLVM 类型和值

这一组函数回答的是：

> “我要在 LLVM 里表达 `int`、函数签名、结构体、数组、空指针、整数常量，该怎么写？”

#### 最常用类型函数

- `Type::getVoidTy(ctx)`
- `Type::getInt1Ty(ctx)`
- `Type::getInt8Ty(ctx)`
- `Type::getInt32Ty(ctx)`
- `Type::getInt64Ty(ctx)`
- `Type::getFloatTy(ctx)`
- `Type::getDoubleTy(ctx)`

这些基本上就是你最先会反复用到的原始类型工厂。

#### 复合类型最常用函数

- `FunctionType::get(retTy, paramTys, isVarArg)`
  构造函数签名。创建 `Function` 前几乎一定先写它。

- `PointerType::get(elemTy, addrSpace)`
  构造指针类型。

- `StructType::create(ctx, "Name")`
  创建 identified struct，适合递归类型、前向声明、对象模型。

- `StructType::get(ctx, fieldTypes, isPacked)`
  创建 literal struct。

- `ArrayType::get(elemTy, count)`
  构造数组类型。

#### 常量最常用函数

- `ConstantInt::get(i32Ty, 42)`
  构造整数常量。

- `ConstantInt::getSigned(i32Ty, -1)`
  构造有符号整型常量。

- `ConstantInt::getBool(ctx, true)`
  构造布尔常量。

- `ConstantFP::get(doubleTy, 3.14)`
  构造浮点常量。

- `Constant::getNullValue(ty)`
  构造某个类型的零值 / null 值。

#### 什么时候最常用

- 初始化符号表时准备基础类型
- 创建函数前构造 `FunctionType`
- 创建结构体 / 对象布局时构造 `StructType`
- 写表达式 lowering 时构造字面量常量
- 创建全局变量初始化器时构造常量初始化值

#### 一个简单例子

```cpp
llvm::Type *i32 = llvm::Type::getInt32Ty(ctx);
llvm::Type *voidTy = llvm::Type::getVoidTy(ctx);

llvm::FunctionType *printTy =
    llvm::FunctionType::get(i32, {i32}, false);

llvm::Constant *zero = llvm::Constant::getNullValue(i32);
llvm::Constant *fortyTwo = llvm::ConstantInt::get(i32, 42);
```

### D. `Function` / `BasicBlock` / `GlobalVariable`：建函数、建块、建全局对象

这一组函数回答的是：

> “函数本体怎么建？入口块怎么挂进去？全局变量怎么放到模块顶层？”

#### `Function` 最常用函数

- `Function::Create(fnTy, linkage, name, module)`
  创建函数并直接挂到模块里。

- `fn->getArg(i)`
  取第 `i` 个参数。

- `fn->args()`
  遍历所有参数。

- `fn->arg_size()`
  查看参数个数。

- `fn->getContext()`
  取函数所属上下文。

#### `BasicBlock` 最常用函数

- `BasicBlock::Create(ctx, "entry", fn)`
  创建基本块并直接插入函数。

- `bb->getParent()`
  获取所属函数。

- `bb->getTerminator()`
  看这个 block 是否已经有 terminator。

- `bb->begin()` / `bb->end()`
  需要直接操作指令链表时使用。

#### `GlobalVariable` 最常用函数

- `new GlobalVariable(module, ty, isConst, linkage, init, name)`
  创建全局变量。

- `gv->setInitializer(init)`
  设置初始化器。

- `gv->setConstant(true)`
  把它标为全局常量。

#### 什么时候最常用

- 进入函数 lowering 前：`Function::Create`
- 准备写函数体第一条指令前：`BasicBlock::Create`
- 处理顶层全局变量声明时：`GlobalVariable`

#### 一个典型全局变量例子

```cpp
llvm::Type *i32 = llvm::Type::getInt32Ty(ctx);

auto *g = new llvm::GlobalVariable(
    module,
    i32,
    false,
    llvm::GlobalValue::ExternalLinkage,
    llvm::ConstantInt::get(i32, 100),
    "g_counter"
);
```

### E. `IRBuilder`：最常用的控制函数

这一组函数回答的是：

> “我现在要往哪里写 IR？切换分支时怎么保留和恢复位置？”

#### 最常用函数

- `builder.SetInsertPoint(bb)`
  把插入点设到某个基本块末尾。

- `builder.SetInsertPoint(inst)`
  把插入点设到某条指令之前。

- `builder.SetInsertPoint(bb, it)`
  精确设到某个块内迭代器位置。

- `builder.GetInsertBlock()`
  查看当前在哪个块里写。

- `builder.GetInsertPoint()`
  查看当前插入位置。

- `auto ip = builder.saveIP();`
  保存当前位置。

- `builder.restoreIP(ip);`
  恢复之前保存的位置。

- `builder.ClearInsertionPoint();`
  清空插入点。此时新建指令不会自动插进 block。

#### 什么时候最常用

- 进入一个新 block 时：`SetInsertPoint(bb)`
- 想在 `ret` / `br` 前补指令时：`SetInsertPoint(inst)`
- 生成嵌套表达式、临时切去别的 block 再回来时：`saveIP/restoreIP`

#### 一个很常见的模式

```cpp
auto saved = builder.saveIP();

builder.SetInsertPoint(thenBB);
builder.CreateBr(mergeBB);

builder.restoreIP(saved);
```

### F. `IRBuilder`：最常用的指令构造函数

这一组函数是前端真正会高频使用的“落笔 API”。

#### 内存相关

- `CreateAlloca(ty, ...)`
  分配栈槽。`memory-first` 前端会频繁使用。

- `CreateLoad(ty, ptr, name)`
  从地址加载值。

- `CreateStore(val, ptr)`
  把值写回地址。

#### 算术相关

- `CreateAdd(lhs, rhs, name)`
- `CreateSub(lhs, rhs, name)`
- `CreateMul(lhs, rhs, name)`

对最初级的表达式 lowering 来说，这三类就已经很核心。

#### 比较相关

- `CreateICmpEQ`
- `CreateICmpNE`
- `CreateICmpSGT`
- `CreateICmpSGE`
- `CreateICmpSLT`
- `CreateICmpSLE`

浮点比较常用：

- `CreateFCmpOEQ`
- `CreateFCmpOLT`
- `CreateFCmpOGT`
- `CreateFCmpOLE`
- `CreateFCmpOGE`

#### 控制流相关

- `CreateBr(dest)`
  无条件跳转。

- `CreateCondBr(cond, thenBB, elseBB)`
  条件跳转。

- `CreateRet(v)`
  返回一个值。

- `CreateRetVoid()`
  `void` 返回。

- `CreatePHI(ty, reservedCount, name)`
  创建 `phi` 节点。

#### 调用相关

- `CreateCall(callee, args, name)`
  创建函数调用。

这个 API 在前端里会反复出现，比如：

- 调运行时函数
- 调用户函数
- 调内建函数

#### 地址计算相关

- `CreateGEP(ty, ptr, indexList, name)`
  泛型地址计算。

- `CreateStructGEP(ty, ptr, fieldIndex, name)`
  结构体字段地址计算。

这两个 API 对数组、结构体、对象布局都很关键。

#### 类型转换相关

- `CreateTrunc`
- `CreateZExt`
- `CreateSExt`
- `CreateIntCast`
- `CreateSIToFP`
- `CreateFPToSI`
- `CreateBitCast`
- `CreatePointerCast`

前端只要有显式或隐式类型转换，迟早会频繁碰到这一组。

#### 字符串和常量辅助

- `CreateGlobalStringPtr("text")`
  很适合快速生成全局字符串字面量指针。

#### 一个典型的局部变量 lowering 片段

```cpp
llvm::AllocaInst *slot = builder.CreateAlloca(i32, nullptr, "x.addr");
builder.CreateStore(llvm::ConstantInt::get(i32, 1), slot);
llvm::Value *x = builder.CreateLoad(i32, slot, "x");
llvm::Value *x2 = builder.CreateAdd(x, llvm::ConstantInt::get(i32, 1), "x2");
builder.CreateStore(x2, slot);
```

### G. Verifier / 调试输出：别等代码跑飞了才看 IR

这一组函数回答的是：

> “我怎么尽早发现 IR 结构错误？”

#### 最常用函数

- `verifyFunction(*fn, &errs())`
  验证单个函数。

- `verifyModule(module, &errs())`
  验证整个模块。

- `value->print(outs())`
  打印一个 `Value`。

- `value->dump()`
  调试时快速输出一个 `Value`。

- `bb->print(outs())`
  打印一个 block。

- `fn->print(outs())`
  打印一个函数。

- `module.print(outs(), nullptr)`
  打印整个模块。

#### 实践建议

最稳妥的习惯通常是：

1. 每生成完一个函数，就 `verifyFunction`
2. 整个模块结束后，再 `verifyModule`
3. 遇到 bug 时，不要先猜，先把当前 IR 打印出来

### H. 前端开发里最常见的 API 组合套路

如果你不想按“类名”记，而想按“任务”记，可以直接记下面这些组合。

#### 1. 声明一个运行时函数

```cpp
llvm::FunctionType *putintTy =
    llvm::FunctionType::get(i32, {i32}, false);
llvm::FunctionCallee putint =
    module.getOrInsertFunction("putint", putintTy);
```

#### 2. 创建一个函数并写入口块

```cpp
llvm::Function *fn =
    llvm::Function::Create(fnTy, llvm::GlobalValue::ExternalLinkage, "main", module);
llvm::BasicBlock *entry =
    llvm::BasicBlock::Create(ctx, "entry", fn);
builder.SetInsertPoint(entry);
```

#### 3. 生成一个局部可变变量

```cpp
auto *slot = builder.CreateAlloca(i32, nullptr, "a.addr");
builder.CreateStore(initValue, slot);
auto *a = builder.CreateLoad(i32, slot, "a");
```

#### 4. 生成 `if / else`

```cpp
builder.CreateCondBr(cond, thenBB, elseBB);

builder.SetInsertPoint(thenBB);
// then ...
builder.CreateBr(mergeBB);

builder.SetInsertPoint(elseBB);
// else ...
builder.CreateBr(mergeBB);

builder.SetInsertPoint(mergeBB);
```

如果你走 `SSA-first`，合流点往往还要接：

```cpp
auto *phi = builder.CreatePHI(i32, 2, "v");
phi->addIncoming(v1, thenBB);
phi->addIncoming(v2, elseBB);
```

#### 5. 生成一个全局变量

```cpp
new llvm::GlobalVariable(
    module,
    i32,
    false,
    llvm::GlobalValue::ExternalLinkage,
    llvm::ConstantInt::get(i32, 0),
    "g_counter"
);
```

#### 6. 调一个函数

```cpp
llvm::Value *ret = builder.CreateCall(callee, {arg1, arg2}, "calltmp");
```

#### 7. 生成结构体字段访问

```cpp
llvm::Value *fieldPtr = builder.CreateStructGEP(structTy, objPtr, 1, "field.ptr");
llvm::Value *fieldVal = builder.CreateLoad(fieldTy, fieldPtr, "field");
```

### I. 初学 LLVM 前端时，最应该先掌握哪一批函数

如果你怕 API 太多，我建议先只牢牢记住下面这一小组：

- `Type::getInt32Ty`
- `FunctionType::get`
- `Function::Create`
- `BasicBlock::Create`
- `IRBuilder::SetInsertPoint`
- `CreateAlloca`
- `CreateLoad`
- `CreateStore`
- `CreateAdd`
- `CreateICmpSLT`
- `CreateCondBr`
- `CreateBr`
- `CreateRet`
- `CreateCall`
- `verifyFunction`
- `verifyModule`
- `module.print`

只靠这一组 API，你已经能写出：

- 算术表达式
- 局部变量
- if/else
- while/for
- 函数调用
- 运行时函数调用
- 最基础的全局变量

也就是说，这一批函数已经足够支撑一个真正能工作的 toy compiler 前端。

---

## 附录：必要但不再喧宾夺主的命令

查看 Clang 生成的 LLVM IR：

```bash
clang -S -emit-llvm demo.c -o demo.ll
```

生成更适合观察的原始 IR：

```bash
clang -S -emit-llvm -O0 -Xclang -disable-O0-optnone demo.c -o demo.ll
```

运行优化并输出文本 IR：

```bash
opt -S -passes='default<O2>' demo.ll -o demo.opt.ll
```

在每一步之后做验证：

```bash
opt -S -passes=mem2reg -verify-each demo.ll -o demo.mem2reg.ll
```

生成汇编：

```bash
llc demo.opt.ll -o demo.s
```

文本 IR 和 bitcode 互转：

```bash
llvm-as demo.ll -o demo.bc
llvm-dis demo.bc -o demo.ll
```

---

## 最后总结

如果你是为了开发一个编译器而学 LLVM，最稳的一条路线不是：

> 先记很多命令，再去猜 IR

而是：

> 先定义语言语义，再建立 lowering 分层；先做一个 memory-first、可验证、可调试的前端，再逐步走向 SSA-first 和更深的优化。
