# 调度与执行层：从 Tensor 到 Device 的完整链路

  

本文聚焦 `Tensor.realize()` 触发的调度与执行路径，解释 `Tensor -> Schedule -> Runner -> Buffer -> Device` 的具体细节，并补充每一段链路的输入、输出与关键职责。

  

```mermaid

sequenceDiagram

participant T as Tensor

participant S as Schedule

participant R as Runner

participant B as Buffer

participant D as Device

T->>S: schedule_with_vars

S->>R: lower/compile

R->>B: allocate

B->>D: execute kernel

```

  

## 1) T -> S：`schedule_with_vars` 生成调度

  

- `Tensor.realize()` 会筛出需要落地的 Tensor，然后调用 `Tensor.schedule_with_vars`，只处理尚未有真实 buffer 的节点。

- `schedule_with_vars` 把待执行的 `UOp` 包进一个 `UOp.sink`，统一入口，交给 `complete_create_schedule_with_vars` 做全局调度准备。

- `complete_create_schedule_with_vars` 会做三件关键事：

- 预处理与缓存键规范化：把 `UNIQUE` 变成 `LUNIQUE`，剥离 `BIND` 的具体值，仅保留变量名，保证调度缓存可复用、跨形状共享。

- 图改写与 kernelize：

- `get_multi_map` 处理多设备分片相关的 `UOp` 改写，确保每个设备只看到自己负责的子图。

- `get_rangeify_map` 抽取 kernel 级别的执行单元，把需要重复执行的区域用 `RANGE` 表达。

- `create_schedule` 对 kernel DAG 做拓扑排序，并展开 `RANGE/END` 为顺序执行的 `ExecItem`。

- 内存规划：`memory_planner` 根据活跃区间决定 buffer 复用与生命周期，尽量减少分配次数。

- 返回结果是 `schedule`（一组 `ExecItem`）与 `var_vals`（符号变量具体值，用于尺寸、步长等运行期参数）。

  

## 2) S -> R：`lower/compile` 生成 Runner

  

- `run_schedule` 逐个取出 `ExecItem`，调用 `.lower()`，把抽象执行项转换成可运行的对象。

- `.lower()` 用 `si_lowerer` 根据 AST 类型决定 Runner：

- `Ops.SINK / Ops.PROGRAM` -> `CompiledRunner`

- `Ops.COPY` -> `BufferCopy/BufferXfer`

- `Ops.BUFFER_VIEW` -> `ViewOp`

- `CompiledRunner` 会：

- 通过 `get_program(ast, renderer)` 生成 `ProgramSpec`。

- 调用 `Device[device].compiler.compile_cached` 编译并缓存。

- 通过 `Device[device].runtime` 获取可执行 kernel 入口与调用约定。

  

## 3) R -> B：`allocate` 准备 Buffer

  

- `ExecItem.run` 会把 buffer 列表整理成正确的参数顺序，然后逐个 `ensure_allocated()`，保证运行前已具备实际存储。

- `Buffer.ensure_allocated` 最终调用设备分配器 `allocator.alloc` 分配实际内存；如果已分配则复用。

- view buffer 通过 `base + offset` 共享底层分配，不重复占用真实内存，也避免额外分配。

  

## 4) B -> D：`execute kernel` 进入设备后端

  

- `Runner.__call__` 被触发后：

- `CompiledRunner` 根据 `var_vals` 计算 `global_size/local_size`，调用设备 runtime 的 kernel 并传入 buffer 与常量参数。

- `BufferCopy/BufferXfer` 使用设备 allocator 的 copy/transfer 路径，负责同设备或跨设备的搬运。

- `ViewOp` 验证视图关系与范围合法性，无需真正执行计算。

- 最终在 `Device[device]` 的运行时后端执行（例如 CUDA/Metal/CPU），由后端完成提交与同步。

  

## 一句话总结

  

`Tensor.realize()` 只负责触发；`schedule_with_vars` 负责从图生成可执行调度；`run_schedule` 将每个 `ExecItem` lowering 成 Runner 并确保 buffer 分配；Runner 调用 `Device` 运行时执行 kernel。