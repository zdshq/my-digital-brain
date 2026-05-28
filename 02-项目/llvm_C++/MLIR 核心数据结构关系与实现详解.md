# MLIR 核心数据结构关系与实现详解

本文根据 LLVM/MLIR 官方文档和源码整理，重点讲清楚 `Operation`、`Region`、`Block`、`Value`、`Type`、`Attribute` 以及 `OperationState` 的关系。

下面的代码是“教学版结构草图”，不是直接拷贝源码，而是按官方实现重写后的精简版，方便你抓住成员职责和对象关系。

## 一图看懂

```mermaid
classDiagram
    direction TB

    OperationState ..> Operation : build
    Operation "1" o-- "*" Region : owns
    Region "1" o-- "*" Block : owns
    Block "1" o-- "*" Operation : contains
    Block "1" o-- "*" BlockArgument : args
    Operation "1" o-- "*" OpResult : results

    Value <|-- BlockArgument
    Value <|-- OpResult

    Type : uniqued handle
    Attribute : uniqued handle

    Operation ..> Type : result types
    Operation ..> Attribute : attrs
    Value ..> Type : value type
```

## 先说结论

- `Operation` 是 MLIR IR 的核心节点。
- `Region` 是 `Operation` 里面装控制流/嵌套 IR 的容器。
- `Block` 是 `Region` 里面装顺序执行语句和参数的容器。
- `Value` 是 SSA 值的统一抽象，实际分成 `BlockArgument` 和 `OpResult`。
- `Type` 和 `Attribute` 都是 `MLIRContext` 里唯一化后的轻量句柄，本身不直接保存大块数据。
- `OperationState` 只是“建 op 的装配台”，不是 IR 节点本体。

## 1. Operation

`Operation` 是 MLIR 里最重要的节点。它负责把一次计算、控制流跳转、嵌套 region、属性和结果串起来。

从源码看，`Operation` 不是简单地把所有东西都塞成普通成员，而是把可变长部分拆成尾随对象和前缀结果存储，这样能兼顾效率和结构稳定性。

```cpp
// 教学版：Operation 的核心成员草图
class Operation {
public:
  // op 的完整名字，例如 "arith.addi"、"func.func"
  OperationName name;

  // 一般属性字典，存放对外可见的 named attributes
  DictionaryAttr attrs;

private:
  // 这个 op 属于哪个 block；为空表示还没插入到 IR 里
  Block *block = nullptr;

  // 记录源码位置或派生位置，用于报错和调试
  Location location;

  // 记录在父 block 中的相对顺序，用于局部支配判断
  mutable unsigned orderIndex = 0;

  // 结果个数
  const unsigned numResults;

  // CFG 后继块个数，分支类 op 会用到
  const unsigned numSuccs;

  // 嵌套 region 个数
  const unsigned numRegions : 23;

  // 是否有 operand 存储；有些 op 可省掉这块开销
  bool hasOperandStorage : 1;

  // properties 这块内联存储的大小，单位是 8 字节块
  unsigned char propertiesStorageSize : 8;
};
```

### `Operation` 里最值得注意的点

- `name` 是 op 的身份标识，点号前通常是 dialect 名，点号后是 dialect 内的操作名。
- `attrs` 是一般属性，`properties` 是更偏“类型安全/注册 op 专用”的那部分数据。
- `block` 指向父块，方便快速回溯父级关系。
- `orderIndex` 用于同一 block 内的局部顺序比较。
- `numResults / numSuccs / numRegions` 让一个 `Operation` 同时知道自己有多少结果、多少后继、多少 region。
- `hasOperandStorage` 和 `propertiesStorageSize` 是空间优化相关字段。

### `Operation` 的组合关系

- 结果不是普通 `std::vector` 成员，而是按 MLIR 的内存布局规则存放。
- operand、successor、region、properties 这类可变长内容，按需要走尾随分配。
- 这也是为什么 `Operation` 很依赖 `TrailingObjects` 这一套机制。

### 相关源码

- `mlir/include/mlir/IR/Operation.h`
- `mlir/include/mlir/IR/OperationSupport.h`

## 2. Region

`Region` 是 `Operation` 的嵌套容器，里面装一串 `Block`。

