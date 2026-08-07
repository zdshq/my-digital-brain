# MiniGrad CUDA（compiler_nv）项目阅读文档

## 1. 项目定位

这个项目是一个“小而完整”的静态图深度学习框架原型：

1. Python 前端负责构图。
2. 图 IR 用 SSA 风格的 `value id` 表达数据流。
3. 编译器对图做 pass、lower、调度元数据补充和 codegen。
4. 运行时把 codegen 产出的 `KernelCall` 顺序下发给 CUDA 原语。
5. 自动求导不是 tape 解释执行，而是“先生成一张反向图，再像前向图一样编译执行”。

它的目标不是做一个高性能工业框架，而是把“传统编译器流水线如何落到一个最小深度学习系统里”这件事讲清楚。

## 2. 先看结论

如果只想先抓住主线，可以把整个项目理解成下面这句话：

> 用户在 Python 里写 `Tensor` 运算，前端把它们拼成一张静态图；编译器先优化前向图，再从前向图生成反向图；前反向图都各自 lower 成低层算子并 codegen 成 `KernelCall` 列表；运行时按列表执行 CUDA kernel，最后优化器直接更新 runtime 里绑定的参数张量。

## 3. 仓库结构

| 路径 | 作用 |
| --- | --- |
| `minigrad/ir.py` | 图 IR 核心数据结构：`Value`、`Node`、`Graph` |
| `minigrad/tensor.py` | 用户侧 API：`GraphSession`、`Tensor` |
| `minigrad/nn.py` | 高层网络模块：`Linear`、`ReLU`、`Sequential`、`MSELoss` |
| `minigrad/analysis.py` | use-def、图统计、SSA 校验 |
| `minigrad/passes.py` | pass pipeline：DCE、CSE、simplify、lower、schedule |
| `minigrad/autodiff.py` | 从前向图生成反向图 |
| `minigrad/codegen.py` | 图到 `KernelCall` 的执行计划生成 |
| `minigrad/program.py` | `KernelCall` 数据结构 |
| `minigrad/runtime.py` | 运行时、临时 buffer 池、执行器 |
| `minigrad/compiler.py` | 总编译入口，串起前向/反向编译 |
| `minigrad/debug_dump.py` | 把编译中间产物落盘成可读文本 |
| `minigrad/ops.py` | Python 到 CUDA 扩展的轻封装 |
| `csrc/bindings.cpp` | pybind11 绑定层 |
| `csrc/cuda_ops.cu` | CUDA kernel 与 C 接口 |
| `examples/train_mlp.py` | 最小两层 MLP 训练示例 |
| `tests/` | 对 pass、codegen、debug dump 的回归测试 |

## 4. 端到端工作流

### 4.1 总览图

```mermaid
flowchart TD
    A[用户写 Tensor/Layer 代码] --> B[GraphSession 构建高层 Graph]
    B --> C[compile_graph]
    C --> D[前向 pass pipeline]
    D --> E[优化后的前向图]
    E --> F[build_backward 生成反向图]
    F --> G[反向 pass pipeline]
    E --> H[前向 codegen]
    G --> I[反向 codegen]
    H --> J[前向执行计划]
    I --> K[反向执行计划]
    J --> L[Runtime 执行前向 CUDA 调用]
    K --> M[Runtime 执行反向 CUDA 调用]
    M --> N[把梯度绑定回参数对象]
    N --> O[SGD 更新参数]
```

### 4.2 一次训练迭代到底发生了什么

以 `examples/train_mlp.py` 为例，真正的时序是：

1. 先创建 `GraphSession`。
2. 再把输入、标签、参数都注册进同一个 `Graph`。
3. 调用 `Linear`、`ReLU`、`MSELoss` 时，并没有立刻算数值，而是在图里追加节点。
4. `session.compile(loss.vid)` 会把当前图的输出固定为 loss，然后触发整条编译链。
5. 训练循环里每一轮的 `loss.backward()` 会先跑前向执行计划，再跑反向执行计划。
6. 反向执行结束后，`Tensor.backward()` 会把反向图输出的梯度 value 包成前端 `Tensor`，挂到原始参数对象的 `.grad` 上。
7. `SGD.step()` 不是就地改 Python 变量，而是调用 CUDA 原语算出新参数，并把新的 `DeviceTensor` 重新绑定到参数 `vid` 上。

### 4.3 `loss.backward()` 的顺序图

```mermaid
sequenceDiagram
    participant U as User
    participant T as Tensor.backward
    participant C as CompiledGraph
    participant R as Runtime
    participant E1 as fwd_exec
    participant E2 as bwd_exec
    participant O as SGD

    U->>T: loss.backward()
    T->>C: run_forward(runtime)
    C->>E1: execute forward KernelCall list
    E1->>R: bind/alloc/release tensors
    T->>C: run_backward(runtime)
    C->>R: 绑定反向 external_map 到前向值
    C->>R: 为 loss seed 填 1.0
    C->>E2: execute backward KernelCall list
    E2->>R: 生成参数梯度张量
    T->>T: 把梯度 value 映射回 param Tensor.grad
    U->>O: optim.step()
    O->>R: 重新绑定更新后的参数 DeviceTensor
```

### 4.4 `compile_graph` 内部的真实细流程

