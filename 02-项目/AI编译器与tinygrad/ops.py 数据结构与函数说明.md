# ops.py 数据结构与函数说明

  

本文档介绍 `tinygrad/uop/ops.py` 中的核心数据结构、辅助函数与图重写机制。该文件定义了 UOp（统一算子节点）及其相关的形状推导、符号化、图重写、渲染与调试工具，是 tinygrad 的 IR 基础。

  

## 模块目标与整体结构

  

`ops.py` 聚焦于以下目标：

- 定义 UOp（图节点）与相关元数据、缓存与生命周期管理。

- 提供形状推导、范围传播、符号化计算与常量折叠等逻辑。

- 定义 PatternMatcher / UPat 用于图重写与优化。

- 提供渲染（render/pyrender）与追踪（trace）工具。

  

主要组成：

- 轴类型与范围控制（`AxisType`、`axis_*`）。

- UOp 的构造、缓存、图遍历与常见算子糖。

- 符号化与形状/范围推导。

- PatternMatcher（模式匹配）与 graph_rewrite（图重写）。

- 调试渲染（`pretty_print` / `render` / `pyrender`）。

  

## 轴与范围相关数据结构

  

- `AxisType`：定义用于内核调度/分块的轴类别（GLOBAL/LOCAL/REDUCE 等）。

- `axis_letters`、`axis_colors`：用于可视化与调试输出的标识。

- `axis_to_pos`：不同轴类型的排序优先级，影响范围排列。

- `range_start`：某些 Ops 的范围 src 起始索引规则。

  

辅助函数：

- `range_str` / `multirange_str`：将 RANGE 相关 UOp 转为字符串（支持颜色）。

- `consumer_map_from_toposort`：从拓扑序生成“被谁消费”的映射，用于渲染和调试。

  

## UOp 构建与缓存机制

  

### UOpMetaClass

`UOp` 使用 `UOpMetaClass` 作为 metaclass，实现全局缓存：

- key 为 `(op, dtype, src, arg, tag)`，确保相同节点共用实例。

- `all_metadata`、`buffers` 通过 `weakref` 挂载到 UOp 实例。

- 如果启用 `SPEC`，会触发规范校验与渲染测试。

  

### 全局缓存与映射

- `buffers`: `UOp(Ops.BUFFER)` -> 具体 `Buffer`/`MultiBuffer` 的弱引用映射。

- `all_metadata`: `UOp` -> `Metadata` 元组。

  

### recursive_property

用于替代 `cached_property`，在递归遍历时避免深递归导致的 `RecursionError`，通过 `toposort` 预先计算并填充缓存。

  

## UOp 核心数据结构

  

`UOp` 是带 `slots` 的 `dataclass`，核心字段：

- `op: Ops`：操作类型。

- `dtype: DType`：输出类型。

- `src: tuple[UOp, ...]`：输入节点。

- `arg: Any`：额外参数（依 op 语义解释）。

- `tag: Any`：调试或标记。

  

### 构造与生命周期

- `__reduce__`：用于 pickle 序列化。

- `__del__`：处理 buffer 引用计数与缓存移除。

- `replace` / `rtag`：构造新节点，允许局部更新。

  

### 基础图遍历

- `toposort`：迭代式拓扑排序，支持 gate 过滤。

- `topovisit`：基于拓扑排序对每个节点做 visitor。

- `get_consumer_map`：获取下游消费关系。

  

### 关键属性

- `shape` / `_shape`：形状推导，覆盖 Movement、Reduce、Buffer 等操作。

- `ranges` / `_ranges` / `ended_ranges`：范围传播与结束范围剔除。

- `ptrdtype`：严格检查指针类型。

- `base`：移除 Movement/MULTI 视图后的基础节点。

- `device` / `_device`：设备传播规则。

- `buffer` / `realized` / `is_realized`：buffer 构造与是否已分配。

  

### 算子糖（部分）

- 构造类：`const`、`unique_const`、`range`、`special`、`variable`、`new_buffer`。

