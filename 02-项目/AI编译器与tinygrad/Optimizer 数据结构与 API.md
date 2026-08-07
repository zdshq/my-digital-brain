# Optimizer 数据结构与 API（全量中文，分层详解）

  

本文以金字塔结构完整讲解 `tinygrad/nn/optim.py` 中的优化器体系、核心类与工厂函数。

除关键函数名与专业术语外，其余语义均为中文。

  

## 顶层结论（30 秒版）

  

- `Optimizer` 是统一入口：管理参数、缓冲区、学习率与执行调度。

- 训练步执行链路为：`schedule_step -> Tensor.realize`，支持 fused 与非 fused。

- 具体算法以 `LARS/LAMB` 为核心，`SGD/Adam/AdamW/Muon` 都是包装或变体。

  

```mermaid

flowchart TB

U[User] --> O[Optimizer.step]

O --> SS[schedule_step]

SS --> R[Tensor.realize]

R --> B[Buffer / Device]

```

  

## 金字塔结构（从上到下）

  

### 第 1 层：用户 API 与训练语义层

  

- `Optimizer.step()`：执行一步更新（必须在 `Tensor.training=True` 下）。

- `Optimizer.zero_grad()`：清空所有参数的梯度。

- 工厂函数：`SGD/Adam/AdamW/Muon` 便捷创建常用优化器。

  

```mermaid

flowchart LR

U[User Code] --> Z[zero_grad]

U --> S[step]

S --> SS[schedule_step]

```

  

### 第 2 层：参数聚合与 fused 计算层

  

- `params`：需要更新的参数（`requires_grad=True`）。

- `buffers`：不更新但需要 realize 的张量（`requires_grad=False`）。

- `fused`：是否把所有参数拼成 1 个大张量计算梯度更新。

  

```mermaid

flowchart TB

P[params] --> F[fused concat]

G[grads] --> F

F --> U[update]

U --> S[split assign]

```

  

### 第 3 层：算法实现层

  

- `LARS`：带信任比率、动量与权重衰减的 SGD 变体。

- `LAMB`：对 Adam/W 添加信任比率（可退化为 Adam/W）。

- `Muon`：基于 LARS 的 Newton-Schulz 梯度变换。

  

```mermaid

flowchart TB

LARS --> SGD

LAMB --> AdamW

LAMB --> Adam

LARS --> Muon

```

  

## 全局数据结构与函数（文件级）

  

### 顶层类与函数

  

- `Optimizer`：所有优化器基类。

- `OptimizerGroup`：把多个优化器组合为一个。

- `SGD`：对 `LARS` 的包装（`tcoef=0`）。

- `Muon`：对 `LARS` 的包装（禁用 fused，带 NS 步）。

- `LARS`：核心 SGD 家族实现。

- `AdamW`：对 `LAMB` 的包装（`adam=True` + weight decay）。

- `Adam`：对 `LAMB` 的包装（无 weight decay）。

- `LAMB`：核心 Adam 家族实现。

  

### 关键环境变量

  

- `FUSE_OPTIM`：控制是否 fused 优化。

- `CONST_LR`：学习率是否作为常量 `Tensor`。

- `OPTIM_DTYPE`：优化器状态的 dtype。

  

## Optimizer：结构、字段与生命周期

  

### 核心字段

  

- `params`：去重后的可训练参数列表。

- `buffers`：去重后的不可训练参数列表（仍参与 realize）。

- `lr`：学习率张量，至少 float32 精度。

- `fused`：是否启用 fused 更新。

- `pos_params`：fused 模式下参数扁平索引前缀和。

  

### 生命周期方法

  

- `__init__(params, lr, fused)`：

- 将 `requires_grad is None` 的参数显式设为可训练。

- 拆分 `params`/`buffers`，并构建 `lr` 张量。

- `device`：设备来自第一个参数。

  

### 运行方法

  

- `_new_optim_param()`：创建与参数对齐的优化器状态张量。

- `zero_grad()`：清空 `param.grad`。

- `step()`：执行一步更新（调用 `schedule_step` + `Tensor.realize`）。

- `schedule_step()`：构造更新图并返回需 realize 的张量列表。

- `_step(params, grads)`：算法实现入口，由子类覆写。

  

## OptimizerGroup：组合优化器

  

- `OptimizerGroup(*optimizers)`：将多个优化器聚合。

- `zero_grad()`：对所有子优化器调用。

- `schedule_step()`：拼接所有子优化器的调度。

  

## LARS：SGD 家族核心实现

  

### 字段

  

- `momentum`：动量系数。

- `wd`：权重衰减系数。

- `nesterov`：是否 Nesterov。

- `classic`：经典动量更新规则开关。

- `pre_wd`：权重衰减在学习率前/后执行。

- `tcoef`：信任比率系数（0 表示退化为 SGD）。

- `b`：动量缓冲区（与参数对齐）。

- `ns_steps/ns_coefficients`：Newton-Schulz 配置（Muon 使用）。

  

### 算法流程（`_step`）

  

- 计算信任比率 `r`（可被 `tcoef` 关闭）。

- 可选权重衰减（前置或后置）。

- 可选动量/Nesterov。

- 可选 Newton-Schulz 变换。

- 输出 `t - g` 作为更新后的参数。

  

## LAMB：Adam 家族核心实现

  

### 字段

  

- `b1/b2/eps`：Adam 一阶/二阶动量与稳定项。

- `wd`：权重衰减。

- `adam`：为 True 时不使用信任比率（退化为 Adam/W）。

- `b1_t/b2_t`：全局动量幂次累积张量。

- `m/v`：一阶、二阶动量缓冲。

  

### 算法流程（`_step`）

  

- 更新 `m/v` 与偏置修正 `m_hat/v_hat`。

- 计算 `up = m_hat / (sqrt(v_hat) + eps) + wd * t`。

- LAMB 模式计算信任比率 `r`，Adam 模式设为 1。

- 输出 `t - lr * r * up`。

  

## 工厂函数与关系

  

### SGD

  

- 通过 `LARS(..., tcoef=0.0)` 实现。

- `classic` 决定动量更新规则。

  

### Muon

  

- 基于 `LARS`，启用 Newton-Schulz 变换。

- 不允许 fused（`assert not fused`）。

  

### AdamW / Adam

  

- 通过 `LAMB(adam=True)` 实现。

- `AdamW` 带权重衰减，`Adam` 不带。

  

## 关键行为与注意事项

  

- `Tensor.training` 必须为 True，否则 `schedule_step()` 会报错。

- fused 模式会将所有参数与梯度拼成一维张量再更新，最后再切分赋值。

- `buffers` 不更新但会被 realize，以保证执行依赖正确。

- 状态张量 dtype 受 `OPTIM_DTYPE` 控制，避免与参数 dtype 强绑定。