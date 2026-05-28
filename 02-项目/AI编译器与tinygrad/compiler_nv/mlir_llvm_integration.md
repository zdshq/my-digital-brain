# MiniGrad MLIR + LLVM 集成技术文档

## 1. 背景和目标

当前项目是一个 Python API + 图 IR + MLIR/LLVM runtime bridge 的小型深度学习编译器。现有流水线大致如下：

```mermaid
flowchart TB
  A[Python Tensor API] --> B[MiniGrad Graph IR]
  B --> C[Python graph passes]
  C --> D[MLIR / LLVM text export]
  D --> E[clang shared object build]
  E --> F[Python ctypes runtime]
```

目标是在保留 Python 前端和训练体验的前提下，把 MLIR 和 LLVM 融入项目中，让项目逐步演进为：

```mermaid
flowchart TB
  A[Python Tensor API] --> B[MiniGrad Graph IR / Autodiff]
  B --> C[MLIR module]
  C --> D[MLIR dialect passes and lowering]
  D --> E[LLVM dialect / LLVM IR]
  E --> F[JIT or GPU codegen]
  F --> G[Runtime execution]
```

这里的核心原则是保留 Python，不把用户 API 和训练循环迁到 C++。Python 继续负责建图、自动微分入口、编译调度、debug dump 和训练脚本。MLIR 负责中间表示、优化、lowering 和可组合 pass。LLVM 负责最终代码生成、JIT、目标代码或 PTX 生成。

当前分支已经移除了旧 CUDA runtime 的主动入口，代码侧现在已经具备“Python 前端 + 图 IR + pass pipeline + MLIR 文本导出 + LLVM 文本 lowering + clang runtime 执行”的形态。下文仍保留完整迁移路线，方便后续继续把更完整的 MLIR/LLVM 后端接上。

## 2. 当前项目结构对应关系

当前仓库中几个关键模块的职责如下：

- `minigrad/tensor.py`: 用户侧 `GraphSession` 和 `Tensor` API，负责用 Python 表达式构建静态图。
- `minigrad/ir.py`: MiniGrad 自有 Graph IR，包含 `Graph`、`Node`、`Value`。
- `minigrad/autodiff.py`: 基于 Graph IR 构建反向图。
- `minigrad/passes.py`: Python 实现的图 pass，包括 SSA 校验、DCE、CSE、代数化简、`linear` lowering、`mean` lowering 和 schedule 标注。
- `minigrad/codegen.py`: 把优化后的 Graph IR 变成 `KernelCall` 序列，并做简单融合和临时 buffer 生命周期规划。
- `minigrad/runtime.py`: 旧运行时的兼容占位模块，当前分支不再作为主执行入口。
- `minigrad/llvm/export.py`: Graph IR 到 textual LLVM IR 的 lowering。
- `minigrad/llvm/runtime.py`: 通过 `clang` + `ctypes` 执行 LLVM IR 的 CPU runtime。
- `setup.py`: 仍保留 Python 包装与测试入口。

当前分支已经删除旧 CUDA 主路径，保留的是清晰的旧入口错误和新的 MLIR/LLVM 路径。后续如果重新引入多后端，建议继续通过编译选项做显式选择。

## 3. 目标架构

建议采用分层后端架构：

```mermaid
flowchart TB
  A[Python Tensor / NN API] --> B[MiniGrad Graph IR<br/>Graph, Node, Value]
  B --> C[Autodiff + high-level graph preparation]
  C --> D[Python passes + codegen]
  D --> E[MLIR export]
  E --> F[LLVM IR export]
  F --> G[clang shared object runtime]
```

旧 CUDA backend 只作为兼容占位保留，不再是默认路径。

### 3.1 Python 保留的部分

这些部分应该长期保留在 Python 中：

- 用户 API: `Tensor`、`GraphSession`、`nn`、`optim`。
- 训练脚本和示例。
- 高层 Graph IR 的构建。
- 自动微分入口。
- 编译选项、debug dump、测试工具。
- 清晰的 backend 错误信息与未来多后端扩展点。