- 形状类：`reshape`/`expand`/`pad` 等（通过 `_mop` 统一生成）。

- 访存类：`index`、`load`、`store`。

- 控制类：`after`、`end`、`barrier`。

- 组合类：`vectorize`、`contract`、`reduce`、`allreduce`。

- 多设备：`multi`、`shard`、`copy_to_device`。

  

## 形状推导与 Movement 逻辑

  

`_shape` 通过 `match` 分支实现：

- 对 `BUFFER/BUFFER_VIEW/ENCDEC` 等初始化形状。

- 对 `RESHAPE/EXPAND/PAD/SHRINK/PERMUTE/FLIP` 等变换进行合法性检查。

- 对 `REDUCE_AXIS/WMMA` 进行维度缩减处理。

  

`_mop` 统一构造 Movement 类 UOp，并借助 `shape` 校验合法性；可根据 `same_shape_noop` 直接返回原对象以减少无效节点。

  

## 符号化与数值推导

  

- `simplify` / `ssimplify`：基于 `symbolic` 规则进行图重写。

- `sintify`：将常量还原为原生 int。

- `_min_max`：推导表达式最小/最大值（支持整型/布尔/特殊操作）。

- `vmin` / `vmax`：对外暴露的区间边界。

- `sym_infer`：将符号表达式转为 Python lambda 并求值。

  

常量相关辅助：

- `identity_element`：给定操作类型返回幺元。

- `resolve`：将布尔 UOp 解析为 Python bool（必要时用默认值）。

- `smax` / `smin`：保持符号信息的 max/min。

  

## PatternMatcher 与图重写

  

### UPat

`UPat` 是模式节点，支持：

- 指定 `op/dtype/arg/src` 约束。

- `named()` 绑定变量以供规则函数使用。

- `or_casted` / `or_after` 等语法糖。

- `match()` 返回匹配成功的变量映射。

  

### PatternMatcher

- 构造时可选择解释执行或编译（`UPAT_COMPILE`）。

- `rewrite(uop)` 会匹配该节点并执行重写规则。

  

### graph_rewrite

- `graph_rewrite` / `graph_rewrite_map`：统一重写入口。

- `RewriteContext`：管理 top-down/bottom-up 的改写流程与缓存。

- `BottomUpGate`：用于在 bottom-up 过程中提前停止向下遍历。

  

### 跟踪与统计

- `TRACK_MATCH_STATS`、`match_stats`、`TrackedGraphRewrite`：用于记录重写次数、耗时与位置。

- 当启用 `VIZ/PROFILE` 时，可输出 `rewrites.pkl` 并进行可视化。

  

## 渲染与调试输出

  

- `pretty_print`：可读性较高的树形打印。

- `render`：符号表达式渲染为字符串。

- `pyrender`：生成可执行的 UOp 构造代码（用于重放与调试）。

  

相关 PatternMatcher：

- `renderer` / `renderer_infer`：默认渲染规则与特殊推断规则。

- `pm_pyrender_extra` / `pm_pyrender`：生成 Python 代码的扩展规则。

  

## Python 端执行与辅助逻辑

  

- `python_alu` / `exec_alu`：在 Python 侧执行算子（含溢出保护和类型截断）。

- `print_uops`：基于拓扑序打印 UOp 列表及依赖关系。

- `sint_to_uop`：将 int 转为 UOp 常量。

  

## 重要全局变量与常量

  

- `SENTINEL`：重写过程中缓存的哨兵对象。

- `syms` / `precedence`：符号渲染所需的运算符与优先级。

- `sugar`：pyrender 可作为“糖”的算子集合。

  

## 使用建议

  

- 需要构建 IR 时，优先通过 `UOp` 的算子糖构造节点，避免直接拼接 `arg/src`。

- Movement 相关操作建议通过 `pad/reshape/permute/...` 等接口，以便复用形状合法性校验。

- 图重写规则建议使用 `UPat` + `PatternMatcher`，避免手写遍历。

- 调试时使用 `pretty_print` 和 `pyrender` 快速定位问题。