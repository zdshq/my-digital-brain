# 虚类到派生类的 IR 生成详解

这篇只讲一件事：当前项目里，抽象基类、派生类、虚表、vptr、thunk 是怎么一步步落成 LLVM IR 的。

如果你已经看过 [这个项目从 AST 到 IR 是怎么生成虚类并且使用的：从 ClassDeclAST、vtable 到虚调用](<这个项目从 AST 到 IR 是怎么生成虚类并且使用的：从 ClassDeclAST、vtable 到虚调用.md>)，这篇就继续往下走，专门看“最后吐出来的 IR 长什么样”。

建议先记住一个结论：

1. `Parser` 只负责把 `class / virtual / 继承 / 成员调用` 这些语义信息记下来。
2. 真正的对象布局、虚表布局、vptr 写入、虚调用 lowering，全部发生在 `CodeGen`。
3. 你在终端里看到的 `--dump-ir-only` 是优化后的 IR；想看“刚生成出来的原始 IR”，去看 `raw-ir` 产物。

```bash
bash scripts/show_artifact.sh --source tests/cases/test_worker_layout_minimal.c --kind raw-ir
```

## 1. 先看例子

这个文档用 `tests/cases/test_worker_layout_minimal.c` 讲解：

```c
class AbstractBase {
    int a;
    virtual int fa() = 0;
    int test() { return a + 11; }
};

class ExtraBase {
    int b;
    virtual int fb() { return 20 + b; }
};

class Worker : public AbstractBase, public ExtraBase {
    int c;
    virtual int fa() { return 100 + a + c; }
    virtual int fb() { return 200 + b + c; }
};
```

对应的 raw IR 里，类类型会变成：

```llvm
%AbstractBase = type { ptr, i32 }
%ExtraBase = type { ptr, i32 }
%Worker = type { %AbstractBase, %ExtraBase, i32 }
```

这已经把核心结论暴露出来了：

- 抽象基类和普通虚类都不是“特殊 IR 类型”，而是普通 `StructType`
- 只要类里有虚方法，就会有 vptr
- 派生类会把基类子对象嵌进自己的结构体里，而不是把字段直接拍平成一长串

## 2. 前端先记什么

### 2.1 类和继承

`Parser::ParseClassDeclaration()` 会先把类名、基类列表、成员信息都收进 AST 和符号表：

- [Parser::ParseClassDeclaration](/home/zeke/data/project/llvm_C++/Parser/Parser.cpp:2008)
- [SymbolTable::addClassInheritance](/home/zeke/data/project/llvm_C++/Parser/SymbolTable.hpp:727)
- [SymbolTable::addVirtualMethodToClass](/home/zeke/data/project/llvm_C++/Parser/SymbolTable.hpp:745)

它做的事情是“记账”，不是“出 IR”。

### 2.2 虚方法和纯虚方法

`Parser::ParseMethodDeclarationWithTypeAndName()` 会把方法标成：

- `isVirtual`
- `isPureVirtual`

对应入口：

- [Parser::ParseMethodDeclarationWithTypeAndName](/home/zeke/data/project/llvm_C++/Parser/Parser.cpp:1806)

像 `virtual int fa() = 0;` 这种，语义上是纯虚，但 IR 阶段不会直接消失，它会变成一个不可达 stub，挂进抽象类的 vtable 里。

### 2.3 成员调用

`Parser::ParsePostfixExpr()` 在看到 `obj.method(...)` 或 `ptr->method(...)` 时，会把它变成 `MemberCallExprAST`，并记录：

- `recordType`
- `ownerClass`
- `mangledName`
- `returnType`
- `isVirtual`

入口在：

- [Parser::ParsePostfixExpr](/home/zeke/data/project/llvm_C++/Parser/Parser.cpp:753)

这一步很重要，因为后面的 `CodeGen` 会根据 `isVirtual` 决定走“直接 call”还是“vtable 间接调用”。

## 3. 类对象怎么变成 LLVM StructType

核心函数是：

- [CodeGen::createClassType](/home/zeke/data/project/llvm_C++/CodeGen/CodeGen.cpp:9475)

