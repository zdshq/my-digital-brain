# CowAgent 项目框架图

## 1. 项目定位

CowAgent 是一个多通道接入的 Agent 系统。

它的核心思路是：

- `channel/` 负责接消息、发消息
- `bridge/` 负责把传统 Bot 体系和 Agent 体系接起来
- `agent/` 负责真正的智能体执行
- `models/` 负责接不同大模型
- `plugins/` 负责事件式扩展
- `~/cow/` 负责工作空间、记忆、知识、技能、目标文件

---

## 2. 总体架构图

```mermaid
flowchart TD
    U[用户 / 群聊 / Web 页面] --> CH[channel/* 消息通道]
    CH --> APP[app.py / ChannelManager]
    APP --> BR[bridge/*]

    BR --> CBR[Bridge<br/>传统 Bot 路由]
    BR --> ABR[AgentBridge<br/>Agent 会话隔离与上下文注入]
    ABR --> AINIT[AgentInitializer<br/>初始化工具/记忆/技能/调度]
    AINIT --> AGENT[agent/protocol/*<br/>Agent / AgentStream / LLMModel]

    AGENT --> TOOLS[agent/tools/*<br/>read/edit/bash/send/browser/scheduler/...]
    AGENT --> MEM[agent/memory/*<br/>长记忆 / 对话持久化 / 检索]
    AGENT --> SK[agent/skills/*<br/>技能加载与提示拼接]
    AGENT --> KNOW[agent/knowledge/*<br/>知识库]
    AGENT --> GOAL[agent/goals/*<br/>月/周/日目标系统]

    AGENT --> MODEL[models/*<br/>OpenAI / Gemini / DeepSeek / Qwen / ...]
    CH --> PLUGINS[plugins/*<br/>事件插件系统]

    MEM --> WS[~/cow 工作空间]
    SK --> WS
    KNOW --> WS
    GOAL --> WS
    TOOLS --> WS
```

---

## 3. 一次请求的处理链路

```mermaid
sequenceDiagram
    participant User as 用户
    participant Channel as channel/*
    participant Bridge as bridge/channel.py
    participant ABridge as bridge/agent_bridge.py
    participant Agent as agent/protocol/agent.py
    participant Tools as agent/tools/*
    participant Model as models/*

    User->>Channel: 发消息
    Channel->>Channel: 解析消息体 / 识别群聊 / 识别发送人
    Channel->>Bridge: build_reply_content(context)
    Bridge->>ABridge: fetch_agent_reply(query, context)
    ABridge->>ABridge: 注入 session_id / user_identity / mentioned_users
    ABridge->>Agent: run_stream()
    Agent->>Agent: 生成 system prompt / 裁剪上下文
    Agent->>Tools: 按需调用工具
    Tools-->>Agent: 返回工具结果
    Agent->>Model: 调用大模型
    Model-->>Agent: 返回推理/回复
    Agent-->>ABridge: 最终回复
    ABridge-->>Channel: Reply
    Channel-->>User: 发回消息
```

---

## 4. 核心目录树

