# HSI 项目 Codex Skill 与子代理系统说明

来源项目：

- `/home/zeke/data/project/hsi_mahalanobis_classification`

当前读取到的 Codex 配置文件：

- `.codex/hooks.json`
- `.codex/hooks/hsi_experiment_stop.py`
- `.codex/agents/hsi-baseline.toml`
- `.codex/agents/hsi-experiment.toml`
- `.codex/agents/hsi-memory.toml`
- `.codex/agents/hsi-search.toml`
- `.codex/agents/hsi-review.toml`

当前也存在这些 skill 目录，但目录里没有文件：

- `.codex/skills/hsi-mahalanobis-explorer/`
- `.codex/skills/hsi-mahalanobis-explorer/agents/`
- `.codex/skills/hsi-mahalanobis-explorer/references/`

说明：当前仓库没有发现有效的 `.codex/skills/hsi-mahalanobis-explorer/SKILL.md`。这版系统看起来已经从“一个项目本地 skill 文件”升级成了“多个专职子代理 + Stop hook 自动排队”的结构。可以把它理解为：旧 skill 的总原则仍然存在，但具体执行被拆分给 baseline、search、memory、experiment、review 五类子代理。

## 为什么你没有看到 skill

Codex 的项目本地 skill 通常需要一个明确的入口文件：

```text
.codex/skills/<skill-name>/SKILL.md
```

这个 `SKILL.md` 才是 skill 的主体，里面通常包含 front matter、description、触发条件、工作流规则和引用文件。当前项目虽然保留了：

```text
.codex/skills/hsi-mahalanobis-explorer/
```

但这个目录是空的，没有 `SKILL.md`，`agents/` 和 `references/` 子目录也是空的。所以严格说，当前仓库里没有一个可见、可读、可触发的项目本地 skill 包；你看到的是 skill 迁移或重构后留下的空目录骨架。

现在真正生效的不是 skill 文件，而是两类配置：

- `.codex/agents/*.toml`：定义五个项目子代理。
- `.codex/hooks.json` + `.codex/hooks/hsi_experiment_stop.py`：定义实验结束后的自动 review 排队机制。

因此，“看不到 skill”的原因不是它被隐藏了，而是这个项目目前把原来 skill 的职责拆到了 agent 和 hook 里。空的 `.codex/skills/hsi-mahalanobis-explorer` 目录本身不会提供流程，也不会承载规则。

如果之后想恢复一个真正的 skill，可以重新创建：

```text
.codex/skills/hsi-mahalanobis-explorer/SKILL.md
```

建议让这个 `SKILL.md` 只做总入口：说明何时使用此系统、如何调度五个 agent、外部 wiki 在哪里、hook 如何闭环。具体职责仍然留在 `.codex/agents/*.toml` 中，这样结构更清楚。

## 他们是通过什么连接起来的

这套系统不是通过一个中心 `SKILL.md` 串起来的，而是通过六种“连接件”组成闭环。

### 1. Agent 发现连接

`.codex/agents/*.toml` 是子代理定义文件。每个文件通过这些字段告诉 Codex 这个 agent 是谁、何时适合使用、应该遵守什么规则：

```toml
name = "hsi-experiment"
description = "..."
model_reasoning_effort = "high"
developer_instructions = """
...
"""
nickname_candidates = [...]
```

这些 agent 不是互相 import 的 Python 模块，也不是从 skill 目录自动继承规则；它们是并列的项目 agent 配置。真正的调度通常由主 Codex、用户请求、或者 hook 队列里的 `agent` 字段来决定。

### 2. 共享记忆连接

所有 agent 通过同一个外部 wiki 共享长期状态：

```text
/home/zeke/data/project/hsi_mahalanobis_classification_wiki
```

这个 wiki 是最重要的软连接。`hsi-baseline` 在里面记录正式 baseline，`hsi-search` 和 `hsi-memory` 在里面记录想法、proposal 和负面结果，`hsi-experiment` 用里面的 baseline 做比较，`hsi-review` 用里面的记录判断实验是否可比。

