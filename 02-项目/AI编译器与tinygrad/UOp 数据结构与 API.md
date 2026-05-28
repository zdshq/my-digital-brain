# UOp 数据结构与 API（全量中文，分层详解）

  

本文以金字塔结构完整讲解 `tinygrad/uop` 目录内的核心数据结构、全局函数与关键流程。

除关键函数名与专业术语外，其余语义均为中文。

  

## 顶层结论（30 秒版）

  

- `UOp` 是 tinygrad 计算图的核心节点类型，`Tensor.uop` 只是它的薄封装。

- 计算图通过 `PatternMatcher/UPat` 分阶段 rewrite；`symbolic/divandmod/decompositions` 提供具体规则。

- `spec.py` 定义图合法性约束，`validate.py` 可选使用 z3 做索引越界验证。

  

```mermaid

flowchart TB

T[Tensor] --> U[UOp Graph]

U --> R1[symbolic/divandmod/decompositions]

U --> R2[PatternMatcher/UPat]

U --> S[Spec Validation]

U --> V[Index Validation]

U --> Sch[Schedule/Linearize]

Sch --> Dev[Device/Runner]

```

  

## 金字塔结构（从上到下）

  

### 第 1 层：用户语义对齐层（与 tensor_full.md 对齐）

  

- `Tensor` 只是 `UOp` 的封装，真实计算图由 `UOp` 组成。

- 用户侧语义（shape/dtype/device）最终都落在 `UOp` 规则与 rewrite 上。

  

```mermaid

flowchart LR

User[User Code] --> Tensor[Tensor API]

Tensor --> UOp[UOp Graph]

```

  

**示例（从 Tensor 到 UOp 的语义映射）**

  

```python

# 用户看到的是 Tensor API，但底层会构出 UOp 图

a = Tensor.ones(2, 2) # -> UOp(CONST/BUFFER/...) 组成的图

b = a + 1 # -> 新增 UOp(ADD)，src 指向 a 对应的 UOp

c = b.sum() # -> UOp(REDUCE_AXIS/REDUCE)

```

  

### 第 2 层：图结构与重写层

  

- `Ops/GroupOp` 定义节点类型与语义分组。

- `UOp` 提供 shape/dtype/graph 操作。

- `UPat/PatternMatcher` 是图 rewrite 引擎。

- `symbolic/divandmod/decompositions` 给出实际 rewrite 规则与算子分解。

  

```mermaid

flowchart TB

Ops --> UOp

UOp --> PM[PatternMatcher/UPat]

PM --> Sym[symbolic]

PM --> DM[divandmod]

PM --> Dec[decompositions]

```

  

**示例（rewrite 把冗余表达式消掉）**

  

```python

# symbolic_simple 中的规则: x + 0 -> x

x = UOp.variable("x", 0, 10, dtypes.int)

expr = x + x.const_like(0)

simplified = expr.simplify() # 变成 x

```

  

### 第 3 层：约束与安全层

  

- `spec.py` 定义图在不同阶段（tensor/kernel/program/full）的合法结构。

- `validate.py` 在索引层面做越界验证（可选 z3）。

  

```mermaid

flowchart TB

UOp --> Spec[spec.py]

UOp --> Validate[validate.py]

```

  

**示例（spec/validate 约束非法索引）**

  

```python

# validate_index 会拒绝越界索引

buf = UOp.new_buffer("CPU", size=4, dtype=dtypes.float32)

idx = UOp.const(dtypes.index, 10) # 越界

buf.index(idx) # validate_index 可能触发报错

```

  

### 第 4 层：调试与可视化辅助层

  

- rewrite 追踪、统计与可视化由 `ops.py` 内的 tracing 与 `VIZ/PROFILE` 开关驱动。

- `print_uops/pyrender` 提供文本级渲染与调试输出。

  

**示例（渲染与追踪）**

  

```python

u = (UOp.const(dtypes.int, 2) + UOp.const(dtypes.int, 3)).simplify()

print(u) # pretty_print 形式的 UOp 图

print(u.pyrender()) # 生成可读表达式字符串

```

  

## 模块关系图（目录级）

  

