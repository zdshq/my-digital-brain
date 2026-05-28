# ops.py 详解（逐函数中文说明）

  

本文详细解释 `tinygrad/uop/ops.py` 的核心类型、函数与方法，并为每个函数给出“经过它会发生什么”的例子。

重点是理解：UOp 如何构图、如何 rewrite、以及如何渲染/追踪。

  

---

  

## 总体职责

  

`ops.py` 是 tinygrad UOp 系统的核心实现，提供：

  

- UOp 数据结构与构图语法糖

- rewrite 规则系统（UPat/PatternMatcher）

- 图遍历、渲染与调试

- rewrite 追踪与可视化

  

---

  

## 枚举与基础类型

  

### `class AxisType(Enum)`

  

**用途**：标记调度轴类型（GLOBAL/LOCAL/REDUCE/UNROLL 等）。

**发生什么**：用于 range 渲染、排序与调度选择。

  

**例子**：

  

```python

AxisType.GLOBAL # 用于表示全局线程轴

```

  

### `axis_letters/axis_colors/axis_to_pos`

  

**用途**：轴类型到字母/颜色/排序的映射。

**发生什么**：用于 pretty_print 和调试可视化。

  

**例子**：

  

```python

axis_letters[AxisType.GLOBAL] # "g"

```

  

### `range_start`

  

**用途**：部分 op 的 range 参数起始位置。

**发生什么**：帮助解析 ops 的 range 参数结构。

  

**例子**：

  

```python

range_start[Ops.REDUCE] # 1

```

  

---

  

## 顶层函数（工具与渲染）

  

### `identity_element(op, dt)`

  

**用途**：返回 op 的幺元。

**发生什么**：ADD -> 0, MUL -> 1, MAX -> dtype 最小值。

  

**例子**：

  

```python

identity_element(Ops.ADD, dtypes.float32) # 0.0

```

  

### `resolve(x, default=True)`

  

**用途**：把 `UOp(bool)` 尽量解析成 Python bool。

**发生什么**：若能推导出确定值则返回该值，否则返回 default。

  

**例子**：

  

```python

resolve(UOp.const(dtypes.bool, True)) # True

```

  

### `_suop`, `smax`, `smin`

  

**用途**：对混合 UOp/常量做符号 max/min。

**发生什么**：把 UOp 与纯数合并，保留符号信息。

  

**例子**：

  

```python

smax(UOp.variable("x", 0, 10, dtypes.int), 5) # 返回符号 max

```

  

### `srender(x)`

  

**用途**：把 `sint` 渲染成字符串。

**发生什么**：UOp -> `render()`，普通数 -> `str`。

  

**例子**：

  

```python

srender(3) # "3"

```

  

### `ssimplify(uop)`

  

**用途**：对 `sint` 做简化。

**发生什么**：UOp 调 `ssimplify`，非 UOp 原样返回。

  

**例子**：

  

```python

ssimplify(UOp.const(dtypes.int, 2) + 0) # -> 2

```

  

### `sym_infer(uop, var_vals)`

  

**用途**：用变量取值推导表达式结果。

**发生什么**：调用 UOp.sym_infer。

  

**例子**：

  

```python

sym_infer(UOp.variable("x", 0, 5, dtypes.int) + 1, {"x": 2}) # 3

```

  

### `range_str(u, color=False)` / `multirange_str(rngs, color=False, pad=None)`

  

**用途**：把 RANGE 轴渲染成字符串。

**发生什么**：把 range 参数变成可读文本。

  

**例子**：

  

```python

multirange_str([UOp.range(4, 0)]) # "0_4_L" 形式

```

  

### `consumer_map_from_toposort(lst)`

  

**用途**：生成“节点 -> 消费者集合”的映射。

**发生什么**：遍历拓扑序，将 src 反向连到 consumer。

  

**例子**：

  

```python

u = (UOp.const(dtypes.int, 1) + 2)

consumer_map_from_toposort(u.toposort().keys())

```

  

### `pretty_print(x, cache=None, d=0)`

  

**用途**：递归打印 UOp 子图。

**发生什么**：输出可读的 DAG 文本。

  

**例子**：

  