### 3.2 MLIR 接管的部分

这些部分适合逐步迁移到 MLIR：

- 标准化 IR 表达。
- SSA、CSE、canonicalization 等通用优化。
- 高层算子到低层算子的 progressive lowering。
- tensor/memref/bufferization。
- schedule、tiling、fusion、vectorization 等中端优化。

### 3.3 LLVM 接管的部分

这些部分适合交给 LLVM：

- LLVM dialect 到 LLVM IR 的翻译。
- CPU JIT。
- 目标机器代码生成。
- 后续 GPU 路径中的 NVPTX/PTX 生成。

## 4. 后端模式设计

当前实现里 `CompilationOptions.backend` 只接受 `mlir`。下面的分支设计保留为后续扩展路线：

```python
backend: str = "mlir"
```

可选值建议分阶段扩展：

- `mlir_dump`: 只导出 MLIR 文本，不执行。用于阶段 1。
- `mlir_opt`: 导出并跑 MLIR pass，然后把结果 dump 出来。用于阶段 2。
- `mlir_cpu_jit`: MLIR lowering 到 LLVM IR，并用 JIT 执行 CPU 版本。用于阶段 3。
- `mlir_gpu_ptx`: MLIR/LLVM 生成 GPU 代码或 PTX。用于阶段 4 之后。

当前分支已经把默认路径切到 `mlir`，但 LLVM CPU runtime 仍是 Python + clang + ctypes 的轻量实现，不是完整的 MLIR ExecutionEngine。

## 5. 依赖和构建策略

当前可执行 runtime 依赖系统 `clang` 把 textual LLVM IR 编译成 `.so`。如果后续要链接 MLIR/LLVM C++ API，LLVM/MLIR 自身是 CMake 工程，建议迁移到 CMake 或 `scikit-build-core`。

建议分两步处理：

1. 短期仍保留 `setup.py`，Python 侧完成 MLIR/LLVM 文本导出和 clang runtime，避免立刻引入复杂构建。
2. 当需要链接 MLIR/LLVM C++ API 时，引入 CMake 构建，例如：

```text
project root
  CMakeLists.txt
  pyproject.toml
  csrc/
    mlir_backend.cpp
    mlir_backend.h
  minigrad/
    mlir/
      __init__.py
      export.py
      backend.py
```

构建时需要明确这些变量：

- `LLVM_DIR`: LLVM CMake package 路径。
- `MLIR_DIR`: MLIR CMake package 路径。
- `CLANG_PATH`: 可选的 clang 路径。
- `CUDA_HOME`: 仅 GPU/NVPTX 路径需要。
- `CUDA_ARCH`: 仅 GPU/NVPTX 路径需要，例如 `sm_89`。

版本策略建议固定一个 LLVM/MLIR 版本，不要追随系统默认版本漂移。MLIR API 变化较快，固定版本可以减少构建和 ABI 问题。

## 6. 分阶段实施计划

### 阶段 0: 工程基座和后端开关

#### 做什么

阶段 0 只搭基础设施，不改变 Python API。当前分支的落点是明确只支持 `mlir` 后端，并让旧后端入口给出清晰错误。

#### 为什么先做这个

MLIR/LLVM 集成会影响构建、测试和调试。先加后端字段和明确错误，可以让调用方知道当前分支只走 MLIR/LLVM 路径，也方便未来重新扩展多后端。

#### 怎么做

1. 在 `CompilationOptions` 中增加：

```python
backend: str = "mlir"
```

2. 在 `compile_graph` 中按 backend 分流：

```python
if options.backend != "mlir":
    raise ValueError("only the MLIR backend is available")
return _compile_graph_mlir(graph, options)
```

3. 保持 Python Graph IR、autodiff 和 pass pipeline 不变，只替换最终执行后端。

4. 新增 `minigrad/mlir/` 包：

```text
minigrad/mlir/
  __init__.py
  export.py
  backend.py
  types.py
```