上面的总览图还不够细，如果要真正看懂这个项目，应该把 `compile_graph` 内部的“前向优化 -> 自动微分 -> 反向优化 -> codegen”拆开。

```mermaid
flowchart TD
    A[高层前向图<br/>linear -> relu -> linear -> sub -> mul -> mean] --> B1[前向 pass 1<br/>ensure-ssa]
    B1 --> B2[前向 pass 2<br/>dce]
    B2 --> B3[前向 pass 3<br/>simplify]
    B3 --> B4[前向 pass 4<br/>cse]
    B4 --> B5[前向 pass 5<br/>dce]
    B5 --> B6[前向 pass 6<br/>lower-linear]
    B6 --> B7[前向 pass 7<br/>lower-mean]
    B7 --> B8[前向 pass 8<br/>simplify]
    B8 --> B9[前向 pass 9<br/>cse]
    B9 --> B10[前向 pass 10<br/>dce]
    B10 --> B11[前向 pass 11<br/>schedule]
    B11 --> C[优化后的前向图 fwd]

    C --> D[build_backward]
    D --> E[原始反向图 raw_bwd]

    E --> F1[反向 pass 1<br/>ensure-ssa]
    F1 --> F2[反向 pass 2<br/>dce]
    F2 --> F3[反向 pass 3<br/>simplify]
    F3 --> F4[反向 pass 4<br/>cse]
    F4 --> F5[反向 pass 5<br/>dce]
    F5 --> F6[反向 pass 6<br/>lower-linear]
    F6 --> F7[反向 pass 7<br/>lower-mean]
    F7 --> F8[反向 pass 8<br/>simplify]
    F8 --> F9[反向 pass 9<br/>cse]
    F9 --> F10[反向 pass 10<br/>dce]
    F10 --> F11[反向 pass 11<br/>schedule]
    F11 --> G[优化后的反向图 bwd]

    G --> H[收集 preserved_forward_values]
    C --> I[前向 build_execution_plan]
    H --> I
    G --> J[offset_graph<br/>整体平移 bwd vid]
    J --> K[反向 build_execution_plan]
    I --> L[前向 Executable]
    K --> M[反向 Executable]
```

这张图里有三个文档最容易写得不准确的点：

1. 反向图不是从原始高层前向图生成的，而是从“已经过前向 pass pipeline 的图”生成的。
2. `lower-linear` 和 `lower-mean` 是 pass；`matmul + add_bias` 融合不是 pass，而是 codegen 做的。
3. `offset_graph` 发生在反向 pass pipeline 之后、反向 codegen 之前。

### 4.5 以 `train_mlp.py` 为例，前后向图长什么样

对当前的 `examples/train_mlp.py` 来说，前向高层图大体是：

1. `linear(x, linear0_W, linear0_b)`
2. `relu(...)`
3. `linear(..., linear1_W, linear1_b)`
4. `sub(pred, y)`
5. `mul(diff, diff)`
6. `mean(square_diff)`

前向 pass 之后，图会更接近：

1. `matmul(x, linear0_W)`
2. `add_bias(mm0, linear0_b)`
3. `relu(...)`
4. `matmul(relu_out, linear1_W)`
5. `add_bias(mm1, linear1_b)`
6. `sub(pred, y)`
7. `mul(diff, diff)`
8. `sum(square_diff)`
9. `mul_scalar(sum_out, 1/size)`

然后 `build_backward()` 会基于这张“已经 lower 完的前向图”倒序生成原始反向图，所以反向原始图里常见的算子是：

1. `mul_scalar`
2. `fill_like`
3. `mul`
4. `add`
5. `relu_backward`
6. `matmul`
7. `sum_rows`
8. `mul_scalar` / `div_scalar`

这也是为什么文档里如果只写“forward passes / backward passes”，但不说明 backward 的输入其实已经是低层图，读者会很容易混淆：

1. 会误以为 backward 也在真正 lower `linear` 和 `mean`
2. 会误以为 `matmul_bias` 是 pass 产物，而不是 codegen 融合产物
3. 会看不懂为什么 backward pipeline 里还会保留 `lower-linear` / `lower-mean`

## 5. 核心数据结构

### 5.1 `Value`

`minigrad/ir.py` 里的 `Value` 表示“图里的一条 SSA 值”。

关键字段：

| 字段 | 含义 |
| --- | --- |
| `vid` | 全图唯一的 value id |
| `shape` | 静态形状 |
| `name` | 调试名字 |
| `is_const` | 是否为常量值 |
| `requires_grad` | 是否需要梯度 |

这里的重点不是张量对象本身，而是“数据流中的一个名字”。真正的设备数据不在 `Value` 里，而在 runtime 里。

### 5.2 `Node`

`Node` 表示一个算子实例，包含：

| 字段 | 含义 |
| --- | --- |
| `op` | 算子名，例如 `add`、`matmul`、`relu` |
| `inputs` | 输入 value id 列表 |
| `outputs` | 输出 value id 列表 |
| `attrs` | 额外属性，例如 shape 参数、标量常数、schedule 元信息 |

### 5.3 `Graph`

`Graph` 是整张静态图，里面最重要的几类状态是：

