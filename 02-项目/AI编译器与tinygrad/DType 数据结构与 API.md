# DType 数据结构与 API（全量中文，分层详解）

  

本文以金字塔结构完整讲解 `tinygrad/dtype.py` 中的所有数据结构、全局函数与类型常量。

除关键函数名与专业术语外，其余语义均为中文。

  

## 顶层结论（30 秒版）

  

- `DType` 是 tinygrad 的类型核心，统一描述标量与向量宽度、位宽、格式与优先级。

- `dtypes` 集合了所有内建类型常量与查询/推断工具，并提供 image dtype 构造。

- 类型提升由 `promo_lattice` 定义，入口是 `least_upper_dtype` 与 `least_upper_float`。

- fp16/bf16/fp8 的截断与互转都集中在 dtype 层完成。

  

```mermaid

flowchart TB

U[User Code] --> DT[DType / dtypes]

DT --> P[Promotion & Cast]

DT --> C[Numeric Convert]

DT --> I[Interop: numpy/torch]

```

  

## 金字塔结构（从上到下）

  

### 第 1 层：用户侧类型入口

  

- `dtypes.*`：内建类型常量与别名。

- `to_dtype()`：字符串或 `DType` 统一转为 `DType`。

- `DTypeLike`：`str | DType` 的输入约定。

- `dtypes.from_py()`：从 Python 值推断 dtype。

  

### 第 2 层：类型系统与布局语义

  

- `DType`：描述标量/向量类型与格式信息。

- `PtrDType`：带指针语义的 dtype，含 `addrspace` 与 `size`。

- `ImageDType`：图像 dtype，含 shape 与 pitch 计算逻辑。

- `DTypeMetaClass`：保证每个 dtype 实例单例化。

  

```mermaid

flowchart TB

D[DType] --> V[vec]

D --> P[ptr]

P --> I[ImageDType]

D --> S[scalar]

```

  

### 第 3 层：类型提升与可转换性

  

- `promo_lattice`：类型提升的有向图。

- `least_upper_dtype()`：计算多个 dtype 的最小上界。

- `least_upper_float()`：保证浮点上界。

- `can_lossless_cast()`：判断是否可无损转换。

- `sum_acc_dtype()`：sum 的默认累加 dtype。

  

### 第 4 层：数值转换与互操作

  

- fp16/bf16/fp8 的软件截断与转换函数。

- `truncate`：dtype 到转换函数的映射表。

- numpy/torch 的 dtype 映射函数。

  

## 全局数据结构与常量（文件级）

  

### 基础类型与别名

  

- `InvalidType` / `Invalid`：单例非法类型标记，支持 pickle。

- `ConstType`：`float | int | bool`。

- `FmtStr`：`struct` 格式字符串的枚举字面量。

- `AddrSpace`：`GLOBAL`/`LOCAL`/`REG` 地址空间。

  

### 类型缓存与字典

  

- `DTypeMetaClass.dcache`：按构造参数缓存 dtype 实例。

- `DTYPES_DICT`：名称到 dtype 的映射。

- `INVERSE_DTYPES_DICT`：dtype name 到名称的反向映射。

  

### 关键表与集合

  

- `promo_lattice`：类型提升关系图。

- `truncate`：类型截断/转换函数表。

- `dtypes.floats / dtypes.ints / dtypes.fp8s`：dtype 分组集合。

  

## 类型结构与方法

  

### DType

  

**核心字段**

  

- `priority`：类型提升优先级。

- `bitsize`：总位宽。

- `name`：底层类型名。

- `fmt`：`struct` 格式字符串。

- `count`：向量宽度。

- `_scalar`：向量 dtype 的标量基础类型。

  

**常用属性与方法**

  

- `itemsize`：字节大小（`bitsize` 向上取整除 8）。

- `new()`：创建基础 dtype。

- `vec(sz)`：创建向量 dtype。

- `ptr(size=-1, addrspace=AddrSpace.GLOBAL)`：创建指针 dtype。

- `scalar()`：返回标量 dtype。

- `min` / `max`：对应类型的最小/最大值。

- `__repr__()`：输出为 `dtypes.xxx` 或 `dtypes.xxx.vec(n)`。

  

### PtrDType

  

**扩展字段**

  

- `_base`：指向的标量 dtype。

- `addrspace`：地址空间。

- `v`：向量宽度。

- `size`：可寻址元素数量（`-1` 表示无限）。

  

**行为特性**

  

- `vec(sz)`：指针向量化，保留指针语义。

- `nbytes()`：需要 size 已知，否则报错。

- `__repr__()`：输出 `base.ptr(size, addrspace).vec(v)`。

  

### ImageDType

  

**扩展字段**

  

- `shape`：图像形状。

- `_pitch`：可选固定 pitch。

  

**行为特性**

  

- `ptr()`：禁止非 GLOBAL 地址空间。

- `pitch`：按平台与对齐规则计算行跨度。

- `__repr__()`：输出 `dtypes.imageh(shape)` 或 `dtypes.imagef(shape)`。

  

## dtypes：内建类型与工具

  

### 内建类型常量

  

- 标量类型：`bool`、`int8/16/32/64`、`uint8/16/32/64`、`float16/bfloat16/float32/float64`。

- 特殊类型：`void`、`index`、`fp8e4m3`、`fp8e5m2`。

- 别名：`half/float/double`、`char/short/int/long`、`uchar/ushort/uint/ulong`。

  

### 常用方法

  

- `is_float()` / `is_int()` / `is_unsigned()` / `is_bool()`：类别判断。

- `from_py()`：从 Python 值推断 dtype。

- `as_const()`：将值按 dtype 规范化。

- `min()` / `max()`：返回 dtype 的边界值。

- `finfo()`：浮点指数位与尾数位。

- `imageh()` / `imagef()`：创建图像 dtype。

  

### 默认类型

  

- `default_float`、`default_int`：默认浮点与整型类型。

- `DEFAULT_FLOAT` 环境变量可覆盖默认浮点类型。

  

## 类型提升与转换

  

### 类型提升

  

- `promo_lattice` 描述提升路径。

- `least_upper_dtype(*ds)` 返回最小上界；若含 `ImageDType`，直接返回首个图像 dtype。

- `least_upper_float(dt)` 确保返回浮点上界。

  

### 可无损转换

  

- `can_lossless_cast(dt0, dt1)` 判断 `dt0` 是否能无损转到 `dt1`。

  

### sum 累加 dtype

  

- `sum_acc_dtype(dt)` 按规则选择默认累加 dtype，支持 `SUM_DTYPE` 环境变量。

  

## 数值截断与 fp8/fp16/bf16

  

- `float_to_fp16()`：通过 `struct` 截断为 fp16。

- `float_to_bf16()`：按舍入规则截断为 bf16。

- `float_to_fp8()` / `fp8_to_float()`：fp8 编码与解码。

- `truncate`：统一的 dtype 截断映射表。

  

## numpy / torch 互操作

  

- `_to_np_dtype()` / `_from_np_dtype()`：numpy dtype 转换。

- `_to_torch_dtype()` / `_from_torch_dtype()`：torch dtype 转换。

  

## 关键使用片段

  

```python

from tinygrad import dtypes

  

x = dtypes.float16

v = x.vec(4)

p = x.ptr(size=1024)

  

up = least_upper_dtype(dtypes.int32, dtypes.float16)

  

if can_lossless_cast(dtypes.int16, dtypes.int32):

pass

```