# upat.py 详解（逐函数中文说明）

  

本文完整解释 `tinygrad/uop/upat.py` 的全部代码与函数行为，尽量做到“看得懂并知道为什么这么写”。

核心目标：把 `UPat` 模式编译成高效匹配函数，用于 `PatternMatcher` 的 compiled 路径。

  

---

  

## 文件定位与作用

  

`upat.py` 的职责是把 `UPat` 的“模式描述”转换成一段 Python 代码（匹配函数），并在运行时用 `exec` 编译出来。

这样可以让 `PatternMatcher` 在大量匹配时避免解释式匹配的开销。

  

整体流程：

  

1. `_get_clause` 把 `UPat` 递归翻译成“逻辑条件 UOp 图”。

2. `do_process_and` 清理 AND/OR 结构、合并 STORE。

3. `pm_renderer` 把逻辑 UOp 图渲染成可拼接字符串片段。

4. `_final_render` 生成 Python if/return 代码行。

5. `_get_code` 返回最终代码字符串与动态符号表。

6. `upat_compile` 使用 `exec` 生成可调用的 compiled matcher。

  

---

  

## 依赖与基础对象

  

```python

from tinygrad.uop.ops import UPat, UOp, Ops, PatternMatcher, graph_rewrite, deconstruct_function

from tinygrad.helpers import partition, dedup, Context

```

  

- `UPat`: 模式定义对象（被匹配的一侧）。

- `UOp`: UOp 图节点，用来表达逻辑条件。

- `PatternMatcher/graph_rewrite`: 用于优化逻辑条件图。

- `partition/dedup`: 工具函数，用于重排与去重节点。

- `Context`: 临时关闭/调整 ContextVar 配置。

  

---

  

## 类与函数逐条详解

  

### 1) `class UPatCompileError(Exception)`

  

**用途**：在编译过程中发现“无法安全/有效编译”的情况就抛出。

  

**触发场景**：

  

- OR 组合太多，编译后的代码可能指数膨胀。

- 渲染中出现不支持的结构。

  

抛出后会回退解释式匹配，不会影响整体流程。

  

**例子（发生了什么）**：

  

```python

# 如果 OR 子句太多，编译时会直接报错并回退

raise UPatCompileError("too big to compile")

```

  

---

  

### 2) `_get_clause(self:UPat, base:UOp, depth=0) -> UOp`

  

**用途**：把 `UPat` 转换成“逻辑条件 UOp 图”。

输出是一个由 `AND/OR/CUSTOM/STORE` 组合成的 UOp 树。

  

**处理规则**：

  

- `self.is_any`：表示 `UPat.any(...)`，输出 `OR` 条件。

- `self.op`：生成 `CUSTOM` 条件，检查 `uop.op` 是否匹配。

- `self.arg`：生成 `CUSTOM` 条件，检查 `uop.arg` 是否匹配。

- `self.strict_length/required_len`：生成 `CUSTOM` 条件，检查 `len(uop.src)`。

- `self.name`：生成 `STORE`，把当前 `base` 存入变量名。

- `self.dtype`：生成 `CUSTOM` 条件，检查 dtype 是否匹配。

- `self.src`：

- 单 tuple：固定长度匹配，逐个递归 `_get_clause`。

- `itertools.repeat`：任意长度重复匹配，生成 `RANGE + all(...)` 表达式。

- 多 tuple：fork 分支匹配，生成 `OR(AND(...), AND(...))`。

  

**直观理解**：

  

`UPat` 是“结构化模板”，`_get_clause` 把它翻译成“可以执行的逻辑条件树”。

  

**例子（发生了什么）**：

  

```python

# UPat: (x + 0)

pat = UPat.var("x") + 0

# _get_clause 会生成类似这样的条件树：

# AND(

# CUSTOM("uop.op == ADD"),

# CUSTOM("len(uop.src) == 2"),

# STORE("x = uop.src[0]"),

# CUSTOM("uop.src[1].op == CONST and uop.src[1].arg == 0")

# )

```

  

---

  

### 3) `do_process_and(a:UOp) -> UOp | None`

  

**用途**：对 `AND`/`OR` 图做“归一化与压缩”，避免编译时爆炸。

  

**主要行为**：

  

1. 展开嵌套 AND，减少层级。

2. 收集 OR 子句，避免多 OR 组合带来的笛卡尔积膨胀。

3. 如果 OR 子句数量 >= 4，直接抛 `UPatCompileError`。

4. 合并多个 OR：把多个 OR 的组合转成 OR of ANDs。

5. 处理 STORE：

- 有 OR 时，把 STORE 推到 OR 分支中。

- 无 OR 时，检测重复 STORE，生成 `CMPNE` 避免冲突。

6. 去重：使用 `dedup` 去掉重复条件。

  

**返回值**：

  

- 有变化时返回新的 `AND`。

- 无变化时返回 `None`（表示不需要 rewrite）。

  

**例子（发生了什么）**：

  

```python

# AND(AND(A,B), C) -> AND(A,B,C)

# AND(OR(A,B), OR(C,D)) -> OR(AND(A,C), AND(A,D), AND(B,C), AND(B,D))

```

  

---

  

### 4) `pm_proc`

  

```python

pm_proc = PatternMatcher([(UPat(Ops.AND, name="a"), do_process_and)], compiled=False)

```

  

**用途**：作为 `graph_rewrite` 的处理器，用于清理 AND/OR 结构。

**为什么 compiled=False**：这里生成的 UOp 图不遵守常规 spec，仅内部使用。

  