```mermaid

flowchart TB

Init[__init__.py] --> OpsEnum[Ops/GroupOp]

OpsFile[ops.py] --> SymFile[symbolic.py]

OpsFile --> DecFile[decompositions.py]

OpsFile --> DMFile[divandmod.py]

OpsFile --> SpecFile[spec.py]

OpsFile --> ValFile[validate.py]

OpsFile --> UPatFile[upat.py]

```

  

## 全局数据结构与函数（目录级）

  

### 全局常量/状态（主要在 ops.py）

  

- `axis_letters/axis_colors/axis_to_pos`: 轴类型到字母/颜色/排序的映射，用于渲染与调度展示。

- `range_start`: 部分 op 的 range 参数起始位置，用于解析范围轴。

- `buffers`: `BUFFER` UOp -> Buffer/Multibuffer 的映射，用于关联真实内存。

- `all_metadata`: `UOp` -> metadata 的映射，用于记录调试或性能信息。

- rewrite 追踪：`TRACK_MATCH_STATS/REWRITE_STACK_LIMIT/match_stats/tracked_ctxs/uop_fields`，控制追踪与可视化数据。

  

### 顶层工具函数

  

- `identity_element`: 返回某个 op 在给定 dtype 下的幺元。

- `resolve`: 把 `UOp(bool)` 尝试解析为 Python bool。

- `smax/smin/ssimplify/sym_infer`: 带符号信息的 max/min 与简化/推导。

- `range_str/multirange_str`: 把 RANGE 轴渲染成字符串。

- `pretty_print/print_uops`: 以可读方式打印图结构。

- `consumer_map_from_toposort`: 根据拓扑结果构建消费者关系。

  

## 核心对象与语义

  

### Ops / GroupOp / AxisType

  

- `Ops`：UOp 全量操作枚举，顺序影响 toposort。

- `GroupOp`：按语义分组（Unary/Binary/Movement/Commutative 等）。

- `AxisType`：调度轴分类（GLOBAL/LOCAL/REDUCE/UNROLL 等）。

  

**示例（用 GroupOp 判断算子归类）**

  

```python

assert Ops.ADD in GroupOp.Binary

assert Ops.ADD in GroupOp.Commutative

```

  

### UOp（核心节点）

  

- 字段：`op`, `dtype`, `src`, `arg`, `tag`。

- 结构：DAG 节点，`src` 指向依赖输入。

- 语义：通过 `op/dtype/arg/src` 完成计算表达。

- 生命周期：由 `UOpMetaClass` 缓存去重，必要时附带 buffer/metadata。

  

**示例（手动构建一个小图）**

  

```python

x = UOp.variable("x", 0, 10, dtypes.int)

y = UOp.const(dtypes.int, 5)

z = x * y + 1

```

  

### PatternMatcher / UPat（rewrite 引擎）

  

- `UPat` 定义匹配模式，支持 OR/AND/重复匹配等结构。

- `PatternMatcher` 负责匹配与替换，支持 compiled/interpret 两种路径。

- rewrite 可选追踪，支持可视化与统计输出。

  

**示例（UPat 规则：x*1 -> x）**

  

```python

pm = PatternMatcher([

(UPat.var("x") * UPat.cvar("c", vec=False, arg=1), lambda x, c: x),

])

```

  

### KernelInfo / Kernel / CustomKernel

  

- `KernelInfo`：kernel 名称、轴类型与优化选项元信息。

- `Kernel`：kernel AST 与 metadata/grad_fxn。

- `CustomKernel`：自定义 kernel 调用封装。

  

**示例（CustomKernel 封装）**

  

```python

def my_fxn(*args): ...

u = UOp.custom_kernel(UOp.const(dtypes.int, 1), fxn=my_fxn)

```

  

## UOp：结构、字段与生命周期

  

### 核心字段

  

- `op`: 节点类型（`Ops`）。

- `dtype`: 节点数据类型。

- `src`: 输入节点列表。

- `arg`: 额外参数（常量、轴信息、shape 等）。

- `tag`: 可选 tag，用于 rewrite/调试。

  

### 生命周期方法

  

- `__init__`: 由 `UOpMetaClass` 构造并缓存。

- `__del__`: 释放 buffer 引用与缓存记录。

- `__reduce__`: pickle 支持。

- `__repr__`: 可读图打印。

  

