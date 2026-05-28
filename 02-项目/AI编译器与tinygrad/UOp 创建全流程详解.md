# UOp 创建全流程详解

  

本文只关注 "UOp 是如何被创建出来" 的全过程，从 API 入口到内部缓存、再到调度与代码生成阶段的二次创建。

  

覆盖范围主要来自这些文件：

- `tinygrad/uop/ops.py`

- `tinygrad/tensor.py`

- `tinygrad/engine/schedule.py`

- `tinygrad/engine/realize.py`

- `tinygrad/schedule/rangeify.py`

- `tinygrad/codegen/__init__.py`

- `tinygrad/codegen/late/expander.py`

- `tinygrad/codegen/late/devectorizer.py`

- `tinygrad/renderer/*`

- `tinygrad/uop/symbolic.py` / `tinygrad/uop/divandmod.py` / `tinygrad/uop/decompositions.py`

  

核心结论

- UOp 的真实创建入口只有一个: `UOp(...)`，所有 helper 最终都会调用它。

- `UOpMetaClass.__call__` 是统一入口，负责缓存去重、metadata 注入、buffer 绑定和 spec 校验。

- Tensor 的构造与算子都会创建 UOp，但调度/重写/代码生成阶段也会生成新的 UOp。

- 任何路径上产生的新 UOp 都遵守同一个缓存键 `(op, dtype, src, arg, tag)`。

  

------------------------------

  

## 1) 最底层入口: `UOpMetaClass.__call__`

  

文件: `tinygrad/uop/ops.py`

  

所有 `UOp(...)` 实际都会进入 metaclass 的 `__call__`，这是 UOp 创建的中心环节。

  

核心流程:

1) 计算 key: `(op, dtype, src, arg, tag)`。

2) 如果 `ucache` 中已有弱引用且未释放，直接复用。

3) 否则调用 `super().__call__` 实际构造 UOp。

4) 若传入 `metadata`，写入全局 `all_metadata`。

5) 若传入 `_buffer`，绑定到 `buffers`，并校验 op 必须是 `Ops.BUFFER`。

6) 若 `SPEC > 1`，执行 spec 校验（`full_spec.rewrite`），失败则抛异常。

  

结论: 任何创建路径都会经过此入口，保证 "结构唯一" 与 "可选验证"。

  

------------------------------

  

## 2) UOp 的直接构造 (基础语法)

  

文件: `tinygrad/uop/ops.py`

  

这是最底层的 UOp 创建方式，代码中出现的 `UOp(Ops.X, ...)` 都属于直接构造。

  

典型出现位置:

- UOp 自身方法内部（如 `UOp.cast`, `UOp.alu`, `UOp.index`）。

- rewrite / pattern matcher 的 lambda 中。

- schedule / codegen / renderer 中的重写和 lowering。

- tests 和示例代码。

  

这些直接构造没有任何额外逻辑，完全依赖 `UOpMetaClass.__call__` 统一处理。

  

------------------------------

  

## 3) UOp 的 helper 构造器 (更高层入口)

  

文件: `tinygrad/uop/ops.py`

  

这些 helper 会集中构造常见 UOp，并补齐设备、形状、唯一性等语义。

所有 helper 最终都会走 `UOp(...)`。

  

### 3.1 常量相关

  

- `UOp.const(dtype, b, device=None, shape=None, unique=False)`

- 创建 `Ops.CONST` 或 `Ops.VCONST`。

- 如果传入 `device`，会在 `src` 中加入 `Ops.DEVICE`。

- 如果传入 `shape`，自动 reshape/expand 成对应形状。

- 带 `functools.cache`，天然可复用。

  

- `UOp.unique_const(dtype, b, device, unique=True)`

- 在 `UOp.const` 的结果上追加 `Ops.UNIQUE`，保证不会被缓存复用。

  

### 3.2 Buffer 相关

  

- `UOp.new_buffer(device, size, dtype, num=None)`

- 创建 `Ops.BUFFER`，src 包含 `Ops.UNIQUE` 和 `Ops.DEVICE`。

- 是所有外部数据落地的核心入口。

  

### 3.3 控制与索引相关

  

- `UOp.range(end, axis_id, axis_type=AxisType.LOOP, ...)`

- 创建 `Ops.RANGE`，用于 loop/axis 表达。

  

- `UOp.special(end, name, dtype=dtypes.index)`

- 创建 `Ops.SPECIAL`，代表硬件特定维度 (如 gidx/lidx)。

  

- `UOp.variable(name, min_val, max_val, dtype=dtypes.index)`

- 创建 `Ops.DEFINE_VAR`，用于符号变量。

  

- `UOp.bind(val)` / `UOp.unbind()`

- 创建 `Ops.BIND`，用于绑定 variable 的具体值。

  

### 3.4 形状与 movement

  

- `_mop` 会创建 `Ops.RESHAPE` / `Ops.EXPAND` / `Ops.PAD` / `Ops.SHRINK` / `Ops.PERMUTE` / `Ops.FLIP`。

- 这些也都直接调用 `UOp(...)` 构建。

  

### 3.5 算子 / 读写

  

- `UOp.alu`, `UOp.load`, `UOp.store`, `UOp.index`, `UOp.reduce` 等都直接创建对应 UOp。

  

结论: helper 只是语义层包装，真正创建仍走统一入口。

  

------------------------------

  

## 4) Tensor 构造阶段的 UOp 创建

  

文件: `tinygrad/tensor.py`

  

Tensor 的构造是 UOp 创建的最常见入口之一。

  

### 4.1 `Tensor.__init__`

  

不同输入类型被统一转换成 UOp:

- `UOp` 直接使用，必要时处理 `dtypes.index` 和 `Ops.BIND`。

- `None` 会构造 `Tensor(0)`，等价于常量路径。

