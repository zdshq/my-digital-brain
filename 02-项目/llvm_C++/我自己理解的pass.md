# SROA 的本质

SROA 的本质，不是源代码层面的“字段替换”，而是一次基于 LLVM IR 的聚合栈槽拆分与地址重写。

它首先识别函数入口处的 `aggregate alloca` 候选，也就是类型为 `struct` 或 `array` 的静态栈槽；然后递归分析这个聚合对象的类型结构，枚举出所有可达的叶子路径。接着，它会检查从这个 `alloca` 根地址出发形成的整棵地址使用树是否“干净”：也就是说，这些 uses 必须都能被解释为沿常量索引 `gep` 逐层下钻，并最终落到 `simple load/store` 上；一旦出现动态索引、地址逃逸、`bitcast`、调用传参或其他当前实现无法安全解释的用户，这个候选就会被整体放弃，而不是部分拆分。

在确认“类型上可拆”且“地址树上可重写”之后，这个 pass 才会为每个叶子路径新建一个 `leaf alloca`，再沿着原来的地址树递归重写相关访问：把原先经由 aggregate 根地址和 `gep` 到达子对象的 `load/store`，改写成直接命中对应 `leaf alloca` 的访问；必要时还会把整块 aggregate 的读写拆成 `insertvalue/extractvalue` 形式来重建或分解值。等所有旧访问都被改写完之后，再删除无用的旧 `gep` 和原 `aggregate alloca`。它做到这里就停止，不负责把这些 `leaf alloca` 进一步提升成 SSA；那是后续 `mem2reg` 的工作。

## `simple load` / `simple store` 的定义

在 LLVM 编译器框架，以及更一般的现代编译器优化理论中，`simple load`（简单加载）和 `simple store`（简单存储）有着极其严格且明确的定义。

在 LLVM 的 C++ 源码中，例如 `LoadInst::isSimple()` 和 `StoreInst::isSimple()`，它们的定义可以用一句话概括：

> 既不是 `volatile`（易变操作），也不是 `atomic`（原子操作）的内存读写指令，就是 `simple load` 或 `simple store`。

为了严谨地理解这个定义，我们需要剖析它排除了什么，以及为什么编译器要专门定义“简单（Simple）”这个概念。

## 1. 不能是 `volatile`

在 LLVM IR 中，如果一个 `load` 或 `store` 被标记为 `volatile`，意味着这块内存可能会被当前程序控制流之外的实体修改或读取，例如硬件设备、中断服务程序、信号处理函数等。

- 非 `Simple` 的例子：

```llvm
%val = load volatile i32, ptr %ptr
```

- 编译器的态度：

编译器对 `volatile` 指令非常敬畏。它绝对不能删除、合并或者重排 `volatile` 的加载和存储。哪怕你连续向同一个 `volatile` 地址写了两次一样的值，编译器也必须老老实实地生成两次写入的机器码，因为这可能是在向某个硬件端口发送两次信号。

因此，`Simple Load/Store` 必须是普通的内存访问，编译器可以确信：如果没有代码显式地写这块内存，它的值就不会变。

## 2. 不能是 `atomic`

多线程编程中，为了防止数据竞争和保证线程间的可见性，会使用原子操作，例如 C++ 的 `std::atomic`。在 LLVM IR 中，这种指令会带上内存序标记，如 `acquire`、`release`、`seq_cst`、`unordered` 等。

- 非 `Simple` 的例子：

```llvm
%val = load atomic i32, ptr %ptr seq_cst, align 4
```

- 编译器的态度：

原子操作不仅规定了读写本身的不可分割性，还充当了内存屏障（Memory Barrier）的作用。编译器不能随意把原子操作前后的普通代码移动到它另一侧，也不能轻易把栈上的局部原子变量优化到 CPU 寄存器里，因为寄存器无法提供跨线程的可见性保证。

因此，`Simple Load/Store` 必须是不受多线程并发同步语义限制的、纯粹的单线程逻辑内存访问。

## 对比示例（LLVM IR）

### 1. `Simple Load / Simple Store`（简单读写）

```llvm
; 这是 pure、clean 的读写，没有任何附加属性
%val = load i32, ptr %p
store i32 %val, ptr %q
```

### 2. Non-Simple Load（`volatile`）

```llvm
; 不简单，禁止优化掉这个 load，即使它没被使用
%val = load volatile i32, ptr %p
```

### 3. Non-Simple Store（`atomic`）

```llvm
; 不简单，带有多线程内存屏障语义
store atomic i32 10, ptr %q release, align 4
```

## 为什么 LLVM 要专门定义 “Simple”？

区分出 `Simple Load / Store` 对于编译器优化，特别是类似 SROA 这样的 pass，至关重要。

当你查看 LLVM 各种优化 pass 的源码时，你会频繁看到类似下面这样的提前退出判断：

```cpp
if (!LI->isSimple()) return false;
```

如果一个 `load/store` 是 `Simple` 的，编译器就获得了极大的自由度，也就是所谓的“优化特权”：

1. 可以被 `SROA/mem2reg` 提升（Promotion）：只有 `Simple` 的读写，SROA 才敢把对应的栈内存（`alloca`）删掉，转而使用 SSA 虚拟寄存器。如果对一个结构体字段使用了 `volatile load`，SROA 会立刻放弃对该字段的优化。
2. 可以做死存储消除（Dead Store Elimination, DSE）：如果连续执行两次 `simple store` 写同一个地址，编译器可以直接删掉第一次；如果是 `volatile` 或 `atomic`，就不能删。
3. 可以做公共子表达式消除或冗余加载消除（GVN / EarlyCSE）：如果从同一个地址连续执行两次 `simple load`，且中间没有被修改，编译器会删掉第二次 `load`，直接复用第一次读到的值。
4. 可以做循环外提（Loop Invariant Code Motion, LICM）：如果循环里有一个 `simple load` 每次读到的值都一样，编译器可以把它提到循环外面，只读一次。

## 总结

在编译器的眼中：

- `Simple Load / Store` 意味着“这只是一块普通的内存，你可以对它做常数折叠、死代码消除、寄存器提升和代码重排”。
- 只要沾上了 `volatile` 或 `atomic`，它就不再“单纯（Simple）”了，优化器必须对它束手束脚，严格遵守语言标准规定的副作用或内存序。