它负责把源语言里的类布局，翻译成 LLVM 里的记录类型。

### 3.1 抽象基类也会有 vptr

只要类里存在虚函数，`createClassType()` 就可能在对象最前面塞一个 `ptr`，作为主 vptr。

对 `AbstractBase`，raw IR 是：

```llvm
%AbstractBase = type { ptr, i32 }
```

对应含义：

1. 第 0 槽是 vptr
2. 第 1 槽是字段 `a`

### 3.2 派生类不是拍平字段，而是嵌套基类子对象

对 `Worker`，raw IR 是：

```llvm
%Worker = type { %AbstractBase, %ExtraBase, i32 }
```

这说明：

- `Worker` 的第 0 槽是 `AbstractBase` 子对象
- 第 1 槽是 `ExtraBase` 子对象
- 第 2 槽才是自己的字段 `c`

这就是为什么后面访问 `a` / `b` / `c` 时，IR 里会连续出现 `getelementptr`。

### 3.3 路径表不是摆设

`createClassType()` 会顺手缓存三张很关键的表：

- `RecordFieldPaths`
- `BaseSubobjectPaths`
- `VPtrPaths`

它们分别用于：

1. 找字段在对象里的完整路径
2. 找某个基类子对象在派生类里的路径
3. 找 vptr 在当前类对象里的路径

后面无论是成员访问、虚调用还是 `this` 调整，基本都靠这三张表。

## 4. 方法怎么变成 LLVM 函数

核心入口：

- [CodeGen::generateMethodPrototype](/home/zeke/data/project/llvm_C++/CodeGen/CodeGen.cpp:9033)
- [CodeGen::generateMethod](/home/zeke/data/project/llvm_C++/CodeGen/CodeGen.cpp:9088)

每个方法都会被降成一个 LLVM 函数，约定是：

1. 第一个参数永远是 `this`
2. 后面才是显式参数

例如：

```llvm
define i32 @Worker__fb(ptr %this) {
```

方法体里，`CodeGen` 会把 `this` 绑定到类对象，再把字段绑成可直接访问的地址：

- `a` 通过 `AbstractBase` 子对象路径访问
- `b` 通过 `ExtraBase` 子对象路径访问
- `c` 直接从 `Worker` 末尾访问

所以 `Worker__fa` 的 raw IR 会像这样：

```llvm
%a.addr = getelementptr inbounds %Worker, ptr %this, i32 0, i32 0
%a.addr1 = getelementptr inbounds %AbstractBase, ptr %a.addr, i32 0, i32 1
%c.addr = getelementptr inbounds %Worker, ptr %this, i32 0, i32 2
```

## 5. 虚表怎么生成

核心入口：

- [CodeGen::createVTable](/home/zeke/data/project/llvm_C++/CodeGen/CodeGen.cpp:9321)
- [CodeGen::buildDispatchVTable](/home/zeke/data/project/llvm_C++/CodeGen/CodeGen.cpp:9246)

这里是整个“虚类到派生类 IR”最关键的一步。

### 5.1 先继承槽位，再覆盖，再追加

`createVTable()` 会：

1. 先找第一个有虚表的基类，拷贝它的槽位布局
2. 再用当前类自己的虚方法覆盖同名槽位
3. 最后把新增虚方法追加到表尾

这意味着：

- 派生类不会重排已有槽位
- 旧的虚调用点还能按原来的 slot 找到方法
- 新虚方法会拿到新槽位

### 5.2 抽象类的槽位不会凭空消失

如果某个槽位仍然是纯虚方法，`createVTable()` 会把类标成抽象类：

- `ClassIsAbstract[className] = true`

同时 `buildDispatchVTable()` 会把这个槽位挂到：

- `@AbstractBase__pure_virtual__fa`

对应 raw IR：

```llvm
@AbstractBase__vtable = private constant [3 x ptr] [ptr null, ptr @AbstractBase__typeinfo, ptr @AbstractBase__pure_virtual__fa]
```

这个 stub 只做一件事：`unreachable`。