- 标量常量: `UOp.const` 或 `UOp.unique_const`。

- `bytes/list/tuple/numpy.ndarray`:

- 统一走 `_frompy` 或 `_fromnp`，内部使用 `UOp.new_buffer` + reshape。

- `pathlib.Path`:

- 使用 `UOp.new_buffer` 创建磁盘 buffer。

  

之后统一执行设备处理:

- 设备不同 -> `UOp.copy_to_device` -> `Ops.COPY`。

- 多设备 -> `Tensor.shard` -> `Ops.MULTI`/`Ops.MSTACK`/`Ops.MSELECT`。

  

### 4.2 `Tensor._apply_uop`

  

几乎所有 Tensor 算子都会进入这里。

  

流程:

1) 收集源 Tensor 的 `uop`。

2) 调用算子函数 `fxn`，生成新的 UOp。

3) 如果 `TRACEMETA` 开启，写入 `all_metadata`。

4) 创建新 Tensor 并挂载 `uop`。

  

结果: 每一个 Tensor 算子都会生成一个新的 UOp 节点。

  

------------------------------

  

## 5) 图重写阶段的 UOp 创建

  

文件:

- `tinygrad/uop/symbolic.py`

- `tinygrad/uop/divandmod.py`

- `tinygrad/uop/decompositions.py`

- `tinygrad/uop/upat.py`

- `tinygrad/uop/ops.py` (PatternMatcher)

  

UOp 图在多个阶段会被 rewrite，rewrite 会创建大量新的 UOp。

  

机制:

- `PatternMatcher` 遍历旧图。

- 匹配到 `UPat` 后执行 lambda。

- lambda 内部直接构造新 `UOp(...)` 或调用 helper。

- 新图通过 `graph_rewrite` 或 `graph_rewrite_map` 产生。

  

结论: 重写是 UOp 的 "二次创建"，也是算子融合、简化、lowering 的核心来源。

  

------------------------------

  

## 6) 调度阶段的 UOp 创建

  

文件:

- `tinygrad/engine/schedule.py`

- `tinygrad/schedule/rangeify.py`

  

调度阶段会把原始 UOp 图转化为 kernel / buffer 级别的 UOp 图。

  

关键点:

- `complete_create_schedule_with_vars` 会构建新的 sink 和 buffer 映射。

- `rangeify.py` 会创建:

- `Ops.BUFFER_VIEW`

- `Ops.BUFFERIZE`

- `Ops.DEFINE_GLOBAL/LOCAL/REG`

- `Ops.RANGE`

- `Ops.KERNEL`

  

这一步已经开始形成可执行 kernel AST，属于新的 UOp 创建路径。

  

------------------------------

  

## 7) 代码生成阶段的 UOp 创建

  

文件:

- `tinygrad/codegen/__init__.py`

- `tinygrad/codegen/late/expander.py`

- `tinygrad/codegen/late/devectorizer.py`

- `tinygrad/renderer/*`

  

这一阶段的 UOp 创建主要用于:

- 结构展开 (UNROLL / CONTRACT / VECTORIZE 等)。

- 数据类型与向量宽度适配。

- 目标后端特定的重写。

  

例如:

- `expander.py` 会生成新的 `Ops.UNROLL`, `Ops.CONTRACT` 等节点。

- `devectorizer.py` 会把向量化节点拆分成标量 UOp。

- renderer 层可能生成对齐或类型转换相关的新 UOp。

  

结论: 代码生成会在原有图基础上继续生成新的 UOp，用于后端适配。

  

------------------------------

  

## 8) 实现与运行阶段的 buffer 绑定 (不创造新 UOp)

  

文件: `tinygrad/engine/realize.py`

  

`realize` 本身不创建新 UOp，而是:

- 读取既有 UOp 图。

- 通过 `UOp.buffer` 分配/获取真实 Buffer。

- 在运行时使用这些 Buffer 执行 kernel。

  

注意:

- `UOp.buffer` 会在第一次访问时创建 `Buffer` 对象，但这不是新的 UOp。

- `UOpMetaClass.__call__` 的 `_buffer` 参数主要用于 pickle 反序列化。

  

------------------------------

  

## 9) 全流程简化图

  

```mermaid

flowchart TD

A[用户/测试/示例] --> B[Tensor 构造]

B --> C[UOp.const / UOp.new_buffer / UOp.copy_to_device]

C --> D[Tensor 算子 -> _apply_uop]

D --> E[UOp 图重写]

E --> F[调度 / rangeify]

F --> G[codegen/renderer 重写]

G --> H[realize 执行]

```

  

------------------------------

  

## 10) 关键创建入口清单 (不漏项原则)

  

这一节列出 "创建 UOp" 的入口类别，帮助定位所有创建点。

  

- 直接构造: `UOp(Ops.X, ...)` (全局任何位置)

- Tensor 构造:

- `Tensor.__init__` -> `UOp.const` / `UOp.unique_const` / `UOp.new_buffer`

- Tensor 算子:

- `Tensor._apply_uop` / `_apply_broadcasted_uop`

- UOp helper:

- `UOp.const` / `UOp.unique_const` / `UOp.new_buffer`

- `UOp.range` / `UOp.special` / `UOp.variable` / `UOp.bind`

- `UOp.load` / `UOp.store` / `UOp.alu` / `UOp.index` / `UOp.reduce`

- movement ops (`RESHAPE/EXPAND/PAD/SHRINK/PERMUTE/FLIP`)

- 重写系统:

- `PatternMatcher` + `UPat` + `graph_rewrite`

- 调度与代码生成:

- `schedule` / `rangeify` / `codegen` / `renderer`

  

只要你看到 UOp 出现，它一定是以上入口之一经过 `UOpMetaClass.__call__` 创建。