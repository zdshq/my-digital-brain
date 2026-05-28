# 这个项目从 AST 到 IR 是怎么生成虚类并且使用的：从 ClassDeclAST、vtable 到虚调用

这篇笔记专门讲当前这个 `llvm_C++` 项目里，带虚函数的类、抽象类、多态调用，是如何一步一步从：

```text
源代码
-> AST
-> 符号表
-> LLVM IR
-> 运行时虚调用
```

最终真正跑起来的。

这里先说明一下“虚类”这个说法。

在这个项目里，真正实现的不是某种单独叫“虚类”的语法，而是这一整套能力：

1. 类里可以有 `virtual` 方法
2. `virtual int f() = 0;` 可以形成抽象类
3. 类可以继承
4. 类对象可以带 vptr
5. 编译器会生成 vtable
6. 调用点会生成动态派发代码

也就是说，这篇笔记真正讲的是：

> 这个项目如何从 AST 一路走到 LLVM IR，把“带虚函数的类”和“虚函数调用”实现出来。

---

## 1. 先给一个全流程概览

先看总流程：

```mermaid
flowchart TB
    SRC[源代码]
    SRC --> PARSER[Parser]
    PARSER --> AST[AST]
    PARSER --> SYM[SymbolTable]
    AST --> CG[CodeGen]
    SYM --> CG
    CG --> LAYOUT[类布局]
    CG --> VTABLE[生成 vtable]
    CG --> INIT[对象创建时初始化 vptr]
    CG --> CALL[调用点生成虚调用]
    CALL --> IR[LLVM IR]
```

可以把它翻译成一句话：

> 前端先把“类、虚函数、成员调用、继承”解析成 AST 和符号表信息；后端再根据这些信息决定类对象怎么布局、虚表怎么生成、调用点怎么从对象里取 vptr 再做动态派发。

---

## 2. 用一个最小样例把整条链路串起来

最适合讲这个问题的最小样例是：

- [test_pointer_virtual_calls.c](/home/zeke/data/project/llvm_C++/tests/cases/test_pointer_virtual_calls.c)

源码是：

```c
class Animal {
    virtual int speak() {
        return 1;
    }
};

class Dog : public Animal {
    virtual int speak() {
        return 5;
    }
};

int main() {
    Dog d;
    Animal* p = &d;
    return p->speak();
}
```

这个例子很经典，因为它同时覆盖了：

1. 类声明
2. 继承
3. 虚函数重写
4. 派生类对象赋给基类指针
5. 虚函数调用

你真正想搞懂的问题，其实就是：

> 为什么 `Animal* p = &d;` 之后，`p->speak()` 最后会调用到 `Dog::speak()`，而不是 `Animal::speak()`？

这篇文档就是把这个问题从 AST 到 IR 全部拆开。

---

## 3. AST 阶段到底生成了什么

这一段最重要的是 3 个 AST 节点：

1. `ClassDeclAST`
2. `MethodDeclAST`
3. `MemberCallExprAST`

对应定义位置：

- `ClassDeclAST` in `AST.hpp:521-561`
- `MethodDeclAST` in `AST.hpp:494-519`
- `MemberCallExprAST` in `AST.hpp:281-311`

### 3.1 `ClassDeclAST`

`ClassDeclAST` 负责保存：

- 类名
- 基类列表
- 字段列表
- 方法列表

它本身不关心“vptr 要不要加在第几个字节”，也不关心“vtable 长什么样”，它只负责把“这是一个类，有哪些基类、有哪些方法”表达出来。

### 3.2 `MethodDeclAST`

`MethodDeclAST` 负责保存：

- 返回类型
- 方法名
- 参数
- `isVirtual`
- `isPureVirtual`
- 可选的方法体

所以它会直接记录：

- 这个方法是不是 `virtual`
- 这个方法是不是 `= 0`
- 这个方法有没有方法体

也就是说，抽象类在 AST 层面的线索，主要就藏在：

```text
某个类的方法里，有没有 isPureVirtual == true 的项
```

### 3.3 `MemberCallExprAST`

这个节点特别关键，因为它是“调用点”在 AST 层面的载体。

它会保存：

- 调用对象 `Object`
- 当前对象的静态记录类型 `RecordType`
- 方法实际归属类 `OwnerClass`
- 方法名 `MethodName`
- 改写后的 mangled 名
- 返回类型
- `IsVirtual`
- 参数列表

