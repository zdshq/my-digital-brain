# Codex 一次 Prompt 从输入到输出的超细时序图

更新时间：2026-03-24

本文目标：

- 只追一件事：用户输入一条 prompt 之后，代码是怎么一路跑到最终输出的
- 主路径以当前更重要的架构为准：
  - `tui_app_server -> app-server -> core`
- 同时补充：
  - `exec` 与这条链路的差异
  - 工具调用 / 审批 / 中断这些分支是插在哪里的

## 1. 先给一句总括

最短主线可以记成：

`用户输入 -> TUI/exec 前端 -> app-server-client -> app-server turn/start -> core submission_loop -> run_sampling_request -> 模型流式输出 -> 工具/审批回环 -> app-server 通知 -> 前端渲染`

## 2. 端到端总时序图

这一张图从“用户按下发送”一直到“前端看到最终输出”。

```mermaid
sequenceDiagram
    participant U as 用户
    participant UI as tui_app_server::App
    participant Sess as AppServerSession
    participant Client as app-server-client
    participant AS as app-server
    participant Proc as codex_message_processor
    participant TM as ThreadManager
    participant CT as CodexThread
    participant Core as core::submission_loop
    participant Task as RegularTask/run_turn
    participant Model as ModelClientSession
    participant Tool as ToolCallRuntime

    Note over U,Tool: 启动阶段通常已完成 thread/start / resume，这里聚焦一次 prompt 提交

    U->>UI: 在终端输入 prompt 并回车
    UI->>UI: 收集文本/图片/上下文
    UI->>Sess: turn_start(...)
    Sess->>Client: request_typed(ClientRequest::TurnStart)
    Client->>AS: 发送 turn/start RPC
    AS->>Proc: turn_start(...)

    Proc->>TM: get_thread(thread_id)
    TM-->>Proc: Arc<CodexThread>

    alt 本轮有 cwd / sandbox / approval / model 等覆盖
        Proc->>CT: submit_with_trace(Op::OverrideTurnContext)
        CT->>Core: Submission 入队
        Core->>Core: handlers::override_turn_context
    end

    Proc->>CT: submit_with_trace(Op::UserInput)
    CT->>Core: Submission 入队
    Proc-->>AS: TurnStartResponse{turn.id,status=InProgress}
    AS-->>Client: typed response
    Client-->>Sess: TurnStartResponse
    Sess-->>UI: turn id

    rect rgb(245,245,245)
        Note over Core,Task: core 内部开始真正执行这一轮 turn
        Core->>Core: submission_loop 匹配到 Op::UserInput
        Core->>Core: handlers::user_input_or_turn
        Core->>Core: Session::new_turn_with_sub_id(...)
        Core->>Core: Session::steer_input(...)

        alt 没有活跃 turn，可直接启动新任务
            Core->>Core: spawn_task(RegularTask)
            Task->>Core: send_event(TurnStarted)
        else 输入并入已有 turn
            Core->>Core: 把输入并入当前 turn
        end

        Task->>Task: run_turn(...)
        Task->>Core: run_sampling_request(...)
        Core->>Core: built_tools(...)
        Core->>Core: build_prompt(...)
        Core->>Tool: ToolCallRuntime::new(...)
        Core->>Model: stream(prompt,...)
    end

    loop 流式接收模型事件
        Model-->>Core: ResponseEvent::OutputItemAdded / OutputTextDelta / OutputItemDone / Completed
        Core->>Core: handle_non_tool_response_item / handle_output_item_done

        alt 产生文本增量
            Core->>AS: 通过 event channel 发 AgentMessageContentDelta
            AS-->>UI: AgentMessageDelta notification
            UI->>UI: chat_widget 增量渲染文本
        else 产生一个 turn item
            Core->>AS: 发送 ItemStarted / ItemCompleted
            AS-->>UI: 对应通知
            UI->>UI: 更新消息、工具块、状态块
        else 模型请求工具
            Core->>Tool: 执行工具调用
            Tool-->>Core: 工具结果(ResponseInputItem)
            Core->>Model: 把工具结果作为后续输入继续采样
        end
    end

    Model-->>Core: ResponseEvent::Completed(token_usage)
    Core->>Core: update_token_usage_info
    Core->>Core: 可选发 TurnDiff
    Core->>Core: send_event(TurnComplete)
    Core->>AS: event channel
    AS-->>UI: TurnCompleted notification
    UI->>UI: 结束 loading，更新状态/用量/turn 完成态
    UI-->>U: 最终看到完整输出
```