## UOp 全量方法（按层级与功能分组）

  

### A. 图遍历与拓扑

  

- `toposort`: 返回从当前节点出发的拓扑排序集合（dict 形式）。

- `topovisit`: 带 visitor 的拓扑遍历，常用于批量缓存结果。

- `get_consumer_map`: 生成每个节点到消费者集合的映射。

- `tuplize`: 将图结构转成可哈希的嵌套 tuple。

- `backward_slice`: 返回所有反向依赖的节点集合（不含自身）。

- `backward_slice_with_self`: 反向依赖集合（含自身）。

- `op_in_backward_slice_with_self`: 判断反向依赖中是否含某些 op。

  

### B. shape/range 推导

  

- `_shape`: 内部递归计算 shape（可能为 None）。

- `shape`: 对外的 shape 视图。

- `size`: 形状乘积，给出元素数量。

- `ended_ranges`: 返回已关闭的 range 集合。

- `_ranges`: 内部递归推导范围集合。

- `ranges`: 对外的范围集合视图。

  

### C. 符号化简与求值

  

- `simplify`: 运行 rewrite，返回更简洁的 UOp。

- `ssimplify`: 若可折叠成 CONST，直接返回常量值。

- `sintify`: 如果是 CONST 返回 arg，否则返回自身。

- `substitute`: 用变量替换节点（用于约束或符号推导）。

- `_eval`: 尝试把 UOp 求值成 Python 基础类型。

- `__bool__/__int__/__float__/__index__`: 对应类型的强制求值入口。

- `trace_num`: 获取节点的追踪编号（用于 rewrite 追踪）。

  

### D. 构图语法糖

  

- `sink`: 构造 SINK，收敛多个输出。

- `group`: 构造 GROUP，把多个子图合并为一个根。

- `vectorize`: 生成 VECTORIZE，把标量扩成向量。

- `detach`: 生成 DETACH，切断部分语义依赖。

- `index/__getitem__`: 构造 INDEX 访问。

- `const_like`: 以当前 dtype 生成常量。

- `broadcast`: 复制到向量维度。

- `cast/bitcast`: 类型转换/位级转换。

- `gep`: 向量分量访问。

- `load/store`: 生成 LOAD/STORE。

- `end/after`: 控制流范围结束与依赖顺序控制。

- `assign/barrier`: 赋值与同步屏障。

- `contract`: 构造 WMMA/UNROLL 的轴组合。

- `alu`: 通用 ALU 构造器（Add/Mul/Max 等）。

  

### E. 静态构造器与控制流

  

- `const`: 直接构造 CONST 节点。

- `unique_const`: 生成带唯一性标记的 CONST（避免共享）。

- `range`: 生成 RANGE，用于循环轴。

- `special`: 生成 SPECIAL（GPU 维度等）。

- `r`: 生成 REDUCE 轴控制。

- `invalid`: 生成 Invalid 常量（用于无效访问）。

- `valid`: 用条件包装为带 valid 的值。

- `get_idx`: 从图中提取 index。

- `get_valid`: 从图中提取 valid gate。

- `reduce`: 构造 REDUCE 节点。

  

### F. 连续性与 buffer

  

- `is_contiguous`: 判断连续布局。

- `contiguous`: 强制连续化。

- `contiguous_backward`: 反向连续化标记。

- `bufferize`: 把图节点转换成 BUFFER 相关节点。

- `allreduce`: 跨设备规约。

- `overflows`: 判断数值范围是否溢出目标 dtype。

- `split_uop`: 按 op 分解图（如 AND/ADD 的拆分）。

  

### G. 多设备与分片

  

- `multi`: 构造 MULTI 节点。

- `bounds`: 多设备切片边界计算。

- `axis`: 返回分片轴。

- `_unshard/_shard`: 低层分片/反分片。

- `shard`: 对指定 devices 做分片。

- `copy_to_device`: 复制到设备或设备组。

- `mselect`: 从 MULTI 中选择一个 buffer。

- `metadata`: 取 metadata。

- `encdec`: 编码/解码节点（用于设备间转换）。

  

### H. movement 与形变

  

- `base`: 获取 movement 的 base 节点。

- `sgep`: movement 相关的 gep 辅助。