| 字段 | 含义 |
| --- | --- |
| `values` | `vid -> Value` 元数据表 |
| `nodes` | 按拓扑顺序保存的节点列表 |
| `inputs` | 图输入 value 集合 |
| `outputs` | 图输出 value 集合 |
| `params` | 参数 value 集合 |
| `initial_tensors` | 初始绑定，既可能是常量，也可能是输入/参数的设备张量 |
| `external_map` | 反向图里“外部输入 value -> 前向 value”的映射 |
| `metadata` | pass、offset 等附加信息 |

这个设计里有一个很关键的分层：

1. `Graph` 只关心结构和元数据。
2. `Runtime` 才关心某个 `vid` 当前绑定到哪块设备内存。

这就是为什么参数更新只需要改 runtime 绑定，不需要重写整张图。

### 5.4 `Tensor` 与 `GraphSession`

用户直接操作的是 `Tensor`，但 `Tensor` 很轻：

| 对象 | 本质 |
| --- | --- |
| `Tensor` | `session + vid` 的前端句柄 |
| `GraphSession` | 构图上下文 + runtime + 最近一次编译结果 |

`Tensor` 上的大部分算子都只是调用 `graph.add_node(...)` 追加 IR 节点，并返回一个新的前端 `Tensor` 包装新输出的 `vid`。

### 5.5 `KernelCall`

`KernelCall` 是 codegen 生成的“运行时执行指令”。

它把图节点进一步整理成：

| 字段 | 作用 |
| --- | --- |
| `op` | 运行时要执行的低层算子 |
| `inputs` / `outputs` | 输入输出 `vid` |
| `attrs` | 传给 runtime 的属性 |
| `output_shapes` | 输出 shape |
| `temp_output` | 输出是否视为临时值 |
| `release_inputs` | 本次调用后可回收的输入 |
| `fused_from` | 这个调用来自哪些图节点 |

可以把它理解为“图节点”和“真实 CUDA 调用”之间的过渡层。

### 5.6 `DeviceTensor`

`DeviceTensor` 是运行时真正拿来执行的设备张量句柄：

| 字段 | 含义 |
| --- | --- |
| `ptr` | Python capsule，内部包着 CUDA 指针 |
| `shape` | 张量形状 |
| `size` | 元素总数 |

## 6. 前端如何构图

### 6.1 输入、参数和常量的进入方式

`GraphSession` 提供两种最常用入口：

1. `tensor_from_numpy(arr, requires_grad, name, is_param)`
2. `zeros(shape, requires_grad, name, is_param)`

这两个函数都会做三件事：

1. 在图里创建一个新的 `Value`。
2. 根据 `is_param` 决定把它放进 `graph.params` 还是 `graph.inputs`。
3. 立刻把对应的 `DeviceTensor` 绑定到 runtime。

也就是说，输入和参数在“图结构层”都只是 value，但在“语义层”会被分组，这个分组会直接影响编译和反向传播。

### 6.2 运算是怎样映射到 IR 的

`Tensor` 的几个核心运算映射关系如下：

| 前端调用 | 图节点 |
| --- | --- |
| `a + b` | `add` |
| `a - b` | `sub` |
| `a * b` | `mul` |
| `a * 3.0` | `mul_scalar` |
| `a / 3.0` | `div_scalar` |
| `a @ b` | `matmul` |
| `a.relu()` | `relu` |
| `a.mean()` | `mean` |
| `x.linear(W, b)` | `linear` |

这里有两个设计点值得注意：

1. 前端保留了较高层的 `linear` 和 `mean`，并不在构图阶段立刻拆成低层算子。
2. 真正的 lower 放在 pass pipeline 里做，这样编译器就能在 high-level IR 上先做优化。

### 6.3 高层网络模块只是语法糖

`Linear`、`ReLU`、`Sequential`、`MSELoss` 都很薄：

1. `Linear` 在初始化时创建权重 `W` 和偏置 `b`。
2. `Linear.__call__` 只是执行 `x.linear(W, b)`。
3. `MSELoss` 只是 `(pred - target) * (pred - target)` 再做 `mean()`。

所以这个项目真正重要的不是 `nn.py`，而是这些高层模块最后落成的 IR 图长什么样。

## 7. 编译器总入口：`compile_graph`

### 7.1 编译步骤

`minigrad/compiler.py` 里的 `compile_graph` 是整个系统的中心调度器，执行流程如下：

```mermaid
flowchart TD
    A[输入高层 Graph] --> B[run_pass_pipeline 前向]
    B --> C[优化后的前向图 fwd]
    C --> D[build_backward]
    D --> E[原始反向图 raw_bwd]
    E --> F[run_pass_pipeline 反向]
    F --> G[优化后的反向图 bwd]
    G --> H[收集 preserved_forward_values]
    C --> I[前向 build_execution_plan]
    H --> I
    G --> J[对反向图做 value id 偏移]
    J --> K[反向 build_execution_plan]
    I --> L[生成前向 Executable]
    K --> M[生成反向 Executable]
    L --> N[CompiledGraph]
    M --> N
```

### 7.2 为什么先优化前向，再生成反向

这里不是从“原始前向图”生成反向，而是从“前向 pass 之后的图”生成反向图。好处是：

1. 反向图只需要对真正保留下来的前向算子求导。
2. `linear`、`mean` 这种高层算子在反向生成前已经被 lower 成更容易写梯度规则的低层算子。
3. 前向图的公共子表达式消除、死代码删除等优化会自然影响反向图规模。

