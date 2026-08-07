# dynamic_cast、shared_ptr、unique_ptr 分别是什么意思，内部结构是什么样子的

这篇笔记想回答 3 个很常见、但又很容易混在一起的问题：

1. `dynamic_cast` 到底是什么意思，它为什么能“安全下转型”？
2. `shared_ptr` 为什么能共享对象所有权，它内部到底存了什么？
3. `unique_ptr` 为什么通常很轻，它和 `shared_ptr` 本质区别是什么？

这 3 个概念都和 C++ 的对象模型有关，但层次不一样：

- `dynamic_cast` 是运行时类型识别和指针调整机制
- `shared_ptr` 是共享所有权智能指针
- `unique_ptr` 是独占所有权智能指针

要先强调一个很重要的前提：

> 标准并没有强制规定它们的具体内存布局。

所以我们下面讲的“内部结构”，本质上是：

- 标准语义
- 主流编译器/标准库实现思路
- 常见 ABI 下的典型布局

不是“所有编译器都必须一字不差这么实现”。

---

## 1. dynamic_cast 是什么意思

`dynamic_cast` 用来做“带运行时检查的类型转换”，最典型的场景是继承体系里的安全转换。

最常见的是这几类：

1. 基类指针转派生类指针
2. 基类引用转派生类引用
3. 多继承里从一个基类分支转到另一个基类分支

例如：

```cpp
struct Base {
    virtual ~Base() = default;
};

struct Derived : Base {
    void hello() {}
};

Base* p = new Derived;
Derived* d = dynamic_cast<Derived*>(p);
```

这里 `dynamic_cast<Derived*>(p)` 的含义不是“把 `Base*` 强行当成 `Derived*`”，而是：

> 在运行时检查 `p` 当前指向的真实对象是不是 `Derived`，如果是，再返回正确的 `Derived*`。

### 1.1 和 static_cast 的区别

```cpp
Derived* d1 = static_cast<Derived*>(p);
Derived* d2 = dynamic_cast<Derived*>(p);
```

两者差别在于：

- `static_cast`
  主要依据编译期类型关系做转换，不做运行时检查
- `dynamic_cast`
  做运行时检查，更安全

如果转换失败：

- 指针版 `dynamic_cast<T*>(...)` 返回 `nullptr`
- 引用版 `dynamic_cast<T&>(...)` 抛 `std::bad_cast`

---

## 2. dynamic_cast 为什么能工作

`dynamic_cast` 能工作，靠的不是“魔法”，而是多态对象里本来就存在的运行时类型信息。

核心依赖两样东西：

1. `vptr`
2. RTTI

### 2.1 多态对象里通常有一个隐藏的 vptr

只要一个类是多态类，也就是它有至少一个虚函数，那么对象里通常就会有一个隐藏指针，通常叫 `vptr`。

例如：

```cpp
struct Base {
    virtual ~Base() = default;
    int x;
};
```

这个对象通常可以粗略理解成：

```text
+------------------+
| vptr             |
+------------------+
| x                |
+------------------+
```

这个 `vptr` 指向 `vtable`。

### 2.2 vtable 里通常不只有函数指针

很多初学者会把虚表理解成“纯函数指针数组”，这不够准确。

主流 ABI 下，虚表通常还会带上：

- 指向类型信息的指针
- 指向完整对象顶部的偏移信息
- 各个虚函数入口

可以先把它想成下面这样：

```text
vtable:
+------------------+
| offset-to-top    |
+------------------+
| type_info*       |
+------------------+
| virtual func #1  |
+------------------+
| virtual func #2  |
+------------------+
```

这就是 `dynamic_cast` 的底层线索来源。

---

## 3. dynamic_cast 做了什么事情

当你写：

```cpp
Derived* d = dynamic_cast<Derived*>(base_ptr);
```

运行时大致会经历下面这些步骤：

1. 先从 `base_ptr` 指向的对象里拿到 `vptr`
2. 再通过 `vptr` 找到 `vtable`
3. 再通过 `vtable` 找到 RTTI
4. 确认这个对象的真实动态类型
5. 在继承层次结构里查找是否存在合法的 `Derived` 子对象
6. 如果存在，就把指针调整到正确偏移并返回
7. 如果不存在，就返回 `nullptr` 或抛异常

注意这里最重要的一点：

> `dynamic_cast` 不是只“检查类型”，它很多时候还要“调整指针”。

---

## 4. 为什么多继承时 dynamic_cast 特别重要

看一个多继承例子：

```cpp
struct A {
    virtual ~A() = default;
};

struct B {
    virtual ~B() = default;
};

struct C : A, B {
    int value;
};

A* pa = new C;
B* pb = dynamic_cast<B*>(pa);
```

这里 `pa` 指向的是 `C` 里的 `A` 子对象，不一定等于整个 `C` 对象起始地址。

所以运行时要做两件事：

1. 先判断 `pa` 指向的完整对象是不是 `C`
2. 再找到 `B` 子对象在这个完整对象里的偏移