```cpp
// 教学版：Region 的核心成员草图
class Region {
public:
  // 这块 region 里的 block 列表
  BlockListType blocks;

private:
  // 拥有这块 region 的 op
  Operation *container = nullptr;
};
```

### `Region` 的成员在干什么

- `blocks` 保存这个 region 下的所有 block。
- `container` 指向父 `Operation`，这样 region 可以反查自己挂在哪个 op 上。

### `Region` 的语义

- `Region` 不是单独执行的 IR 单元，它一定隶属于某个 `Operation`。
- 一个 `Operation` 可以有 0 个或多个 region。
- 比如 `func.func`、`scf.if`、`scf.for` 这类结构，都会用 region 来表达嵌套语义。

### 相关源码

- `mlir/include/mlir/IR/Region.h`

## 3. Block

`Block` 是 `Region` 内部的基本顺序单元。它既可以有参数，也可以有一串顺序执行的 `Operation`。

```cpp
// 教学版：Block 的核心成员草图
class Block {
private:
  // 父 region 指针 + “block 内 operation 顺序是否有效”的标记位
  llvm::PointerIntPair<Region *, 1, bool> parentValidOpOrderPair;

  // 这个 block 里的 operation 列表
  OpListType operations;

  // 这个 block 的参数列表，也就是 block arguments
  std::vector<BlockArgument> arguments;
};
```

### `Block` 的成员在干什么

- `parentValidOpOrderPair` 把“父 region 指针”和“操作顺序是否有效”打包在一起，省空间。
- `operations` 保存 block 里的 op，通常用稳定节点容器，方便迭代器和引用长期有效。
- `arguments` 保存 block 参数，也就是 SSA 入口值。

### `Block` 和 `Region` 的关系

- `Region` 管 block。
- `Block` 管 `Operation`。
- 这种两层嵌套让 MLIR 能表达“结构化控制流 + SSA”的混合 IR。

### 相关源码

- `mlir/include/mlir/IR/Block.h`

## 4. Value 家族

`Value` 是 MLIR 里 SSA 值的统一视图。它本身只是一个轻量句柄，真正的数据在内部实现对象里。

MLIR 把 `Value` 分成两类：

- `BlockArgument`，表示 block 的参数。
- `OpResult`，表示某个 operation 的结果。

### 4.1 ValueImpl / Value

```cpp
namespace detail {
class ValueImpl {
public:
  // 值的类型 + 值的类别，打包在一起省空间
  llvm::PointerIntPair<Type, 3, Kind> typeAndKind;
};
} // namespace detail

class Value {
protected:
  // 指向真实实现对象的轻量指针
  detail::ValueImpl *impl = nullptr;
};
```

### 4.2 BlockArgument

```cpp
namespace detail {
class BlockArgumentImpl : public ValueImpl {
private:
  // 这个参数属于哪个 block
  Block *owner;

  // 参数在 block 参数列表里的位置
  int64_t index;

  // 参数对应的源位置
  Location loc;
};
} // namespace detail

class BlockArgument : public Value {
  // 这里只是更语义化的包装层，底层还是 ValueImpl
};
```

### 4.3 OpResult

```cpp
namespace detail {
class OpResultImpl : public ValueImpl {
  // 这里本身不一定额外存字段；
  // 小号结果通常把结果编号塞进 kind 里
};

class OutOfLineOpResult : public OpResultImpl {
public:
  // 超过内联范围后的结果序号偏移
  uint64_t outOfLineIndex;
};
} // namespace detail

class OpResult : public Value {
  // 同样只是包装层
};
```

### `Value` 家族里的关键规则

- `Value` 是句柄，不是大对象。
- `typeAndKind` 把类型和类别编码到一个小字段里。
- `BlockArgument` 需要知道自己属于哪个 block、排第几个、源位置是什么。
- `OpResult` 需要知道自己属于哪个 op、是第几个结果。
- `Value` 的实现对象里还会维护 use-list，所以才能快速枚举使用者并做替换。
- 小结果编号可以直接塞进 `Kind`，大结果才走 `OutOfLineOpResult`。

### 相关源码

- `mlir/include/mlir/IR/Value.h`