### 7.3 为什么反向图还要 offset value id

前向图和反向图原本各自从 `0` 开始编号，如果直接放到同一个 runtime 里执行，value id 会撞车。

所以 `compile_graph` 会在前向 codegen 之后，对整张反向图做一次 `_offset_graph(max_fwd_vid + 1)`，把反向图全部 `vid` 平移到前向图编号空间之后。

注意：

1. `external_map` 的 value 不会 offset，因为它们指向的是前向图里的真实 `vid`。
2. 这样 runtime 就能同时持有“前向中间值”和“反向图自己的值”。

## 8. Pass Pipeline 详解

默认 pass 顺序是：

1. `ensure-ssa`
2. `dce`
3. `simplify`
4. `cse`
5. `dce`
6. `lower-linear`
7. `lower-mean`
8. `simplify`
9. `cse`
10. `dce`
11. `schedule`（可选）

### 8.1 为什么这条 pipeline 要跑两轮 `simplify/cse/dce`

如果只看名字，这条 pipeline 容易让人觉得“重复 pass 太多”。但这里的重复是有目的的：

1. 第一轮 `dce + simplify + cse` 先在高层图上清垃圾，避免 lower 放大无用计算。
2. `lower-linear` 和 `lower-mean` 会引入新的低层 node 和新的中间 value，所以 lower 之后必须再来一轮 `simplify + cse + dce`。
3. `schedule` 一定要放在最后，因为它只是给稳定下来的图挂 metadata，不应该反过来影响前面的表达式合并。

### 8.2 前向 pipeline 细化图

前向 pipeline 的输入是高层图，里面可能还含有 `linear` 和 `mean` 这种高层 op。

```mermaid
flowchart TD
    A[高层前向图] --> B1[ensure-ssa]
    B1 --> B2[dce]
    B2 --> B3[simplify]
    B3 --> B4[cse]
    B4 --> B5[dce]
    B5 --> B6[lower-linear<br/>linear -> matmul + add_bias]
    B6 --> B7[lower-mean<br/>mean -> sum + mul_scalar]
    B7 --> B8[simplify]
    B8 --> B9[cse]
    B9 --> B10[dce]
    B10 --> B11[schedule]
    B11 --> C[优化后的前向低层图]
```

对于 `train_mlp.py` 来说，前向各阶段最值得盯住的变化是：

1. 两个 `linear` 会在 `lower-linear` 之后各自拆成 `matmul + add_bias`
2. 最后的 `mean` 会在 `lower-mean` 之后变成 `sum + mul_scalar`
3. `schedule` 最终只是在这些低层 node 的 `attrs` 里补充调度提示

### 8.3 反向 pipeline 细化图

反向 pipeline 的输入不是高层图，而是 `build_backward()` 基于“前向优化后图”生成的 `raw_bwd`。

```mermaid
flowchart TD
    A[优化后的前向图 fwd] --> B[build_backward]
    B --> C[原始反向图 raw_bwd]
    C --> D1[ensure-ssa]
    D1 --> D2[dce]
    D2 --> D3[simplify]
    D3 --> D4[cse]
    D4 --> D5[dce]
    D5 --> D6[lower-linear]
    D6 --> D7[lower-mean]
    D7 --> D8[simplify]
    D8 --> D9[cse]
    D9 --> D10[dce]
    D10 --> D11[schedule]
    D11 --> E[优化后的反向图 bwd]
```

这里最关键的阅读点是：

1. backward 里的 `lower-linear` / `lower-mean` 往往什么都不做，因为 autodiff 已经直接生成低层 op 了
2. backward 中真正有价值的 usually 是 `dce`、`simplify`、`cse`
3. backward 结束后还会有一次 `offset_graph`，但那不是 pass，而是 runtime 编号空间整理

### 8.4 `EnsureSSAPass`

它的职责不是优化，而是“先把图约束住”：

1. 调用 `validate_ssa(graph)` 检查 value 是否只定义一次
2. 检查每个输入 value 是否在使用前已经定义
3. 检查 `inputs`、`outputs`、`params`、`external_map` 是否引用合法 value
4. 把 `use-def` 摘要写进 `graph.metadata["ssa"]`

在前向里，它的主要价值是尽早发现构图错误。  
在反向里，它能很快发现 autodiff 生成图是不是把某个 value 重定义了，或者 `external_map` 是否引用错误。

### 8.5 `DeadCodeEliminationPass`

这个 pass 从“真正要保留什么”反推“哪些 node/value 是活的”。

具体做法：

1. 把 `graph.outputs` 放进 `live`
2. 把 `graph.external_map.keys()` 也放进 `live`
3. 反向扫描节点
4. 如果一个 node 的任何输出在 `live` 里，就把它的输入也标活
5. 最后只重建活跃部分

为什么反向图里要把 `external_map.keys()` 当活跃值？

因为它们虽然不是反向图最终输出，但它们是“从前向图借值”的入口。如果把它们删了，`relu_backward`、`matmul` 梯度之类就没法读到前向中间结果。

在前向中，`dce` 常见地会删掉：