### 3. Git 分支连接

实验通过 Git 分支和 commit 连接到 baseline：

- baseline 来自 main/base commit。
- 每个实验从记录好的 commit 新开分支。
- 实验代码提交在实验分支。
- wiki 更新提交在外部 wiki 仓库。

这让每次实验都能回答三个问题：从哪里开始、改了什么、结果记录在哪里。

### 4. 指标契约连接

五个 agent 都围绕同一套指标契约工作：

- 主指标：Open OA。
- guardrails：close_oa、AUC、known recall、unknown recall。
- 默认矩阵：IP/PU x samples_per_class 10/20。
- 阈值风险：对 label/distribution-dependent 阈值保持警惕。
- proposal fingerprint：用机制字段识别重复实验。

这套契约让 search、memory、experiment、review 说的是同一种实验语言。

### 5. 文件标记连接

`hsi-experiment` 完成、失败、跳过或阻塞时，需要写实验完成标记：

```text
.codex/automation/experiment_done.json
```

这个 JSON 是实验 agent 和 hook 系统之间的机器可读交接单。它通常包含实验分支、状态、summary、wiki_root 和 next_prompt。

### 6. Hook 队列连接

`.codex/hooks.json` 注册 Stop hook。Codex 停止时会运行：

```text
.codex/hooks/hsi_experiment_stop.py
```

这个脚本读取 `.codex/automation/experiment_done.json`，然后在外部 wiki 的运行时队列中写入 review 任务：

```text
/home/zeke/data/project/hsi_mahalanobis_classification_wiki/.queue/pending/*.json
```

队列 JSON 里会写：

```json
{
  "agent": "hsi-review",
  "task": "review_experiment",
  "marker_path": ".codex/automation/experiment_done.json",
  "next_prompt": "..."
}
```

这就是 `hsi-experiment` 和 `hsi-review` 之间最明确的自动连接。默认情况下它只是排队；只有设置 `HSI_HOOK_AUTORUN_CODEX=1` 时，hook 才会尝试自动运行 Codex review。

## 总体目标

这套系统服务于高光谱开集分类实验，核心目标是更可靠地改进 PU/IP 数据集上的 Open OA，同时避免实验不可复现、指标不可比较、重复尝试失败方案、把实验分支互相叠加、以及用有泄漏风险的阈值方法误判结果。

它的基本思想是：

1. 用外部 wiki 保存长期记忆，避免代码分支切换时丢失实验记录。
2. 用一个假设一个分支的方式隔离代码改动。
3. 用 baseline agent 固定正式基线，防止拿不完整或过期 baseline 比较。
4. 用 memory agent 查重、记录指标和负面结果。
5. 用 search agent 从论文和仓库里找可迁移机制，而不是泛泛做文献综述。
6. 用 experiment agent 只实现一个已批准假设，并按 smoke、筛选、完整矩阵逐级评估。
7. 用 review agent 审计结果是否可比、是否泄漏、是否真的提升 Open OA。
8. 用 Stop hook 在实验结束标记出现后，自动把 review 任务写入外部 wiki 队列。

## 外部 Wiki

外部 wiki 路径固定为：

```text
/home/zeke/data/project/hsi_mahalanobis_classification_wiki
```

它承担“实验记忆系统”的角色，和代码仓库分开。这样做的作用是：即使代码仓库切换到不同实验分支，baseline、论文想法、实验结果、负面记录和 review 队列仍然保持可见。

当前子代理约定维护的关键文件包括：

- `baselines.md`：正式 baseline 与 baseline 快照。
- `paper-ideas.md`：从论文和仓库转化来的候选想法。
- `proposals.md`：实验提案和 fingerprint。
- `experiments/index.csv`：实验索引。
- `results/metrics.csv`：统一指标表。
- `negative-results.md`：失败方案和不要重复尝试的理由。
- `active-experiments.md`：正在进行或待处理的实验。
- `hook-queue.md`：给人看的 hook 队列契约。
- `.queue/`：运行时队列文件，不作为 wiki 正文追踪。