5. 加测试：

- 默认 backend 是 `mlir`。
- 非法 backend 报清晰错误。
- compile 阶段能生成 MLIR/LLVM 调试文件。

#### 验收标准

- 现有测试全部通过。
- `examples/train_mlp.py` 通过 LLVM runtime 继续运行。
- 新增 backend 选项不会破坏 Python API。

### 阶段 1: Graph IR 到 MLIR 文本导出

#### 做什么

把 MiniGrad Graph IR 导出为 MLIR module。此阶段只生成 MLIR 文本和 debug 文件，不做执行。

#### 为什么这么做

先做文本导出可以降低接入风险。即使还没有链接 MLIR C++ API，也能用 `.mlir` 文件验证 IR 结构、类型映射和算子覆盖。

#### 怎么做

1. 新增 `minigrad/mlir/export.py`。

2. 定义导出入口：

```python
def export_graph_to_mlir(graph: Graph, *, function_name: str = "main") -> str:
    ...
```

3. 类型映射建议：

```text
MiniGrad shape (M, N) -> tensor<MxNxf32>
MiniGrad shape (N,)   -> tensor<Nxf32>
MiniGrad shape (1,)   -> tensor<1xf32>
```

4. 先用自定义 op 命名空间表达当前算子：

```mlir
"minigrad.matmul"(%a, %b) {
  a_rows = 4 : i64,
  a_cols = 8 : i64,
  b_rows = 8 : i64,
  b_cols = 16 : i64,
  transA = false,
  transB = false
} : (tensor<4x8xf32>, tensor<8x16xf32>) -> tensor<4x16xf32>
```

5. 导出 module 结构：

```mlir
module {
  func.func @forward(%arg0: tensor<4x8xf32>, %arg1: tensor<8x16xf32>) -> tensor<4x16xf32> {
    ...
    return %out : tensor<4x16xf32>
  }
}
```

6. `Graph.inputs` 和 `Graph.params` 统一作为 function arguments。

7. `Graph.initial_tensors` 不直接嵌入大数组。参数值仍由 Python runtime 管理，MLIR 只表达计算。

8. 为 debug dump 增加：

```text
debug/latest_compile/mlir/forward.mlir
debug/latest_compile/mlir/backward.mlir
```

#### 算子覆盖顺序

先覆盖当前项目已有低层 op：

- `add`
- `sub`
- `mul`
- `mul_scalar`
- `div_scalar`
- `relu`
- `relu_backward`
- `matmul`
- `add_bias`
- `matmul_bias`
- `sum`
- `sum_rows`
- `fill_like`

然后再覆盖高层 op：

- `linear`
- `mean`

高层 op 可以有两种策略：

- 先沿用 Python pass，把 `linear` 和 `mean` 降成低层 op 后再导出。
- 或者直接导出为 `minigrad.linear` 和 `minigrad.mean`，后续交给 MLIR lowering。

建议第一步沿用 Python pass，减少 MLIR 侧工作量。

#### 验收标准

- 简单图可以导出合法 MLIR 文本。
- forward 和 backward 都能导出。
- golden file 测试覆盖至少一个 MLP 子图。
- 默认 runtime 行为不变。

### 阶段 2: MLIR 中端 pass 和 lowering

#### 做什么

让 MLIR 接管一部分优化和 lowering。最初可以只做验证和 canonicalization，之后逐步把 Python pass 迁到 MLIR。

#### 为什么这么做

当前 `passes.py` 已经具备编译器 pipeline 雏形，但这些 pass 都绑定在自定义 Python IR 上。MLIR 的价值在于提供标准 SSA、dialect conversion、pattern rewrite、canonicalization、bufferization 和 lowering 基础设施。

#### 怎么做

1. 短期策略：文本 MLIR 调用 `mlir-opt`。

```bash
mlir-opt input.mlir \
  --canonicalize \
  --cse \
  -o optimized.mlir
```

2. 中期策略：C++ 后端中直接构建 `mlir::PassManager`。