```python

print(pretty_print(UOp.const(dtypes.int, 3) + 1))

```

  

---

  

## UOp 缓存与元类

  

### `class UOpMetaClass`

  

**用途**：为 UOp 提供缓存与去重。

**发生什么**：相同 `(op, dtype, src, arg, tag)` 会复用实例。

  

**例子**：

  

```python

a = UOp(Ops.CONST, dtypes.int, arg=3)

b = UOp(Ops.CONST, dtypes.int, arg=3)

assert a is b # 被缓存复用

```

  

### `buffers` / `all_metadata`

  

**用途**：存储 BUFFER 节点对应的真实 Buffer 和 metadata。

**发生什么**：当 UOp 是 BUFFER 时，保存对应对象。

  

**例子**：

  

```python

buf = UOp.new_buffer("CPU", 16, dtypes.float32)

buffers[buf] # -> Buffer

```

  

### `class recursive_property`

  

**用途**：递归属性的缓存版本，避免递归爆栈。

**发生什么**：在 toposort 中批量填充属性值。

  

**例子**：

  

```python

u.shape # 通过 recursive_property 计算并缓存

```

  

---

  

## UOp 核心类（按方法解释）

  

### 构造与替换

  

- `__del__`: 删除时释放 buffer 计数与缓存条目。

  

```python

del u # BUFFER 会减引用计数

```

  

- `__reduce__`: pickle 支持，序列化重建 UOp。

  

```python

import pickle; pickle.dumps(u)

```

  

- `replace(**kwargs)`: 替换字段，生成新节点或复用旧节点。

  

```python

u2 = u.replace(dtype=dtypes.float32)

```

  

- `rtag(tag=True)`: 设置 tag 并返回新节点。

  

```python

u2 = u.rtag("dbg")

```

  

- `key`: 结构哈希，用于比较/缓存。

  

```python

u.key # bytes

```

  

### 图遍历

  

- `backward_slice`: 返回反向依赖节点集合（不含自身）。

- `backward_slice_with_self`: 反向依赖集合（含自身）。

- `op_in_backward_slice_with_self`: 检查依赖中是否出现某些 op。

  

```python

u.backward_slice

u.op_in_backward_slice_with_self(Ops.LOAD)

```

  

- `toposort(gate=None)`: 返回拓扑排序 dict。

- `topovisit(visitor, cache)`: 拓扑遍历并缓存计算值。

- `get_consumer_map()`: 返回消费者映射。

- `tuplize`: 把图结构转成 tuple。

  

```python

list(u.toposort().keys())

```

  

### dtype/shape

  

- `ptrdtype`: 断言 dtype 是指针并返回。

- `_shape/shape/size`: 递归推导形状与元素数。

  

```python

u.shape

u.size

```

  

### range

  

- `ended_ranges/_ranges/ranges`: 计算范围轴集合。

  

```python

u.ranges

```

  

### 简化与求值

  

- `simplify`: 运行 rewrite。

- `ssimplify`: 如果可以，直接返回常量值。

- `sintify`: CONST -> arg，否则返回自身。

- `_eval`: 强制求值入口。

- `__bool__/__int__/__float__/__index__`: 转换为 Python 值。

- `substitute(dvars)`: 用变量替换。

- `trace_num`: 追踪编号。

  

```python

(UOp.const(dtypes.int, 2) + 0).simplify()

```

  

### 语法糖构图

  

- `sink(*srcs)`: 收敛多个输出到 SINK。

- `group(*srcs)`: GROUP 合并。

- `vectorize(*srcs)`: VECTORIZE。

- `detach()`: DETACH。

- `index(*srcs)`: INDEX。

- `__getitem__(idx)`: 语法糖调用 index。

  

```python

u = UOp.const(dtypes.int, 1)

u = u.vectorize(u, u)

```

  

- `const_like(b)`: 按 dtype 生成常量。

- `broadcast(count)`: 扩展为向量。

- `cast(dtype)`: CAST。

- `bitcast(dtype)`: BITCAST。

- `gep(i)`: 取向量分量。

- `load(*src)`: LOAD。

- `store(src)`: STORE。

- `end(*src)`: END。

- `after(*src)`: AFTER。

- `assign(x)`: ASSIGN。