这意味着到了 CodeGen 阶段，代码生成器不用重新猜：

- 它是不是虚调用
- 它的静态类型是谁
- 它应该落到哪个方法名

这些信息 AST 里已经准备好了。

---

## 4. 这个样例在 AST 里实际长什么样

当前项目跑：

```bash
./compiler tests/cases/test_pointer_virtual_calls.c --dump-ast-only
```

生成的 AST 片段是：

```text
TranslationUnitAST top_level=3
  top_level[0]: ClassDeclAST name="Animal" bases="[]" fields=0 methods=1
    methods[0]: MethodDeclAST name="speak" return_type="int" signature="()" virtual=true pure=false has_body=true
  top_level[1]: ClassDeclAST name="Dog" bases="[public Animal]" fields=0 methods=1
    methods[0]: MethodDeclAST name="speak" return_type="int" signature="()" virtual=true pure=false has_body=true
  top_level[2]: FunctionDefAST name="main"
    ...
      statements[1]: VarDeclStmtAST type="Animal*" name="p" has_init=true
      statements[2]: ReturnStmtAST has_value=true
        value: MemberCallExprAST record_type="Animal" owner_class="Animal" method="speak" mangled="Animal__speak" return_type="int" virtual=true argc=0
          object: UnaryExprAST op="*"
            operand: VariableExprAST name="p"
```

这个片段非常值得仔细看，因为它已经把后面代码生成最关键的几件事暴露出来了：

### 4.1 `Animal::speak` 和 `Dog::speak` 都是虚函数

AST 里你能直接看到：

```text
virtual=true
```

### 4.2 `Dog` 的基类列表里有 `Animal`

也就是：

```text
bases="[public Animal]"
```

### 4.3 `p->speak()` 在 AST 里已经是 `MemberCallExprAST`

而且更重要的是，它已经被标记成：

```text
record_type="Animal"
virtual=true
```

这里说明两件事：

1. 这个调用点的静态类型是 `Animal`
2. 这个调用点后面要走虚调用路径

也就是说，**虚派发在 AST 层面已经被“识别出来了”，但还没有真正“实现出来”**。

真正实现它的是后面的符号表和 CodeGen。

---

## 5. Parser 阶段是怎么把这些 AST 节点造出来的

这一段主要看：

- `Parser::ParseClassDeclaration` in `Parser.cpp:1991`
- `Parser::ParseMethodDeclarationWithTypeAndName` in `Parser.cpp:1790`
- `Parser::ParsePostfixExpr` in `Parser.cpp:748`

### 5.1 `ParseClassDeclaration`

类声明入口是：

- `Parser::ParseClassDeclaration`

它做的事情可以概括成：

1. 读类名
2. 读继承列表
3. 进入类作用域
4. 逐个解析字段和方法
5. 把结果塞进 `ClassDeclAST`

其中跟“虚函数”最相关的部分是：

```text
如果成员前面有 virtual
-> isVirtual = true
-> 继续按“方法声明”去解析
```

对应代码位置：

- `Parser.cpp:2067-2074`
- `Parser.cpp:2095-2121`

### 5.2 `ParseMethodDeclarationWithTypeAndName`

这个函数负责真正把方法解析成 `MethodDeclAST`。

它特别重要，因为它会处理：

- 普通方法
- 虚函数
- 纯虚函数
- 只有声明没有函数体的方法

纯虚函数的关键逻辑是：

- 如果方法后面看到 `=`
- 那么前面必须已经有 `virtual`
- 且后面必须是 `0`
- 然后把 `isPureVirtual = true`

对应代码位置：

- `Parser.cpp:1798-1818`

所以这个项目里，`virtual int f() = 0;` 的语义是在 parser 阶段就被识别出来了。

### 5.3 `ParsePostfixExpr`

成员调用的入口是：

- `Parser::ParsePostfixExpr`

当 parser 读到：

```c
p->speak()
```

它大概会做这些事：

1. 发现这是 `->`
2. 先把 `p` 转成一层解引用表达式 `UnaryExprAST("*")`
3. 找到记录类型 `recordType`
4. 用符号表去查这个类里 `speak` 的方法信息
5. 构造 `MemberCallExprAST`

关键代码：

- `Parser.cpp:780-794`
- `Parser.cpp:806-865`

也就是说，AST 层面的“调用点”不仅知道“我要调 `speak`”，还知道：

