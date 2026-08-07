# Tensor 创建与 UOp 构建流程详解

  

本文基于 `tinygrad/tensor.py` 与 `tinygrad/uop/ops.py`，详细解释 Tensor 在不同输入类型下如何创建，以及对应的 UOp 是如何被构建出来的。文档包含流程图与关键路径说明。

  

## 核心结论

  

- `Tensor` 是 `UOp` 的轻量封装，真正的计算图节点是 `UOp`。

- `Tensor.__init__` 根据输入类型选择不同路径，把数据统一转为 `UOp`。

- 常量与数组类输入会通过 `UOp.const` 或 `UOp.new_buffer` 创建底层节点，然后根据需要 reshape/copy/shard。

- 设备选择与多设备切分最终也会体现为 `UOp`（如 `COPY`、`MULTI`、`MSELECT`、`MSTACK`）。

  

## 入口函数

  

Tensor 的入口是：

- `Tensor.__init__` in `tinygrad/tensor.py`：负责处理输入数据，统一生成 `UOp`。

  

UOp 的主要构造入口是：

- `UOp.const` / `UOp.unique_const`

- `UOp.new_buffer`

- `UOp.copy_to_device`

- Movement 操作（`reshape/expand/pad/...`）

  

## Tensor 创建的完整流程图

  

```mermaid

flowchart TD

A["Tensor.__init__"] --> B{data 类型}

B -->|UOp| C["直接使用 UOp"]

B -->|"None"| D["Tensor(0) 再取 uop"]

B -->|标量 ConstType| E["UOp.const 或 UOp.unique_const"]

B -->|bytes| F["_frompy -> UOp.new_buffer"]

B -->|list/tuple| G["_frompy -> UOp.new_buffer + reshape"]

B -->|numpy ndarray| H["_fromnp -> UOp.new_buffer + reshape"]

B -->|pathlib.Path| I["UOp.new_buffer on DISK"]

C --> J{设备匹配?}

D --> J

E --> J

F --> J

G --> J

H --> J

I --> J

J -->|单设备相同| K["使用原 UOp"]

J -->|单设备不同| L["UOp.copy_to_device"]

J -->|多设备输入为单设备| M["Tensor(...).shard -> UOp.MULTI"]

J -->|多设备一致| N["使用原 UOp"]

K --> O["Tensor.uop 就绪"]

L --> O

M --> O

N --> O

```

  

## 输入类型到 UOp 的映射关系

  

### 1) 输入为 UOp

  

路径：`Tensor.__init__` -> 直接使用 `data`，必要时修正 dtype 或 bind。

  

- 若 `data.dtype == dtypes.index`，先用 `_index_to_concrete_int` 将符号 index 具体化。

- 若 `data.op is Ops.BIND`，会把 bound 值显式放到目标 device 上：

- 通过 `UOp.const` 生成常量

- 将原绑定变量的 src 改为这个常量的 src

  

关键点：

- UOp 在 Tensor 创建前就已经存在。

- Tensor 只是一个包装，并负责后续设备处理。

  

### 2) 输入为 None

  

路径：`Tensor(0, ...)` -> 走标量常量路径 -> `UOp.const`。

  

目的：为 None 构造一个可用的 0 值 Tensor。

  

### 3) 输入为标量（ConstType）

  

路径：

- `UOp.const(dtype, value, device)`

- 如果 `requires_grad=True` 或 `_force_unique=True`，使用 `UOp.unique_const`

  

原因：

- 常量 UOp 会被缓存复用，梯度场景下需要唯一节点以避免累积错误。

  

### 4) 输入为 bytes

  

路径：`_frompy` -> `UOp.new_buffer("PYTHON", ...)`。

  

关键逻辑：

- bytes 直接视为连续内存。

- 生成的 UOp 是 `Ops.BUFFER`，后续通过 `buffer.allocate(...)` 填充数据。

  