```text
CowAgent/
├── app.py                        # 入口；启动 ChannelManager
├── config.py                     # 配置加载、环境覆盖、用户数据
├── bridge/                       # Bot/Agent 桥接层
│   ├── bridge.py                 # 传统 Bridge
│   ├── agent_bridge.py           # Agent 会话与上下文桥接
│   ├── agent_initializer.py      # 初始化 Agent、工具、记忆、技能、调度
│   ├── context.py                # ContextType / Context
│   └── reply.py                  # Reply / ReplyType
├── channel/                      # 各种输入输出通道
│   ├── channel_factory.py        # 通道工厂
│   ├── chat_channel.py           # 通用聊天通道基类
│   ├── web/                      # Web 控制台
│   ├── feishu/                   # 飞书
│   ├── qq/                       # QQ
│   ├── dingtalk/                 # 钉钉
│   ├── weixin/                   # 微信
│   ├── wechatmp/                 # 公众号
│   ├── wechatcom/                # 企微自建应用
│   └── wecom_bot/                # 企微机器人
├── agent/                        # Agent 核心
│   ├── protocol/                 # Agent 执行协议层
│   │   ├── agent.py              # Agent 主类
│   │   ├── agent_stream.py       # 流式执行、工具循环、上下文裁剪
│   │   ├── models.py             # LLM 请求/响应模型
│   │   └── result.py             # 执行结果结构
│   ├── prompt/                   # System prompt 组装
│   │   ├── builder.py
│   │   └── workspace.py
│   ├── memory/                   # 长期记忆、对话库、向量/关键词检索
│   ├── skills/                   # 技能系统
│   ├── tools/                    # 工具系统
│   │   ├── read/edit/write/bash/send/ls
│   │   ├── browser/web_fetch/web_search/vision
│   │   ├── memory/               # memory_search / memory_get
│   │   ├── scheduler/            # 定时任务系统
│   │   └── goals/                # 目标管理工具 goal_manager
│   ├── knowledge/                # 知识库服务
│   ├── chat/                     # Web/聊天协议封装
│   └── goals/                    # 目标系统底层服务
├── models/                       # 各模型适配层
│   ├── openai/
│   ├── gemini/
│   ├── deepseek/
│   ├── dashscope/
│   ├── minimax/
│   ├── moonshot/
│   ├── zhipuai/
│   └── ...
├── plugins/                      # 插件系统（事件驱动）
│   ├── godcmd/
│   ├── cow_cli/
│   ├── keyword/
│   ├── role/
│   ├── hello/
│   └── ...
├── cli/                          # 命令行工具 cow
├── common/                       # 公共基础设施
├── voice/                        # 语音 ASR/TTS
├── translate/                    # 翻译适配
├── docs/                         # 项目官方文档
└── tests/                        # 测试
```

---

## 5. 关键模块职责

### 5.1 启动层

- `app.py`
  - 读取 `config.json`
  - 解析 `channel_type`
  - 启动多个 channel
  - 负责整体进程生命周期

### 5.2 通道层

- `channel/*`
  - 负责各平台消息协议
  - 统一转成 `Context`
  - 负责把 `Reply` 发回对应平台

### 5.3 桥接层

- `bridge/bridge.py`
  - 老体系的 Bot 路由入口
- `bridge/agent_bridge.py`
  - Agent 模式入口
  - 负责 `session_id`
  - 负责用户身份、群聊上下文、@提及用户注入
  - 负责多会话 Agent 实例管理

### 5.4 Agent 执行层

- `agent/protocol/agent.py`
  - Agent 主类
  - 每轮构造完整 system prompt
- `agent/protocol/agent_stream.py`
  - 推理循环
  - 工具调用
  - 上下文裁剪
  - 防止工具死循环

### 5.5 工具层

- 文件工具：`read / write / edit / bash / send / ls`
- 外部工具：`browser / web_fetch / web_search / vision`
- 记忆工具：`memory_search / memory_get`
- 调度工具：`scheduler`
- 目标工具：`goal_manager`

### 5.6 数据层

- `agent/memory/*`
  - 对话持久化
  - 向量/关键词混合检索
  - 日级摘要
- `~/cow`
  - Agent 工作空间
  - 上下文文件、记忆文件、知识文件、技能文件、目标文件

---

## 6. 当前工作空间结构

这个项目运行时真正依赖的是 `~/cow`，不是仓库目录本身。

```text
~/cow/
├── AGENT.md                      # Agent 身份设定
├── USER.md                       # 单用户静态身份（多人场景不再作为实时身份来源）
├── RULE.md                       # 工作空间规则
├── MEMORY.md                     # 共享长期记忆
├── memory/
│   ├── YYYY-MM-DD.md             # 共享日记忆
│   └── users/
│       └── <user_id>/
│           ├── MEMORY.md         # 用户作用域记忆
│           └── goals/            # 用户目标系统
│               ├── profile.md
│               ├── index.md
│               └── 2026/
│                   └── 04/
│                       ├── month.md
│                       └── weeks/
│                           └── 2026-W15/
│                               ├── week.md
│                               └── days/
│                                   ├── 2026-04-07.md
│                                   ├── 2026-04-08.md
│                                   └── ...
├── knowledge/
├── skills/
└── scheduler/
    └── tasks.json
```

---

## 7. 这次你项目里新增的目标系统落点