1. 最终 loss 不依赖的支路
2. 已经无用的中间 node
3. 某些由于构图失误多注册进去但不参与输出的 input value

在反向中，`dce` 的威力通常更大，因为最终只保留“参数梯度”。  
例如输入 `x` 和标签 `y` 的梯度链即使被算出来，只要不在 `bwd.outputs` 里，后面也会被剪掉。

### 8.6 `AlgebraicSimplificationPass`

这个 pass 做的是局部代数规则替换，不靠全局搜索。

目前规则主要有：

1. `mul_scalar(x, 1)` 变成 `x`
2. `div_scalar(x, 1)` 变成 `x`
3. `add(x, x)` 变成 `mul_scalar(x, 2)`
4. `relu(relu(x))` 消掉外层 ReLU
5. 连续的 `mul_scalar` / `div_scalar` 合并成一次缩放

它在前向里的作用主要是：

1. 清掉无意义缩放
2. 把简单重复模式变得更规整，方便后面的 `cse`

它在反向里的作用更容易看出收益。  
例如 `mul(diff, diff)` 的梯度理论上会生成两份完全一样的贡献，经过 `cse` 合并后，再遇到 `add(g, g)`，第二轮 `simplify` 就可以把它改写成一次 `mul_scalar(g, 2)`。

### 8.7 `CommonSubexpressionEliminationPass`

这是 node 级别的公共子表达式消除。

具体做法：

1. 先把输入沿 alias 链解析到最终代表 value
2. 用 `(op, resolved_inputs, frozen_attrs)` 构造表达式 key
3. 如果单输出 node 的 key 已经见过，就把当前输出 alias 到旧输出
4. 如果没见过，才把 node 真正写进新图

有两个实现细节很重要：

1. 当前只处理 `len(node.outputs) == 1` 的 node
2. `schedule` 会从哈希 key 里剔除，避免因为调度说明不同而错过结构上相同的表达式

它在前向里常见地会合并重复逐元素表达式。  
它在反向里尤其有用，因为 autodiff 常常会生成两份完全一样的梯度贡献。

最典型的例子就是：

1. 前向有 `square_diff = diff * diff`
2. 反向会先生成两份相同的 `mul(gout, diff)`
3. `cse` 先把这两份乘法并成一份
4. 后面的 `simplify` 再把 `add(g, g)` 规整成 `mul_scalar(g, 2)`

### 8.8 `LowerLinearPass`

这个 pass 把高层的：

```text
linear(x, w, b)
```

改成：

```text
mm_out = matmul(x, w)
out    = add_bias(mm_out, b)
```

它做的事情不只是“拆 node”，还会：

1. 检查 `x.shape` 和 `w.shape` 是否匹配
2. 为新建的 `mm_out` 分配新的 SSA value
3. 给 `matmul` 填上后端需要的 shape 属性

这个 pass 在前向里是实打实会改图的。  
在反向里通常是空操作，因为 `build_backward()` 已经直接生成 `matmul` 和 `add_bias` 的梯度图了。

这里还要特别区分两个概念：

1. `lower-linear` 只是把 `linear` 拆成低层 node
2. `matmul + add_bias` 融合成 `matmul_bias` 不是 pass，而是 codegen 时的融合规则

### 8.9 `LowerMeanPass`

这个 pass 把：

```text
mean(x)
```

改成：

```text
sum_out = sum(x)
out     = mul_scalar(sum_out, 1 / size)
```

它的意义是把高层规约统一成更小的一组原语：

1. `sum`
2. `mul_scalar`

这样自动求导和 runtime 都只需要理解更低层的算子集合。  
和 `lower-linear` 一样，它在 forward 中有真实作用，在 backward 中往往不会改动任何 node。

### 8.10 `SchedulePass`

这个 pass 不改数学含义，只是在 `node.attrs["schedule"]` 里写调度提示。

当前启发式大致是：

1. `matmul` / `matmul_bias`：按矩阵规模写二维 block 和 `tile_k`
2. `add_bias` / `sum_rows`：写二维 block
3. 其他逐元素或规约类：按输出元素总数写一维 block

这一步的阅读重点不是“它调得多聪明”，而是“分层已经对了”。  
当前实现里 runtime 和 CUDA backend 还没有真正按这个 `schedule` 去决定 launch 参数，所以它更像一个：

1. 编译器附加的调度说明
2. 未来后端继续演进时的接口预留

### 8.11 同一套 pass 为什么前向和反向效果不同

表面看，forward 和 backward 跑的是同一套 pass；实际上它们的输入图完全不同。

前向输入图：

1. 还有 `linear`
2. 还有 `mean`
3. 更接近用户写的高层模型结构

反向输入图：

1. 来自 `build_backward(fwd, loss_vid)`
2. 已经直接是 `fill_like`、`mul`、`add`、`relu_backward`、`matmul`、`sum_rows` 这些低层 op
3. 更接近“梯度计算程序”

所以：

1. forward 里真正起大作用的是 `lower-linear` 和 `lower-mean`
2. backward 里真正起大作用的通常是 `dce`、`simplify`、`cse`
3. backward 的 `lower-linear` / `lower-mean` 大多数时候只是为了保持 pipeline 统一

### 8.12 看 pass 最好的方式不是猜，而是直接看生成的 txt