### 5) 输入为 list/tuple

  

路径：`_frompy` -> `UOp.new_buffer` -> `reshape`。

  

关键逻辑：

- `get_shape` 递归计算嵌套结构的形状。

- flatten 后按 dtype 写入 buffer。

- `UOp.reshape` 用于恢复多维形状。

  

### 6) 输入为 numpy.ndarray

  

路径：`_fromnp` -> `UOp.new_buffer("NPY", ...)` -> `reshape`。

  

关键逻辑：

- numpy scalar 先转为 Python 标量，再走标量路径。

- ndarray 会被直接拷贝到对应 buffer。

  

### 7) 输入为 pathlib.Path

  

路径：`UOp.new_buffer("DISK:...", ...)`。

  

说明：

- 这是一个延迟的磁盘 buffer，用于 mmap 或磁盘读取。

- 不会立即读取数据。

  

## 设备与多设备逻辑

  

无论是哪条路径，最终都会经过设备处理：

  

- `data.device == target_device`：直接使用。

- `data.device != target_device`：调用 `UOp.copy_to_device`，生成 `Ops.COPY`。

- 当目标 device 是 tuple：

- 如果 `data.device` 是单设备，使用 `Tensor(...).shard(...)` 生成 `Ops.MULTI`。

- 如果已经是多设备，要求 device 匹配。

  

这些设备处理会在 UOp 图中体现为：

- `Ops.COPY`

- `Ops.MULTI` / `Ops.MSELECT` / `Ops.MSTACK`

  

## UOp 的具体构建过程

  

### UOp.const / UOp.unique_const

  

- 创建 `Ops.CONST` 或 `Ops.VCONST` 节点。

- 若有 device，会在 src 中插入 `Ops.DEVICE` 节点。

- `unique_const` 会附加一个 `Ops.UNIQUE` src，确保不被缓存复用。

  

### UOp.new_buffer

  

- 返回 `Ops.BUFFER` 节点，src 包含 `Ops.UNIQUE` 和 `Ops.DEVICE`。

- `buffer.allocate(...)` 仅在 Python 侧填充数据，与 UOp 结构无关。

  

### Movement 操作

  

- `_frompy` 与 `_fromnp` 使用 `reshape` 恢复维度。

- `UOp.reshape` 会通过 `Movement` 逻辑生成新的 UOp，并验证形状合法性。

  

### copy_to_device / shard

  

- `copy_to_device` 会生成 `Ops.COPY`。

- `shard` 会产生 `Ops.MULTI` 并生成分片视图，后续可能通过 `MSELECT` 选择某个设备切片。

  

## 关键函数与文件索引

  

- `tinygrad/tensor.py`：

- `Tensor.__init__`

- `_frompy`, `_fromnp`

- `tinygrad/uop/ops.py`：

- `UOp.const`, `UOp.unique_const`, `UOp.new_buffer`

- `UOp.copy_to_device`, `UOp.shard`

- movement 相关 `_mop` 与 `shape` 推导

  

## 从 Tensor 到 UOp 的示例路径

  

### 示例 1：标量

  

- 输入：`Tensor(3.14, device="CPU")`

- UOp：`Ops.CONST` + `Ops.DEVICE`

  

### 示例 2：列表

  

- 输入：`Tensor([[1,2],[3,4]], dtype=dtypes.int)`

- UOp：`Ops.BUFFER` -> `Ops.RESHAPE`

  

### 示例 3：numpy

  

- 输入：`Tensor(np.ones((2,3), dtype=np.float32))`

- UOp：`Ops.BUFFER` -> `Ops.RESHAPE`

  

### 示例 4：跨设备

  

- 输入：`Tensor([1,2,3], device="CUDA")`

- UOp：`Ops.BUFFER (PYTHON)` -> `Ops.COPY` (to CUDA)

  

## 说明与建议

  

