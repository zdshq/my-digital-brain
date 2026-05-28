# Ops 枚举与算子语义（全量中文，分层详解）

  

本文以金字塔结构完整讲解 `tinygrad/uop` 中 `Ops` 枚举的全部操作语义，

以及 `ops.py` 对这些操作的形状推导与构图使用方式。

除关键函数名与专业术语外，其余语义均为中文。

  

## 顶层结论（30 秒版）

  

- `Ops` 是 tinygrad IR 的“操作词表”，每个 `UOp` 节点都由 `op` 与 `src/arg/dtype` 共同定义语义。

- `Ops` 的顺序影响 toposort 顺序，进而影响 rewrite、调度与渲染流程。

- `ops.py` 是 `Ops` 的主要语义解释器：形状推导、范围传播、构图糖、Python 端执行与重写引擎都集中在这里。

  

```mermaid

flowchart TB

Ops[Ops Enum] --> U[UOp Nodes]

U --> Shape[Shape/DType Inference]

U --> Rewrite[PatternMatcher/UPat]

U --> Sch[Schedule/Linearize]

Sch --> Dev[Runner/Device]

```

  

## 金字塔结构（从上到下）

  

### 第 1 层：语义词表层（Ops）

  

- `Ops` 定义 IR 可表达的全部操作类型。

- `GroupOp` 以“操作性质”分组，为 rewrite 与合法性检查服务。

  

```mermaid

flowchart LR

Ops --> GroupOp

Ops --> UOp

```

  

### 第 2 层：图结构层（UOp）

  

- `UOp(op, dtype, src, arg)` 是操作的结构化表达。

- `ops.py` 提供形状与范围推导，决定每个 `Ops` 的合法性。

  

### 第 3 层：调度与执行层

  

- `Ops` 里的 `PROGRAM/LINEAR/SOURCE/BINARY` 表示渲染后的程序结构。

- `LOAD/STORE/BUFFER*` 对应实际的内存访问与 buffer 生命周期。

  

### 第 4 层：控制流与并行层

  

- `RANGE/IF/END/ENDIF/BARRIER` 构成控制流与同步语义。

- `SPECIAL/DEFINE_*` 描述 GPU 维度、局部寄存器与共享内存。

  

## Ops 全量语义（按分组）

  

### 1) 定义与特殊节点

  

- `DEFINE_GLOBAL`: 定义全局指针参数，通常代表外部输入/输出。

- `DEFINE_VAR`: 定义符号变量（shape 变量）。

- `BIND`: 将 `DEFINE_VAR` 与具体值绑定，常见于形状/范围实例化。

- `SPECIAL`: GPU 特殊轴（如 block/thread 维度），区别于纯符号 shape。

- `DEFINE_LOCAL`: 定义本地（shared/local）内存块。

- `DEFINE_REG`: 定义寄存器级临时存储。

  

### 2) 非执行型 UOp（不会直接渲染）

  

- `NOOP`: 空操作，占位或图结构辅助。

- `REWRITE_ERROR`: rewrite 标记节点，用于错误回溯。

- `PROGRAM`: 渲染后的程序节点（顶层容器）。

- `LINEAR`: 线性化后的 UOp 列表。

- `SOURCE`: 可读源码字符串（调试/展示）。

- `BINARY`: 已编译的二进制表示（bytes）。

- `SINK`: toposort 收敛点，收集最终输出依赖。

- `AFTER`: 保证 `src[0]` 在 `src[1:]` 之后执行，用于调度约束。

- `GROUP`: 合并多个依赖的无语义节点，辅助调度。

- `GEP`: 从向量中取元素（类似指针 GEP 或向量索引）。

- `VECTORIZE`: 构造向量（pack）以支持向量化或 WMMA。

  

### 3) 内存与访存

  

- `INDEX`: 指针对应的索引偏移计算（指针语义的 BinaryOp）。

- `LOAD`: 从 `INDEX` 或指针读取数据。

- `STORE`: 写入内存，通常以 `src=(index, value)` 表达。

- `BUFFER`: 代表物理 buffer 的抽象节点。

- `BUFFER_VIEW`: 对 `BUFFER` 的视图，支持偏移与 shape。

- `BUFFERIZE`: 将张量图转换为 buffer 级别的 IR。

- `COPY`: 显式拷贝节点，常用于跨设备或跨 buffer。

- `MSELECT`: 多设备选择（multi-device select）。

- `MSTACK`: 多设备 stack（multi-device stack）。

- `ENCDEC`: 编码/解码元数据的操作（打包视图信息）。

  

### 4) 数学与算术（ALU）

  

**矩阵/张量核**

- `WMMA`: 矩阵乘加的张量核操作（非 elementwise）。

  

**UnaryOps**

- `CAST`: 类型转换，保持数值语义。

- `BITCAST`: 位级 reinterpret，可能改变 shape（与 `dtype.itemsize` 相关）。

- `EXP2`: 以 2 为底的指数。

- `LOG2`: 以 2 为底的对数。

- `SIN`: 正弦。

- `SQRT`: 平方根。

- `RECIPROCAL`: 倒数。

- `NEG`: 取负。