- 调用对象是什么
- 静态类型是什么
- 这个方法是不是虚函数

---

## 6. 符号表阶段到底保存了什么

AST 只负责表示语法树，真正和“类语义、继承关系、虚函数属性、vtable 槽位概念”接近的是符号表。

核心数据结构在：

- `MethodInfo` in `Parser/SymbolTable.hpp:87-107`
- `VirtualMethodInfo` in `Parser/SymbolTable.hpp:109-124`
- `ClassInheritanceInfo` in `Parser/SymbolTable.hpp:126-143`

### 6.1 `MethodInfo`

它保存：

- `ownerClass`
- `methodName`
- `returnType`
- `parameters`
- `mangledName`
- `isVirtual`
- `isPureVirtual`

这个结构可以理解成：

> 一份“代码生成已经够用”的方法说明书。

到了 CodeGen 阶段，只要拿到 `MethodInfo`，基本就已经知道：

- 真实目标函数符号名是什么
- 是否需要进 vtable
- 是否是纯虚

### 6.2 `VirtualMethodInfo`

它是更靠近 vtable 视角的数据结构：

- 方法名
- 返回类型
- 参数
- `vtableIndex`
- `isPureVirtual`

这个结构的存在说明：

> 从 parser / 符号表阶段开始，项目就已经把“虚函数不只是方法，它还对应一个 vtable 槽位”这件事显式建模了。

### 6.3 `ClassInheritanceInfo`

它保存：

1. 基类列表 `baseClasses`
2. 当前类声明的虚函数集合 `virtualMethods`

### 6.4 把虚函数写进符号表

真正执行这一步的是：

- `SymbolTable::addVirtualMethodToClass` in `Parser/SymbolTable.hpp:736-749`

在 `ParseClassDeclaration` 里，当解析出一个虚函数后，会调用这个函数。

也就是说，类体解析完之后，符号表里已经保存了：

```text
这个类继承了谁
这个类有哪些虚函数
哪些虚函数是纯虚
```

### 6.5 继承链方法查找

调用点在 parser 里之所以能知道某个方法的信息，是因为：

- `getMethodInfo` in `Parser/SymbolTable.hpp:569-590`

它会先查当前类，如果找不到，就递归向基类查。

这一步非常重要，因为后面 `Dog` 对象通过 `Animal*` 来调 `speak()` 时，静态类型是 `Animal`，但项目必须仍然能知道这是一条虚函数调用路径。

---

## 7. 从 AST 进入 CodeGen 的总入口

真正进入类代码生成的是：

- `CodeGen::generateClassDecl` in `CodeGen.cpp:2731`

这个函数的流程是：

```text
createClassType
-> generateMethodPrototype
-> createVTable
-> generateMethod
```

这条顺序特别关键：

1. 先决定类的物理布局
2. 再给方法准备函数原型
3. 再生成虚表
4. 最后才生成方法体

如果你理解了这个顺序，后面很多实现细节就会变得非常自然。

---

## 8. 类布局是怎么从 AST 变成 LLVM 类型的

这一段最关键的函数是：

- `CodeGen::createClassType` in `CodeGen.cpp:2633-2758`

这是“从 `ClassDeclAST` 到 LLVM struct type”的核心桥梁。

### 8.1 输入是什么

输入是：

- 类名
- 基类列表
- 字段列表
- 方法列表

也就是 `ClassDeclAST` 里的内容。

### 8.2 输出是什么

输出是：

- LLVM `StructType*`
- 当前类字段路径表
- 基类子对象路径表
- vptr 路径表

也就是说，这个函数不只是创建一个 LLVM 结构体类型，它还会缓存一堆“布局元信息”，供后面：

- 字段访问
- 基类 upcast
- vptr 初始化
- thunk 生成
- 虚调用

统一复用。

### 8.3 它什么时候给类加 vptr

核心判断逻辑是：

1. 看这个类自己有没有虚函数
2. 看基类链上是否已经继承到 vptr

如果：

- 当前类第一次引入虚函数
- 且没有从基类继承到 vptr

那就会在对象头部新增一个 vptr 字段。

对应代码：

- `CodeGen.cpp:2650-2676`

### 8.4 单继承下生成的 IR

当前样例 `test_pointer_virtual_calls.c` 的 IR 是：

```llvm
%Dog = type { %Animal }
%Animal = type { ptr }
```

这说明：