现在这个项目已经支持把每个 pass 的结果都导出成单独 `.txt` 文件。  
直接跑 `examples/train_mlp.py` 后，会在：

1. `debug/pass_txt/forward/`
2. `debug/pass_txt/backward/`

生成：

1. `00_input_graph.txt`
2. `01_ensure_ssa.txt`
3. `02_dce.txt`
4. ...
5. `99_final_graph.txt`

这些文件里已经包含：

1. `vid`
2. `name`
3. `shape`
4. `producer`
5. `uses`
6. `last_use`
7. `nodes`
8. `inputs/outputs`
9. `attrs`

阅读这套文本，再回头看 pass 代码，会比只看文档抽象描述清楚得多。

## 9. 自动求导：反向图是怎么生成的

### 9.1 反向图的基本思路

`build_backward(fwd, loss_vid)` 的策略是：

1. 从前向 loss 创建一个种子梯度 `one`。
2. 倒序遍历前向节点。
3. 对每个节点，根据算子类型生成它对输入的梯度贡献。
4. 如果同一个前向 value 收到多路梯度贡献，就在反向图里插入 `add` 节点把它们累加。

所以它不是“边执行边回传”，而是“先造出一张完整的梯度计算图”。

### 9.2 `external_map` 的作用

有些梯度公式需要读前向值，例如：

1. `mul` 的梯度要读另一个前向输入。
2. `relu_backward` 要读前向输入值判断掩码。
3. `matmul` 的梯度要读前向输入矩阵。

这时 `ensure_external(fwd_vid)` 会在反向图里新建一个 value，并记录：

```text
bwd.external_map[bwd_vid] = fwd_vid
```

运行时执行反向图之前，会把这些 `bwd_vid` 直接绑定到前向图里对应的 `fwd_vid` 张量上，因此反向图就能“借用前向中间结果”。

### 9.3 loss 的梯度种子

反向图一开始会创建一个常量 value `one`，并且写成：

```python
bwd.initial_tensors[one] = None
```

这里的 `None` 不是没有值，而是表示“这个常量会在 runtime 里被延迟填成 `[1.0]`”。  
`CompiledGraph.run_backward()` 执行前会专门检查这类常量，并绑定一个设备端标量 `1.0`。

### 9.4 已实现的梯度规则

| 前向算子 | 反向规则 |
| --- | --- |
| `add(a, b)` | `ga += gout`, `gb += gout` |
| `sub(a, b)` | `ga += gout`, `gb += -gout` |
| `mul(a, b)` | `ga += gout * b`, `gb += gout * a` |
| `mul_scalar(a, s)` | `ga += gout * s` |
| `div_scalar(a, s)` | `ga += gout / s` |
| `relu(x)` | `gx += relu_backward(gout, x)` |
| `matmul(a, b)` | `ga += gout @ b^T`, `gb += a^T @ gout` |
| `add_bias(a, b)` | `ga += gout`, `gb += sum_rows(gout)` |
| `sum(a)` | `ga += fill_like(gout)` |

### 9.5 `fill_like` 为什么要存在

`sum(x)` 的输出是标量，反向时需要把这个标量梯度广播回 `x` 的形状。

当前实现没有通用 broadcast IR，所以用了一个专门的低层算子：

```text
fill_like(scalar_grad) -> tensor_of_same_shape
```

runtime 执行 `fill_like` 时会先把标量读回主机，再用 `ops.fill` 把整块输出 buffer 填满这个值。

这条路径是正确的，但性能上不是最优；它更像是一个便于讲解的最小实现。

### 9.6 反向图输出为什么只保留参数梯度

`build_backward` 最后会做：

1. `bwd.outputs = [grad_of[p] for p in fwd.params if p in grad_of]`
2. `bwd.inputs = list(bwd.external_map.keys())`
3. `bwd.params = []`

这表示反向图的“最终产物”只关心前向参数的梯度，不把普通中间值梯度暴露出去。

## 10. Codegen：从图节点到执行计划

### 10.1 codegen 做的不是生成 CUDA 代码

这里的 `build_execution_plan` 并不输出 PTX/CUDA 源码，而是把图线性化成一串 `KernelCall`。  
它更接近“解释器执行计划生成”而不是“文本代码生成”。

### 10.2 线性融合规则

当前唯一的显式融合模式是：

```text
matmul -> add_bias
```

当且仅当满足下面条件时会融合成一个 `matmul_bias` 调用：

1. 两个节点紧邻。
2. `matmul` 只有一个输出。
3. `add_bias` 的第一个输入就是这个 `matmul` 输出。
4. `matmul` 输出只被使用一次。
5. 这个中间值不是整张图的最终输出。

融合之后：

1. 调用数变少。
2. 中间 `mm_out` 不再需要真实落地成一个持久值。
3. `fused_from` 会记录它来自哪两个原始节点。

### 10.3 什么值会被视为“持久值”

codegen 会把下面这些 value 视为不可回收：

1. 图输入 `inputs`
2. 图参数 `params`
3. 图输出 `outputs`
4. `external_map.keys()`
5. `preserved_values`

其中 `preserved_values` 对前向图尤其重要，因为反向图可能还要读前向中间值。

### 10.4 为什么前向 codegen 需要 `preserved_forward_values`

