# 反向传播与 Autograd（全量中文，分层详解）

  

本文以金字塔结构完整讲解 tinygrad 的反向传播链路，覆盖 `tinygrad/gradient.py` 与 `tinygrad/tensor.py` 里的核心数据结构与关键函数。

除关键函数名与专业术语外，其余语义均为中文。

  

## 顶层结论（30 秒版）

  

- 反向传播由 `Tensor.gradient`/`Tensor.backward` 触发，核心计算在 `compute_gradient` 完成。

- 梯度规则不是硬编码在算子实现中，而是由 `PatternMatcher/UPat` 统一定义在 `pm_gradient`。

- 反向传播在 UOp 图上进行，`_deepwalk` 控制梯度流经范围，并避开 `DETACH/ASSIGN`。

- 梯度累计与元数据传播在 `compute_gradient` 内部完成，最终写入 `Tensor.grad`。

  

```mermaid

flowchart TB

User[User Code] --> T[Tensor.backward / Tensor.gradient]

T --> G[compute_gradient]

G --> PM[pm_gradient]

PM --> U[Backward UOp Graph]

U --> Acc[grad accumulation]

Acc --> Grad[Tensor.grad]

```

  

## 金字塔结构（从上到下）

  

### 第 1 层：用户语义层（Tensor 训练接口）

  

- `Tensor.gradient` 用于显式计算对目标的梯度列表。

- `Tensor.backward` 用于写入 `Tensor.grad`，并支持梯度累计。

- `Tensor.requires_grad` 控制是否参与梯度图构建。

  

```mermaid

flowchart LR

User[Training Loop] --> Backward[Tensor.backward]

User --> Gradient[Tensor.gradient]

Backward --> Grad[Tensor.grad]

```

  

### 第 2 层：图与遍历层（UOp 反向图）

  

- 反向传播在 UOp DAG 上进行。

- `_deepwalk` 从 `root` 反推可达目标并筛掉 `DETACH/ASSIGN`。

- `compute_gradient` 以逆拓扑顺序回传梯度。

  

```mermaid

flowchart TB

U[Forward UOps] --> Walk[_deepwalk]

Walk --> Rev[reverse toposort]

Rev --> CG[compute_gradient]

```

  

### 第 3 层：规则层（pm_gradient / reduce_gradient）

  

- `pm_gradient` 用模式匹配为每个 `Ops` 给出局部梯度规则。

- `reduce_gradient` 处理 `REDUCE/REDUCE_AXIS` 的广播与计数问题。

  

```mermaid

flowchart TB

CG --> PM[pm_gradient]

PM --> RG[reduce_gradient]

```

  

### 第 4 层：聚合与元数据层

  

- 同一 UOp 的梯度会被累加（`grads[k] = grads[k] + v`）。

- `all_metadata` 让反向新建的 UOp 继承前向元数据（标记为 backward）。

- 若梯度带有 ranges，则在末尾自动插入 `reduce sum`。

  

## 模块关系图（目录级）

  

```mermaid

flowchart TB

TensorPy[tinygrad/tensor.py] --> GradPy[tinygrad/gradient.py]

GradPy --> OpsUop[tinygrad/uop/ops.py]

OpsUop --> PM[PatternMatcher/UPat]

```

  

## 数据结构清晰说明（核心对象）

  

### Tensor

  

- `requires_grad`: 三态标记（True/False/None），决定是否记录梯度。

- `grad`: 反向传播结果，存放在 `Tensor.grad`。

- `uop`: 前向计算图节点，反向在此图上进行。

  

### UOp

  

- 反向传播在 UOp 图上建图与回传。

- `UOp` 也是梯度图节点，因此反向会产生新的 UOp 子图。

  

### PatternMatcher / UPat

  

- 统一定义梯度规则的模式系统。

- `pm_gradient.rewrite` 接受 `ctx`（grad_output）并返回每个输入的局部梯度。

  

### all_tensors / all_metadata

  

- `all_tensors` 追踪当前作用域内存活的 Tensor，用于 `backward` 自动搜集需要 grad 的对象。

- `all_metadata` 在反向构图时传播元信息，用于调试与追踪。

  

## 文件级详解（函数与类全量说明）

  

### 1) `tinygrad/gradient.py`

  

**用途**：定义反向传播的梯度规则与图遍历逻辑。

  

#### reduce_gradient(ctx, ret, op)

  

**核心职责**：处理 `REDUCE/REDUCE_AXIS` 的梯度回传，确保形状与广播正确。

  

- 输入：

- `ctx`：grad_output（上游梯度）。

- `ret`：前向 `REDUCE` 产生的 UOp。

- `op`：归约类型（`ADD/MAX/MUL`）。

- 输出：对 `ret.src[0]` 的梯度元组。

- 关键细节：

- `broadcast_to_input` 负责把 `ctx` 扩展回输入 shape。

- `ADD`：梯度直接广播回输入。

- `MAX`：构造 mask，处理重复最大值的均分（`count`）。