- Tensor 构造的目标是生成正确的 UOp 图，所有后续调度与执行都依赖该图。

- 需要调试创建路径时，建议使用 `Tensor.uop.pyrender()` 或 `pretty_print` 快速查看结构。

- 若涉及梯度，尽量使用 `requires_grad=True` 以避免常量复用问题。

  

## Tensor 操作到调度/执行流程图

  

```mermaid

flowchart TD

A[Tensor 操作<br/>例如 add/matmul/reshape] --> B[构建新的 UOp 图]

B --> C[simplify / symbolic rewrite]

C --> D[complete_create_schedule_with_vars]

D --> E[Schedule 列表 ExecItem]

E --> F[run_schedule / realize]

F --> G[Device Runner 执行内核]

G --> H[Buffer 分配与写回]

```

  

## 设计解读

  

### 设计原则

  

- 数据输入只负责“落到 UOp 图”，不做执行或调度逻辑。

- 所有设备语义通过 UOp 明确表达，避免隐式状态。

- 常量节点可缓存复用，但梯度场景需要唯一化，保证语义正确。

  

## UOp 节点结构与作用

  

下面按“结构字段”解释 UOp 节点，然后列出常见节点类型的具体结构与作用。UOp 的统一字段为：

  

- `op`: 操作枚举 `Ops`，决定节点语义。

- `dtype`: 输出数据类型 `DType`。

- `src`: 输入节点列表（DAG 边）。

- `arg`: 额外参数，按 `op` 语义解释。

  

### 常量与设备相关

  

1) `Ops.CONST` / `Ops.VCONST`

- 结构：`UOp(op=CONST|VCONST, dtype, src=(DEVICE?), arg=const_value)`

- `arg`：具体常量值，`VCONST` 时为 tuple。

- 作用：表示纯常量。若有 `DEVICE` src，表示常量归属设备。

  

2) `Ops.DEVICE`

- 结构：`UOp(op=DEVICE, arg=device_str_or_tuple)`

- 作用：设备声明节点，仅作为其他节点的 src 依赖。

  

3) `Ops.UNIQUE`

- 结构：`UOp(op=UNIQUE, arg=unique_id)`

- 作用：防止被缓存复用，用于 `BUFFER` 与 `unique_const`。

  

### Buffer 与存储

  

4) `Ops.BUFFER`

- 结构：`UOp(op=BUFFER, dtype, src=(UNIQUE, DEVICE), arg=size)`

- `arg`：buffer 大小（元素数量）。

- 作用：代表真实存储位置，`Buffer`/`MultiBuffer` 会挂载到此节点。

  

5) `Ops.BUFFER_VIEW`

- 结构：`UOp(op=BUFFER_VIEW, dtype, src=(...), arg=(size, ...))`

- 作用：表示对 buffer 的视图（用于某些后端或优化路径）。

  

6) `Ops.BUFFERIZE`

- 结构：`UOp(op=BUFFERIZE, dtype, src=(value, range0, range1, ...))`

- 作用：将临时计算结果“物化”为 buffer，范围来自 `RANGE`。

  

### 数据移动与形状

  

7) `Ops.RESHAPE`

- 结构：`UOp(op=RESHAPE, dtype, src=(x, shape_vec), arg=shape_tuple)`

- 作用：形状变换，保持元素总数不变。

  

8) `Ops.EXPAND`

- 结构：`UOp(op=EXPAND, dtype, src=(x, shape_vec), arg=shape_tuple)`

- 作用：广播扩展。

  

9) `Ops.PAD` / `Ops.SHRINK`

- 结构：`UOp(op=PAD|SHRINK, dtype, src=(x, starts_vec, ends_vec), arg=((b,e),...))`

- 作用：边界填充或裁剪。

  

10) `Ops.PERMUTE` / `Ops.FLIP`

- 结构：`UOp(op=PERMUTE|FLIP, dtype, src=(x,), arg=perm_or_mask)`