反向图通过 `external_map` 声明自己依赖了哪些前向 value。  
`compile_graph` 会把这些前向 value 的真实 id 提前收集成：

```python
preserved_forward_values = tuple(sorted(set(bwd.external_map.values())))
```

然后传给前向 codegen。这样前向执行时，即使这些值不是前向输出，也不会被误判成可回收临时值。

### 10.5 临时 buffer 生命周期

`release_inputs` 的计算逻辑是：

1. 先做 use-def 分析，拿到每个 value 的 `last_use`。
2. 对一次调用的所有输入，检查它是不是持久值。
3. 如果不是持久值，且它的 `last_use <= 当前节点编号`，就把它放进 `release_inputs`。

执行器在每个 `KernelCall` 结束后会调用 `runtime.release(vid)`，把这些临时值放回池里。

### 10.6 temp pool 的一个实现细节

runtime 的临时池是按“元素个数”而不是按“完整 shape”分桶的。  
也就是说，只要元素总数相同，不同形状的张量也可能复用同一块设备内存。

这在当前实现里是成立的，因为真正决定 kernel 解释方式的是本次调用传入的 shape/attrs，而不是 buffer 自带的布局描述。

## 11. Runtime：执行计划如何落到设备

### 11.1 Runtime 自己维护一个 value 到设备张量的映射表

`Runtime.tensors` 就是当前执行现场的“真相表”：

```text
vid -> DeviceTensor(ptr, shape, size)
```

这张表会同时保存：

1. 输入和参数的当前值
2. 前向中间值
3. 反向 external value
4. 参数梯度
5. 临时张量

### 11.2 `Executable.run()` 的基本节奏

执行顺序是：

1. 先把图里的常量绑定到 runtime。
2. 顺序执行每个 `KernelCall`。
3. 每个调用执行后，回收 `release_inputs` 对应的临时值。

### 11.3 输出张量如何分配

`Executable._prepare_output()` 的逻辑分三种：

1. 如果 `temp_output=True`，就从 temp pool 里拿一块 buffer。
2. 如果是持久输出，并且 runtime 里已经有同 shape 的旧张量，就直接复用那个输出张量。
3. 否则新分配一个 `DeviceTensor.empty(shape)`。

这意味着参数梯度、loss 等持久输出在多轮训练中通常会复用已有输出 buffer。

### 11.4 反向执行前 runtime 会做什么额外准备

`CompiledGraph.run_backward()` 在真正执行反向 `Executable` 之前会做两件事：

1. 把 `initial_tensors[vid] is None` 的常量替换成设备端标量 `1.0`。
2. 按 `external_map` 把反向图外部输入绑定到前向图对应 value 的当前设备张量。

这就是前向图和反向图能在同一个 runtime 里衔接起来的关键。

### 11.5 `Tensor.backward()` 如何把梯度回写给参数对象

运行完反向图后，`Tensor.backward()` 会：

1. 取前向参数列表 `self.session.graph.params`
2. 取反向图输出列表 `self.session.compiled.bwd_graph.outputs`
3. 用 `zip(fwd_params, bwd_outputs)` 建立一一对应
4. 找到最初注册进 `session.param_tensors` 的前端参数对象
5. 把它们的 `.grad` 设成 `Tensor(self.session, g_vid)`

所以参数梯度本身也是 runtime 里的一块设备张量，只是多了一层前端包装。

### 11.6 `SGD.step()` 的真实含义

`SGD.step()` 对每个参数做的是：

1. `scaled = grad * lr`
2. `new_ptr = data - scaled`
3. `runtime.bind(param_vid, DeviceTensor(new_ptr, data.shape))`

这里有一个很关键的阅读点：

> 参数更新后，最新参数值主要存在于 runtime 绑定里，而不是回写到 `graph.initial_tensors`。

这说明一旦进入训练循环，runtime 才是参数状态的主存。

## 12. CUDA 后端分层

### 12.1 Python 封装层：`minigrad/ops.py`

这一层几乎不做逻辑，只负责把 Python 调用转发给 `_minigrad_cuda` 扩展：

1. `from_numpy` / `to_numpy`
2. `empty` / `fill`
3. 各种逐元素、规约、矩阵乘和带 bias 版本

### 12.2 pybind11 绑定层：`csrc/bindings.cpp`

这里最重要的设计是 `DevicePtr` + `py::capsule`：

1. Python 侧看到的是一个 capsule。
2. capsule 里包着 `{float* ptr, size_t count}`。
3. capsule 析构时会调用 `cuda_free` 自动释放显存。

因此 Python 层并不直接持有裸指针，而是通过 capsule 托管生命周期。

### 12.3 CUDA 实现层：`csrc/cuda_ops.cu`

当前实现的 kernel 分三类：

| 类型 | 代表算子 | 实现特点 |
| --- | --- | --- |
| 一维逐元素 | `add/sub/mul/relu/mul_scalar/div_scalar` | 固定 `256` 线程一维 launch |
| 二维逐元素/规约 | `add_bias/sum_rows` | 固定 `16x16` block |
| 矩阵乘 | `matmul/matmul_bias` | `16x16` tile，共享内存缓存 A/B tile |
| 全局求和 | `sum` | block 内 shared-memory 规约，block 间 `atomicAdd` |

### 12.4 `matmul_tiled_kernel` 的实现思路