3. 迁移 pass 的建议顺序：

```text
Python EnsureSSAPass
  -> MLIR 原生 SSA verifier

Python CommonSubexpressionEliminationPass
  -> MLIR CSE pass

Python AlgebraicSimplificationPass
  -> MLIR canonicalization patterns

Python LowerLinearPass
  -> minigrad.linear -> linalg.matmul + add/broadcast

Python LowerMeanPass
  -> minigrad.mean -> linalg.reduce + arith.mulf

Python SchedulePass
  -> op attributes first, later transform dialect
```

4. 逐步把自定义 `minigrad.*` op 降到标准 dialect：

```text
minigrad.add        -> arith.addf / linalg.generic
minigrad.mul        -> arith.mulf / linalg.generic
minigrad.relu       -> arith.cmpf + arith.select / linalg.generic
minigrad.matmul     -> linalg.matmul
minigrad.add_bias   -> linalg.generic with broadcast
minigrad.sum        -> linalg.reduce
```

5. 保留 pass dump：

```text
debug/latest_compile/mlir/
  00_input.mlir
  01_canonicalize.mlir
  02_cse.mlir
  03_lower_minigrad_to_linalg.mlir
```

#### 验收标准

- MLIR pass 后的 module 可以通过 verifier。
- Python legacy pipeline 和 MLIR pipeline 的 op 语义一致。
- 至少 `linear + relu + mean` 图可以完成 MLIR 中端 lowering。
- 每次 pass 后都有可读 dump，方便定位问题。

### 阶段 3: Bufferization 和 Lower 到 LLVM dialect

#### 做什么

把 tensor 风格的 MLIR 逐步降到 memref，再降到 LLVM dialect，最后翻译成 LLVM IR。

#### 为什么这是独立阶段

MLIR tensor/linalg 层适合表达数学计算，但 LLVM IR 需要更底层的内存和控制流表示。bufferization 是从“值语义 tensor”到“内存 buffer”的关键桥梁。

#### 怎么做

1. 先选择 CPU 路径验证：

```text
tensor/linalg/arith
  -> bufferization
  -> memref/scf/arith
  -> llvm dialect
  -> LLVM IR
  -> JIT
```

2. 增加 C++ bridge：

```text
csrc/mlir_backend.h
csrc/mlir_backend.cpp
```

暴露给 Python 的接口可以先很小：

```cpp
std::string run_mlir_pipeline(std::string moduleText, std::string pipeline);
std::string translate_mlir_to_llvm_ir(std::string moduleText);
```

3. Python 侧 wrapper：

```text
minigrad/mlir/backend.py
```

4. 先只返回优化后的文本和 LLVM IR 文本，不立即执行。

5. 编译选项：

```python
CompilationOptions(
    backend="mlir_opt",
    debug_dump_dir="debug/latest_compile",
)
```

#### 验收标准

- 一个 elementwise 图可以生成 LLVM IR。
- 一个 `matmul` 图可以完成到 LLVM dialect 的 lowering，哪怕初期性能很普通。
- `.mlir` 和 `.ll` 都能 dump。
- 错误信息能指明是 parse、verify、pass 还是 translate 阶段失败。

### 阶段 4: CPU JIT 可执行后端

#### 做什么

用 LLVM JIT 先跑通 CPU 版本执行。目标不是性能，而是验证完整 MLIR/LLVM 编译执行闭环。

#### 为什么先 CPU

CPU JIT 的运行时复杂度远低于 GPU。它可以先验证类型映射、ABI、输入输出 buffer 管理和数值正确性，避免一上来同时处理 MLIR lowering、LLVM IR、PTX、CUDA launch 和 device memory。

#### 怎么做

1. 新增 `mlir_cpu_jit` backend。

2. 运行路径：

```text
Graph
  -> MLIR
  -> MLIR pass pipeline
  -> LLVM dialect
  -> LLVM IR
  -> ORC JIT / MLIR ExecutionEngine
  -> host buffers
```