**例子（发生了什么）**：

  

```python

raw = _get_clause(pat, UOp(Ops.NOOP, arg="uop"))

clean = graph_rewrite(raw, pm_proc, name="process UPat") # AND/OR 被压平

```

  

---

  

### 5) `wrap(ctx, x) -> UOp`

  

**用途**：在渲染阶段处理 `BIND`，把动态参数放进 `ctx`。

  

**行为**：

  

- 给 `x.arg` 分配一个占位符名 `a0/a1/...`。

- 把占位符写入 `ctx` 字典。

- 返回 `NOOP(arg="aN")`，用于后续字符串拼接。

  

**例子（发生了什么）**：

  

```python

ctx = {}

noop = wrap(ctx, UOp(Ops.BIND, arg=("float32",)))

# ctx={"a0": ("float32",)}, noop.arg == "a0"

```

  

---

  

### 6) `pm_renderer`

  

`pm_renderer` 把逻辑 UOp 图渲染成“字符串拼装”的中间结构。

  

关键规则：

  

- `BIND` -> `wrap`：把动态值替换成占位符。

- `CMPNE` -> `CUSTOM`：这里语义反转为 “is” 比较。

- `RANGE` 包含 OR 时，把 OR 展成字符串合取式。

- `CUSTOM` + `NOOP`：执行 `str.format` 拼接。

- `GEP(NOOP)`：把字符串拼成 `.src[i]` 的路径访问。

  

**目的**：把逻辑 UOp 图变成“字符串片段拼接树”，为 `_final_render` 做准备。

  

**例子（发生了什么）**：

  

```python

# CUSTOM("{0}.op == 3") + NOOP("uop") -> 变成 "uop.op == 3" 片段

```

  

---

  

### 7) `_final_render(x:UOp, has_ctx:bool, depth=1) -> list[str]`

  

**用途**：把“渲染后的条件树”转为 Python if/return 代码。

  

**处理逻辑**：

  

- `AND` 中的 `NOOP` 变成条件片段。

- `STORE` 收集成函数参数（如 `x=...`）。

- `OR` 变成多个分支的 if 递归渲染。

- 叶子分支最终生成：

- `if <and_clause>: return _ret`

  

**输出示例**（示意）：

  

```python

if uop.op == 1 and uop.dtype == dtypes.float32:

if (_ret:=_fxn(ctx=ctx, x=uop)) is not None: return _ret

```

  

**例子（发生了什么）**：

  

```python

# 输入: AND(NOOP("uop.op==ADD"), STORE(x=NOOP("uop.src[0]")))

# 输出: [" if uop.op==ADD and (_ret:=_fxn(x=uop.src[0])) is not None: return _ret"]

```

  

---

  

### 8) `_get_code(self:UPat, has_ctx:bool)`

  

**用途**：把 `UPat` 编译成 Python 源码字符串，并返回动态参数表。

  

**执行步骤**：

  

1. `_get_clause` 生成逻辑条件 UOp 图。

2. `graph_rewrite(..., pm_proc)` 做 AND/OR 归一化。

3. `graph_rewrite(..., pm_renderer)` 生成渲染树，并填充 `dyn_lookup`。

4. `_final_render` 输出最终 if/return 代码行。

5. 拼接成完整函数源码：

- `def compiled_match(uop, ctx): ...`

  

**失败处理**：

  

- 如果过程中抛出 `UPatCompileError`，返回 `None` 表示无法编译。

  

**例子（发生了什么）**：

  

```python

code = _get_code(pat, has_ctx=False)

# 返回 ("def compiled_match(...): ...", dyn_lookup) 或 None

```

  

---

  

### 9) `upat_compile(self:UPat, fxn) -> Callable | None`

  

**用途**：真正编译并返回“可调用 matcher”。

  

**关键流程**：

  

- `deconstruct_function` + `types.FunctionType`: 还原真实函数对象。

- 通过 `inspect.signature` 判断是否需要 `ctx` 参数。

- 关闭 `SPEC` 约束（`Context(SPEC=0)`），因为这里的临时 UOp 图不符合 spec。

- 调用 `_get_code` 获取源码与动态符号表。

- `exec` 编译函数，返回 `compiled_match`。

  

**返回值**：

  

- 成功：返回 `compiled_match(uop, ctx)`。

- 失败：返回 `None`，外层会回退解释式匹配。

  

**例子（发生了什么）**：

  

```python

def rule(x): return x

matcher = upat_compile(pat, rule)

result = matcher(uop, ctx) # 若匹配成功，返回 rewrite 结果，否则 None

```

  

---

  

## 直观例子：从 UPat 到 compiled matcher

  

```python

pat = UPat.var("x") + 0

  

def rule(x):

	return x

  

matcher = upat_compile(pat, rule) # 返回 compiled_match

```

  

**编译后逻辑**大致相当于：

  

```python

def compiled_match(uop, ctx):

if uop.op == Ops.ADD and len(uop.src) == 2:

if uop.src[1].op == Ops.CONST and uop.src[1].arg == 0:

if (_ret:=_fxn(x=uop.src[0])) is not None: return _ret

return None

```

  

---

  

## 总结

  

- `upat.py` 的核心价值是把 `UPat` 的结构化描述，变成“可执行的匹配代码”。

- `_get_clause` 是结构化语义的转换器。

- `do_process_and/pm_renderer/_final_render` 负责把逻辑图变成具体 Python 代码。

- `upat_compile` 承担最后的编译与回退策略。