```mermaid
flowchart TD
    User[用户说 本月/本周/今天目标] --> Feishu[feishu/web/qq 通道]
    Feishu --> AgentBridge[AgentBridge 注入 user_id]
    AgentBridge --> GoalTool[goal_manager 工具]
    GoalTool --> GoalService[agent/goals/service.py]
    GoalService --> UserGoalDir[~/cow/memory/users/<user_id>/goals/*]
    GoalService --> Scheduler[scheduler/tasks.json]
    Scheduler --> NightCheck[23:00 自动催报]
    Scheduler --> WeekRollup[周汇总]
    Scheduler --> MonthRollup[月汇总]
```

目标系统的职责：

- 每个人独立目标目录
- 按 `月 -> 周 -> 日` 嵌套存放
- 周评估只读“当月目标 + 已过去的周目标”
- 日评估只读“当周目标 + 已过去的日目标”
- 23:00 自动催报当日完成度
- 自动生成周/月汇总

---

## 8. 我自己理解后的主干文件

如果只看最重要的 10 个文件，可以抓这几个：

1. `app.py`
2. `config.py`
3. `channel/channel_factory.py`
4. `channel/chat_channel.py`
5. `channel/feishu/feishu_channel.py`
6. `bridge/agent_bridge.py`
7. `bridge/agent_initializer.py`
8. `agent/protocol/agent.py`
9. `agent/protocol/agent_stream.py`
10. `agent/tools/__init__.py`

如果只看你这次改动相关，再额外加：

11. `agent/goals/service.py`
12. `agent/tools/goals/goal_manager.py`
13. `agent/tools/scheduler/integration.py`
14. `agent/tools/scheduler/task_store.py`

---

## 9. 一句话总结

CowAgent 可以理解成：

**“多通道消息入口 + Bridge 桥接层 + Agent 执行内核 + 工具/记忆/技能/知识/目标系统 + 多模型适配层”**。

其中你这次重点改的是：  
**在原本 Agent 架构之上，叠加了一个按用户隔离的日/周/月目标管理子系统。**

---

## 10. 系统工作流程

这里说的是：**CowAgent 平时整体是怎么工作的**。

### 10.1 启动阶段

1. `app.py` 读取 `config.json`
2. 解析 `channel_type`
3. 创建 `ChannelManager`
4. 启动各个通道线程（`web / qq / feishu / ...`）
5. 加载插件系统
6. 如果是 Agent 模式，则后续请求都会走 AgentBridge

对应源码主入口：

- `app.py`
- `channel/channel_factory.py`

### 10.2 消息进入系统

不同平台的消息先由各自通道接收：

- 飞书：`channel/feishu/`
- Web：`channel/web/`
- QQ：`channel/qq/`
- 微信 / 钉钉 / 企微：各自目录

这些平台消息会被转换成统一的 `Context` 结构，便于后续统一处理。

### 10.3 通用消息处理

`channel/chat_channel.py` 会做这些事情：

1. 判断是不是群聊 / 私聊
2. 判断消息是否满足触发条件
3. 识别 `session_id`
4. 提取发送人身份
5. 把 bot 的 `@` 去掉
6. 触发插件事件
7. 调用 `build_reply_content()`

### 10.4 进入 Bridge

`channel/channel.py` 会决定：

- 如果 `agent=true`：走 `AgentBridge`
- 如果没开 Agent：走旧 Bot 回复逻辑

也就是说，Bridge 是“消息调度总入口”。

### 10.5 AgentBridge 做的事情

`bridge/agent_bridge.py` 负责：

1. 按 `session_id` 找到或创建对应 Agent
2. 注入当前调用人身份
3. 注入群聊里额外被 `@` 的人
4. 初始化目标目录和自动任务
5. 把上下文挂到工具上
6. 调用 `agent.run_stream()`

### 10.6 Agent 执行

`agent/protocol/agent.py` 和 `agent/protocol/agent_stream.py` 会做：

1. 动态拼装 system prompt
2. 读入工作空间上下文文件
3. 把当前用户消息压入上下文
4. 调用大模型
5. 如果模型要用工具，就执行工具
6. 把工具结果再喂回模型
7. 循环直到生成最终回复

### 10.7 数据落盘

执行中可能会写入：