3. CPU JIT 初期可以只支持小算子：

- `add`
- `mul`
- `relu`
- `sum`

4. Python `DeviceTensor` 当前表示 CUDA device pointer，不适合 CPU JIT。建议先引入抽象基类或 backend-specific tensor：

```text
RuntimeTensor
  CudaDeviceTensor
  CpuHostTensor
```

5. `Runtime` 根据 backend 分配 tensor：

```python
if backend == "mlir_cpu_jit":
    tensor = CpuHostTensor(...)
else:
    tensor = DeviceTensor(...)
```

6. 先支持 forward，再支持 backward。

#### 验收标准

- `backend="mlir_cpu_jit"` 能跑通至少一个小 forward 图。
- 输出与 NumPy reference 对齐。
- JIT 路径有独立测试，不影响现有 Python/LLVM 测试。

### 阶段 5: GPU / NVPTX 路径

#### 做什么

把 MLIR/LLVM 路径扩展到 GPU。目标是生成可由 CUDA driver/runtime 执行的 GPU 代码。

#### 为什么放在后面

GPU 路径需要处理 kernel outlining、block/thread mapping、device memory、PTX 生成、module loading 和 kernel launch。它依赖前面 MLIR lowering 和 runtime tensor 抽象已经稳定。

#### 怎么做

1. 引入 GPU 相关 dialect lowering：

```text
linalg / scf / memref
  -> gpu dialect
  -> nvvm dialect
  -> LLVM dialect
  -> NVPTX / PTX
```

2. 把现有 `schedule` 元数据映射到 GPU launch 配置：

```text
schedule.block -> blockDim
grid shape     -> gridDim
tile_k         -> loop tiling parameter
```

3. runtime 侧新增 PTX module 管理：

```text
load_ptx_module(ptx: str)
lookup_kernel(name: str)
launch_kernel(name, grid, block, args)
```

4. 初期不要同时替换全部手写 CUDA kernel。建议逐个 op 迁移：

```text
add / mul / relu
  -> sum
  -> add_bias
  -> matmul
  -> matmul_bias fusion
```

5. `matmul` 初期可以继续调用现有 CUDA kernel 或 cuBLAS wrapper。等 MLIR GPU lowering 稳定后再替换。

#### 验收标准

- elementwise op 可以通过 MLIR/LLVM 生成 PTX 并执行。
- GPU 输出与 NumPy reference 或 previous CUDA branch baseline 对齐。
- 现有 MLP 示例可以选择 `backend="mlir_gpu_ptx"` 运行至少 forward。
- 性能回归有 benchmark 记录。

### 阶段 6: 融合、调度和性能优化

#### 做什么

在功能跑通之后，把现有手写融合和 buffer 复用能力迁移到 MLIR/LLVM 路径，并进一步扩展。

#### 怎么做

1. 当前 `codegen.py` 中的 `matmul + add_bias -> matmul_bias` 融合可以迁移成 MLIR rewrite pattern。

2. 当前临时 buffer 生命周期规划可以迁移到 bufferization 后的 allocation planning，短期也可以继续由 Python runtime 管理。

3. 引入更系统的优化：

- elementwise fusion。
- `relu` 和 elementwise op 融合。
- reduction tiling。
- vectorization。
- GPU shared memory tiling。
- layout-aware matmul。

4. 引入 benchmark：

```text
benchmarks/
  bench_elementwise.py
  bench_matmul.py
  bench_mlp.py
```

5. 每个 benchmark 对比：

- NumPy 或 PyTorch baseline。
- previous CUDA branch baseline（可选）。
- `mlir_cpu_jit`。
- `mlir_gpu_ptx`。

#### 验收标准

- MLIR/LLVM 路径功能覆盖主要训练例子。
- 性能至少不明显差于现有基准的简单 op。
- debug dump 可以解释每个融合和 lowering 决策。

## 7. 推荐目录和接口设计

建议新增目录：