1. `Animal` 对象里放了一个 `ptr`
2. 这个 `ptr` 就是 vptr
3. `Dog` 自己没有再单独放一个新的头部 vptr
4. `Dog` 直接把 `Animal` 子对象放在最前面

也就是说，当前项目在单继承下采用的是：

> 如果基类已经有 vptr，派生类优先复用基类子对象中的 vptr。

### 8.5 多继承下的布局

如果看：

- [test_multiple_inheritance_pointer_cast.c](/home/zeke/data/project/llvm_C++/tests/cases/test_multiple_inheritance_pointer_cast.c)

生成出来的是：

```llvm
%Dog = type { %Animal, %Pet, i32 }
%Animal = type { ptr }
%Pet = type { ptr }
```

这说明：

1. `Dog` 第一个基类子对象是 `Animal`
2. 第二个基类子对象是 `Pet`
3. 两个基类子对象内部都各自带有自己的 vptr
4. 然后 `Dog` 自己的字段再放在后面

这就是后面为什么需要：

- `BaseSubobjectPaths`
- `VPtrPaths`
- virtual thunk

---

## 9. 方法原型是怎么生成的

函数入口：

- `CodeGen::generateMethodPrototype` in `CodeGen.cpp:2347-2399`

它会把一个类方法变成一个普通 LLVM 函数，但第一个参数固定是：

```text
pointer to class type
```

也就是隐式 `this`。

例如：

```c
class Dog {
    virtual int speak();
};
```

生成的实际函数符号名会是：

```text
Dog__speak
```

并且它的 LLVM 形态更接近：

```c
int Dog__speak(Dog* this);
```

而不是源码表面看到的：

```c
int speak();
```

这个名字改写来自：

- `mangleMethodName` in `CodeGen.cpp:28-30`

所以：

- 虚表里放的不是“源代码方法名”
- 放的是 mangled 后的真正函数符号地址

---

## 10. vtable 是怎么从类 AST 生成出来的

这一段是整个虚函数机制的核心。

入口函数：

- `CodeGen::createVTable` in `CodeGen.cpp:2502-2607`

它的流程非常清晰，可以概括成：

```mermaid
flowchart TB
    S[ClassDeclAST]
    S --> B[继承基类已有的 vtable 条目]
    B --> O[遍历当前类虚函数]
    O --> R[同名就覆盖已有槽位]
    O --> A[没有同名就追加槽位]
    R --> P[检查是否仍有纯虚条目]
    A --> P
    P --> I[建立槽位索引表]
    I --> M[把每个槽位物化成函数指针]
    M --> G[生成全局变量 Class__vtable]
```

### 10.1 先继承基类条目

函数一开始会先看有没有基类已经有 vtable：

- `CodeGen.cpp:2505-2511`

如果有，就把第一份基类 vtable 条目复制出来，作为当前类的初始表。

这一步的含义是：

> 派生类的虚表不是从空开始建，而是先继承一份，再根据 override 和新增虚函数修正。

### 10.2 override 怎么体现

如果当前类声明了与基类同名的虚函数：

- 就找到已有槽位
- 把 `ownerClass`
- 返回类型
- mangled name
- 参数
- `isPureVirtual`

这些信息更新成当前类版本。

对应代码：

- `CodeGen.cpp:2518-2534`

所以 override 在 vtable 层面不是“追加一个新函数”，而是：

> 复用原槽位，只把槽位里的目标换掉。

### 10.3 新虚函数怎么体现

如果当前类引入了一个基类里没有的虚函数：

- 就会新建一个条目，追加到表尾

对应代码：

- `CodeGen.cpp:2536-2544`

### 10.4 抽象类怎么判断

vtable 条目构建完成后，函数会检查：

```text
最终条目中是否还有 isPureVirtual == true
```

如果有，就把：

```text
ClassIsAbstract[className] = true
```

对应代码：

- `CodeGen.cpp:2552-2559`

这说明当前项目里“抽象类”不是 parser 单独打的最终标签，而是：

> 在 vtable 建好之后，根据最终是否仍有纯虚槽位推导出来的。

---

## 11. 纯虚函数槽位怎么落地

如果一个槽位仍然是纯虚函数，`createVTable` 不会给它填正常实现，而会调用：

- `CodeGen::generatePureVirtualStub` in `CodeGen.cpp:1507-1553`

这个函数做的事情很直接：