## 子代理职责

### hsi-baseline

作用：验证或登记正式 main baseline，保证后续实验有可比较的基准。

关键规则：

- 只处理 baseline 验证和记录。
- 不修改实验模型代码，除非明确是在修复阻塞 baseline 的 bug。
- 把 Open OA 作为主指标。
- 要求完整 main 矩阵：`IndianPines-10`、`IndianPines-20`、`pu-10`、`pu-20`。
- 不使用 checkpoint 顶层分数作为 baseline 指标。
- 只有在命令、seed、commit、输出目录和 guardrails 都记录完整时，才把 baseline 标记为 ready。
- 除非 baseline 缺失、过期或用户明确要求，否则不重跑 main。

它返回的内容包括：baseline 状态、缺失 cell、精确命令和 wiki 更新。

### hsi-search

作用：为 HSI 项目寻找可迁移的新机制，尤其是马氏距离、协方差、方差、不确定性、OOD、异常检测、开集识别、度量学习和 few-shot/prototype 方向。

关键规则：

- 不编辑项目代码。
- 按机制搜索，而不是只搜 hyperspectral imagery。
- 先广泛搜索，再收窄到 HSI。
- 优先 AI 顶会、强期刊和官方 GitHub 仓库。
- 除非能指出证据，否则不声称 SCI Q1。
- 返回 source cards，而不是泛泛的文献综述。

每个 source card 应包含：标题、链接、会议/类型、排名证据、领域、核心机制、涉及统计量、如何映射到本仓库、预期 Open OA 影响、失败判据、实现规模、依赖、证据强度、决策和假设草稿。

### hsi-memory

作用：维护外部 wiki，让实验想法、结果、负面经验和队列状态可搜索、可追踪。

关键规则：

- 使用仓库外 wiki。
- 不编辑模型代码。
- 在批准一个想法前，把它分类为 duplicate、variant、new 或 blocked-by-negative-result。
- 按机制和 fingerprint 比较，不按标题比较。
- 提交 wiki 更新，并报告 wiki commit。

它要求 proposal fingerprint 使用类似格式：

```text
domain=<...>;component=<...>;intervention=<...>;score=<...>;threshold=<...>;eval=IP/PU-s10/s20
```

这个 fingerprint 的作用是把“实验本质”结构化，避免同一个想法换个名字又跑一次。

### hsi-experiment

作用：实现一个已经批准的、分支隔离的 HSI 假设，并运行或排队 Open OA 导向的 IP/PU benchmark。

关键规则：

- 每个假设一个分支。
- 不把新想法叠加在另一个实验分支上。
- 使用外部 wiki 中记录的 main baseline。
- 如果 baseline 缺失或过期，停止并交给 `hsi-baseline`，不要用部分运行结果比较。
- 主优化目标是 Open OA。
- 同时跟踪 `close_oa`、AUC、known recall、unknown recall 作为 guardrails。
- 评估进度为：smoke -> IP-10/PU-10 筛选 -> 完整 IP/PU x 10/20。
- 代码改动必须最小，并局限在声明的机制内。
- 完成、失败、跳过或阻塞时，写入 per-run 的 `COMPLETE.json`/`FAILED.json`，并写入实验级 `.codex/automation/experiment_done.json`。

这个 agent 是唯一默认可以改实验代码的角色，但它的权限被“一个假设、一个分支、最小改动、正式 baseline”严格限制。

### hsi-review

作用：审计实验代码和结果，判断实验是否真的可接受。

关键检查：

- 是否用 Open OA 对比外部 wiki 记录的正式 main baseline。
- 是否错误使用 checkpoint 顶层分数做决策。
- baseline 是否缺失或过期；如果是，返回 blocked 并要求 `hsi-baseline`。
- split、seed、阈值、测试标签、指标计算是否可比。
- 是否存在 threshold leakage。
- 是否使用测试标签或 eval 分布进行方法选择。
- known/unknown recall 是否出现 guardrail collapse。
- 实现是否有风险。
- 是否有 random data fallback。
- unknown-feature diagnostics 是否反向泄漏进方法设计。
- 是否重复已知负面结果。