- 作用：维度换位或翻转。

  

### 索引与访存

  

11) `Ops.INDEX`

- 结构：`UOp(op=INDEX, dtype, src=(buf, idx0, idx1, ...[, valid]))`

- 作用：构造指针索引，`valid` 可用于掩码访问。

  

12) `Ops.LOAD`

- 结构：`UOp(op=LOAD, dtype, src=(ptr, [valid]))`

- 作用：从指针读取数据。

  

13) `Ops.STORE`

- 结构：`UOp(op=STORE, dtype=void, src=(ptr, value, [valid]))`

- 作用：向指针写入数据。

  

### 计算与归约

  

14) `Ops.ALU` 相关（如 `ADD/MUL/MAX/...`）

- 结构：`UOp(op=ALU_OP, dtype, src=(x, y, ...))`

- 作用：元素级算子，要求输入形状一致或可广播。

  

15) `Ops.REDUCE_AXIS`

- 结构：`UOp(op=REDUCE_AXIS, dtype, src=(x,), arg=(reduce_op, axis_tuple))`

- 作用：按指定轴做归约。

  

16) `Ops.REDUCE`

- 结构：`UOp(op=REDUCE, dtype, src=(x, range0, range1, ...), arg=reduce_op)`

- 作用：低层归约节点，配合 `RANGE` 描述循环。

  

### 控制与图结构

  

17) `Ops.RANGE`

- 结构：`UOp(op=RANGE, dtype=index, src=(end, ...), arg=(axis_id, axis_type, ...))`

- 作用：表示循环/范围变量，用于调度与 bufferize。

  

18) `Ops.SINK`

- 结构：`UOp(op=SINK, dtype=void, src=(x1, x2, ...))`

- 作用：将多个输出聚合为图根，便于调度或重写。

  

19) `Ops.CONTIGUOUS`

- 结构：`UOp(op=CONTIGUOUS, dtype, src=(x, ...))`

- 作用：表示需要连续内存布局的要求。

  

### 多设备

  

20) `Ops.COPY`

- 结构：`UOp(op=COPY, dtype, src=(x, DEVICE))`

- 作用：设备迁移。

  

21) `Ops.MULTI`

- 结构：`UOp(op=MULTI, dtype, src=(x,), arg=axis)`

- 作用：把数据按轴切分到多设备。

  

22) `Ops.MSELECT`

- 结构：`UOp(op=MSELECT, dtype, src=(multi,), arg=device_index)`

- 作用：从多设备切分中选取一个分片。

  

23) `Ops.MSTACK`

- 结构：`UOp(op=MSTACK, dtype, src=(x0, x1, ...))`

- 作用：多设备 buffer 的组合视图。

  

### 数据结构视角

  

- `Tensor`：对用户暴露的容器，关键字段为 `uop`，不直接保存数据。

- `UOp`：IR 节点，包含 `op/dtype/src/arg`，表达计算与依赖。

- Buffer：通过 `UOp.new_buffer` 生成的存储节点，与设备绑定。

  

### 方法与职责

  

- `Tensor.__init__`：识别输入类型并选择对应 UOp 构造路径。

- `UOp.const / UOp.unique_const`：生成常量节点，支持唯一化避免梯度复用风险。

- `UOp.new_buffer`：为 Python/numpy/磁盘等来源创建存储节点。

- Movement 操作：在图中显式表达形状变换，保持形状一致性检查。

- `UOp.copy_to_device / Tensor.shard`：明确设备迁移与多设备切分的图语义。

  

### 典型路径总结

  

- 标量 -> `UOp.const` -> 可能 `copy_to_device`

- list/tuple/bytes/numpy -> `UOp.new_buffer` -> `reshape` -> 可能 `copy_to_device`

- 路径对象 -> `UOp.new_buffer` (DISK) -> 设备处理

- UOp 输入 -> dtype/bind 修正 -> 设备处理