## 3. `core` 内部更细的执行图

这一张只展开 `core` 里这一轮 turn 的执行细节。

```mermaid
sequenceDiagram
    participant Submit as CodexThread::submit
    participant SubLoop as submission_loop
    participant Handler as user_input_or_turn
    participant Sess as Session
    participant Task as RegularTask
    participant Turn as TurnContext
    participant Prompt as build_prompt
    participant Router as built_tools
    participant Runtime as ToolCallRuntime
    participant Model as ModelClientSession

    Submit->>SubLoop: Submission{op=UserInput/UserTurn}
    SubLoop->>Handler: 分发
    Handler->>Sess: new_turn_with_sub_id(sub_id, updates)
    Sess-->>Handler: Arc<TurnContext>
    Handler->>Sess: steer_input(items)

    alt steer_input 成功并入已有 turn
        Sess-->>Handler: Ok
    else 没有活跃 turn
        Sess-->>Handler: NoActiveTurn(items)
        Handler->>Sess: refresh_mcp_servers_if_requested
        Handler->>Sess: spawn_task(turn_context, items, RegularTask)
        Sess->>Task: run(...)
        Task->>Sess: send_event(TurnStarted)
    end

    Task->>Sess: run_turn(sess, ctx, input,...)
    Sess->>Router: built_tools(sess, turn_context, input,...)
    Sess->>Prompt: build_prompt(input, router, turn_context,...)
    Sess->>Runtime: ToolCallRuntime::new(...)
    Sess->>Model: stream(prompt,...)

    loop 直到收到 Completed
        Model-->>Sess: ResponseEvent
        alt OutputItemAdded
            Sess->>Sess: handle_non_tool_response_item
            Sess->>Sess: emit_turn_item_started
        else OutputTextDelta
            Sess->>Sess: send_event(AgentMessageContentDelta)
        else OutputItemDone
            Sess->>Sess: handle_output_item_done
            opt 需要工具 future
                Sess->>Runtime: 执行工具
                Runtime-->>Sess: 工具输出
            end
        else Completed
            Sess->>Sess: update_token_usage_info
            Sess->>Sess: send_event(TurnComplete)
        end
    end
```

## 4. 工具调用 / 审批分支插入点

真正容易绕的地方不是主线，而是“模型流里插入工具与审批”的回环。

```mermaid
sequenceDiagram
    participant Model as 模型流
    participant Core as core
    participant Runtime as ToolCallRuntime
    participant AS as app-server
    participant UI as 前端
    participant User as 用户

    Model-->>Core: 输出 tool call
    Core->>Runtime: 根据工具类型执行

    alt 不需要审批
        Runtime-->>Core: 直接返回工具结果
        Core->>Model: 把工具结果继续喂给模型
    else 需要审批
        Runtime->>Core: 触发 ExecApprovalRequest / ApplyPatchApprovalRequest / RequestUserInput
        Core->>AS: event channel
        AS-->>UI: ServerRequest
        UI-->>User: 弹出审批 / 补充输入界面
        User->>UI: 同意 / 拒绝 / 回答
        UI->>AS: response
        AS->>Core: Op::ExecApproval / Op::PatchApproval / Op::UserInputAnswer
        Core->>Runtime: 恢复挂起的工具调用
        Runtime-->>Core: 工具结果
        Core->>Model: 继续后续采样
    end
```

### 这一段的关键理解

- 工具执行不是在模型调用前后“单独跑一下”
- 它是嵌在模型流处理中间的
- 所以一轮 turn 里可能出现：
  - 模型吐一点文本
  - 发一个工具调用
  - 等审批
  - 工具执行
  - 再把结果送回模型
  - 模型继续吐文本

这就是为什么它看起来像“回环”而不是“直线”。

## 5. app-server 怎样把 `core` 事件变成前端通知

这部分是前后端衔接的关键。

