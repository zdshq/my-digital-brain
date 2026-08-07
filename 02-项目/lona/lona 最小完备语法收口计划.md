# lona 最小完备语法收口计划

## Goal Description

本计划用于收口 `grammar/*.yacc` 中已经出现、但尚未形成“语法可写 + 语义可用 + 后端可落地”的最小完备语法。

目标不是一次性扩张语言表面，而是把当前已经暴露给用户的语法整理成一套一致规则：

- 删除误导性语法入口
- 补齐最小可用的元组、浮点、数组和运算符能力
- 明确 `byte copy` 语义，避免沿用 C 风格数值转换直觉
- 让 parser、AST、resolve、sema、codegen、文档、测试保持一致

本轮计划遵循以下设计约束：

- 元组采用 `var tuple <type0, type1> = (val0, val1)` 风格
- `TYPE operand` 语法删除
- 数值转换不采用 C 风格 cast，当前阶段统一收口为 `byte copy` 语义
- 浮点优先支持 `f32`、`f64`
- 字符串只保留占位与友好诊断，不在本轮做完整运行时方案
- 数组支持两套等价维度写法与 `()` 访问语法
- 连续 `[]` 与单个 `[,]` 不只是书写差异，而是不同的组合语义
- 运算符集合和优先级尽量与 C 风格一致，但只覆盖当前 `lona` 语义模型中合理的部分

## Acceptance Criteria

以下 AC 采用 TDD 风格组织；每条都要求同时补充 parser / sema / codegen / 文档 / 测试中的最小闭环，而不是只修改其中一层。

- AC-1: 删除误导性语法入口，保证“文法可写”与“语义可用”一致
  - Positive Tests (expected to PASS):
    - grammar 中不再保留 `TYPE operand` 入口，`make gram_check` 通过且无新增冲突
    - 之前仅靠注释或空动作挂着的语法入口，要么被正式实现，要么被明确移除
    - 对于本轮暂不完整支持的能力，必须有显式占位策略和友好错误，而不是 generic `unsupported`
  - Negative Tests (expected to FAIL):
    - `f32 1`、`i32 x`、`bool(expr)` 这类旧式 `TYPE operand` 写法必须失败，并给出“lona 不支持 C 风格数值 cast”的明确诊断
    - parser 中不能继续保留空动作体的 tuple 规则或其它 reachable dead rule

- AC-2: 元组语法落地为最小可用能力
  - Positive Tests (expected to PASS):
    - `var pair <i32, bool> = (1, true)` 能成功 parse、typecheck、lower 和 codegen
    - 元组类型列表的 `<...>` 语法与函数显式取指针 `foo&<i32, bool>` 并存且无冲突
    - 元组值可以参与局部变量初始化、函数参数传递或返回值中的至少一种完整链路
  - Negative Tests (expected to FAIL):
    - `(1, true)` 在缺少上下文或不符合本轮最小规则时，必须报出明确错误，而不是落入 generic parse failure
    - `var pair <i32> = (1, true)`、`var pair <i32, bool> = (1)` 这类元素个数不匹配必须失败
  - AC-2.1: 元组本轮只实现最小闭环
    - Positive Tests (expected to PASS):
      - 元组至少支持声明、构造、存储和传递中的一条完整路径
    - Negative Tests (expected to FAIL):
      - 若元组成员访问、模式解构等未纳入本轮，则必须明确禁止并给出 targeted diagnostic

- AC-3: 删除 C 风格数值转换语法，并收口为 `byte copy` 语义
  - Positive Tests (expected to PASS):
    - 初始化与赋值路径中不存在隐式数值转换；成功路径的实现语义是“按目标存储写入字节表示”，不是数值 cast
    - 至少补一组测试证明浮点与整数之间不会偷偷发生 C 风格数值转换
    - 文档中明确说明：真实数值转换未来通过显式函数如 `toInt` 提供
  - Negative Tests (expected to FAIL):
    - 依赖 C 风格 cast 语义的样例必须失败
    - 对于本轮未定义清楚的跨类型 `byte copy` 场景，不能悄悄做数值转换；要么明确支持，要么明确拒绝
  - AC-3.1: `byte copy` 规则必须是确定性的
    - Positive Tests (expected to PASS):
      - 相同类型之间的赋值、初始化、参数传递保持现有值语义
      - 若本轮支持同尺寸 plain value 的跨类型 bit reinterpret，必须有固定规则和对应测试
    - Negative Tests (expected to FAIL):
      - 不允许出现“有时按数值转、有时按字节拷”的混合行为

- AC-4: 浮点类型 `f32` / `f64` 形成最小完整支持
  - Positive Tests (expected to PASS):
    - `f32`、`f64` 变量声明、字面量、返回值、赋值、函数参数链路可用
    - 至少支持基础浮点算术与比较
    - 混合模块、结构体字段、数组或元组中的浮点类型，至少覆盖一条完整链路
  - Negative Tests (expected to FAIL):
    - `float literal` 不能再停留在“AST 能建、HIR 不支持”的状态
    - 未定义的整型/浮点混算必须给出明确错误，而不是隐式转换
  - AC-4.1: 字符串本轮只保留占位
    - Positive Tests (expected to PASS):
      - 文档中明确字符串不属于本轮完成项
    - Negative Tests (expected to FAIL):
      - 字符串相关样例若仍未实现，必须给出清晰、面向用户的占位诊断，而不是模糊的 unsupported message