1. 生成一个内部函数
2. 参数签名和真实方法一致
3. 函数体里只放一条 `unreachable`

也就是说，纯虚槽位不是“空”，而是会被填成一个：

```text
不可达占位函数
```

这样 vtable 里每个槽位始终都有一个符号地址可放。

---

## 12. 多继承为什么需要 virtual thunk

入口函数：

- `CodeGen::generateVirtualThunk` in `CodeGen.cpp:1415-1505`

这是当前项目里非常重要但也最容易被忽略的一步。

### 12.1 为什么会需要 thunk

如果一个虚表槽位挂在当前类上，但最终真实实现属于某个基类方法，那么：

- 调用点拿到的 `this`
  往往是“当前类对象地址”或某个当前静态类型子对象地址
- 但目标方法需要的 `this`
  却是 `ownerClass` 子对象地址

这两者不一定一样。

尤其在多继承里，基类子对象可能位于对象内部偏移位置。

所以 thunk 的本质是：

> 先把 `this` 指针调整到目标基类子对象，再转调真正的方法实现。

### 12.2 thunk 具体做什么

`generateVirtualThunk` 会：

1. 根据 `lookupBaseSubobjectPath` 找到从当前类到目标 `ownerClass` 的路径
2. 一层层 `CreateStructGEP`
3. 得到调整后的 `this`
4. 再调用真正的目标方法

对应代码：

- `CodeGen.cpp:1459-1480`
- `CodeGen.cpp:1483-1495`

### 12.3 多继承样例里的真实 IR

在：

- [test_multiple_inheritance_pointer_cast.c](/home/zeke/data/project/llvm_C++/tests/cases/test_multiple_inheritance_pointer_cast.c)

生成的 IR 里，你能看到：

```llvm
define internal i32 @Dog__vthunk__Animal__getAge(ptr %this) {
entry:
  %base.addr = getelementptr inbounds %Dog, ptr %this, i32 0, i32 0
  %thunkcall = call i32 @Animal__getAge(ptr %base.addr)
  ret i32 %thunkcall
}
```

这就是：

```text
Dog* this
-> 调整成 Animal* this
-> 再调用 Animal__getAge
```

---

## 13. 局部类对象创建时，vptr 是什么时候写进去的

入口函数：

- `CodeGen::generateVarDeclStmt` in `CodeGen.cpp:1923-2008`

这里逻辑很重要：

### 13.1 抽象类先拦截

如果变量类型是类，并且 `ClassIsAbstract[type] == true`，直接报错：

```text
Cannot instantiate abstract class
```

对应代码：

- `CodeGen.cpp:1929-1932`

### 13.2 局部对象先 `alloca`

如果是局部类对象，会先：

1. 创建对象内存
2. 再初始化 vptr

对应代码：

- `CodeGen.cpp:1972-1978`

也就是说，当前项目里构造函数语义还没有完整展开，但：

> 对象创建时最核心的“多态基础设施初始化”已经在变量声明阶段完成了。

### 13.3 真正写 vptr 的函数

入口是：

- `CodeGen::initializeVTablePointer` in `CodeGen.cpp:1555-1632`

它做的事情是：

1. 根据 `VPtrPaths` 找当前类主 vptr 所在位置
2. 把 `Class__vtable` 地址写进去
3. 再递归给其它基类子对象初始化它们自己的 vptr

这就是为什么：

```c
Dog d;
```

之后，`d` 才真正成为一个“运行时能做虚调用的对象”。

---

## 14. 成员调用在 CodeGen 里怎么分流

入口：

- `CodeGen::generateMemberCallExpr` in `CodeGen.cpp:1326-1412`

这里的逻辑非常关键，因为它是：

> 普通方法调用 和 虚方法调用 的分水岭

代码本质上做的是：

```text
如果 node->isVirtual():
    走 generateVTableCall
否则:
    走普通直接调用
```

对应代码：

- `CodeGen.cpp:1341-1343`

这说明 AST 里 `MemberCallExprAST::isVirtual()` 那个布尔值，不只是个语义标签，它会直接决定 LLVM IR 的调用路径。

---

## 15. 虚调用的 IR 是怎么生成的

真正的动态派发逻辑在：

- `CodeGen::generateVTableCall` in `CodeGen.cpp:1634-1688`

它的流程可以总结成：