```mermaid
sequenceDiagram
    participant Core as core::Session
    participant Thread as CodexThread
    participant Listener as app-server listener task
    participant Bespoke as apply_bespoke_event_handling
    participant UI as TUI/exec 前端

    Core->>Thread: send_event_raw(event)
    Thread-->>Listener: next_event()
    Listener->>Listener: 序列化 legacy codex/event/*
    Listener->>Bespoke: apply_bespoke_event_handling(event,...)

    alt TurnStarted
        Bespoke-->>UI: ServerNotification::TurnStarted
    else AgentMessageContentDelta
        Bespoke-->>UI: ServerNotification::AgentMessageDelta
    else ItemStarted/ItemCompleted
        Bespoke-->>UI: 对应 Item 通知
    else TurnComplete
        Bespoke-->>UI: ServerNotification::TurnCompleted
    else 审批/用户输入请求
        Bespoke-->>UI: ServerRequest
    end
```

### 这里要记住两件事

1. `core` 并不知道 TUI 长什么样，它只发内部 `Event`
2. `app-server` 会把这些内部 `Event` 翻译成 typed notification / request

也就是说：

- `core` 负责业务事实
- `app-server` 负责协议翻译
- 前端负责展示

## 6. TUI 和 `exec` 在这条链路上的差异

主干其实一样，差别主要在前端层。

```mermaid
flowchart LR
    A["用户输入 prompt"] --> B{"前端类型"}
    B -->|tui_app_server| C["ChatWidget / 终端界面渲染"]
    B -->|exec| D["EventProcessor 输出到 stdout / JSONL"]

    C --> E["app-server-client"]
    D --> E
    E --> F["app-server"]
    F --> G["core"]
```

### `tui_app_server`

- 接收通知后会更新聊天窗口
- 会维护 active turn、thread event buffer、状态栏、审批 UI
- 重点是“可视化渲染”

### `exec`

- 接收通知后主要做两件事：
  - 转成可读文本
  - 转成 JSONL
- 重点是“流式输出结果”

所以：

- TUI 是“看界面”
- exec 是“看输出流”
- 但后面的 `app-server -> core` 几乎是一条线

## 7. 关键函数索引

如果你想对着源码跟这张图走，建议按下面顺序看：

### 前端提交

- `codex-rs/tui_app_server/src/app_server_session.rs`
  - `turn_start`
- `codex-rs/exec/src/lib.rs`
  - `run_main`

### app-server RPC 入口

- `codex-rs/app-server/src/codex_message_processor.rs`
  - `turn_start`
  - `ensure_conversation_listener_task`

### core 提交与执行

- `codex-rs/core/src/codex_thread.rs`
  - `submit`
- `codex-rs/core/src/codex.rs`
  - `submission_loop`
  - `user_input_or_turn`
  - `new_turn_with_sub_id`
  - `run_sampling_request`
  - `try_run_sampling_request`

### task 生命周期

- `codex-rs/core/src/tasks/regular.rs`
  - `RegularTask::run`
- `codex-rs/core/src/tasks/mod.rs`
  - `TurnComplete` 发送逻辑

### app-server 事件翻译

- `codex-rs/app-server/src/bespoke_event_handling.rs`
  - `apply_bespoke_event_handling`

## 8. 最容易卡住的几个点

### 8.1 `turn/start` 不等于马上拿到最终输出

`turn/start` 只是在服务层成功启动了这轮任务，并返回一个 `turn.id`。  
真正的输出是后续通过事件流慢慢回来的。

### 8.2 文本输出不是一次性返回的

模型通常是流式输出，所以前端看到的是：

- `TurnStarted`
- 多个 `AgentMessageDelta`
- 若干 item 通知 / 工具请求
- `TurnCompleted`

### 8.3 工具调用会让这条链路回环

模型不是只输出文本，它还可能输出工具调用。  
一旦触发工具调用，整个流程会在：

`模型 -> 工具 -> 模型`

之间往返，直到模型真正完成。

### 8.4 审批不是 UI 自己决定的

UI 只是展示审批请求。  
真正需要审批，是 `core` 在工具执行时根据 sandbox / approval policy 决定的。

## 9. 一句话总结

一次 prompt 的真实执行方式，不是“发请求 -> 收结果”的简单 RPC，而是：

“前端发起一个 turn，`core` 在 turn 内部启动一个可回环的流式任务，模型输出、工具调用、审批请求和最终结果都会变成事件，再经由 `app-server` 持续推回前端。”