- `MUL`：利用 `ret` 与 `ret.src[0]` 形成 `ctx * ret / input`。

  

#### pm_gradient（PatternMatcher）

  

**核心职责**：定义每个 `Ops` 的局部梯度规则。

  

- 输入：`ctx`（grad_output），被匹配的 `ret`（前向 UOp）。

- 输出：`tuple[UOp|None, ...]`，与 `ret.src` 一一对应。

- 关键规则示例：

- `CAST`：把梯度 cast 回输入 dtype。

- `RECIPROCAL/SIN/LOG2/EXP2/SQRT`：使用解析式回传。

- `ADD/MUL/POW/MAX`：多输入算子按数学公式拆分梯度。

- `WHERE`：只对被选中的分支传梯度。

- `RESHAPE/EXPAND/PAD/SHRINK/PERMUTE/FLIP`：结构变换类算子回传形状逆操作。

- `CONTIGUOUS/CONTIGUOUS_BACKWARD`：插入/保持连续性。

- `COPY/MULTI`：设备/分片相关的梯度回流。

- `AFTER`：特殊控制流，梯度对两个分支都传递（仅单输出 kernel 正确）。

- `CUSTOM_KERNEL`：调用 `grad_fxn` 完成反向。

- `BITCAST`：无梯度（返回 `None`）。

  

#### _deepwalk(root, targets)

  

**核心职责**：裁剪图与确定反向传播路径。

  

- 先自顶向下构建 `in_target_path`，标记是否能到达目标。

- 生成 toposort，但过滤：

- `DETACH/ASSIGN` 阻断梯度。

- 不在 target path 的节点不会出现在反向遍历中。

  

#### compute_gradient(root, root_grad, targets)

  

**核心职责**：基于前向 UOp 构建反向梯度图。

  

**详细流程**：

  

1) 初始化梯度表 `grads = {root: root_grad}`。

2) 按 `_deepwalk` 的逆拓扑顺序遍历节点。

3) 对当前节点 `t0`：

- 取 `ctx = grads[t0]`，调用 `pm_gradient.rewrite(t0, ctx=ctx)`。

- 校验返回的局部梯度数量等于 `len(t0.src)`。

4) 对每个输入 `k` 与对应梯度 `v`：

- `v is None` 表示没有梯度，直接跳过。

- 若 `k` 已有梯度则累加：`grads[k] = grads[k] + v`。

5) 元数据传播：

- 如果 `t0` 有 `all_metadata`，则为反向新建的 UOp 复制并标记 `backward=True`。

6) ranges 收尾：

- 若梯度 UOp 含有 ranges，则追加 `reduce sum` 以结束范围。

7) 返回 `grads`。

  

### 2) `tinygrad/tensor.py`

  

**用途**：反向传播 API 与 Tensor 生命周期关联。

  

#### Tensor._apply_uop(...)

  

**核心职责**：在前向构图时决定 `requires_grad`，并把新 Tensor 放入 `all_tensors`。

  

- `needs_input_grad` 由输入 Tensor 的 `requires_grad` 计算。

- 输出 Tensor 的 `requires_grad`：

- 任一输入为 True => True。

- 任一输入为 None 且无 True => None。

- 全为 False => False。

  

#### Tensor.requires_grad_(requires_grad=True)

  

**核心职责**：显式开启/关闭梯度追踪。

  

- 对 `CONST` 进行 `unique_const` 替换，避免共享常量导致的梯度累加错误。

  

#### Tensor.gradient(*targets, gradient=None, materialize_grads=False)

  

**核心职责**：返回 `self` 对多个目标 Tensor 的梯度列表。

  

**关键步骤**：

  

- 检查 `self` 与 `targets` 必须是浮点类型。

- 若 `gradient` 缺省，则 `self` 必须为标量，默认梯度为 1。

- 调用 `compute_gradient(self.uop, gradient.uop, set(target_uops))`。

- 若某目标无梯度：

- `materialize_grads=True` 时返回 0。

- 否则抛出异常。

- 返回值为新的 Tensor 列表，device 与目标一致。

  

#### Tensor.backward(gradient=None)

  

**核心职责**：将梯度写入 `Tensor.grad` 并支持累加。

  

**详细流程**：

  

1) 计算 `all_uops = self.uop.toposort()`，限定反向搜索范围。

2) 从 `all_tensors` 中筛出：

- `uop` 在 `all_uops` 中。

- `requires_grad` 为 True。

3) 调用 `self.gradient(..., materialize_grads=True)`。

4) 对每个 `t, g`：

- 断言形状一致。

- 若 `t.grad` 为空则赋值，否则累加（`t.grad.assign(t.grad + g)`）。

  

## 反向传播在整体链路中的位置（与 tensor_full 对齐）

  

```mermaid

sequenceDiagram

participant User

participant Tensor

participant UOp

participant Gradient

participant PM

User->>Tensor: backward / gradient

Tensor->>Gradient: compute_gradient

Gradient->>PM: pm_gradient.rewrite

PM->>UOp: build backward graph

UOp->>Tensor: write Tensor.grad

```