```mermaid
flowchart TB
    A[拿到对象地址]
    A --> B[根据静态类型查槽位号]
    B --> C[根据 vptr 路径找到对象里的 vptr]
    C --> D[load 出 vptr]
    D --> E[从 vtable 指定槽位取出函数指针]
    E --> F[bitcast 成正确函数类型]
    F --> G[把 this 和参数一起 call]
```

### 15.1 先找槽位号

先通过：

```text
VTableIndices[recordType][methodName]
```

找到这个虚函数在当前静态类型对应虚表里的槽位编号。

对应代码：

- `CodeGen.cpp:1635-1643`

### 15.2 再找到对象里的 vptr

因为 vptr 不一定就在对象起始位置，所以会根据：

```text
VPtrPaths[recordType]
```

一路 `CreateStructGEP` 找过去。

对应代码：

- `CodeGen.cpp:1645-1667`

### 15.3 再去 vtable 里取函数地址

然后：

1. `load` 出 vptr
2. 根据槽位号算槽位地址
3. `load` 出函数指针

对应代码：

- `CodeGen.cpp:1669-1672`

### 15.4 最后再 bitcast + call

因为函数指针在表里是以统一 `opaque ptr` 形式存的，所以调用前要先把它 cast 成真正函数类型，再调用。

对应代码：

- `CodeGen.cpp:1674-1688`

---

## 16. 单继承样例在 IR 里到底长什么样

回到：

- [test_pointer_virtual_calls.c](/home/zeke/data/project/llvm_C++/tests/cases/test_pointer_virtual_calls.c)

生成的关键 IR 是：

```llvm
%Dog = type { %Animal }
%Animal = type { ptr }

@Animal__vtable = private constant [1 x ptr] [ptr @Animal__speak]
@Dog__vtable = private constant [1 x ptr] [ptr @Dog__speak]
```

这部分说明：

1. `Animal` 对象里有一个 `ptr`，这就是 vptr
2. `Dog` 通过包含 `Animal` 子对象复用了这个多态头部
3. `Animal` 和 `Dog` 各自都有自己的 vtable 全局变量

对象初始化部分：

```llvm
%d = alloca %Dog, align 8
%vptr.addr = getelementptr inbounds %Dog, ptr %d, i32 0, i32 0
store ptr @Dog__vtable, ptr %vptr.addr, align 8
```

这说明：

```text
创建 Dog d
-> 为 d 分配内存
-> 把 Dog__vtable 写进 d 的 vptr
```

而虚调用部分：

```llvm
%p1 = load ptr, ptr %p, align 8
%vptr.addr2 = getelementptr inbounds %Animal, ptr %p1, i32 0, i32 0
%vptr = load ptr, ptr %vptr.addr2, align 8
%vslot.addr = getelementptr ptr, ptr %vptr, i32 0
%vfunc = load ptr, ptr %vslot.addr, align 8
%virtualcalltmp = call i32 %vfunc(ptr %p1)
```

它的含义就是：

1. 从 `p` 里拿到对象地址
2. 找到对象里的 vptr
3. 从 vptr 指向的 vtable 第 0 个槽位取函数地址
4. 用这个函数地址发起真正调用

所以 `p->speak()` 之所以最后调到 `Dog__speak`，不是因为调用点知道 `p` 是 `Dog*`，而是因为：

> `p` 指向的对象里写进去的 vptr 本来就是 `Dog__vtable`。

---

## 17. 抽象类在这条链路里是怎么形成的

先看一个例子：

```c
class Animal {
    virtual int speak() = 0;
};
```

它在 AST 里体现为：

- `MethodDeclAST.isVirtual == true`
- `MethodDeclAST.isPureVirtual == true`

然后符号表会把它记成：

- `MethodInfo.isPureVirtual == true`
- `VirtualMethodInfo.isPureVirtual == true`

最后在 `createVTable` 里，如果最终条目还有纯虚项，就会把：

```text
ClassIsAbstract[className] = true
```

然后在 `generateVarDeclStmt` 里，凡是：

```text
要实例化一个 ClassIsAbstract == true 的类
```

就直接报错。

这就是当前项目里：

```text
抽象类 = 最终虚表里仍有纯虚槽位的类
```

---

## 18. 从 AST 到 IR 的整条链路，压缩成一张流程图