它会特别标记这些阈值模式为 label/distribution-dependent，除非明确声明为 oracle diagnostics：

```text
youden, f1, fbeta, eer, fpr_at, known_q
```

它还把 `otsu` 视为 transductive，因为它使用 eval score distribution。

最终 verdict 是：

```text
keep, mixed, reject, blocked, stop-family
```

## 自动 Hook 系统

### hooks.json

`.codex/hooks.json` 配置了一个 Stop hook。每当 Codex 停止时，它会运行：

```bash
/usr/bin/python3 "$(git rev-parse --show-toplevel)/.codex/hooks/hsi_experiment_stop.py"
```

状态提示是：

```text
Checking HSI experiment completion marker
```

它的作用是把“实验 agent 已完成”的事件，自动转化成“review agent 待处理任务”。

### hsi_experiment_stop.py

这个脚本检查实验完成标记：

```text
.codex/automation/experiment_done.json
```

如果标记不存在，直接退出，不做任何事。

如果标记存在，脚本会：

1. 读取 `experiment_done.json`。
2. 对标记内容计算 SHA256 hash，避免重复处理同一个完成标记。
3. 根据标记中的 `wiki_root` 或默认规则找到外部 wiki。
4. 在 wiki 下创建运行时队列目录：

```text
.queue/pending
.queue/hook-runs
```

5. 把 review 任务写成一个 JSON 文件，放入 `.queue/pending`。
6. 将已处理 marker hash 写入 `.hook-state.json`。
7. 将 hook 本次输出写入 `.queue/hook-runs/<hash>.json`。
8. 打印类似信息：

```text
HSI_REVIEW_QUEUED path=<queue_path> agent=hsi-review
```

如果设置了环境变量：

```bash
HSI_HOOK_AUTORUN_CODEX=1
```

脚本会尝试自动运行：

```bash
codex exec --sandbox workspace-write --output-last-message <hook-run-output> <next_prompt>
```

否则默认只是排队，不自动执行 review。

这个 hook 的核心作用是形成闭环：实验结束后，不靠人记得手动发起 review，而是自动把 review 任务沉淀到外部 wiki 队列里。

### 它判断的“完成”到底是什么

这里的“完成”不是指实验已经成功、指标已经提升、论文想法已经被证明有效，也不是指完整 IP/PU x 10/20 benchmark 一定全部跑完。

Stop hook 判断的是一个更低层、更机械的事情：

```text
当前实验尝试是否已经写出了实验级完成标记，可以交给 hsi-review 审计。
```

具体判断依据只有这个文件：

```text
.codex/automation/experiment_done.json
```

也就是说，`hsi_experiment_stop.py` 并不会自己去判断：

- Open OA 有没有提升。
- full matrix 有没有全部跑完。
- baseline 是否真的可比。
- 阈值有没有泄漏。
- known/unknown recall 有没有崩。
- 代码改动是否合理。
- wiki 是否已经写完整。

这些都不是 hook 的职责，而是后续 `hsi-review` 和 `hsi-memory` 的职责。

hook 的判断逻辑更像这样：

1. Codex 停止时，运行 Stop hook。
2. hook 查找 `.codex/automation/experiment_done.json`。
3. 如果没有这个文件，说明当前没有实验完成事件，直接退出。
4. 如果有这个文件，读取其中的 `experiment_branch`、`status`、`summary`、`wiki_root`、`next_prompt` 等信息。
5. 对文件内容算 hash，检查这个 marker 是否已经处理过。
6. 如果是新的 marker，就向外部 wiki 的 `.queue/pending/` 写入一个 `hsi-review` 任务。

所以这里的“完成”更准确地说是：