- `marg`: movement 操作的 arg 视图。

- `_mop`: 通用 movement 构造。

- `forced_reshape`: 强制 reshape（不省略同形状）。

- `pad`: 构造 PAD。

  

### I. 缓存/设备/变量

  

- `unique`: 生成 UNIQUE 节点。

- `new_buffer`: 创建 BUFFER UOp。

- `device/_device`: 获取设备信息。

- `buf_uop/as_buf/buf_target`: buffer 节点构造与目标提取。

- `buffer/realized/is_realized`: 访问真实 Buffer 及其状态。

- `variable`: 构造符号变量。

- `expr`: 渲染为表达式字符串。

- `bind/unbind/unbind_all`: 绑定/解除变量值。

- `val/vars/variables`: 获取变量值与集合。

  

### J. 符号算术与范围

  

- `is_increasing`: 判断表达式是否单调递增。

- `const_factor`: 提取常数因子。

- `divides/divide_exact`: 判断与执行整除拆分。

- `pop_const`: 从加法表达式中剥离常量。

- `gcd`: 计算 gcd 的 UOp 表达。

- `sum/prod`: 生成加法/乘法折叠。

- `vmin/vmax/_min_max`: 估计最小/最大值范围。

- `_sym_fxn/sym_infer`: 符号推导与求值。

  

### K. 渲染与高级构造

  

- `render`: 使用 renderer 输出代码级字符串。

- `pyrender`: 输出 Python 风格表达式字符串。

- `placeholder/placeholder_like`: 构造占位符输入。

- `set`: store + end + after 的组合写法。

- `custom_kernel`: 构造自定义 kernel 调用。

  

## 常用 API 逐条解释（带最小示例）

  

### 1) 创建与常量

  

- `UOp.const(dtype, value)`: 生成常量节点；用于表达固定值。

- `UOp.variable(name, min, max, dtype)`: 生成符号变量，带范围约束。

  

```python

c = UOp.const(dtypes.int, 7)

x = UOp.variable("x", 0, 31, dtypes.index)

```

  

### 2) 算术与 ALU

  

- `alu(op, *src)`: 通用算子入口，op 取自 `Ops`。

- `+/-/*/==` 等操作符：最终会调用 `alu`。

  

```python

y = x.alu(Ops.ADD, c) # x + 7

z = (x * 2) + 1 # 语法糖会落到 alu

```

  

### 3) 形状与 movement

  

- `reshape/permute/expand/pad/shrink/flip`: 构造 movement 节点。

- movement 只改变 shape/视图语义，不改变数值。

  

```python

t = UOp.const(dtypes.float32, 1).reshape((1, 1))

t = t.expand((2, 3)) # 广播扩展

```

  

### 4) 索引与读写

  

- `index(idx)`: 构造 INDEX，用于地址计算。

- `load/store`: 读写 buffer。

  

```python

buf = UOp.new_buffer("CPU", size=16, dtype=dtypes.float32)

idx = UOp.const(dtypes.index, 3)

val = buf.index(idx).load()

buf.index(idx).store(val + 1)

```

  

### 5) 规约

  

- `reduce(src, *ranges, arg=Ops.ADD/OPS.MAX/OPS.MUL)`: 构造 REDUCE。

- `REDUCE_AXIS` 在 tensor 图中更常见。

  

```python

rng = UOp.range(4, axis_id=0)

red = (rng.const_like(1)).reduce(rng, arg=Ops.ADD) # 1+1+1+1

```

  

### 6) 简化与推导

  

- `simplify`: 应用 rewrite 规则，去掉冗余表达式。

- `vmin/vmax`: 推导表达式最小/最大值范围。

  

```python

expr = (x + 0) * 1

expr = expr.simplify() # -> x

```

  

### 7) 渲染与调试

  

- `render/pyrender`: 生成可读字符串（代码级或 Python 风格）。

- `pretty_print/print_uops`: 打印图结构。

  

```python

print(expr.pyrender())

print(expr)

```

## 文件级详解（函数与类全量说明）

  

### 1) `tinygrad/uop/__init__.py`

  

**用途**：定义基础枚举与分组。

  

- `FastEnum`: IntEnum 包装，确保 `auto()` 唯一且保留 Enum 行为。