- `TRUNC`: 截断（向零取整）。

  

**BinaryOps**

- `ADD`: 加法。

- `MUL`: 乘法。

- `SHL`: 位左移。

- `SHR`: 位右移。

- `IDIV`: 整数除法（截断）。

- `MAX`: 最大值。

- `MOD`: 取模。

- `CMPLT`: 小于比较。

- `CMPNE`: 不等比较。

- `CMPEQ`: 相等比较。

- `XOR`: 按位异或。

- `OR`: 按位或。

- `AND`: 按位与。

- `THREEFRY`: threefry RNG 的核心算子。

- `SUB`: 减法。

- `FDIV`: 浮点除法。

- `POW`: 幂运算。

  

**TernaryOps**

- `WHERE`: 条件选择（if-then-else）。

- `MULACC`: 乘加，常用于融合优化。

  

### 5) 控制流、常量与自定义

  

**控制流**

- `BARRIER`: 同步屏障。

- `RANGE`: 迭代范围节点，用于循环展开与调度。

- `IF`: 条件分支开始。

- `END`: 结束一个 `RANGE/IF` 等控制结构。

- `ENDIF`: 条件分支结束（与 `IF` 配对）。

  

**常量**

- `VCONST`: 向量常量（vectorized const）。

- `CONST`: 标量常量。

  

**自定义**

- `CUSTOM`: 自定义代码片段（生成到代码中）。

- `CUSTOMI`: 内联自定义代码片段。

  

### 6) 图级语义与调度辅助

  

- `UNIQUE`: 全局唯一节点，常用于缓存与去重。

- `LUNIQUE`: 局部唯一节点（作用域内唯一）。

- `DEVICE`: 设备标识节点。

- `KERNEL`: 代表内核级节点，包含 AST 与元数据。

- `CUSTOM_KERNEL`: 用户自定义 kernel 的封装节点。

- `ASSIGN`: 赋值语义（在图级表达原地更新）。

- `CONTIGUOUS`: 强制连续内存视图。

- `CONTIGUOUS_BACKWARD`: 反向传播的连续性标记。

- `DETACH`: 断开梯度图（tensor 级语义下沉到 UOp）。

  

### 7) Movement 与形状变换

  

**核心 movement ops**

- `RESHAPE`: 形状重排（不改变元素数）。

- `PERMUTE`: 维度置换。

- `EXPAND`: 广播扩展（只允许维度为 1 的扩展）。

- `PAD`: 边界填充。

- `SHRINK`: 截取子区域。

- `FLIP`: 轴反转。

- `MULTI`: 多设备视图的 movement 组合（语义上等同 movement）。

  

**规约**

- `REDUCE_AXIS`: 指定被规约的轴与保持维度信息。

- `REDUCE`: 规约节点（sum/max 等由 `arg` 指定）。

- `ALLREDUCE`: 多设备规约。

  

**展开与拼接**

- `UNROLL`: 展开循环或向量维度。

- `CONTRACT`: 收缩/合并维度（与 UNROLL 互补）。

- `CAT`: 张量拼接。

- `PTRCAT`: 指针级拼接。

  

## GroupOp 语义分组（用于 rewrite 与规则）

  

- `Unary/Binary/Ternary/ALU`: 算术类别，用于 pattern 匹配与融合。

- `Elementwise`: elementwise 组（含 `CAST/BITCAST`）。

- `Defines`: `DEFINE_*` 节点组。

- `Irreducible`: 不可被化简的节点（如 `CONST/DEFINE_VAR/SPECIAL/RANGE`）。

- `Movement`: movement 组（reshape/expand/permute/pad/shrink/flip）。

- `Buffer`: 访存相关组（load/store/const/define_var）。

- `Commutative/Associative/Idempotent`: 重写规则的代数性质。

- `Comparison`: 比较操作，可能改变 dtype 为 bool。

- `UnsafePad`: 对 padding 不安全的 ops（数值不保持 f(0)=0）。

  

## ops.py 中对 Ops 的关键用法

  

### 形状推导与合法性检查

  

- `UOp._shape` 根据 `op` 决定 shape 传播与合法性检查。

- movement 与 `REDUCE_AXIS/WMMA` 有特殊形状推导逻辑。

- `BITCAST` 可改变最后一维大小，依赖 `dtype.itemsize`。

  

### 符号化与范围推导

  

- `identity_element` 定义 `ADD/MUL/MAX` 的幺元。

- `resolve/smax/smin` 处理符号 bool 与符号范围。

- `_ranges` 与 `range_start` 决定 `RANGE/STORE/REDUCE` 的范围切片位置。

  

### 图重写与渲染

  

- `PatternMatcher/UPat` 在 `Ops` 层做匹配与重写。

- `pretty_print/render/pyrender` 依赖 `op` 生成调试输出。

  

## 使用建议

  

- 在构图层面优先通过 `UOp` 的算子糖生成节点，而非直接拼接 `arg/src`。

- movement 和 reduce 操作应保持 shape 规则一致，避免非法 `RESHAPE/EXPAND`。

- 控制流节点需要 `RANGE/IF` 与 `END/ENDIF` 成对使用，以保证范围推导正确。