```text
docs/
  mlir_llvm_integration.md

minigrad/mlir/
  __init__.py
  export.py
  backend.py
  pipeline.py
  runtime.py

csrc/
  mlir_backend.h
  mlir_backend.cpp
```

建议新增 Python API：

```python
from minigrad import CompilationOptions

options = CompilationOptions(
    backend="mlir",
    debug_dump_dir="debug/latest_compile",
)
session.compile(loss.vid, options=options)
```

建议新增内部接口：

```python
def export_graph_to_mlir(graph: Graph, *, function_name: str) -> str:
    ...

def compile_mlir_backend(graph: Graph, options: CompilationOptions) -> CompiledGraph:
    ...

def run_mlir_pipeline(module_text: str, pipeline: str) -> str:
    ...
```

## 8. 测试计划

### 单元测试

- Graph 到 MLIR 的类型映射。
- 每个 op 的 MLIR 文本导出。
- backend 选项分流。
- MLIR dump 文件生成。

### Golden 文件测试

为典型图维护 `.mlir` golden：

- elementwise。
- linear。
- mean。
- MLP forward。
- backward 子图。

### 数值测试

每个 backend 输出对齐：

```text
NumPy reference
  vs previous CUDA branch baseline（可选）
  vs mlir_cpu_jit
  vs mlir_gpu_ptx
```

### 编译错误测试

覆盖这些错误：

- 不支持的 op。
- shape mismatch。
- MLIR parse error。
- MLIR verify error。
- lowering 不完整。
- JIT symbol lookup 失败。

## 9. 风险和应对

### 风险 1: MLIR/LLVM 构建复杂

应对：

- 阶段 1 先做 MLIR 文本导出，不链接 MLIR。
- C++ bridge 后置到阶段 3。
- 固定 LLVM/MLIR 版本。

### 风险 2: Python runtime 和 LLVM ABI 不匹配

应对：

- 先做 CPU host buffer。
- 明确 function ABI。
- 输入输出都使用显式 buffer，不让 JIT 直接管理 Python 对象。

### 风险 3: GPU lowering 工程量大

应对：

- 先 CPU JIT。
- GPU 先覆盖 elementwise。
- `matmul` 可以阶段性继续走现有 CUDA kernel 或 cuBLAS。

### 风险 4: 一次性替换导致现有功能回退

应对：

- 默认 backend 保持 `mlir`。
- 旧 backend 请求给出清晰错误。
- 每个阶段都有独立测试，避免 MLIR/LLVM 路径悄悄回退。

## 10. 建议优先级

推荐按以下顺序实施：

1. 阶段 0: 增加 backend 开关和新目录骨架。
2. 阶段 1: 实现 Graph 到 MLIR 文本导出。
3. 阶段 2: 接入 `mlir-opt` 或 C++ PassManager，跑 canonicalize 和 CSE。
4. 阶段 3: 引入 C++ MLIR bridge，生成 LLVM IR 文本。
5. 阶段 4: CPU JIT 跑通小图。
6. 阶段 5: GPU/PTX 路径。
7. 阶段 6: 融合、调度和性能优化。

最小可交付版本建议定义为：

```text
Python API 不变
backend="mlir" 可用
forward/backward 图都能导出 MLIR/LLVM
debug dump 中包含 MLIR 和 LLVM 文件
loss.backward() 可以通过 LLVM runtime 跑通
```

这个最小版本完成后，再继续推进 MLIR pass、LLVM IR 和 JIT，会更稳。

## 11. 参考资料

- MLIR Language Reference: https://mlir.llvm.org/docs/LangRef/
- MLIR Getting Started: https://mlir.llvm.org/getting_started/
- MLIR LLVM IR Target: https://mlir.llvm.org/docs/TargetLLVMIR/
- MLIR Python Bindings: https://mlir.llvm.org/docs/Bindings/Python/
- MLIR Toy Tutorial: https://mlir.llvm.org/docs/Tutorials/Toy/
- LLVM ORC JIT Tutorial: https://llvm.org/docs/tutorial/BuildingAJIT1.html