```text
实验 agent 宣告：这个实验尝试已经进入终止/交接状态。
```

这个终止状态可以是多种情况，不一定是成功：

- `done` / `complete`：实验流程完成，可以审计结果。
- `failed`：实验失败，但失败原因需要记录和审计。
- `skipped`：某些运行被跳过，需要审计跳过理由是否成立。
- `blocked`：实验被阻塞，需要审计阻塞原因和下一步。

因此，`experiment_done.json` 的本质不是“胜利旗帜”，而是“交接单”。它告诉系统：这次实验尝试已经不应该继续悄悄往下做了，应该进入 review 阶段。

真正的质量判断发生在后面：

| 阶段 | 判断什么 |
| --- | --- |
| Stop hook | 是否出现新的 `experiment_done.json`，是否需要排队 review |
| `hsi-review` | 实验结果是否可信、可比、无泄漏，verdict 是 keep/mixed/reject/blocked/stop-family |
| `hsi-memory` | 是否把结果、指标、负面经验和后续建议写回外部 wiki |

## 端到端工作流程

```mermaid
flowchart TD
    User[用户请求] --> Orchestrator[主 Codex 调度]

    subgraph CodeRepo["代码仓库: hsi_mahalanobis_classification"]
        Agents[".codex/agents/*.toml"]
        BaselineAgent[hsi-baseline]
        SearchAgent[hsi-search]
        MemoryAgent[hsi-memory]
        ExperimentAgent[hsi-experiment]
        ReviewAgent[hsi-review]
        HookConfig[".codex/hooks.json"]
        HookScript[".codex/hooks/hsi_experiment_stop.py"]
        Marker[".codex/automation/experiment_done.json"]
        Branches[Git 分支与实验 commit]
        EmptySkill["空 skill 目录: .codex/skills/hsi-mahalanobis-explorer"]
    end

    subgraph ExternalWiki["外部 wiki: hsi_mahalanobis_classification_wiki"]
        Baselines["baselines.md"]
        Ideas["paper-ideas.md / proposals.md"]
        Metrics["results/metrics.csv"]
        Experiments["experiments/index.csv / active-experiments.md"]
        Negative["negative-results.md"]
        Queue[".queue/pending/*.json"]
        HookState[".hook-state.json / .queue/hook-runs"]
    end

    Orchestrator --> Agents
    Agents --> BaselineAgent
    Agents --> SearchAgent
    Agents --> MemoryAgent
    Agents --> ExperimentAgent
    Agents --> ReviewAgent
    EmptySkill -. 缺少 SKILL.md 不参与调度 .-> Orchestrator

    BaselineAgent <--> Baselines
    SearchAgent --> Ideas
    MemoryAgent <--> Ideas
    MemoryAgent <--> Metrics
    MemoryAgent <--> Experiments
    MemoryAgent <--> Negative
    ExperimentAgent --> Branches
    ExperimentAgent --> Marker
    ExperimentAgent <--> Baselines
    ExperimentAgent --> Metrics

    Marker --> HookScript
    HookConfig --> HookScript
    HookScript --> Queue
    HookScript --> HookState
    Queue --> ReviewAgent
    ReviewAgent <--> Baselines
    ReviewAgent <--> Metrics
    ReviewAgent <--> Negative
    ReviewAgent --> MemoryAgent

    MemoryAgent --> Orchestrator
    ReviewAgent --> Orchestrator
```

图里的关键点：

- `.codex/skills/hsi-mahalanobis-explorer` 只是空目录，因为缺少 `SKILL.md`，所以不承担实际调度。
- `.codex/agents/*.toml` 定义了五个并列子代理，它们通过主 Codex 调度、用户请求、wiki 状态和 hook 队列协作。
- 外部 wiki 是长期状态中心；它比代码仓库分支更稳定。
- `.codex/automation/experiment_done.json` 是实验完成后的事件标记。
- Stop hook 把这个事件标记转换成 `.queue/pending/*.json` 中的 review 任务。
- `hsi-review` 审计后再把结论交给 `hsi-memory` 写回 wiki，形成闭环。

