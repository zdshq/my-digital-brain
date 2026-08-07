# 改进版流程图 Mermaid

  

```mermaid

flowchart TD

req[需求输入]

tools[tool_list]

planDoc["plan.md<br/>只读基线，不在执行期回写"]

taskStore["tasks/*.md<br/>独立任务卡集合"]

issueDoc[issue.md]

replanReq[replan_request.md]

endNode([结束])

  

planner["规划 agent<br/>只产出高层 plan：<br/>任务拆分、顺序、依赖、范围"]

humanReview{人工检查<br/>plan 是否合理}

taskBuilder["任务卡生成 agent<br/>读取需求 + 只读 plan<br/>生成独立任务卡，不修改 plan"]

humanDecision{人工决定<br/>补任务卡还是新建 plan 版本}

  

subgraph projectModule["项目生成模块"]

scheduler["调度器 / 任务管理器<br/>只管理任务状态和队列"]

taskQueue[ready 任务队列]

queueEmpty{ready 队列是否为空}

pickTask[取出一个任务 ID]

taskCard["当前任务卡<br/>包含：标题 / 主要目的 / 依赖 / 最小约束 / 最大约束 / 验收条件 / 重试上限"]

coder["代码生成 agent<br/>只按当前任务卡实现"]

validator["验收 agent<br/>必须读取当前任务卡<br/>检查：目的是否达成 / 最小约束 / 最大约束 / 验收条件"]

taskPass{当前任务是否通过}

retryGate{是否属于实现问题<br/>且未超过重试上限}

markDone[标记任务完成]

globalCheck{全局验收是否通过}

finalReview{人工最终确认}

end

  

req --> planner

tools --> planner

planner --> planDoc

planDoc --> humanReview

humanReview -- 否 --> planner

  

humanReview -- 是 --> taskBuilder

req --> taskBuilder

planDoc --> taskBuilder

taskBuilder --> taskStore

taskStore --> scheduler

tools --> scheduler

scheduler --> taskQueue

taskQueue --> queueEmpty

  

queueEmpty -- 否 --> pickTask

pickTask --> taskCard

taskCard --> coder

taskCard --> validator

coder --> validator

validator --> taskPass

  

taskPass -- 是 --> markDone

markDone --> scheduler

  

taskPass -- 否 --> issueDoc

issueDoc --> retryGate

retryGate -- 是：返回当前任务继续修改 --> coder

retryGate -- 否：生成重规划请求，不改 plan --> replanReq

  

queueEmpty -- 是 --> globalCheck

globalCheck -- 否 --> replanReq

globalCheck -- 是 --> finalReview

finalReview -- 通过 --> endNode

finalReview -- 不通过 --> replanReq

  

replanReq --> humanDecision

humanDecision -- 补充或重建任务卡 --> taskBuilder

humanDecision -- 新建 plan 版本，不覆盖旧 plan --> planner

```

  

## 这版流程修正了什么

  

- `plan.md` 被定义为只读基线，执行阶段任何 agent 都不能回写它。

- 执行阶段不直接消费 `plan.md`，而是消费独立的 `task card`，避免和 plan 耦合。

- `验收 agent` 明确必须拿到 `当前任务卡`，而任务卡里包含：

- `主要目的`

- `最小约束`

- `最大约束`

- `验收条件`

- `代码生成 agent` 和 `验收 agent` 读取的是同一份任务卡，避免两边理解不一致。

- 当发现问题时，执行阶段只生成 `replan_request.md`，不会直接改你已经写好的 `plan.md`。

- 如果必须调整计划，只能由人工决定：

- 补充或重建任务卡

- 新建一个新的 plan 版本

- `队列为空` 也不会直接结束，仍然要经过全局验收和人工最终确认。

  

## 任务卡最小契约

  

- 标题：这个任务是什么。

- 主要目的：这个任务要解决的核心问题是什么，为什么要做。

- 依赖：它依赖哪些前置任务或前置产物。

- 最小约束：这个任务必须实现什么。

- 最大约束：这个任务最多实现到哪里，明确不能顺手做什么。

- 验收条件：围绕最小约束定义的通过条件。

- 重试上限：连续失败达到阈值后，不再死循环返工。

  

## 推荐的任务结构

  

```yaml

id: task-01

title: 用户登录接口

purpose: 提供基础登录能力，作为后续鉴权流程的入口

depends_on: []

minimum_constraints:

- 提供 POST /login 接口

- 校验用户名和密码

- 登录成功后返回 token

maximum_constraints:

- 不实现注册功能

- 不接入第三方登录

- 不修改用户资料模块

acceptance_criteria:

- 接口返回码符合约定

- 错误密码会返回预期错误信息

- 自动化测试全部通过

retry_limit: 3

```

  

## 推荐的执行原则

  

- `plan.md` 只负责高层规划，不承担执行期的细粒度控制信息。

- 细粒度控制信息统一放进任务卡，包括 `主要目的`、`最小约束`、`最大约束`、`验收条件`。

- 编码时只实现当前任务卡允许实现的范围，不顺手扩展邻近需求。

- 验收时先判断“任务目的是否达成”，再判断“必须实现的点是否全部完成”，最后判断“是否越界实现”。

- 只有当前任务全部通过后，调度器才允许进入下一个任务。