也就是说，`dynamic_cast` 在多继承里本质上是在做：

- 动态类型识别
- 子对象定位
- 指针偏移修正

所以它比很多人想象得“重”得多。

---

## 5. dynamic_cast 的前提条件

很多人只记得“能安全转型”，但忘了它有前提。

最核心的一条是：

> 用来做运行时检查的源类型通常必须是多态类型。

也就是基类里至少得有一个虚函数，例如：

```cpp
struct Base {
    virtual ~Base() = default;
};
```

如果没有虚函数，一般就没有 `vptr`，没有 `vptr` 通常就没有足够的 RTTI 支撑 `dynamic_cast` 做运行时检查。

---

## 6. shared_ptr 是什么意思

`shared_ptr` 的核心语义不是“像指针一样能解引用”，而是：

> 多个智能指针对象可以共同拥有同一个堆对象的生命周期。

例如：

```cpp
auto p1 = std::make_shared<int>(42);
auto p2 = p1;
```

这里 `p1` 和 `p2` 都拥有那个 `int` 对象。

这意味着必须解决两个问题：

1. 谁知道现在还有多少个所有者？
2. 最后一个所有者消失时，谁去删除对象？

`shared_ptr` 的答案就是：控制块。

---

## 7. shared_ptr 的典型内部结构

一个典型的 `shared_ptr<T>`，内部通常至少有两部分：

```text
shared_ptr:
+------------------+
| stored pointer   |
+------------------+
| control block*   |
+------------------+
```

### 7.1 stored pointer

这是你平时通过：

- `operator*`
- `operator->`
- `get()`

访问到的那个“当前指针”。

### 7.2 control block

这是 `shared_ptr` 的核心。

控制块通常会保存：

- 强引用计数
- 弱引用计数
- 删除器
- 分配器
- 被管理对象本身，或者被管理对象指针

可以粗略画成这样：

```text
control block:
+------------------+
| strong_count     |
+------------------+
| weak_count       |
+------------------+
| deleter          |
+------------------+
| allocator        |
+------------------+
| object / obj ptr |
+------------------+
```

---

## 8. shared_ptr 为什么要有控制块

因为共享所有权本质上是“状态共享”，不是“单个指针共享”。

看这个例子：

```cpp
auto p1 = std::make_shared<int>(42);
auto p2 = p1;
auto p3 = p2;
```

从逻辑上看，大概像这样：

```text
p1 ----+
       |
p2 ----+----> control block ----> object
       |
p3 ----+
```

也就是说：

- 每个 `shared_ptr` 自己是一个小对象
- 它们都指向同一个控制块
- 控制块里统一维护生命周期状态

### 8.1 强引用计数

强引用计数表示：

> 现在还有多少个 `shared_ptr` 真正在拥有这个对象。

规则通常是：

- 拷贝一个 `shared_ptr`：强引用计数 `+1`
- 销毁一个 `shared_ptr`：强引用计数 `-1`
- 强引用计数变成 `0`：销毁被管理对象

### 8.2 弱引用计数

弱引用计数主要给 `weak_ptr` 用。

对象销毁后，控制块未必立刻消失，因为还可能有 `weak_ptr` 在观察它。

所以常见规则是：

- 强引用计数归零：对象析构
- 强弱计数都归零：控制块释放

---

## 9. make_shared 和 shared_ptr(new T) 的区别

这个问题很经典。

### 9.1 `make_shared`

```cpp
auto p = std::make_shared<int>(42);
```

主流实现通常会把“控制块 + 对象”放在同一块分配里。

可以粗略理解成：

```text
+------------------+------------------+
| control block    | object           |
+------------------+------------------+
```

优点：

- 分配次数更少
- 局部性更好
- 通常更省内存
- 通常更快

### 9.2 `shared_ptr<T>(new T)`

```cpp
std::shared_ptr<int> p(new int(42));
```

主流实现通常是两次分配：

```text
shared_ptr ---> control block
                 |
                 +----> object
```

也就是说：

- 对象一块内存
- 控制块另一块内存

---

## 10. shared_ptr 里一个容易忽略的细节

很多人以为 `shared_ptr` 只管理“一个对象指针”，其实更准确地说，它往往有两层指针概念：

1. 当前用于访问的 stored pointer
2. 控制块实际管理的所有权对象

它们不一定总是完全相同。

例如 aliasing constructor：

```cpp
std::shared_ptr<Base> p = ...;
std::shared_ptr<Member> q(p, member_ptr);
```

此时：

- `q` 访问时用的是 `member_ptr`
- 但 `q` 的生命周期依附的是 `p` 那个控制块

所以 `shared_ptr` 真正表达的是：

> 一个访问指针 + 一份共享所有权状态

而不是“一个单纯的裸指针替代品”。

---

## 11. unique_ptr 是什么意思

`unique_ptr` 的核心语义是：

> 这个对象只有一个所有者。

例如：