### 1. 启动检查

主代理先确认代码仓库和外部 wiki 的状态：

```bash
REPO_ROOT="$(git rev-parse --show-toplevel)"
WIKI_ROOT="$(dirname "$REPO_ROOT")/$(basename "$REPO_ROOT")_wiki"
git status --short --branch
git rev-parse --abbrev-ref HEAD
git rev-parse HEAD
git -C "$WIKI_ROOT" status --short --branch
```

作用：确认当前分支、当前 commit、工作区是否干净，以及外部 wiki 是否存在且可提交。

### 2. 查记忆和查重

由 `hsi-memory` 检查外部 wiki：

- 当前 baseline 是否 ready。
- 新想法是否 duplicate。
- 是否只是旧想法的 variant。
- 是否命中 `negative-results.md` 中的失败族。
- 是否需要新 proposal fingerprint。

作用：减少重复实验，避免把已经失败的路线重新跑一遍。

### 3. 搜索候选机制

如果需要新想法，由 `hsi-search` 搜索论文和官方仓库。

搜索范围先从通用机制开始，包括：

- Mahalanobis distance
- covariance / precision / shrinkage
- robust covariance
- variance modeling
- uncertainty calibration
- OOD / anomaly detection
- open-set recognition
- metric / prototype / few-shot learning

再收窄到 HSI 场景。

作用：让实验想法来自可解释的机制，而不是凭空调参。

### 4. 确认正式 baseline

由 `hsi-baseline` 检查外部 wiki 中是否已有正式 main baseline。

正式 baseline 至少要覆盖：

| Dataset | samples_per_class |
| --- | --- |
| IndianPines | 10 |
| IndianPines | 20 |
| pu | 10 |
| pu | 20 |

作用：所有实验都要和同一个、完整、可复现的 baseline 比较，主指标是 Open OA。

### 5. 开实验分支

由 `hsi-experiment` 从记录好的 main/base commit 开新分支。

原则：

- 一个假设一个分支。
- 不从别的实验分支继续堆新想法。
- 只实现当前假设。
- 改动尽量局部。

作用：保证每次结果能归因到一个机制，而不是混合多个不清楚的变化。

### 6. 分阶段评估

`hsi-experiment` 按下面顺序跑：

1. smoke：只检查代码是否崩溃，不作为最终指标。
2. IP-10/PU-10 screening：先看小规模关键设置。
3. full matrix：跑完整 IP/PU x 10/20。

记录指标：

- Open OA：主指标。
- close_oa：已知类闭集表现 guardrail。
- AUC：排序质量参考。
- known recall：已知类保留能力。
- unknown recall：未知类拒识能力。
- 阈值方法和值。
- 命令、seed、commit、输出目录。

作用：先低成本排除崩溃和明显失败，再决定是否投入完整矩阵。

### 7. 写完成标记

实验结束时，`hsi-experiment` 写：

```text
.codex/automation/experiment_done.json
```

这个文件需要表达实验分支、状态、摘要、wiki_root，以及可交给 review agent 的 next prompt。

作用：把“实验完成”变成机器可读事件。

### 8. Stop Hook 自动排队

Codex 停止时触发 `hsi_experiment_stop.py`。

脚本看到 `experiment_done.json` 后，把 review 任务写入：

```text
/home/zeke/data/project/hsi_mahalanobis_classification_wiki/.queue/pending/
```

作用：自动把实验送审，避免实验完成后无人检查。

### 9. Review 审计

`hsi-review` 读取实验结果和 marker，对实验做 read-only 审计。

它重点判断：

- 是否真的比正式 baseline 的 Open OA 更好。
- 是否存在阈值泄漏或测试标签泄漏。
- guardrails 是否崩塌。
- 是否使用了不可比较的 split、seed 或数据。
- 是否重复负面结果。
- 是否应该 keep、mixed、reject、blocked 或 stop-family。