- `barrier(*src)`: BARRIER。

- `contract(*rngs)`: CONTRACT。

- `alu(op, *src)`: 构造 ALU。

  

```python

u = UOp.const(dtypes.int, 1).cast(dtypes.float32)

```

  

### 静态构造器

  

- `const(dtype, b, device=None, shape=None, unique=False)`: 生成 CONST。

- `unique_const(dtype, b, device, unique=True)`: 唯一 CONST。

- `range(end, axis_id, axis_type=AxisType.LOOP, ...)`: RANGE。

- `special(end, name, ...)`: SPECIAL。

- `r(op, axis)`: REDUCE 轴控制。

- `invalid(count=1)`: Invalid 常量。

- `valid(cond)`: 基于 cond 生成 valid。

- `get_idx()`: 取 index。

- `get_valid()`: 取 valid gate。

- `reduce(*src, **kwargs)`: REDUCE。

  

```python

UOp.range(8, 0)

```

  

### 连续性与 buffer

  

- `is_contiguous()`: 判断连续。

- `contiguous(...)`: 强制连续。

- `contiguous_backward()`: 反向连续标记。

- `bufferize(...)`: BUFFERIZE。

- `allreduce(op, device)`: ALLREDUCE。

- `overflows(dtype)`: 是否溢出。

- `split_uop(sep)`: 按 op 拆分表达式。

  

```python

u.contiguous()

```

  

### 多设备与分片

  

- `multi(axis=None)`: MULTI。

- `bounds()`: 返回分片边界。

- `axis()`: 分片轴。

- `_unshard/_shard`: 内部分片/反分片。

- `shard(devices, axis)`: 分片入口。

- `copy_to_device(device, arg=None)`: 复制到设备。

- `mselect(arg)`: 选设备。

- `metadata()`: 取 metadata。

- `encdec(*src, arg=None)`: 编码/解码。

  

```python

u.copy_to_device("GPU")

```

  

### movement

  

- `base()`: 获取 movement base。

- `sgep(i)`: 形变的 gep。

- `marg()`: movement 的 arg。

- `_mop(op, arg, same_shape_noop=False)`: 通用 movement。

- `forced_reshape(arg)`: 强制 reshape。

- `pad(arg)`: PAD。

  

```python

u.pad(((1,1),(0,0)))

```

  

### 缓存/设备

  

- `unique(arg=None)`: UNIQUE。

- `new_buffer(device, size, dtype, num=None)`: BUFFER。

- `device/_device`: 返回设备标识。

- `buf_uop/as_buf/buf_target`: buffer 目标提取。

- `buffer()`: 返回 Buffer。

- `realized()`: 已实现的 Buffer 或 None。

- `is_realized()`: 是否已实现。

  

```python

buf = UOp.new_buffer("CPU", 8, dtypes.float32)

```

  

### 变量与符号

  

- `variable(name, min, max, dtype)`: 符号变量。

- `expr()`: 输出表达式字符串。

- `bind(val)`: 绑定值。

- `unbind()`: 解绑定，返回 (Variable, int)。

- `unbind_all()`: 解绑定全部变量。

- `val()`: 获取变量值。

- `vars()`: 变量集合。

- `variables()`: 变量列表。

  

```python

v = UOp.variable("v", 0, 10, dtypes.index)

v.expr()

```

  

### 算术范围与推导

  

- `is_increasing()`: 是否单调递增。

- `const_factor()`: 提取常数因子。

- `divides(v)`: 检查是否可整除。

- `pop_const(op=Ops.ADD)`: 提取加法常量。

- `gcd(*uops)`: gcd UOp。

- `divide_exact(v)`: 精确整除。

- `sum(*uops)`: 求和折叠。

- `prod(*uops)`: 求积折叠。

- `vmin/vmax/_min_max`: 估计范围。

- `_sym_fxn/sym_infer`: 推导函数与结果。

  

```python

v.vmin, v.vmax

```

  

### 渲染与高级构造

  

- `render(simplify=True, pm=None)`: 使用 renderer 输出。

- `pyrender()`: Python 表达式渲染。

- `placeholder(shape, dtype, slot, addrspace)`: 构造占位符。

