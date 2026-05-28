# 多继承下次级 vtable 是怎么生成和使用的：从 viewClass、secondary vtable 到 this 调整

> 这份文档专门解释当前 `llvm_C++` 项目里，多继承场景下“为什么需要次级 vtable、什么时候生成、生成时放什么函数指针、对象创建时如何写入、调用时如何利用它完成动态派发”。  
> 重点会对齐 `CodeGen.cpp` 里 `createClassType`、`createVTable`、`buildDispatchVTable`、`initializeVTablePointer`、`generateViewVirtualThunk` 这几条真实代码路径。

## 目录

1. [先给结论](#先给结论)
2. [为什么多继承会引出次级 vtable](#为什么多继承会引出次级-vtable)
3. [先建立几个核心术语](#先建立几个核心术语)
4. [对象布局阶段先把基类子对象路径记下来](#对象布局阶段先把基类子对象路径记下来)
5. [主虚表和次级虚表分别是什么](#主虚表和次级虚表分别是什么)
6. [次级 vtable 是在 `createVTable` 里什么时候生成的](#次级-vtable-是在-createvtable-里什么时候生成的)
7. [`resolveVirtualMethodForView` 如何决定某个基类视角最终该调用谁](#resolvevirtualmethodforview-如何决定某个基类视角最终该调用谁)
8. [`buildDispatchVTable` 如何为每个槽位选择目标函数](#builddispatchvtable-如何为每个槽位选择目标函数)
9. [为什么有时要生成 `generateVirtualThunk`，有时要生成 `generateViewVirtualThunk`](#为什么有时要生成-generatevirtualthunk有时要生成-generateviewvirtualthunk)
10. [对象创建时如何把次级 vtable 写进对应基类子对象](#对象创建时如何把次级-vtable-写进对应基类子对象)
11. [调用时是怎么真正用到次级 vtable 的](#调用时是怎么真正用到次级-vtable-的)
12. [用一个最小例子把整条链路跑一遍](#用一个最小例子把整条链路跑一遍)
13. [把 `ExtraBase*` 这条多态调用拆成“编译期分析”和“运行时派发”两层看](#把-extrabase-这条多态调用拆成编译期分析和运行时派发两层看)
14. [这个实现的设计特点和边界](#这个实现的设计特点和边界)
15. [一句话总结](#一句话总结)

---

## 先给结论

如果只记一句话，可以记住：

**这个项目里的次级 vtable，本质上是“为某个非主基类视角量身定做的一张虚表”，它让 `Base2*` 指向最派生对象时，仍然能沿着 `Base2` 这条视角正确做动态派发。**

更具体一点说：

- 主虚表通常对应“当前类对象的主视角”
- 次级虚表对应“某个基类子对象视角”
- 在多继承下，如果某个基类视角看到的虚函数实现已经被最派生类改写，直接复用基类原始 vtable 就不够了
- 这时编译器会专门生成一张 `MostDerived__vtable__as__Base` 形式的次级 vtable
- 并在对象初始化时，把这张表的地址写进对应基类子对象里的 vptr
- 后面如果通过 `Base*` 指针做虚调用，就会先拿到这张次级 vtable，再从里面找到正确的 thunk 或真实函数

---

## 为什么多继承会引出次级 vtable

单继承时，问题相对简单：

- 一个对象通常只有一条主继承链
- 动态派发只需要一张主 vtable
- `Base*` 指向 `Derived` 时，只要 vptr 指向 `Derived` 的主虚表即可

但多继承时，一个对象里会同时包含多个基类子对象。

例如：

```c
class A {
    virtual int fa();
};

class B {
    virtual int fb();
};

class C : public A, public B {
    virtual int fa();
    virtual int fb();
};
```

`C` 对象内部不是“只有一个统一的 base 部分”，而是更接近：

```text
C object
  ├─ A 子对象
  ├─ B 子对象
  └─ C 自己的字段
```

这意味着：

- `A*` 指向 `C` 时，它实际指向的是 `C` 里的 `A` 子对象
- `B*` 指向 `C` 时，它实际指向的是 `C` 里的 `B` 子对象

于是问题来了：

> 当 `B* p = &c; p->fb();` 发生时，`p` 读到的 vptr 应该指向哪张表？

如果直接让 `B` 子对象继续保留 `B` 自己原始 vtable`，那里面放的可能还是 `B::fb`，而不是 `C::fb`。  
所以在多继承下，某些基类视角需要一张“以该基类视角看 `C` 对象时的专用虚表”，这就是次级 vtable。

---

## 先建立几个核心术语

理解这部分代码，先记住 3 个词：

### 1. `mostDerivedClass`

也就是“当前正在为哪个最派生类构造虚表”。

例如：

- 当在构造 `C` 的虚表时，`mostDerivedClass = C`

### 2. `viewClass`

也就是“当前这张 vtable 是站在哪个类视角看对象”。

例如：

- `C__vtable`
  - `viewClass = C`
- `C__vtable__as__B`
  - `viewClass = B`

这张表的调用者会把 `this` 当成 `B*` 来看待。

### 3. `ownerClass`

也就是“真正定义这个虚函数实现的类是谁”。

例如：

- 视角是 `B`
- 但最终实现可能在 `C`
- 那么 `viewClass = B`，`ownerClass = C`

这三个类名不一定相同。

---

## 对象布局阶段先把基类子对象路径记下来

次级 vtable 能成立，前提是后端先知道：

> 某个基类子对象在最终对象里到底嵌套在什么位置。

这一层发生在 `createClassType`，对应 `CodeGen.cpp` 里的类布局构造逻辑。

### 它做了什么

在 [CodeGen.cpp](/home/zeke/data/project/llvm_C++/CodeGen/CodeGen.cpp) 的 `createClassType` 中，后端会：

- 把每个基类类型作为当前类结构体里的一个字段放进去
- 为每个基类记录一条路径 `BaseSubobjectPaths[class][base]`
- 为当前类记录主 vptr 在对象内的路径 `VPtrPaths[class]`

相关成员定义在 [CodeGen.hpp](/home/zeke/data/project/llvm_C++/CodeGen/CodeGen.hpp)：

- `BaseSubobjectPaths`：见 [CodeGen.hpp#L74](/home/zeke/data/project/llvm_C++/CodeGen/CodeGen.hpp#L74)
- `VPtrPaths`：见 [CodeGen.hpp#L80](/home/zeke/data/project/llvm_C++/CodeGen/CodeGen.hpp#L80)

### 路径是什么意思

路径是一个 `vector<unsigned>`，表示“从对象根地址开始，连续做几次 `CreateStructGEP`，才能走到目标子对象或目标字段”。

例如，假设对象布局近似是：

```text
C
  field[0] = A 子对象
  field[1] = B 子对象
  field[2] = C 自己字段
```

那么可能有：

- `BaseSubobjectPaths["C"]["A"] = {0}`
- `BaseSubobjectPaths["C"]["B"] = {1}`

如果 `B` 自己内部的 vptr 在它的第 0 个槽位，那么：

- `VPtrPaths["B"] = {0}`

于是当 `B` 作为 `C` 的一个基类子对象嵌进去时，`B` 视角下的 vptr 在 `C` 对象里的完整路径就是：

```text
BaseSubobjectPaths["C"]["B"] + VPtrPaths["B"]
= {1} + {0}
= {1, 0}
```

这件事后面会被复用到：

- 构造次级 vtable
- 初始化次级 vptr
- 通过基类视角做虚调用

### 布局图

```mermaid
flowchart TD
    A["createClassType(C)"] --> B["把每个基类作为嵌套子对象放入 C 的 StructType"]
    B --> C["记录 BaseSubobjectPaths[C][A] = A 子对象路径"]
    B --> D["记录 BaseSubobjectPaths[C][B] = B 子对象路径"]
    B --> E["确定主 vptr 路径 VPtrPaths[C]"]
    C --> F["后续用于 this 上转型"]
    D --> G["后续用于次级 vtable 初始化"]
    E --> H["后续用于主视角虚调用"]
```

---

## 主虚表和次级虚表分别是什么

在这个项目里：

- `VTableGlobals[className]`
  - 保存主虚表
- `SecondaryVTableGlobals[className][baseClass]`
  - 保存某个基类视角下的次级虚表

对应定义在 [CodeGen.hpp#L77](/home/zeke/data/project/llvm_C++/CodeGen/CodeGen.hpp#L77) 到 [CodeGen.hpp#L80](/home/zeke/data/project/llvm_C++/CodeGen/CodeGen.hpp#L80)。

可以把它理解成：

- `C__vtable`
  - “以 `C` 自己视角看 `C` 对象”的虚表
- `C__vtable__as__B`
  - “以 `B` 视角看 `C` 对象”的虚表

主虚表不是“对象里唯一的表”，它只是当前对象最主要的那张表。  
多继承下，其他基类子对象可能还会各自携带一张专门的次级表。

---

## 次级 vtable 是在 `createVTable` 里什么时候生成的

这段逻辑就在你提到的那部分，也就是 `createVTable` 里从 [CodeGen.cpp#L6142](/home/zeke/data/project/llvm_C++/CodeGen/CodeGen.cpp#L6142) 开始的代码。

### 它的整体思路

对当前最派生类 `className` 来说：

1. 先生成主虚表
2. 然后遍历当前类对象里的所有基类子对象
3. 对每个基类视角判断：
   - 这个基类本身有没有虚表
   - 它的 vptr 是否和主视角共用
   - 站在这个基类视角看，虚函数目标是否已经被最派生类改写
4. 只有当“这个基类视角的虚表内容已经和原始基类虚表不一样”时，才生成一张次级虚表

### 伪代码

```text
createVTable(C):
  先构造 C 的主虚表

  对 C 对象里的每个 baseClass 子对象:
    如果 baseClass 没有自己的 vptr 或没有 vtable:
      跳过

    计算该 baseClass 子对象内 vptr 在 C 对象里的完整路径

    如果这个路径和主 vptr 路径相同:
      说明它就是主视角
      跳过

    拿 baseClass 原始 vtable entries 做一份副本
    对每个 entry 重新解析：
      “从 C 作为最派生类、以 baseClass 视角看，这个槽位最终该指向谁？”

    如果解析后结果和原始 baseClass vtable 完全一样:
      不需要专门生成次级 vtable
      跳过

    否则:
      buildDispatchVTable(C, baseClass, specializedEntries,
                          "C__vtable__as__" + baseClass)
      SecondaryVTableGlobals[C][baseClass] = 这张新表
```

### 关键判断点

#### 1. 这个基类视角有没有自己独立的 vptr

如果某个基类根本没有虚函数，或者没有 vptr，那当然不需要次级 vtable。

#### 2. 这个视角是不是其实已经和主视角共用同一个 vptr

代码会把该基类视角的完整 vptr 路径和主视角 vptr 路径比较。  
如果一样，说明这是“主链那条视角”，已经由主虚表负责，不需要再生成次级表。

#### 3. 这个视角下的槽位内容有没有变化

这是最关键的一步。

代码会取出 `baseClass` 原始的 `VTableEntries[baseClass]`，然后逐个槽位调用：

- `resolveVirtualMethodForView(className, baseClass, methodName, resolvedEntry)`

如果解析出的 `resolvedEntry` 和原始 entry 不同，就说明：

> 站在 `baseClass` 视角看 `className` 对象时，这个槽位已经不是原来那套语义了

这时就必须生成次级 vtable。

### 决策图

```mermaid
flowchart TD
    A["createVTable(className)"] --> B["先生成主虚表"]
    B --> C["遍历 BaseSubobjectPaths[className] 中的每个 baseClass"]
    C --> D{"baseClass 有 vptr 且有 vtable 吗?"}
    D -- 否 --> C
    D -- 是 --> E["计算 fullVPtrPath = basePath + VPtrPaths[baseClass]"]
    E --> F{"fullVPtrPath == primaryVPtrPath ?"}
    F -- 是 --> C
    F -- 否 --> G["复制 baseClass 的原始 VTableEntries"]
    G --> H["逐槽位调用 resolveVirtualMethodForView 重新解析最终目标"]
    H --> I{"解析后内容是否和原始表不同?"}
    I -- 否 --> C
    I -- 是 --> J["buildDispatchVTable(className, baseClass, specializedEntries, className__vtable__as__baseClass)"]
    J --> K["SecondaryVTableGlobals[className][baseClass] = 新表"]
    K --> C
```

---

## `resolveVirtualMethodForView` 如何决定某个基类视角最终该调用谁

这个函数的作用非常关键，它定义了：

> 当最派生类是 `mostDerivedClass`，当前视角是 `viewClass` 时，某个虚函数槽位最终应该落到哪个实现上。

对应代码是 [CodeGen.cpp#L4197](/home/zeke/data/project/llvm_C++/CodeGen/CodeGen.cpp#L4197)。

### 它的策略

它会从 `mostDerivedClass` 开始递归向下找：

1. 先看当前类有没有自己声明这个虚函数
   - 有就直接返回这个实现
2. 如果当前类已经走到 `viewClass`
   - 再从 `viewClass` 自己原始的 `VTableEntries` 里兜底找
3. 否则继续沿继承链递归
   - 但只沿着“能够通往 `viewClass` 这条视角”的路径继续找

换句话说，它不是简单地“全图乱搜”，而是在回答：

> 对 `mostDerivedClass` 这个最终对象来说，从 `viewClass` 这条继承视角看，这个槽位最终应该看到哪一个覆盖结果？

### 它为什么重要

因为次级 vtable 的每个槽位，都不是简单复制基类原表，而是：

```text
baseClass 的原始槽位
  -> 站在 mostDerivedClass + viewClass 上重新解析
  -> 变成 specialized entry
```

没有这一步，就不知道 `B` 视角下的某个槽位是不是已经该指向 `C::fb` 而不是 `B::fb`。

---

## `buildDispatchVTable` 如何为每个槽位选择目标函数

当次级表确定“要生成”之后，真正填表是在 `buildDispatchVTable`，对应 [CodeGen.cpp#L6013](/home/zeke/data/project/llvm_C++/CodeGen/CodeGen.cpp#L6013)。

它会遍历最终的 `entries`，为每个槽位选一个可以放进 vtable 的函数符号。

### 选择规则

#### 1. 纯虚函数

如果槽位还是纯虚函数，就生成一个 pure virtual stub 填进去。

#### 2. `ownerClass == viewClass`

如果最终实现就定义在当前视角类本身上，那最简单，直接把真实函数符号放进去。

#### 3. `ownerClass` 是 `viewClass` 内部可达的基类

如果从 `viewClass` 出发，能通过普通基类路径走到 `ownerClass`，就生成一个普通虚 thunk：

- `generateVirtualThunk(viewClass, entry)`

这个 thunk 的职责是：

- 接收一个 `viewClass* this`
- 继续沿着 `viewClass -> ownerClass` 的基类路径做 `this` 调整
- 然后调用真实实现

#### 4. `ownerClass` 不在 `viewClass` 自己的内部路径里

这时会生成：

- `generateViewVirtualThunk(mostDerivedClass, viewClass, entry)`

这是次级 vtable 最关键的部分。

它解决的是这种场景：

> 当前调用者拿到的是 `viewClass*`，但最终实现属于最派生类本体，或者属于当前 `viewClass` 外部的另一条子对象路径。

这时不能只靠“在 `viewClass` 内继续走基类路径”来调整 `this`，而要：

- 先知道 `viewClass` 子对象在最派生对象里的字节偏移
- 再知道 `ownerClass` 子对象在最派生对象里的字节偏移
- 用两者差值把 `this` 从 `viewClass*` 调整到 `ownerClass*`

### 槽位目标选择图

```mermaid
flowchart TD
    A["buildDispatchVTable(mostDerivedClass, viewClass, entries)"] --> B["遍历每个 entry"]
    B --> C{"entry.isPureVirtual ?"}
    C -- 是 --> D["generatePureVirtualStub"]
    C -- 否 --> E{"entry.ownerClass == viewClass ?"}
    E -- 是 --> F["直接放真实函数 entry.mangledName"]
    E -- 否 --> G{"lookupBaseSubobjectPath(viewClass, ownerClass) 成立?"}
    G -- 是 --> H["generateVirtualThunk(viewClass, entry)"]
    G -- 否 --> I["generateViewVirtualThunk(mostDerivedClass, viewClass, entry)"]
    D --> J["把函数指针 bitcast 成 opaque ptr 填进 vtable"]
    F --> J
    H --> J
    I --> J
```

---

## 为什么有时要生成 `generateVirtualThunk`，有时要生成 `generateViewVirtualThunk`

这是这套实现里最容易混淆的地方。

### `generateVirtualThunk`

对应 [CodeGen.cpp#L4789](/home/zeke/data/project/llvm_C++/CodeGen/CodeGen.cpp#L4789)。

它适用于：

> `ownerClass` 仍然位于 `viewClass` 的内部继承路径里

也就是说，当前拿到的是 `viewClass*`，只需要继续“往里钻”就能到真正实现所属类。

例如：

```text
viewClass = B
ownerClass = B 的某个基类
```

这时 thunk 可以直接按 `lookupBaseSubobjectPath(viewClass, ownerClass)` 的路径连做几次 GEP，把 `this` 调整到 ownerClass 子对象起点。

### `generateViewVirtualThunk`

对应 [CodeGen.cpp#L4881](/home/zeke/data/project/llvm_C++/CodeGen/CodeGen.cpp#L4881)。

它适用于：

> `ownerClass` 不在 `viewClass` 自己这条内部路径里

最典型的情况就是：

- 当前视角是 `B`
- 最终实现却在最派生类 `C`

例如：

```c
class A { virtual int fa(); };
class B { virtual int fb(); };
class C : public A, public B {
    virtual int fb();
};
```

当通过 `B*` 去调用 `fb` 时：

- `viewClass = B`
- `ownerClass = C`

此时不可能从 `B` 内部“向下走基类路径”到 `C`，因为 `C` 不是 `B` 的基类。  
所以只能从“最派生对象整体布局”的角度，计算：

```text
byteDelta = offset(ownerClass in mostDerivedClass)
          - offset(viewClass in mostDerivedClass)
```

然后把 `this` 做一个字节级地址调整，再转成 `ownerClass*`。

### 这一点非常关键

也就是说：

- `generateVirtualThunk`
  - 解决“视角类内部还能直接走到实现类”的情况
- `generateViewVirtualThunk`
  - 解决“视角类本身到不了实现类，只能借助最派生对象整体布局做横向/回退调整”的情况

---

## 对象创建时如何把次级 vtable 写进对应基类子对象

次级表生成完还不够，必须真的写进对象里。  
这一步发生在 `initializeVTablePointer`，对应 [CodeGen.cpp#L5029](/home/zeke/data/project/llvm_C++/CodeGen/CodeGen.cpp#L5029)。

### 它做的事

1. 先处理主 vptr
   - 如果当前类有主 vptr 路径，就把主虚表地址写到那里
2. 再遍历 `BaseSubobjectPaths[className]` 里的每个基类子对象
3. 对每个有自己 vptr 的基类，计算它在当前对象里的完整 vptr 路径
4. 然后优先看：
   - `SecondaryVTableGlobals[className][baseClass]` 里有没有专门的次级表
5. 如果有，就写次级表地址
6. 如果没有，就退回写基类自己的主虚表地址

这一步非常重要，因为它说明：

**次级 vtable 的使用不是调用时临时切换出来的，而是在对象构造阶段就已经把不同基类子对象的 vptr 预先写好了。**

### 初始化图

```mermaid
flowchart TD
    A["initializeVTablePointer(className, objectAddress)"] --> B["写主 vptr -> 主虚表"]
    B --> C["遍历当前对象里的每个 baseClass 子对象"]
    C --> D{"该 baseClass 有独立 vptr 吗?"}
    D -- 否 --> C
    D -- 是 --> E["计算 fullVPtrPath = basePath + VPtrPaths[baseClass]"]
    E --> F{"是否存在 SecondaryVTableGlobals[className][baseClass]?"}
    F -- 是 --> G["写入 className__vtable__as__baseClass"]
    F -- 否 --> H["写入 baseClass 自己的主虚表"]
    G --> C
    H --> C
```

---

## 调用时是怎么真正用到次级 vtable 的

调用点并不会显式区分“这是主表还是次级表”，它只会：

1. 根据静态类型 `recordType` 找该方法在这个视角下的槽位编号
2. 按 `VPtrPaths[recordType]` 去对象里读 vptr
3. 从这根 vptr 指向的表里取函数指针
4. 还原函数类型并 `call`

对应实现是 `generateVTableCall`，见 [CodeGen.cpp#L5125](/home/zeke/data/project/llvm_C++/CodeGen/CodeGen.cpp#L5125)。

真正的关键在于：

- 如果对象当前就是 `B*`
- 那它指向的其实是对象里的 `B` 子对象
- 这个 `B` 子对象里的 vptr 在初始化时已经被写成了：
  - 专门的 `C__vtable__as__B`
  - 或者基类原表

所以调用时无需再额外判断：

> “我现在是不是在走次级表？”

因为对象内部的 vptr 已经天然把这件事编码好了。

### 运行时视角图

```mermaid
sequenceDiagram
    participant CallSite as 调用点 B* p
    participant Obj as C 对象里的 B 子对象
    participant VPtr as B 子对象内的 vptr
    participant SVT as C__vtable__as__B
    participant Thunk as view thunk / virtual thunk
    participant Impl as 最终实现函数

    CallSite->>Obj: p->fb()
    Obj->>VPtr: 读取 vptr
    VPtr->>SVT: 指向次级 vtable
    SVT->>Thunk: 按槽位取出函数指针
    Thunk->>Impl: 调整 this 后转调真实实现
```

---

## 用一个最小例子把整条链路跑一遍

考虑下面这个最小例子：

```c
class A {
    virtual int fa() { return 1; }
};

class B {
    virtual int fb() { return 2; }
};

class C : public A, public B {
    virtual int fa() { return 10; }
    virtual int fb() { return 20; }
};
```

### 1. 布局阶段

`createClassType(C)` 近似得到：

```text
C
  ├─ field[0] = A 子对象
  ├─ field[1] = B 子对象
  └─ 其他字段...
```

并记录：

- `BaseSubobjectPaths["C"]["A"] = {0}`
- `BaseSubobjectPaths["C"]["B"] = {1}`

如果 `A` 和 `B` 各自都在自己的对象起点有 vptr，那么：

- `VPtrPaths["A"] = {0}`
- `VPtrPaths["B"] = {0}`

于是：

- `C` 主视角的 vptr 路径可能来自 `A`，即 `{0, 0}`
- `B` 视角的 vptr 路径在 `C` 对象里是 `{1, 0}`

### 2. 主虚表

`createVTable("C", classDecl)` 先构造主虚表。  
由于实现里主表是“先继承第一个已有虚表的基类”，所以它会优先沿第一条带虚表的基类链来做主表。

### 3. 次级虚表

随后它会检查 `B` 视角：

- `B` 有自己的 vptr
- `B` 的完整 vptr 路径 `{1,0}` 不等于主视角路径 `{0,0}`
- 拿 `VTableEntries["B"]` 复制一份出来
- 对 `fb` 重新调用 `resolveVirtualMethodForView("C", "B", "fb", resolvedEntry)`

此时解析结果会是：

- 原始 `B` 视角 entry 可能指向 `B::fb`
- 但现在 `C` 已经重写了它
- 所以 `resolvedEntry.ownerClass = C`

于是说明：

> `B` 视角下这张表已经不能继续复用 `B` 自己原始 vtable 了

所以生成：

```text
C__vtable__as__B
```

### 4. 次级表槽位里放什么

因为：

- `viewClass = B`
- `ownerClass = C`

`buildDispatchVTable` 会发现没法从 `B` 内部直接走到 `C`，于是生成：

- `generateViewVirtualThunk("C", "B", entry)`

这张次级表的对应槽位里放的就不是 `B::fb`，而是这个 thunk。

### 5. 对象初始化

当 `C c;` 被创建时：

- `A` 子对象里的 vptr 会被写成主表
- `B` 子对象里的 vptr 会被写成 `C__vtable__as__B`

### 6. 调用

当：

```c
B* p = &c;
p->fb();
```

发生时：

- `p` 指向 `C` 里的 `B` 子对象
- 取出该子对象的 vptr
- 实际读到的是 `C__vtable__as__B`
- 槽位里拿到的是 thunk
- thunk 把 `this` 从 `B*` 调整成 `C*`
- 最终调用 `C::fb`

这就是次级 vtable 存在的全部意义。

---

## 把 `test_worker_layout_minimal` 这个真实例子对上 IR

你这次贴出来的 IR，正好就是项目里的：

- [test_worker_layout_minimal.c](/home/zeke/data/project/llvm_C++/tests/cases/test_worker_layout_minimal.c)
- [01_raw_ir.txt](/home/zeke/data/project/llvm_C++/artifacts/test_worker_layout_minimal/ir/01_raw_ir.txt)

先把测试里的核心定义摘出来：

```c
class AbstractBase {
    int a;
    virtual int fa() { return 10 + a; }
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

并且在 `main` 里有这两句：

```c
AbstractBase* ap = &w;
ExtraBase* ep = &w;
```

这就意味着：

- `ap` 指向 `Worker` 里的 `AbstractBase` 子对象
- `ep` 指向 `Worker` 里的 `ExtraBase` 子对象

### 1. 为什么对象布局是这样的

IR 里先给出：

```llvm
%AbstractBase = type { ptr, i32 }
%ExtraBase = type { ptr, i32 }
%Worker = type { %AbstractBase, %ExtraBase, i32 }
```

对应关系非常直接：

- `AbstractBase`
  - `ptr` 是它自己的 vptr
  - `i32` 是字段 `a`
- `ExtraBase`
  - `ptr` 是它自己的 vptr
  - `i32` 是字段 `b`
- `Worker`
  - 第 0 个字段是 `AbstractBase` 子对象
  - 第 1 个字段是 `ExtraBase` 子对象
  - 第 2 个字段是 `c`

所以 `Worker` 的内存可以近似看成：

```text
Worker
  offset 0   -> AbstractBase 子对象
      offset 0   -> AbstractBase 的 vptr
      offset 8   -> a

  offset 16  -> ExtraBase 子对象
      offset 16  -> ExtraBase 的 vptr
      offset 24  -> b

  offset 32  -> c
```

`AbstractBase` 和 `ExtraBase` 由于都包含一个 `ptr` 和一个 `i32`，在当前目标布局下大小都是 16 字节，因此：

- `ExtraBase` 子对象相对 `Worker` 根地址的偏移正好是 `16`

这一点后面会直接出现在 thunk 里的 `-16`。

### 2. 为什么 `Worker__vtable` 是 `[2 x ptr]`

IR 里有：

```llvm
@Worker__vtable = private constant [2 x ptr] [ptr @Worker__fa, ptr @Worker__fb]
```

这是 `Worker` 主视角的虚表。

它之所以有 2 个槽位，是因为这个项目的主虚表构造规则是：

1. 先继承第一个带虚表基类的槽位布局
2. 再对当前类的虚函数做“覆盖或追加”

对 `Worker` 来说：

- 第一个带虚表的基类是 `AbstractBase`
- `AbstractBase` 原始虚表里有一个槽位：`fa`
- `Worker` 重写了 `fa`
- `Worker` 还新增了一个从 `ExtraBase` 视角能看到的虚函数 `fb`

于是 `Worker` 主表最终变成：

```text
slot 0 -> Worker::fa
slot 1 -> Worker::fb
```

这张表是给：

- `Worker` 自己的静态类型调用
- 主视角，也就是沿第一条虚表继承链的调用

使用的。

### 3. 为什么 `ExtraBase` 视角不能直接复用 `Worker__vtable`

你最关心的是这句：

```llvm
@Worker__vtable__as__ExtraBase = private constant [1 x ptr] [ptr @Worker__vthunk__as__ExtraBase__Worker__fb]
```

要理解它，先看 `call_via_extra`：

```llvm
define i32 @call_via_extra(ptr %p) {
entry:
  %vptr.addr = getelementptr inbounds %ExtraBase, ptr %p2, i32 0, i32 0
  %vptr = load ptr, ptr %vptr.addr, align 8
  %vslot.addr = getelementptr ptr, ptr %vptr, i32 0
  %vfunc = load ptr, ptr %vslot.addr, align 8
  %virtualcalltmp = call i32 %vfunc(ptr %p2)
  ret i32 %virtualcalltmp
}
```

这里的重点是：

- `%p2` 的静态类型是 `ExtraBase*`
- 调用 `%vfunc` 时，传进去的也是 `%p2`
- 也就是说，槽位里的函数必须能接受一个“指向 `ExtraBase` 子对象起点”的 `this`

但是 `Worker__fb` 的实现不是按 `ExtraBase*` 写的，而是按 `Worker*` 写的：

```llvm
define i32 @Worker__fb(ptr %this) {
entry:
  %b.addr = getelementptr inbounds %Worker, ptr %this, i32 0, i32 1
  %b.addr2 = getelementptr inbounds %ExtraBase, ptr %b.addr, i32 0, i32 1
  %c.addr = getelementptr inbounds %Worker, ptr %this, i32 0, i32 2
  ...
}
```

它把 `%this` 当成的是 `Worker` 对象根地址：

- `%Worker, 0, 1` 表示“走到 Worker 里的 ExtraBase 子对象”
- `%Worker, 0, 2` 表示“走到 Worker 里的 c”

如果你把一个 `ExtraBase*` 直接传给 `Worker__fb`，那 `%this` 就不再是 `Worker` 根地址，而是：

- `Worker + 16`

也就是 `ExtraBase` 子对象的地址。

这样一来，`Worker__fb` 里的 GEP 全都会从错误的基地址开始计算，结果当然就错了。

### 4. 为什么必须有 thunk

所以 `ExtraBase` 视角下的槽位不能直接放：

```llvm
ptr @Worker__fb
```

而必须先放一个中间函数，把 `this` 从 `ExtraBase*` 调回 `Worker*`。

这就是：

```llvm
define internal i32 @Worker__vthunk__as__ExtraBase__Worker__fb(ptr %this) {
entry:
  %this.adjust = getelementptr inbounds i8, ptr %this, i64 -16
  %thunkcall = call i32 @Worker__fb(ptr %this.adjust)
  ret i32 %thunkcall
}
```

这个 thunk 做的事情只有一件：

- 当前 `%this` 是 `ExtraBase*`
- `ExtraBase` 子对象位于 `Worker` 根地址之后 `16` 字节
- 所以向回退 `16` 字节，就能回到 `Worker` 根地址

于是：

```text
ExtraBase* this
  -> this - 16
  -> Worker* this
  -> 调 Worker__fb
```

这就是为什么这里会看到：

```llvm
@Worker__vtable__as__ExtraBase =
  private constant [1 x ptr]
  [ptr @Worker__vthunk__as__ExtraBase__Worker__fb]
```

而不是直接：

```llvm
@Worker__vtable__as__ExtraBase =
  private constant [1 x ptr]
  [ptr @Worker__fb]
```

### 5. 为什么这张次级表只有 1 个槽位

因为它表示的是“`ExtraBase` 视角”。

`ExtraBase` 自己的接口里只有一个虚函数：

```c
virtual int fb();
```

所以从 `ExtraBase*` 看对象时，虚表布局只需要保留 `ExtraBase` 那套槽位形状，也就是 1 个槽位。

也就是说：

- `@ExtraBase__vtable = [1 x ptr] [ptr @ExtraBase__fb]`
- `@Worker__vtable__as__ExtraBase = [1 x ptr] [ptr @Worker__vthunk__as__ExtraBase__Worker__fb]`

两者的“形状”一样，区别只在于槽位内容：

- 基类原表槽位里是 `ExtraBase__fb`
- 最派生类 `Worker` 的次级表槽位里是“经过 this 调整后再调 `Worker__fb` 的 thunk”

### 6. 为什么 `AbstractBase` 没有单独的 `Worker__vtable__as__AbstractBase`

因为在这个测试里，`AbstractBase` 是第一条带虚表的基类视角，也就是主视角。

它对应的 vptr 已经直接被写成主虚表：

```llvm
store ptr @Worker__vtable, ptr %vptr.addr1, align 8
```

而 `ExtraBase` 是第二个独立的带虚表基类，它的 vptr 路径和主视角不同，所以才需要额外一张：

```llvm
store ptr @Worker__vtable__as__ExtraBase, ptr %base.vptr.addr2, align 8
```

### 7. 这一段 IR 的最短翻译

把你贴出来的这几行：

```llvm
%AbstractBase = type { ptr, i32 }
%ExtraBase = type { ptr, i32 }
%Worker = type { %AbstractBase, %ExtraBase, i32 }

@AbstractBase__vtable = private constant [1 x ptr] [ptr @AbstractBase__fa]
@ExtraBase__vtable = private constant [1 x ptr] [ptr @ExtraBase__fb]
@Worker__vtable = private constant [2 x ptr] [ptr @Worker__fa, ptr @Worker__fb]
@Worker__vtable__as__ExtraBase = private constant [1 x ptr] [ptr @Worker__vthunk__as__ExtraBase__Worker__fb]
```

翻成人话就是：

```text
Worker 对象里有两个独立的带 vptr 的基类子对象：
  1. AbstractBase 子对象
  2. ExtraBase 子对象

主视角走 Worker__vtable
  - fa 槽位 -> Worker::fa
  - fb 槽位 -> Worker::fb

ExtraBase 视角不能直接用 Worker::fb，
因为 ExtraBase* 指向的是对象内部偏移 16 的子对象，
而 Worker::fb 需要的是 Worker 根地址。

所以编译器专门为 ExtraBase 视角生成一张次级表：
  Worker__vtable__as__ExtraBase

它唯一的槽位放的是一个 thunk：
  Worker__vthunk__as__ExtraBase__Worker__fb

这个 thunk 会先把 this 从 ExtraBase* 调整回 Worker*，
再调用真正的 Worker::fb。
```

---

## 把 `ExtraBase*` 这条多态调用拆成“编译期分析”和“运行时派发”两层看

很多人看到这段 IR 时，最容易混淆的一点是：

> “`call_via_extra(p)` 最后能调用到 `Worker__fb`，是不是调用发生时才去分析出这是 `Worker`？”

更准确的答案是：

- **编译期分析的是静态视角**
  - 这里分析出：`p` 的静态类型是 `ExtraBase*`
  - 要调用的方法是 `fb`
  - 这是虚调用
  - 在 `ExtraBase` 视角下，`fb` 对应的槽位编号是 `0`
- **运行时决定的是最终目标**
  - 运行时只会从对象里读 vptr
  - 这根 vptr 事先已经被初始化成 `Worker__vtable__as__ExtraBase`
  - 再从 slot 0 取出 thunk
  - thunk 把 `this` 调整回 `Worker*`
  - 最终调用 `Worker__fb`

也就是说：

**编译器在生成 IR 时不会直接把 `p->fb()` 写死成 `call @Worker__fb(...)`，而是先按 `ExtraBase` 这条静态视角生成“读 vptr -> 取槽位 -> 调函数指针”的通用虚调用逻辑。**

### 1. 编译期到底分析了什么

以这个函数为例：

```c
int call_via_extra(ExtraBase* p) {
    return p->fb();
}
```

编译期大致会做下面这些分析：

1. `Parser` 先把 `p->fb()` 解析成 `MemberCallExprAST`
2. 在 AST 里记录：
   - `RecordType = ExtraBase`
   - `MethodName = fb`
   - `IsVirtual = true`
3. `CodeGen` 生成类布局时，记录：
   - `Worker` 里 `ExtraBase` 子对象的位置
   - `ExtraBase` 视角下 vptr 在对象内的位置
4. `createVTable(Worker)` 时，重新分析：
   - “如果最派生类是 `Worker`，站在 `ExtraBase` 视角看，`fb` 这个槽位最终该放谁？”
5. 发现：
   - 原始 `ExtraBase` 表里是 `ExtraBase__fb`
   - 但现在最终应该落到 `Worker` 的实现
   - 且 `ExtraBase*` 不能直接传给 `Worker__fb`
6. 因此：
   - 生成 thunk `Worker__vthunk__as__ExtraBase__Worker__fb`
   - 生成次级表 `Worker__vtable__as__ExtraBase`
   - 在对象初始化时，把这张表写进 `Worker` 里的 `ExtraBase` 子对象 vptr

### 2. 编译期分析流程图

```mermaid
flowchart TD
    A["源码: p->fb()<br/>其中 p 的静态类型是 ExtraBase*"] --> B["Parser 构造 MemberCallExprAST"]
    B --> C["记录 RecordType = ExtraBase<br/>MethodName = fb<br/>IsVirtual = true"]
    C --> D["CodeGen::createClassType(Worker)<br/>记录 BaseSubobjectPaths 和 VPtrPaths"]
    D --> E["CodeGen::createVTable(Worker)"]
    E --> F["取出 ExtraBase 原始槽位布局"]
    F --> G["resolveVirtualMethodForView(Worker, ExtraBase, fb)"]
    G --> H{"最终槽位是否仍等于 ExtraBase 原始实现?"}
    H -- 否 --> I["需要专门生成次级表"]
    I --> J["buildDispatchVTable(Worker, ExtraBase, ...)"]
    J --> K["发现不能直接放 Worker__fb"]
    K --> L["生成 Worker__vthunk__as__ExtraBase__Worker__fb"]
    L --> M["生成 @Worker__vtable__as__ExtraBase"]
    M --> N["initializeVTablePointer 时写入 ExtraBase 子对象 vptr"]
```

### 3. 运行时又发生了什么

再看 IR：

```llvm
define i32 @call_via_extra(ptr %p) {
entry:
  %vptr.addr = getelementptr inbounds %ExtraBase, ptr %p2, i32 0, i32 0
  %vptr = load ptr, ptr %vptr.addr, align 8
  %vslot.addr = getelementptr ptr, ptr %vptr, i32 0
  %vfunc = load ptr, ptr %vslot.addr, align 8
  %virtualcalltmp = call i32 %vfunc(ptr %p2)
  ret i32 %virtualcalltmp
}
```

这里可以看到：

- 它按 `ExtraBase` 布局去读 `p->vptr`
- 再按 slot `0` 取函数指针
- 最后把 `ExtraBase*` 直接传给槽位里的函数

所以运行时做的并不是“重新分析继承关系”，而是：

1. 从对象里读 vptr
2. 从 vtable 里读槽位
3. 调用槽位里的函数

### 4. 运行时派发流程图

```mermaid
flowchart TD
    A["call_via_extra(ep)"] --> B["ep 的静态类型是 ExtraBase*"]
    B --> C["按 ExtraBase 布局取 ep->vptr"]
    C --> D["读到 @Worker__vtable__as__ExtraBase"]
    D --> E["按 slot 0 取函数指针"]
    E --> F["得到 @Worker__vthunk__as__ExtraBase__Worker__fb"]
    F --> G["用 ExtraBase* 调 thunk"]
    G --> H["thunk 把 this 从 ExtraBase* 调整成 Worker*"]
    H --> I["调用真正的 @Worker__fb"]
    I --> J["返回 205"]
```

### 5. 为什么这里必须分清“编译期分析”和“运行时派发”

因为这两层做的事情完全不同：

- 编译期负责把“静态类型视角”和“对象模型规则”编码进：
  - 类布局
  - vptr 写入位置
  - 主表 / 次级表
  - thunk
- 运行时负责按已经编码好的规则机械执行：
  - 读 vptr
  - 取槽位
  - 调函数

也就是说，运行时根本不需要再懂“多继承”“次级表”“视角类”这些概念。  
这些复杂性都已经在编译期被提前消化掉了。

### 6. 一句话收束这一节

`ExtraBase*` 这条多态调用在生成 IR 时，编译器分析的是“该调用的静态视角是 `ExtraBase`，因此应该走 `ExtraBase` 的 vptr 和槽位布局”；而运行时只是顺着对象里已经预先写好的 `Worker__vtable__as__ExtraBase` 取到 thunk，再由 thunk 完成 `this` 调整并跳转到 `Worker__fb`。

---

## 这个实现的设计特点和边界

### 设计特点

- 它不是把“所有虚函数都硬塞进一张超大主表”
- 而是区分：
  - 主视角主虚表
  - 非主基类视角的次级虚表
- 对象里每个有多态能力的基类子对象，都有机会拥有自己的 vptr
- `this` 调整不是在调用点硬编码，而是放进 thunk 里统一处理

### 工程上很漂亮的一点

对象初始化和调用阶段是解耦的：

- 初始化阶段只负责把正确的表地址写进正确的 vptr
- 调用阶段只负责“按静态类型读 vptr -> 按槽位取函数”

这样运行时路径就比较干净。

### 边界

这套实现支持的是“基础面向对象对象模型”，不是完整工业级 C++ ABI：

- 没有虚继承 ABI 兼容层
- 没有 RTTI / `dynamic_cast`
- 没有 Itanium ABI 那种完整对象模型约束
- 次级表构造逻辑服务于当前教学型编译器，不等价于 GCC/Clang 的全部细节

但对“单继承、多继承、虚函数、动态派发、纯虚函数和抽象类”这条核心能力链来说，已经是完整可运行的。

---

## 一句话总结

多继承下的次级 vtable，本质上是“针对某个基类视角定制的一张专用虚表”；它由 `createVTable` 在检测到“该视角的虚函数解析结果已不同于原始基类表”时生成，由 `initializeVTablePointer` 写入对应基类子对象的 vptr，并在运行时通过 `generateVTableCall` + thunk 完成正确的 `this` 调整和动态派发。