## 5. Type 和 Attribute

`Type` 和 `Attribute` 在 MLIR 里都很轻：它们是 context 里唯一化后的句柄，真正的数据都放在 storage 里。

### 5.1 Type

```cpp
class Type {
public:
  using ImplType = TypeStorage;
  using AbstractTy = AbstractType;

private:
  // 指向 MLIRContext 中唯一化后的类型存储
  ImplType *impl = nullptr;
};
```

### 5.2 Attribute

```cpp
class Attribute {
public:
  using ImplType = AttributeStorage;
  using AbstractTy = AbstractAttribute;

private:
  // 指向 MLIRContext 中唯一化后的属性存储
  ImplType *impl = nullptr;
};
```

### 它们为什么这么设计

- `Type` / `Attribute` 经常被大量复制传递，所以必须是轻量句柄。
- 它们本身不负责拥有复杂内容，复杂内容由 `TypeStorage` / `AttributeStorage` 承担。
- 这种设计让比较、拷贝、哈希都很便宜。

### 相关源码

- `mlir/include/mlir/IR/Types.h`
- `mlir/include/mlir/IR/Attributes.h`

## 6. OperationState

`OperationState` 是“创建一个 op 之前的临时装配结构”。它收集所有构造参数，最后交给 `Operation::create(...)`。

```cpp
struct OperationState {
  // 新 op 的位置
  Location location;

  // 新 op 的名字
  OperationName name;

  // 操作数，也就是输入 SSA value
  SmallVector<Value, 4> operands;

  // 结果类型
  SmallVector<Type, 4> types;

  // 一般属性集合
  NamedAttrList attributes;

  // CFG 后继块
  SmallVector<Block *, 1> successors;

  // 新 op 持有的 region
  SmallVector<std::unique_ptr<Region>, 1> regions;

  // properties 的中间表示，既能支持已注册 op，也能支持未注册 op
  Attribute propertiesAttr;

private:
  // 真正的 properties 句柄
  PropertyRef properties;

  // properties 被销毁时的回调
  llvm::function_ref<void(PropertyRef)> propertiesDeleter;

  // properties 被重新写入时的回调
  llvm::function_ref<void(PropertyRef, const PropertyRef)> propertiesSetter;
};
```

### `OperationState` 的成员在干什么

- `location` 决定这个 op 的报错和调试定位。
- `name` 决定创建什么操作。
- `operands`、`types`、`attributes`、`successors`、`regions` 是构造参数集合。
- `propertiesAttr` 用来把 op 的 properties 先装进一个统一的属性形式。
- `properties / propertiesDeleter / propertiesSetter` 是给注册 op 做类型化 properties 管理用的。

### 相关源码

- `mlir/include/mlir/IR/OperationSupport.h`

## 7. 阅读顺序建议

如果你想顺着源码往下啃，我建议按这个顺序：

1. `OperationState`
2. `Operation`
3. `Region`
4. `Block`
5. `Value` / `BlockArgument` / `OpResult`
6. `Type`
7. `Attribute`

这个顺序是从“怎么建 IR”走到“IR 本体”，再走到“SSA 值”和“类型系统”。

## 参考资料

- [MLIR Language Reference](https://mlir.llvm.org/docs/LangRef/)
- [Understanding The IR Structure](https://mlir.llvm.org/docs/Tutorials/UnderstandingTheIRStructure/)
- [Operation.h](https://codebrowser.dev/llvm/mlir/include/mlir/IR/Operation.h.html)
- [OperationSupport.h](https://codebrowser.dev/llvm/mlir/include/mlir/IR/OperationSupport.h.html)
- [Region.h](https://codebrowser.dev/llvm/mlir/include/mlir/IR/Region.h.html)
- [Block.h](https://codebrowser.dev/llvm/mlir/include/mlir/IR/Block.h.html)
- [Value.h](https://codebrowser.dev/llvm/mlir/include/mlir/IR/Value.h.html)
- [Types.h](https://codebrowser.dev/llvm/mlir/include/mlir/IR/Types.h.html)
- [Attributes.h](https://codebrowser.dev/llvm/mlir/include/mlir/IR/Attributes.h.html)