- `placeholder_like(slot)`: 按自身形状构造占位符。

- `set(val, end=())`: store + end + after 组合。

- `custom_kernel(*srcs, fxn, grad_fxn=None)`: 自定义 kernel。

  

```python

u.pyrender()

```

  

---

  

## Kernel 相关类

  

### `class KernelInfo`

  

**用途**：保存 kernel 的名称/轴/优化信息。

**发生什么**：用于 codegen 选择和缓存键。

  

**例子**：

  

```python

KernelInfo(name="matmul")

```

  

### `class CustomKernel`

  

**用途**：包装 Python 自定义 kernel 函数。

**发生什么**：存储 `fxn` 与可选 `grad_fxn`。

  

**例子**：

  

```python

ck = CustomKernel(lambda *x: x)

```

  

### `class Kernel`

  

**用途**：保存 kernel AST 与 metadata。

**发生什么**：作为 codegen 的输入。

  

**例子**：

  

```python

Kernel(ast=UOp.const(dtypes.int, 1))

```

  

---

  

## Python 端算子

  

### `safe_exp2(x)` / `safe_pow(x, y)`

  

**用途**：处理溢出与异常。

**发生什么**：溢出返回 inf 或 nan。

  

**例子**：

  

```python

safe_exp2(1024) # inf

```

  

### `exec_alu(op, dtype, operands, truncate_output=True)`

  

**用途**：按 dtype 执行 op。

**发生什么**：向量 dtype 会逐元素处理。

  

**例子**：

  

```python

exec_alu(Ops.ADD, dtypes.int, [2, 3]) # 5

```

  

---

  

## UPat 与 PatternMatcher

  

### `class UPat`

  

**用途**：描述匹配模式。

**发生什么**：构造后用于 rewrite 匹配。

  

**例子**：

  

```python

UPat.var("x") + 0

```

  

### `deconstruct_function(fxn)` / `upat_interpret(p, fxn)`

  

**用途**：把函数拆解并生成解释式 matcher。

**发生什么**：用于 compiled 不可用时的回退。

  

**例子**：

  

```python

pm = PatternMatcher([(UPat.var("x") + 0, lambda x: x)], compiled=False)

```

  

### `class PatternMatcher`

  

**用途**：实际匹配与 rewrite 引擎。

**发生什么**：匹配成功则返回新 UOp。

  

**例子**：

  

```python

pm.rewrite(UOp.const(dtypes.int, 1) + 0)

```

  

---

  

## Rewrite 追踪与可视化

  

### `track_rewrites(...)` / `profile_matches(...)`

  

**用途**：记录 rewrite 的统计与耗时。

**发生什么**：在 rewrite 周期中记录匹配过程。

  

**例子**：

  

```python

@track_rewrites()

def my_rewrite(x): ...

```

  

### `TrackedPatternMatcher`

  

**用途**：带统计信息的 PatternMatcher。

**发生什么**：记录匹配次数与耗时。

  

**例子**：

  

```python

PatternMatcher = TrackedPatternMatcher

```

  

---

  

## 图 rewrite 引擎

  

### `graph_rewrite(sink, pm, ctx=None, bottom_up=False, name=None, bpm=None)`

  

**用途**：对图进行 rewrite。

**发生什么**：对图中每个节点应用 PatternMatcher。

  

**例子**：

  

```python

graph_rewrite(UOp.const(dtypes.int, 1) + 0, pm)

```

  

### `graph_rewrite_map(...)`

  

**用途**：返回 rewrite 后的图与替换映射。

**发生什么**：可用于分析 rewrite 前后差异。

  

**例子**：

  

```python

graph_rewrite_map(u, pm)

```

  

---

  

## 渲染辅助函数

  

### `pyrender(ast)`

  

**用途**：把 UOp 渲染成 Python 表达式字符串。

**发生什么**：调用 renderer 规则集。

  

**例子**：

  

```python

pyrender(UOp.const(dtypes.int, 2) + 1)

```

  

---

  

## 小结

  

`ops.py` 提供了从“构图”到“rewrite”再到“渲染”的全链路能力。

理解 UOp 的方法与 PatternMatcher 的工作方式，是理解 tinygrad 执行链路的关键。