`matmul` 和 `matmul_bias` 复用了同一个模板 kernel：

1. 用 `HasBias` 模板参数决定最后是否加偏置。
2. 用 `transA`、`transB` 控制索引方式，而不是显式转置数据。
3. 按 `kMatmulTile = 16` 的 tile 从全局内存搬运到 shared memory。
4. 每个线程负责一个输出元素。

这也是为什么 codegen 会把 `matmul + add_bias` 融合成 `matmul_bias`，因为后端确实已经提供了融合原语。

### 12.5 当前 CUDA 后端的“硬编码”特征

虽然前面有 `SchedulePass`，但当前 CUDA kernel launch 参数基本都写死在 `cuda_ops.cu`：

1. 一维算子固定 `256` threads
2. `add_bias` / `sum_rows` 固定 `16x16`
3. `matmul` 固定 tile `16`

所以当前后端更像“最小可用内核库”，而不是“真正由编译器 schedule 驱动的后端”。

## 13. Debug Dump：如何把编译中间结果看清楚

如果调用：

```python
session.compile(
    loss.vid,
    options=CompilationOptions(debug_dump_dir="debug/latest_compile"),
)
```

编译器会输出一套很适合阅读的文本目录：

```mermaid
flowchart TD
    A[调试输出目录] --> B[summary 文件]
    A --> C[前向 codegen plan]
    A --> D[反向 codegen plan]
    A --> E[forward pipeline 目录]
    A --> F[backward pipeline 目录]
    E --> E1[输入图文件]
    E --> E2[每个 pass 的前后对比]
    E --> E3[前向最终图文件]
    F --> F1[autodiff 原始反向图]
    F --> F2[每个 pass 的前后对比]
    F --> F3[runtime offset 后的反向图]
    F --> F4[反向最终图文件]
```

这个模块做了三件特别有价值的事：

1. 自动给没有名字的 value 生成尽量可读的语义名。
2. 为每个 pass 同时导出 before、after 和 diff。
3. 把 codegen 结果也格式化成“调用列表 + 输入输出细节 + 生命周期信息”。

对于阅读这个项目来说，`debug_dump.py` 几乎就是“编译器可视化层”。

## 14. 测试覆盖了什么

`tests/` 里当前主要覆盖了四类行为：

1. `linear` 和 `mean` 是否被正确 lower。
2. CSE 是否真的能复用重复表达式。
3. codegen 是否能识别 `matmul + add_bias` 融合，并正确给出临时值生命周期。
4. debug dump 是否能正确导出 pipeline 和 codegen 文件。
5. SSA 校验是否会拒绝 value 重定义。

这些测试很像“编译器回归测试”，不是数值精度 benchmark。

## 15. 阅读这个项目时最值得抓住的几个关键点

### 15.1 这是“静态图 + 显式编译 + 显式执行”

它不是 eager autograd，也不是解释执行反向传播。  
用户先搭图，再编译，然后每轮执行同一套计划。

### 15.2 反向传播也走完整编译链

这个设计是全项目最有“编译器味道”的地方：

1. 前向图先变成低层图。
2. 再由低层前向图导出低层反向图。
3. 反向图也继续跑 pass 和 codegen。

### 15.3 runtime 才是训练时的数据主场

图结构描述“应该算什么”，runtime 描述“当前设备上实际存了什么”。  
参数更新、临时 buffer 复用、梯度输出复用都发生在 runtime 这一层。

### 15.4 codegen 的重点是“计划”和“生命周期”，不是文本代码

这个项目里 codegen 的价值主要体现在：

1. 调用融合
2. 持久值和临时值划分
3. 输入释放时机规划
4. 峰值临时值统计

### 15.5 `schedule` 已经出现，但还没真正驱动后端

这说明项目的分层是对的，但后端还在原型阶段。  
如果后续继续扩展，一个自然方向就是让 runtime 真正消费 `schedule` 元数据。

## 16. 当前实现的边界与局限

从源码上看，这个项目目前有这些明显边界：

1. 只支持 `float32`。
2. shape 推导很简单，几乎没有广播系统。
3. 自动求导只覆盖当前已实现的少量算子。
4. CSE 只处理单输出节点。
5. schedule 还没有真正参与 kernel launch。
6. `fill_like` 需要把标量回读主机再填充，属于正确但不够高效的实现。
7. `sum_rows` 用 `atomicAdd` 做列规约，适合原型，不一定适合更大规模性能场景。

## 17. 如果你要继续扩这个项目，最自然的方向

按当前架构，最顺手的扩展路径通常是：

1. 加新前端算子，然后在 `autodiff.py`、`runtime.py`、`ops.py`、`cuda_ops.cu` 补齐支持。
2. 扩大 lower 体系，把更多高层算子拆成统一低层原语。
3. 让 `schedule` 真正驱动 CUDA launch 配置。
4. 增加更强的 buffer alias / inplace / memory planning。
5. 把调试导出从纯文本再升级成图可视化。

## 18. 一句话总结

这个仓库最值得学习的，不是某个单独的 CUDA kernel，而是它把“前端构图、IR、pass、autodiff、codegen、runtime、后端原语”用非常少的代码串成了一条完整闭环；它已经具备了一个小型 AI 编译器原型最核心的骨架。