### 5.3 派生类的主虚表

`Worker` 的主虚表是：

```llvm
@Worker__vtable = private constant [4 x ptr] [ptr null, ptr @Worker__typeinfo, ptr @Worker__fa, ptr @Worker__fb]
```

含义是：

1. `null` 位置是 offset-to-top
2. 第二项是 typeinfo
3. 第三项开始才是虚函数槽位

对象里的 vptr 不指向数组开头，而是指向第 3 项，也就是 address point。

## 6. 为什么会有 secondary vtable

多重继承里，派生对象不止一种“视图”。

对 `Worker` 来说：

- 作为 `AbstractBase*` 看，它是一个 `AbstractBase` 子对象
- 作为 `ExtraBase*` 看，它是另一个 `ExtraBase` 子对象

所以除了主虚表，还要有 secondary vtable：

```llvm
@Worker__vtable__as__ExtraBase = private constant [3 x ptr] [ptr inttoptr (i64 -16 to ptr), ptr @Worker__typeinfo, ptr @Worker__vthunk__as__ExtraBase__Worker__fb]
```

这里的 `-16` 是 `ExtraBase` 子对象相对 `Worker` 起始地址的偏移。

这张表的意思是：

- 你如果拿的是 `ExtraBase*`
- 但对象实际是 `Worker`
- 那么虚调用要先把 `this` 往回调 16 字节
- 再跳去 `Worker__fb`

对应 thunk：

```llvm
define internal i32 @Worker__vthunk__as__ExtraBase__Worker__fb(ptr %this) {
entry:
  %this.adjust = getelementptr inbounds i8, ptr %this, i64 -16
  %thunkcall = call i32 @Worker__fb(ptr %this.adjust)
  ret i32 %thunkcall
}
```

这就是“派生类对象被基类指针看到时，IR 怎么把调用引回派生实现”。

## 7. 对象什么时候写 vptr

核心入口：

- [CodeGen::generateVarDeclStmt](/home/zeke/data/project/llvm_C++/CodeGen/CodeGen.cpp:8596)
- [CodeGen::initializeVTablePointer](/home/zeke/data/project/llvm_C++/CodeGen/CodeGen.cpp:8207)

当代码里出现：

```c
Worker w;
```

生成器会先 `alloca %Worker`，然后立刻把 vptr 写进去。

raw IR 里是：

```llvm
%w = alloca %Worker, align 8
%vptr.addr = getelementptr inbounds %Worker, ptr %w, i32 0, i32 0
%vptr.addr1 = getelementptr inbounds %AbstractBase, ptr %vptr.addr, i32 0, i32 0
store ptr getelementptr inbounds ([4 x ptr], ptr @Worker__vtable, i32 0, i32 2), ptr %vptr.addr1, align 8
%base.vptr.addr = getelementptr inbounds %Worker, ptr %w, i32 0, i32 1
%base.vptr.addr2 = getelementptr inbounds %ExtraBase, ptr %base.vptr.addr, i32 0, i32 0
store ptr getelementptr inbounds ([3 x ptr], ptr @Worker__vtable__as__ExtraBase, i32 0, i32 2), ptr %base.vptr.addr2, align 8
```

这几行最关键的点是：

1. `Worker` 有两个需要写入的 vptr 位置
2. 主 vptr 写到 `AbstractBase` 子对象里
3. `ExtraBase` 子对象也有自己的 secondary vptr

这也是为什么 `AbstractBase* ap = &w;` 和 `ExtraBase* ep = &w;` 都能正确虚调用。

## 8. 基类指针是怎么生成的

`castToTypeWithContext()` 会处理静态 upcast：

- [CodeGen::castToTypeWithContext](/home/zeke/data/project/llvm_C++/CodeGen/CodeGen.cpp:6811)

它会沿着 `BaseSubobjectPaths` 一层层 `getelementptr`，把 `Worker*` 转成 `AbstractBase*` 或 `ExtraBase*`。

raw IR 里：