- AC-5: 数组语法、类型和访问方式形成一致模型
  - Positive Tests (expected to PASS):
    - `i32[4][5]` 的语义是 `5x4` 的矩阵；推广到更高维时，连续 `[]` 表示逐层嵌套容器
    - `i32[5, 4]` 的语义是 `5x4` 的向量；单个 `[,]` 表示同层多维向量
    - `i32[3][4, 5]` 的语义会被解析成 `4x5` 的 `i32[3]` 向量，而不是简单拍平成三维矩阵
    - 数组访问统一使用 `()`
    - 第一种写法支持 `a(4)(3)`，第二种写法支持 `a(4, 3)`
    - 至少支持固定显式维度数组的声明、零初始化占位和读写访问
    - `var a i32[4][5] = {{}}` 这类最小初始化路径有确定语义
  - Negative Tests (expected to FAIL):
    - `a[4][3]` 不应继续被接受为数组访问语法
    - 维度数量、索引数量不匹配必须失败
    - 数组维度隐式推导若未实现，必须保留占位并给出 targeted diagnostic
  - AC-5.1: 数组内部表示必须统一
    - Positive Tests (expected to PASS):
      - 类型哈希、模块接口缓存、代码生成都保留“连续 `[]` 嵌套”和“单个 `[,]` 同层维度”之间的结构差异
      - 内部标准化表示必须能区分“5x4 矩阵”和“5x4 向量”虽然形状数值相同，但容器层次不同
    - Negative Tests (expected to FAIL):
      - 不能把 `i32[4][5]` 和 `i32[5, 4]` 误当成同一种类型
      - 不能把 `i32[3][4, 5]` 错误解释成与 `i32[3, 4, 5]` 等价

- AC-6: 运算符集合与优先级收口到 C 风格一致的可实现子集
  - Positive Tests (expected to PASS):
    - lexer、parser、AST、HIR、codegen 使用统一的运算符集合定义
    - 优先级与结合性至少覆盖：乘除模、加减、位移、比较、相等性、位与、位异或、位或、逻辑与、逻辑或、赋值及复合赋值
    - 至少补一组 precedence regression test，验证表达式树与 C 风格一致
  - Negative Tests (expected to FAIL):
    - 不能只在 lexer 里声明 token 却不在 parser / sema / codegen 中实现
    - 不允许继续存在“能 parse，但 lowering 直接 unsupported”的位运算或逻辑运算
  - AC-6.1: 本轮只覆盖 `lona` 当前对象模型中合理的 C 风格运算符
    - Positive Tests (expected to PASS):
      - `+ - * / % < > <= >= == != & ^ | && || ! ~` 及赋值家族在当前类型系统允许的范围内有完整实现或明确限制
    - Negative Tests (expected to FAIL):
      - 若 `?:`、`++/--`、`sizeof`、`,` 等不纳入本轮，必须在计划和文档里明确排除，而不是默许半成品状态

- AC-7: 文档、样例和测试体系同步更新
  - Positive Tests (expected to PASS):
    - `docs/grammer.md`、相关专题文档、example、acceptance / pass-fail 测试同步更新
    - 对于本轮保留占位的字符串与数组维度推导，文档中明确说明当前边界
  - Negative Tests (expected to FAIL):
    - 不能出现文档声称支持，但 grammar 或 sema 实际不支持的情况

## Path Boundaries

Path boundaries define the acceptable range of implementation quality and choices.

### Upper Bound (Maximum Acceptable Scope)

在不引入额外大特性的前提下，本轮最完整的可接受实现包括：

- 元组的专用 AST/HIR/IR 闭环
- 浮点 `f32/f64` 的完整表达式与调用链路
- 固定维度数组的统一类型表示、初始化、索引、读写和代码生成
- C 风格一致的主要运算符与优先级
- `byte copy` 语义的明确规则与诊断
- 全套文档、样例、acceptance / pass-fail 回归用例

### Lower Bound (Minimum Acceptable Scope)

最低可接受实现必须满足：

- 移除 `TYPE operand` 旧语法
- tuple 不再是空规则，最少支持“类型声明 + 字面量构造 + 一条完整传递链路”
- `f32/f64` 不再停留在 AST 阶段，至少形成局部变量、返回值、基础算术与比较的闭环
- 数组至少支持固定维度类型、`()` 访问和零初始化占位
- 运算符不再存在“lexer 有 token，后端没实现”的显性残缺
- 未纳入本轮的能力必须有明确、友好的占位错误

### Allowed Choices

- Can use:
  - 新增 AST / HIR / helper 节点来区分 tuple、array index、array init
  - 在内部对数组维度进行标准化表示
  - 在 sema 阶段做 capability / rule gate，而不是把所有限制推迟到 codegen
  - 为未完成能力保留“明确保留位 + targeted diagnostic”