- `~/cow/memory/` 长短期记忆
- `~/cow/knowledge/` 知识库
- `~/cow/memory/users/<user_id>/goals/` 用户目标系统
- `~/cow/scheduler/tasks.json` 定时任务

### 10.8 回复返回用户

最后结果会回到：

`Agent -> AgentBridge -> Channel -> 对应平台用户`

通道层会负责：

- 文本装饰
- 群聊回复格式
- 文件/图片/视频发送
- 平台 API 调用

---

## 11. 我与你进行一次对话的工作流程

这里说的是：**你发一条消息给它时，它内部具体怎么走**。

假设你在飞书群里发：

> `@bot 我本月的目标是学习 LLVM pass 优化`

### 11.1 飞书接收到原始事件

飞书 SDK 或 WebSocket 收到事件后，进入：

- `channel/feishu/feishu_channel.py`

里面会拿到：

- 消息内容
- 发送人 `open_id`
- 群 ID
- `mentions`
- 消息类型

### 11.2 解析发言人和被 @ 的人

飞书通道会：

1. 识别当前是谁发的消息
2. 识别 bot 自己是不是被 `@`
3. 去掉 bot 的 `@`
4. 保留其他被 `@` 的用户
5. 生成统一 `FeishuMessage`

### 11.3 变成统一 Context

这条消息会被组装成一个统一 `Context`，里面通常会带：

- `type=TEXT`
- `content=我本月的目标是学习 LLVM pass 优化`
- `session_id`
- `user_id`
- `caller_name`
- `mentioned_users`
- `channel_type=feishu`

### 11.4 进入 ChatChannel 通用逻辑

`channel/chat_channel.py` 会做：

1. 校验是否需要回复
2. 触发插件的 `ON_RECEIVE_MESSAGE`
3. 生成最终要送进 Agent 的 query

### 11.5 进入 AgentBridge

`bridge/agent_bridge.py` 会做两件关键事情：

1. 识别当前用户身份  
   把你是谁、在哪个群、是否群聊注入进去

2. 如果你消息里还 `@` 了别人  
   会把“当前发言人是谁、额外提到了谁”塞进消息上下文，帮助模型理解“他/这个人”到底指谁

### 11.6 初始化你的目标系统

因为你说的是“本月目标”，Bridge 会顺手确保你的目标目录已经存在：

```text
~/cow/memory/users/<你的open_id>/goals/
├── profile.md
├── index.md
└── 2026/04/
    ├── month.md
    └── weeks/
        └── 2026-W15/
            ├── week.md
            └── days/
                └── 2026-04-13.md
```

同时会保证：

- 23:00 自动催报任务存在
- 周汇总任务存在
- 月汇总任务存在

### 11.7 Agent 开始推理

`agent.run_stream()` 启动后会：

1. 构建 system prompt
2. 把你的消息压入消息历史
3. 调用模型
4. 看模型要不要调用工具

### 11.8 模型决定调用 goal_manager

如果模型判断你说的是“月目标”，它应该调用：

- `goal_manager(action=set_goal, period=month, ...)`

这个工具会把你的自然语言整理成结构化目标内容，再写进你的 `month.md`。

### 11.9 目标文件被更新

`goal_manager` 底层会调用：

- `agent/goals/service.py`

写入内容包括：

- 月目标摘要
- 目标要点
- 当前进度
- 后续待推进项
- 难度评估和节奏评估

### 11.10 模型生成自然语言回复

拿到工具结果后，模型再组织成你能看到的话，比如：

- “已帮你记录本月目标”
- “我拆成了 4 个关键点”
- “当前你的 LLVM 进度已到 mem2reg/GVN 阶段”

### 11.11 飞书发送回复

最后结果会回到飞书通道：

- `channel/feishu/feishu_channel.py`

由它调用飞书 API 把消息回给你。

---

## 12. 用一句话概括“对话一次”的内部路径

你发一条消息时，它内部实际走的是：

**飞书/网页/QQ消息 -> 通道解析 -> 统一 Context -> AgentBridge 注入身份与会话 -> Agent 推理 -> 工具执行 -> 写入记忆/目标/知识 -> 生成回复 -> 通道发回用户**

如果是目标相关消息，还会额外走：

**目标识别 -> `goal_manager` -> 用户专属目标目录 -> 自动调度任务**