```llvm
%vardecl.cast.basecast = getelementptr inbounds %Worker, ptr %w, i32 0, i32 0
store ptr %vardecl.cast.basecast, ptr %ap, align 8
%vardecl.cast.basecast3 = getelementptr inbounds %Worker, ptr %w, i32 0, i32 1
store ptr %vardecl.cast.basecast3, ptr %ep, align 8
```

这两个指针不是“重新分配”的新对象，只是同一个 `Worker` 对象里不同子对象的地址。

## 9. 虚调用是怎么发射的

核心入口：

- [CodeGen::generateMemberCallExpr](/home/zeke/data/project/llvm_C++/CodeGen/CodeGen.cpp:7874)
- [CodeGen::generateVTableCall](/home/zeke/data/project/llvm_C++/CodeGen/CodeGen.cpp:8304)

只要 `MemberCallExprAST::isVirtual()` 为真，代码生成就不会直接 `call Class__method`，而是：

1. 根据静态类型找到 vptr 路径
2. 通过路径拿到对象里的 vptr
3. 从 vtable 里按 slot 取函数指针
4. 把函数指针 bitcast 成正确签名
5. 再 call

`call_via_abstract(AbstractBase* p)` 的 raw IR 长这样：

```llvm
%vptr.addr = getelementptr inbounds %AbstractBase, ptr %p, i32 0, i32 0
%vptr = load ptr, ptr %vptr.addr, align 8
%vslot.addr = getelementptr ptr, ptr %vptr, i32 0
%vfunc = load ptr, ptr %vslot.addr, align 8
%virtualcalltmp = call i32 %vfunc(ptr %p)
```

`call_via_extra(ExtraBase* p)` 也是同样套路。

这里最重要的不是“call 语法长什么样”，而是：

- 槽位由静态类型决定
- 真正的目标由对象里的 vptr 决定
- 只要 vptr 指向正确的 vtable，派生实现就会被调用

## 10. 非虚调用也会做 this 调整

不是所有基类成员调用都会走 vtable。

像：

```c
w.test();
```

`test` 不是虚函数，生成器会直接调用 `AbstractBase__test`，但在调用之前要先把 `this` 调到 `AbstractBase` 子对象。

对应入口：

- [CodeGen::generateMemberCallExpr](/home/zeke/data/project/llvm_C++/CodeGen/CodeGen.cpp:7874)

raw IR 里：

```llvm
%base.addr = getelementptr inbounds %Worker, ptr %w, i32 0, i32 0
%this.cast.basecast = getelementptr inbounds %Worker, ptr %base.addr, i32 0, i32 0
%methodcalltmp = call i32 @AbstractBase__test(ptr %this.cast.basecast)
```

也就是说：

- 虚调用靠 vtable
- 非虚的基类成员调用靠静态 this 调整

两条路径都要知道对象内部的基类布局。

## 11. 抽象类为什么不能直接实例化

`createVTable()` 会把是否抽象记录进 `ClassIsAbstract`。

当 `generateVarDeclStmt()` 看到：

```c
AbstractBase x;
```

它会直接报错：

```text
Cannot instantiate abstract class: AbstractBase
```

入口在：

- [CodeGen::generateVarDeclStmt](/home/zeke/data/project/llvm_C++/CodeGen/CodeGen.cpp:8596)

这意味着抽象类在 IR 层不是“没有代码”，而是：

- 有类型
- 有 vtable
- 有纯虚 stub
- 但不能作为可实例化对象出现

## 12. 一句话收尾

这个项目里的“虚类到派生类 IR 生成”，本质上就是四张表和三条路径：

1. `StructType` 表示对象长什么样
2. `VTableEntries / VTableIndices` 表示虚槽位怎么排
3. `BaseSubobjectPaths / VPtrPaths` 表示对象内部怎么走
4. `generateVarDeclStmt`、`initializeVTablePointer`、`generateVTableCall` 把这些表真正落成 IR

如果你想继续对照看，最值得一起打开的是：

- `raw-ir`
- `CodeGen/CodeGen.cpp`
- `Parser/Parser.cpp`
- `Parser/SymbolTable.hpp`