```cpp
std::unique_ptr<int> p(new int(42));
```

它和 `shared_ptr` 最大的不同不是“语法”，而是所有权模型：

- `shared_ptr`：共享拥有
- `unique_ptr`：独占拥有

所以 `unique_ptr`：

- 不能拷贝
- 只能移动
- 不需要控制块
- 不需要引用计数

---

## 12. unique_ptr 的典型内部结构

`unique_ptr` 通常比 `shared_ptr` 简单很多。

典型结构可以理解成：

```text
unique_ptr:
+------------------+
| pointer          |
+------------------+
| deleter          |
+------------------+
```

也就是说它通常只保存：

1. 被管理对象指针
2. 删除器对象

默认删除器是：

```cpp
std::default_delete<T>
```

---

## 13. unique_ptr 为什么通常很轻

这是因为默认删除器往往是空类型。

例如：

```cpp
std::unique_ptr<int>
```

很多实现会利用：

- EBO
- compressed pair

把“空删除器”压缩掉。

所以在主流实现里，`unique_ptr<int>` 往往大小接近一个裸指针。

可以粗略理解为：

```text
sizeof(unique_ptr<int>) ~= sizeof(int*)
```

当然这不是标准保证，只是很常见。

### 13.1 如果删除器有状态，就会变大

例如：

```cpp
struct Deleter {
    int state;
    void operator()(int* p) const {
        delete p;
    }
};

std::unique_ptr<int, Deleter> p;
```

这时 `unique_ptr` 里必须真的存一个 `Deleter` 对象，所以整体尺寸会变大。

---

## 14. unique_ptr 为什么不需要控制块

因为它不共享所有权。

它的逻辑非常简单：

```text
unique_ptr 存在
-> 对象存在

unique_ptr 析构
-> 删除器被调用
-> 对象释放
```

不需要：

- 强引用计数
- 弱引用计数
- 共享状态
- 控制块

所以它的成本通常远低于 `shared_ptr`。

---

## 15. 三者的层次差别

这一点特别重要。

很多人会把它们放在一起问，但它们其实不在同一个抽象层。

### 15.1 dynamic_cast

它解决的是：

> 这个对象运行时到底是什么类型？

本质上是：

- RTTI
- 多态对象模型
- 继承关系里的安全转换

### 15.2 shared_ptr

它解决的是：

> 这个对象的生命周期由谁共同拥有？

本质上是：

- 控制块
- 引用计数
- 共享所有权

### 15.3 unique_ptr

它解决的是：

> 这个对象的生命周期由谁唯一拥有？

本质上是：

- 独占所有权
- 移动语义
- 删除器

---

## 16. 一张总的内部结构图

可以把它们一起放在一张脑图里理解：

```text
dynamic_cast
  对象里依赖 vptr
  vptr -> vtable
  vtable -> RTTI
  RTTI + 继承关系 -> 判断能否转换并调整偏移

shared_ptr
  shared_ptr 对象
    -> stored pointer
    -> control block*
         -> strong_count
         -> weak_count
         -> deleter
         -> allocator
         -> object / object pointer

unique_ptr
  unique_ptr 对象
    -> pointer
    -> deleter
```

---

## 17. 最后做一个对比表

| 项目 | dynamic_cast | shared_ptr | unique_ptr |
| --- | --- | --- | --- |
| 解决的问题 | 运行时类型转换 | 共享所有权 | 独占所有权 |
| 是否依赖多态 | 通常是 | 否 | 否 |
| 是否依赖 RTTI | 是 | 否 | 否 |
| 是否有控制块 | 否 | 是 | 否 |
| 是否有引用计数 | 否 | 是 | 否 |
| 是否可拷贝 | 不适用 | 是 | 否 |
| 是否可移动 | 不适用 | 是 | 是 |
| 典型额外成本 | RTTI 检查和指针调整 | 控制块和原子计数 | 很低，通常接近裸指针 |

---

## 18. 一句话总结

如果要用最短的话概括：

- `dynamic_cast`：安全地问一句“你运行时到底是不是这个类型？”
- `shared_ptr`：让多个地方一起拥有同一个对象
- `unique_ptr`：让一个地方唯一拥有这个对象

如果要再进一步压缩成一句：

> `dynamic_cast` 管“类型身份”，`shared_ptr` 和 `unique_ptr` 管“对象生命周期所有权”。

---

## 19. 延伸理解

学这三个概念时，最好顺便建立两个独立脑回路：

### 19.1 对象模型脑回路

这一套主要理解：

- 多态对象为什么有 `vptr`
- `vtable` 和 RTTI 是什么关系
- 为什么多继承时指针需要调整
- `dynamic_cast` 为什么不是简单改类型名

### 19.2 所有权模型脑回路

这一套主要理解：

- 对象什么时候被释放
- 谁负责释放
- 为什么 `shared_ptr` 需要控制块
- 为什么 `unique_ptr` 更轻

把这两套脑回路分开之后，这 3 个概念就不会再互相打架了。