作用：防止“看起来变好”的实验混入主线。

### 10. Memory 落库

最后由 `hsi-memory` 把结果写回外部 wiki：

- 更新实验索引。
- 更新 metrics 表。
- 更新 active experiments。
- 写入 negative result 或 follow-up。
- 提交 wiki commit。

作用：让本次实验成为之后所有实验决策的上下文。

## 推荐调用顺序

一个标准实验可以按这个顺序组织：

```text
hsi-memory -> hsi-search -> hsi-memory -> hsi-baseline -> hsi-experiment -> hook queue -> hsi-review -> hsi-memory
```

含义：

1. 先查记忆，避免重复。
2. 再找文献和仓库机制。
3. 再把候选想法结构化成 proposal。
4. 确认 baseline 可比较。
5. 开分支实现一个假设。
6. 实验完成后由 hook 排 review 队列。
7. review 做独立审计。
8. memory 把最终结论沉淀下来。

如果只是补 baseline：

```text
hsi-baseline -> hsi-memory
```

如果只是查论文：

```text
hsi-search -> hsi-memory
```

如果只是审计已有实验：

```text
hsi-review -> hsi-memory
```

## 这套系统解决的问题

### 防止实验漂移

每个假设单独开分支，不能叠在其他实验分支上。这样可以清楚知道是哪一个机制导致了指标变化。

### 防止 baseline 不可比

baseline agent 要求完整 main 矩阵，并记录命令、seed、commit 和输出目录。review agent 又会二次检查 baseline 是否缺失或过期。

### 防止指标幻觉

系统把 Open OA 作为主指标，同时用 close_oa、AUC、known recall、unknown recall 做 guardrails。一个方法不能只提升某个数值，同时让 known 或 unknown recall 严重崩塌。

### 防止阈值泄漏

review agent 会标记 `youden`、`f1`、`fbeta`、`eer`、`fpr_at`、`known_q` 等依赖标签或分布的阈值模式。`otsu` 也会被视为 transductive，因为它使用 eval score distribution。

### 防止重复失败

memory agent 用 fingerprint 和 negative-results 做查重。失败实验要写入负面记录，之后相同机制会被识别出来。

### 防止实验结束后无人复盘

experiment agent 写 `experiment_done.json`，Stop hook 自动创建 `hsi-review` 队列项。这样实验结束和审计之间有机器可读的交接。

## 当前结构和旧版 skill 的关系

旧版文档里描述的是一个集中式 `hsi-mahalanobis-explorer` skill：它把分支协议、wiki 纪律、文献搜索、实验矩阵和最终报告都写在一个 `SKILL.md` 中。

当前仓库保留了 `.codex/skills/hsi-mahalanobis-explorer` 空目录，但没有 `SKILL.md`，所以它不是一个完整的有效 skill。实际结构更像是把这个集中式 skill 拆开：

| 旧版 skill 职责 | 当前承接者 |
| --- | --- |
| 文献/仓库挖掘 | `hsi-search` |
| 外部 wiki 记忆 | `hsi-memory` |
| baseline 管理 | `hsi-baseline` |
| 单假设分支实验 | `hsi-experiment` |
| 结果审计和决策 | `hsi-review` |
| 实验完成后的自动交接 | `hooks.json` + `hsi_experiment_stop.py` |

连接关系也从“一个 skill 统领所有规则”变成了“多个契约共同连接”：

- 人或主 Codex 根据任务选择 agent。
- agent 之间通过外部 wiki 共享状态。
- 实验和 review 通过 `.codex/automation/experiment_done.json` 与 hook 队列连接。
- baseline、proposal、metrics、negative results 通过统一文件和指标契约连接。
- Git 分支和 commit 负责保证每个实验可追溯。

如果之后恢复项目本地 `SKILL.md`，建议让它只承担“总入口”和“流程调度说明”的角色，把具体执行仍然交给这些子代理。这样 skill 不会越来越长，子代理也能保持职责边界清晰。