- `Ops`: UOp 全量操作枚举。

- `GroupOp`: Ops 的语义分组集合。

  

**示例（枚举的顺序影响 toposort）**

  

```python

# Ops 的顺序用于稳定拓扑排序，新增 op 时要考虑先后关系

```

  

### 2) `tinygrad/uop/ops.py`

  

**用途**：UOp 核心实现、rewrite 引擎与渲染工具。

  

**基础常量/工具**

  

- `AxisType/axis_letters/axis_colors/axis_to_pos/range_start`: 轴类型与渲染/排序的基础信息。

- `identity_element/resolve/smax/smin/srender`: 幺元与符号比较、渲染工具。

- `ssimplify/sym_infer/range_str/multirange_str`: 简化、推导与范围字符串化。

- `consumer_map_from_toposort/pretty_print/print_uops`: 消费者关系与图打印。

  

**示例（print_uops 输出图结构）**

  

```python

u = (UOp.const(dtypes.int, 2) + 3).simplify()

print_uops(list(u.toposort().keys()))

```

  

**UOp 构造与缓存**

  

- `UOpMetaClass`：全局缓存与 SPEC 校验入口。

- `buffers/all_metadata`：全局映射。

- `recursive_property`：递归属性缓存。

  

**UOp 核心类**

  

- `UOp`：图节点与语法糖入口（详见上文分组方法）。

  

**Kernel 相关**

  

- `KernelInfo`: 描述 kernel 的名称、轴类型与优化开关。

- `CustomKernel`: Python 侧自定义 kernel 调用封装。

- `Kernel`: kernel AST 与 metadata/grad 组合体。

  

**Python 端算子与执行**

  

- `safe_exp2/safe_pow`: 避免溢出/异常的安全数学函数。

- `python_alu`: op -> Python 实现的映射表。

- `exec_alu`: 按 dtype 执行 ALU，处理向量与截断。

  

**示例（exec_alu）**

  

```python

out = exec_alu(Ops.ADD, dtypes.int, [2, 3]) # -> 5

```

  

**UPat 与 PatternMatcher**

  

- `UPat`: 用于描述匹配模式（op/dtype/src/arg）。

- `deconstruct_function/upat_interpret`: 解析函数并生成解释式 matcher。

- `PatternMatcher`: rewrite 主引擎，负责匹配与替换。

  

**示例（解释式匹配）**

  

```python

pm = PatternMatcher([(UPat.var("x") + 0, lambda x: x)], compiled=False)

```

  

**rewrite 追踪与可视化**

  

- `TrackedGraphRewrite/TrackedPatternMatcher/RewriteTrace`: 保存 rewrite 轨迹与统计。

- `track_rewrites/profile_matches/add_trace_group`: 采集与分组统计入口。

- `print_match_stats/launch_viz`: 统计输出与可视化启动。

  

**图 rewrite 与渲染**

  

- `graph_rewrite/graph_rewrite_map/RewriteContext/BottomUpGate`: rewrite 主流程与上下文控制。

- `sint_to_uop/select_dtype/_index_to_concrete_int`: 索引与 dtype 的转换辅助。

- `_substitute/_remove_all_tags/do_unbind/pm_unbind/pm_lower_index_dtype`: 替换/解绑/降 dtype 的内部规则。

- `renderer/renderer_infer/pm_pyrender/pyrender`: UOp -> 字符串的渲染流程。

  

**示例（pyrender）**

  

```python

u = (UOp.const(dtypes.int, 2) * 3) + 1

u.pyrender() # -> "((2*3)+1)" 形式

```

  

### 3) `tinygrad/uop/symbolic.py`

  

**用途**：符号化简与有效性优化。

  

- `simplify_pow`: 幂运算折叠与降阶。

- `fold_bitcast`: 常量 bitcast 折叠。

- `lt_folding/canonicalize_simplex`: 不等式折叠与 simplex 规范化。

- `gep_through_wmma`: GEP 穿透 WMMA 的重写。

- `parse_valid/uop_given_valid/simplify_valid`: 基于 valid 约束简化表达式。

- `reduce_mul_chain`: 把可外提的乘法移出 reduce。