- Cannot use:
  - 继续保留 reachable dead grammar
  - 继续使用 `TYPE operand` 风格 cast
  - 让 parser、sema、codegen、文档各自维持不同语义
  - 用“暂时先这样”保留 silent fallback 或隐式数值转换

## Feasibility Hints and Suggestions

### Conceptual Approach

推荐把这轮实现拆成“先收口语法，再补语义，再补后端”，不要一上来直接扩张 codegen：

```text
1. 先清理 grammar
   - 删除 TYPE operand
   - 补 tuple / array / operator grammar
   - 固定 precedence

2. 再补 AST/HIR
   - tuple literal / tuple type list
   - array init / array index
   - operator family normalization

3. 再补语义规则
   - byte copy policy
   - float typing
   - array dimension normalization
   - tuple arity/type matching

4. 最后补 codegen
   - float arithmetic/comparison
   - array address calculation
   - tuple storage layout
```

建议的实现取向：

- tuple 不要复用空的 `field_call` 或逗号表达式语义，单独建节点更清楚
- 数组索引不要伪装成函数调用到底层，建议在 AST/HIR 上显式区分 call 和 index
- 数组类型节点建议保留“嵌套层级”和“同层维度组”两种信息，而不是只存一串扁平维度
- `byte copy` 规则要先写成确定表，再落代码；不要边写边猜语义
- 运算符实现要先有一份统一表，lexer / parser / sema / codegen 共用同一套来源

### Relevant References

- `grammar/main.yacc` - 当前表达式、赋值、函数指针与 dead tuple 规则
- `grammar/type.sub.yacc` - 当前类型、函数类型、数组类型规则
- `grammar/lexer.lex` - 当前 token 集合与尚未完整接通的运算符
- `src/lona/ast/astnode.hh` - AST 节点定义，适合新增 tuple/index/init 节点
- `src/lona/sema/analysis.cc` - HIR lowering，当前浮点/string/位运算缺口的主要落点
- `src/lona/sema/collect.cc` - LLVM lowering，当前一元/二元运算与数组表示的主要落点
- `src/lona/type/type.hh` - 数组、函数、指针等类型对象定义
- `src/lona/type/type.cc` - 当前数组 LLVM lowering 仍然退化为指针
- `src/lona/module/compilation_unit.cc` - 类型哈希、模块接口缓存，需要与数组/tuple 统一
- `scripts/acceptance.sh` - 当前语法回归入口
- `tests/pass_fail.py` - pass/fail 测试框架

## Dependencies and Sequence

### Milestones

1. Milestone 1: 文法收口与 AST 基础节点
   - Phase A: 删除 `TYPE operand`，清理空规则，固定运算符 token 与优先级表
   - Phase B: 新增 tuple、array init、array index 对应 AST 节点与 JSON 输出
   - Phase C: 把“未纳入本轮的保留能力”统一成明确占位错误，而不是 reach 到 unsupported fallback

2. Milestone 2: 语义规则与类型系统
   - Phase A: 定义 `byte copy` 语义边界，移除任何残留的 C 风格 numeric cast 直觉
   - Phase B: 落地 `f32/f64` 常量、变量、函数参数/返回、比较和基础算术
   - Phase C: tuple 的类型列表匹配、数组两套写法的维度标准化、数组索引的类型检查

3. Milestone 3: 后端闭环
   - Phase A: 浮点运算与比较的 LLVM lowering
   - Phase B: 数组布局、地址计算、读写和最小初始化 lowering
   - Phase C: tuple 存储表示与最小传递链路 lowering

4. Milestone 4: 运算符家族补齐
   - Phase A: 按统一表扩充 parser / sema / codegen 的运算符实现
   - Phase B: 完成复合赋值、位运算、逻辑运算和 precedence regression tests
   - Phase C: 明确排除不纳入本轮的 C 运算符，并在文档中写清边界

5. Milestone 5: 文档、样例、测试收口
   - Phase A: 更新 `docs/grammer.md` 与相关专题文档
   - Phase B: 在 `example/` 中补 tuple / float / array / operator 样例
   - Phase C: 补 acceptance + pass/fail 回归，锁住“已实现”和“明确未实现”的行为

相对依赖关系：

- Milestone 1 完成后，Milestone 2 才能避免语义建立在错误 AST 之上
- Milestone 2 完成后，Milestone 3 才能稳定做 lowering
- Milestone 4 依赖统一的语义规则，不应提前零散补运算符
- Milestone 5 贯穿始终，但应在每个里程碑末尾增量补测试

## Implementation Notes

### Code Style Requirements

- Implementation code and comments must NOT contain plan-specific terminology such as `AC-`, `Milestone`, `Step`, `Phase`, or similar workflow markers
- These terms are for plan documentation only, not for the resulting codebase
- Use descriptive, domain-appropriate naming in code instead

### Scope Notes

- 本轮不要求完成字符串运行时设计
- 本轮不要求完成数组维度隐式推导，但必须保留清晰占位
- 本轮不要求引入 C 的全部语法细枝末节；只要求把当前 `lona` 可承载的最小完备表达式与类型系统收口