```mermaid
flowchart TB
    A[ClassDeclAST 和 MethodDeclAST]
    A --> B[Parser 识别 virtual 和 pure virtual]
    B --> C[SymbolTable 保存 MethodInfo 和 VirtualMethodInfo]
    C --> D[createClassType 决定类布局和 vptr 路径]
    D --> E[generateMethodPrototype 生成带 this 的真实函数]
    E --> F[createVTable 继承和修正虚表槽位]
    F --> G[generatePureVirtualStub 或 generateVirtualThunk]
    G --> H[generateVarDeclStmt 创建对象]
    H --> I[initializeVTablePointer 写入 vptr]
    I --> J[generateMemberCallExpr 判断是否虚调用]
    J --> K[generateVTableCall 从对象里取 vptr 再取槽位]
    K --> L[LLVM IR 中的间接调用]
```

这张图可以看成这篇文档的总答案。

---

## 19. 关键函数总表

如果你想按源码顺着看，我建议直接按下面这个表跳：

| 阶段 | 文件 / 函数 | 作用 |
| --- | --- | --- |
| AST 定义 | `AST.hpp:281-311` `MemberCallExprAST` | 保存成员调用点及虚调用标记 |
| AST 定义 | `AST.hpp:494-519` `MethodDeclAST` | 保存方法虚函数/纯虚属性 |
| AST 定义 | `AST.hpp:521-561` `ClassDeclAST` | 保存类、基类、字段、方法 |
| 解析类 | `Parser.cpp:1991` `ParseClassDeclaration` | 解析类声明、继承、成员和 virtual 关键字 |
| 解析方法 | `Parser.cpp:1790` `ParseMethodDeclarationWithTypeAndName` | 解析普通/虚/纯虚方法 |
| 解析调用 | `Parser.cpp:748` `ParsePostfixExpr` | 解析成员调用并构造 `MemberCallExprAST` |
| 记录方法 | `SymbolTable.hpp:87` `MethodInfo` | 保存方法的完整语义信息 |
| 记录虚函数 | `SymbolTable.hpp:109` `VirtualMethodInfo` | 保存虚表槽位相关信息 |
| 记录继承 | `SymbolTable.hpp:126` `ClassInheritanceInfo` | 保存基类列表与虚函数集合 |
| 符号表更新 | `SymbolTable.hpp:736` `addVirtualMethodToClass` | 把虚函数写入类继承信息 |
| 方法查找 | `SymbolTable.hpp:569` `getMethodInfo` | 支持沿继承链查方法 |
| 类型兼容 | `SymbolTable.hpp:752` `isSubclassOf` | 支持派生类指针到基类指针 |
| 方法原型 | `CodeGen.cpp:2347` `generateMethodPrototype` | 把类方法变成带 `this` 的函数 |
| 方法实现 | `CodeGen.cpp:2401` `generateMethod` | 生成方法体并绑定字段路径 |
| 类布局 | `CodeGen.cpp:2633` `createClassType` | 生成 LLVM struct 布局，确定 vptr 路径 |
| 虚表生成 | `CodeGen.cpp:2502` `createVTable` | 生成 vtable，全局变量落地 |
| 纯虚占位 | `CodeGen.cpp:1507` `generatePureVirtualStub` | 为纯虚槽位生成占位 stub |
| this 调整 | `CodeGen.cpp:1415` `generateVirtualThunk` | 多继承时调整 `this` |
| 对象创建 | `CodeGen.cpp:1923` `generateVarDeclStmt` | 创建对象并检查抽象类实例化 |
| vptr 初始化 | `CodeGen.cpp:1555` `initializeVTablePointer` | 对象创建时写入 vptr |
| 调用分流 | `CodeGen.cpp:1326` `generateMemberCallExpr` | 决定走普通调用还是虚调用 |
| 虚调用落地 | `CodeGen.cpp:1634` `generateVTableCall` | 生成真正的动态派发 IR |

---

## 20. 最后一句总结

如果要把这套机制压成一句话：

> AST 负责把“类、虚函数、继承、成员调用”表达出来，符号表负责把这些语义整理成可查询的类信息，CodeGen 再根据这些信息生成类对象布局、vtable、vptr 初始化和虚调用 IR，最终让 `Base* p = &derived; p->f();` 在运行时真正跳到正确实现。

如果再压成更短的一句：

> 这个项目里，虚函数不是“看到 `virtual` 就完了”，而是要从 `MethodDeclAST` 一路走到 `Class__vtable` 和 `%vfunc = load ptr, ptr %vslot.addr` 才算真正实现完成。