- `drop_and_clauses/where_on_load/gated_given_valid`: 条件下沉与 gate 简化。

- rewrite 规则集：`propagate_invalid/symbolic_simple/symbolic/pm_drop_and_clauses/pm_move_where_on_load/pm_simplify_valid/sym`。

  

**示例（x + 0 归约）**

  

```python

x = UOp.variable("x", 0, 5, dtypes.int)

(x + 0).simplify() # -> x

```

  

### 4) `tinygrad/uop/divandmod.py`

  

**用途**：整除/取模代数折叠。

  

- `fold_divmod_general`：通用 div/mod 折叠核心。

- `div_and_mod_symbolic`：规则集合。

  

**示例（(x//c+a)//d 折叠）**

  

```python

x = UOp.variable("x", 0, 99, dtypes.index)

expr = (x // 4 + 1) // 2

expr.simplify() # -> (x+4)//8 形式

```

  

### 5) `tinygrad/uop/decompositions.py`

  

**用途**：高阶算子分解与近似实现。

  

- `_lazy_map_numbers`: lazy 处理 inf/nan 的映射。

- `mantissa_bits/exponent_bias/exponent_mask`: 浮点位操作参数。

- `shr/shl/rintk/pow2if/ilogb2k/ldexp3k/ldexp2k/frexp`: 位级与指数相关工具。

- `payne_hanek_reduction/cody_waite_reduction`: 三角函数降阶。

- `trig_poly/sin_poly/sin_poly_small/sin_poly_large/xsin`: sin 的多项式近似。

- `xexp2/xlog2/xpow`: exp/log/pow 的近似实现。

- `magicgu/fast_idiv/threefry2x32`: 除法与 PRNG 相关优化。

- `get_late_rewrite_patterns`: 后期 rewrite 规则集入口。

  

**示例（xsin 分解为多项式近似）**

  

```python

theta = UOp.variable("theta", -10, 10, dtypes.float32)

xsin(theta, fast=True) # 返回由多项式组合的 UOp 图

```

  

### 6) `tinygrad/uop/spec.py`

  

**用途**：分阶段合法性约束与验证入口。

  

- `shared_spec`: 任意阶段通用的合法规则。

- `movement_ops`: movement 类 op 的合法约束。

- `_tensor_spec/tensor_spec`: Tensor 图阶段的约束。

- `shared_codegen_spec`: kernel/program 公共约束。

- `kernel_spec/program_spec/full_spec`: 各阶段总约束集合。

- `type_verify`: 对 AST 做类型校验。

- `eval_pyrender/test_pyrender`: 渲染与测试辅助。

  

**示例（spec 拒绝非法 dtype）**

  

```python

# 例如 CMPLT 的输出必须是 bool，违反会被 spec 拒绝

```

  

### 7) `tinygrad/uop/validate.py`

  

**用途**：索引越界验证。

  

- `validate_index`: 索引越界验证主入口。

- `z3_renderer`: 把 UOp 表达式变成 z3 表达式。

- `uops_to_z3`: 批量转换并生成约束求解。

  

**示例（z3 辅助发现越界）**

  

```python

# 当无法静态证明 idx 范围时，z3 会尝试求解是否存在越界

```

  

### 8) `tinygrad/uop/upat.py`

  

**用途**：UPat 编译优化与加速匹配。

  

- `UPatCompileError`: 编译失败异常。

- `_get_clause`: 把 UPat 转为逻辑条件树。

- `do_process_and/pm_proc`: AND/OR 归一化与去重。

- `wrap/pm_renderer/_final_render/_get_code`: 渲染条件并生成匹配代码。

- `upat_compile`: 编译入口，失败时回退解释式。

  

**示例（UPat 编译失败会回退解释式）**

  

```python

# 规则太复杂时抛 UPatCompileError，PatternMatcher 会 fallback 到解释式匹配

```

## UOp 在整体链路中的位置（与 tensor_full 对齐）

  

```mermaid

sequenceDiagram

participant Tensor

participant UOp

participant Rewrite

participant Spec

participant Schedule

participant Device

Tensor->>UOp: build graph

UOp->>Rewrite: simplify/decompose

Rewrite->>Spec: validate

UOp->>Schedule: lower/linearize

Schedule->>Device: run

```