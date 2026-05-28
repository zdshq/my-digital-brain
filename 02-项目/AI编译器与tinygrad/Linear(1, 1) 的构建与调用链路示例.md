# Linear(1, 1) 的构建与调用链路（以 tinygrad 为例）

  

本文专门解释 `examples/linear_fit_simple.py` 中 `Linear(1, 1)` 是如何构建的，并进一步展开它在前向与训练过程中的

调用路径，重点覆盖参数创建、UOp 生成与优化器接入。

  

## 顶层结论（30 秒版）

  

- `Linear` 是一个很薄的 Python 类，构造时创建 `weight` 与 `bias` 两个 `Tensor` 参数。

- 参数初始化使用 `Tensor.uniform`，底层依赖 `Tensor.rand` 生成随机比特并转换为浮点。

- 前向计算是 `x.linear(weight.T, bias)`，核心落在 `Tensor.dot` 和 `Tensor.add`，这一步会生成对应的 UOp。

- `get_parameters(model)` 会遍历 `model.__dict__` 收集所有 `Tensor`，优化器初始化时会把 `requires_grad=None` 的参数置为 `True`。

  

## 1. Linear 的构建（参数创建）

  

代码入口：`tinygrad/nn/__init__.py:156`

  

```python

class Linear:

def __init__(self, in_features:int, out_features:int, bias=True):

bound = 1 / math.sqrt(in_features)

self.weight = Tensor.uniform(out_features, in_features, low=-bound, high=bound)

self.bias = Tensor.uniform(out_features, low=-bound, high=bound) if bias else None

```

  

以 `Linear(1, 1)` 为例：

  

- `bound = 1 / sqrt(1) = 1`

- `weight` 形状为 `(out_features, in_features) = (1, 1)`

- `bias` 形状为 `(out_features,) = (1,)`

  

### 1.1 Tensor.uniform 的构建链路

  

`Tensor.uniform` 位于 `tinygrad/tensor.py:875`。

  

```python

return (((high-low) * Tensor.rand(*shape, **kwargs)).cast(dtype or dtypes.default_float) + low).requires_grad_(requires_grad)

```

  

可以看到它做了三步：

  

1. `Tensor.rand` 生成 `[0, 1)` 的随机浮点 Tensor。

2. 线性变换到 `[low, high)`。

3. 按需设置 `requires_grad`。

  

### 1.2 Tensor.rand 的底层生成逻辑

  

`Tensor.rand` 位于 `tinygrad/tensor.py:566`。核心流程：

  

- 按设备维护 `_device_seeds` 与 `_device_rng_counters`。

- 使用 `UOp.threefry` 生成随机比特。

- 通过 bitcast 和 mantissa 填充构造符合 dtype 的浮点数。

  

这一步是 `Linear` 参数从“Python 调用”走到“UOp 图”的第一条路径。

  

## 2. 前向调用路径（从 model(x) 到 UOp）

  

### 2.1 Linear.__call__

  

`tinygrad/nn/__init__.py:165`

  

```python

def __call__(self, x:Tensor) -> Tensor:

return x.linear(self.weight.transpose(), self.bias)

```

  

### 2.2 Tensor.linear

  

`tinygrad/tensor.py:3433`

  

```python

def linear(self, weight:Tensor, bias:Tensor|None=None, dtype:DTypeLike|None=None) -> Tensor:

if dtype is not None: return self.cast(dtype).linear(weight.cast(dtype), bias.cast(dtype) if bias is not None else bias)

x = self.mul(weight) if len(weight.shape) == 1 else self.dot(weight)

return x.add(bias) if bias is not None else x

```

  

- 对二维权重使用 `dot`。

- 偏置通过 `add` 叠加。

  

### 2.3 Tensor.dot

  

`tinygrad/tensor.py:2399` 负责形状对齐、转置与归约：

  

- reshape + transpose 对齐维度

- `(x * w).sum(-1)` 触发乘法与求和的 UOp 生成

  

这就是 `Linear` 前向时的实际 UOp 图生成入口。

  

## 3. 参数如何被优化器“看到”

  

`examples/linear_fit_simple.py` 中使用：

  

```python

opt = SGD(get_parameters(model), lr=1e-1)

```

  

### 3.1 get_parameters

  

`tinygrad/nn/state.py:70`

  

- `get_state_dict` 会递归遍历对象的 `__dict__`，提取所有 `Tensor`。

- `Linear` 的 `weight` 与 `bias` 都会被收集到参数列表。

  

### 3.2 Optimizer 初始化时的 requires_grad 处理

  

`tinygrad/nn/optim.py:8`

  

- 如果参数 `requires_grad is None`，会被自动设置为 `True`。

- 这样 `loss.backward()` 才会为它们生成 `grad`。

  

## 4. 一条完整的路径（从构造到一次前向）

  

```text

Linear(1,1)

-> Tensor.uniform (weight, bias)

-> Tensor.rand

-> UOp.threefry (随机比特)

-> bitcast + reshape

  

model(x)

-> Linear.__call__

-> Tensor.linear

-> Tensor.dot

-> mul + sum UOps

-> add (bias)

```

  

## 5. 你可以进一步追的点

  

- `Tensor.dot` 之后进入 `schedule_with_vars`，最终由 `run_schedule` 编译并执行。

- `Tensor.rand` 使用 threefry 的细节在 `UOp.threefry` 的 lower 中可继续追踪。

- `Optimizer.step` 会把 `grad` 应用到 `weight`/`bias` 上，并生成新的 UOp。

  

如果你希望我继续把某一段“UOp -> schedule -> codegen -> runtime”的链路再拆一层，我可以再写一份更深的文档。