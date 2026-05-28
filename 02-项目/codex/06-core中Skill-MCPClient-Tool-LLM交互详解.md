# Core 中 Skill、MCP Client、Tool、LLM 交互详解

更新时间：2026-03-24

本文目标：

1. 详细讲清 `core` 里 skill 是怎么加载和注入的
2. 详细讲清 MCP client 是怎么初始化、刷新、列工具的
3. 详细讲清 tool 是怎么构造成模型可见工具集的
4. 详细讲清最终如何把这些东西带到大模型请求里，并在流式响应中回环执行

这篇文档只聚焦 `codex-rs/core`。

## 1. 总览：四条链路如何汇合

```mermaid
flowchart TD
    A["ThreadManager::spawn_thread_with_source"] --> B["Codex::spawn"]
    B --> C["Session::new"]

    C --> D["SkillsManager::skills_for_config"]
    C --> E["McpManager::effective_servers"]
    C --> F["McpConnectionManager::new"]

    D --> G["TurnContext.turn_skills"]
    F --> H["SessionServices.mcp_connection_manager"]

    I["run_turn"] --> J["识别 skill / plugin / app mentions"]
    J --> K["build_skill_injections"]
    J --> L["maybe_prompt_and_install_mcp_dependencies"]
    I --> M["run_sampling_request"]

    M --> N["built_tools"]
    N --> O["读取 MCP tools"]
    N --> P["按 config/features 组装 ToolRouter"]
    P --> Q["build_prompt"]
    Q --> R["ModelClientSession::stream"]

    R --> S["模型输出文本 / tool call"]
    S --> T["handle_output_item_done"]
    T --> U["ToolCallRuntime"]
    U --> V["shell / mcp / dynamic / web / apply_patch ..."]
    V --> R
```

## 2. 核心对象关系

可以先记住下面这组对象：

```mermaid
classDiagram
    class ThreadManager {
      +start_thread()
      +spawn_thread_with_source()
    }
    class Codex {
      +spawn()
      +submit()
    }
    class Session {
      +new_turn_with_sub_id()
      +refresh_mcp_servers_if_requested()
      +send_event()
    }
    class SessionServices {
      +skills_manager
      +mcp_manager
      +mcp_connection_manager
      +plugins_manager
      +model_client
    }
    class TurnContext {
      +tools_config
      +turn_skills
      +dynamic_tools
      +model_info
    }
    class SkillsManager {
      +skills_for_config()
    }
    class McpManager {
      +effective_servers()
    }
    class McpConnectionManager {
      +new()
      +list_all_tools()
      +call_tool()
    }
    class ToolRouter {
      +from_config()
      +model_visible_specs()
    }
    class ToolCallRuntime {
      +handle_tool_call()
    }
    class ModelClientSession {
      +stream()
    }

    ThreadManager --> Codex
    Codex --> Session
    Session --> SessionServices
    Session --> TurnContext
    SessionServices --> SkillsManager
    SessionServices --> McpManager
    SessionServices --> McpConnectionManager
    SessionServices --> ModelClient
    TurnContext --> ToolRouter
    ToolRouter --> ToolCallRuntime
    Session --> ModelClientSession
```

## 3. Skill 是怎么加载的

### 3.1 Session 启动时先做一次 skill 加载

在 `Codex::spawn_internal(...)` 里，会先调用：

- `skills_manager.skills_for_config(&config)`

这一步的目的不是立刻把 skill 内容塞给模型，而是先把当前 session 能看到的 skill 清单和元数据加载出来。

```mermaid
sequenceDiagram
    participant TM as ThreadManager
    participant Spawn as Codex::spawn_internal
    participant SM as SkillsManager
    participant Loader as skills::loader

    TM->>Spawn: spawn_thread_with_source(...)
    Spawn->>SM: skills_for_config(config)
    SM->>SM: skill_roots_for_config(config)
    SM->>Loader: load_skills_from_roots(roots)
    Loader->>Loader: discover_skills_under_root(...)
    Loader-->>SM: SkillLoadOutcome
    SM->>SM: resolve_disabled_skill_paths
    SM-->>Spawn: SkillLoadOutcome
```

### 3.2 SkillsManager 做的事情

`SkillsManager` 主要做 4 件事：

1. 根据 config 计算 skill roots
2. 从这些 root 发现 `SKILL.md`
3. 应用启用/禁用规则
4. 把结果缓存起来

### 3.3 skill roots 从哪里来

skill roots 并不是只有一个目录，而是多层来源叠加出来的：

```mermaid
flowchart TD
    A["ConfigLayerStack"] --> B["Project config folder/skills"]
    A --> C["User config folder/skills"]
    A --> D["$HOME/.agents/skills"]
    A --> E["system cached skills: $CODEX_HOME/skills/.system"]
    A --> F["/etc/codex/skills"]
    G["PluginsManager.effective_skill_roots()"] --> H["plugin skill roots"]
    I["repo_agents_skill_roots(...)"] --> J["项目根到 cwd 之间的 .agents/skills"]

    B --> Z["最终 roots"]
    C --> Z
    D --> Z
    E --> Z
    F --> Z
    H --> Z
    J --> Z
```

这些 roots 会被去重、排序，然后交给 loader 扫描。

### 3.4 loader 产出什么

loader 的核心产物是 `SkillLoadOutcome`，里面包括：

- `skills`
- `errors`
- `disabled_paths`
- implicit invocation 相关索引

所以它不只是“读到了哪些 skill”，还带着：

- 哪些 skill 加载失败了
- 哪些虽然被发现，但被配置禁用了
- 哪些 skill 支持隐式调用

## 4. Skill 是怎么进入 turn 的

### 4.1 TurnContext 会保存当前 session 的 skill 结果

每次创建 `TurnContext` 时，都会重新拿一次：

- `skills_manager.skills_for_config(&per_turn_config)`

然后放进：

- `turn_context.turn_skills`

这意味着：

- skill 并不是只在 session 启动时静态决定一次
- turn 级 config 变化后，skill 可见性也会跟着更新

```mermaid
flowchart TD
    A["Session::new_turn_with_sub_id"] --> B["build_per_turn_config"]
    B --> C["skills_manager.skills_for_config(&per_turn_config)"]
    C --> D["TurnSkillsContext::new(skills_outcome)"]
    D --> E["TurnContext.turn_skills"]
```

### 4.2 真正把 skill 内容注入模型输入，是在 `run_turn`

`run_turn(...)` 里会做一轮 skill 相关预处理：

1. 从用户输入里找显式 skill mentions
2. 收集 skill 依赖
3. 必要时请求 env var
4. 必要时提示安装缺失的 MCP 依赖
5. 读取 skill 对应 `SKILL.md` 内容
6. 把内容包装成 `ResponseItem`
7. 记录进会话历史

```mermaid
sequenceDiagram
    participant Turn as run_turn
    participant Skills as turn_context.turn_skills
    participant Mention as collect_explicit_skill_mentions
    participant EnvDep as resolve_skill_dependencies_for_turn
    participant McpDep as maybe_prompt_and_install_mcp_dependencies
    participant Inject as build_skill_injections
    participant Sess as Session

    Turn->>Skills: 读取 SkillLoadOutcome
    Turn->>Mention: 从 input 中找显式 skill mentions
    Mention-->>Turn: mentioned_skills
    Turn->>EnvDep: 处理 env_var 依赖
    Turn->>McpDep: 处理 skill 依赖的 MCP servers
    Turn->>Inject: 读取 SKILL.md 内容
    Inject-->>Turn: SkillInjections{items,warnings}
    Turn->>Sess: record_conversation_items(skill_items)
```

### 4.3 重要结论

skill 不是通过 “tools” 暴露给模型的。  
skill 的本质更像：

- 一段额外的高优先级上下文/指令
- 在 turn 开始前被插入到历史里

也就是说：

- skill 更偏“指令注入”
- tool 更偏“能力暴露”

## 5. MCP client 是怎么加载的

### 5.1 MCP 有两层对象

要区分：

- `McpManager`
- `McpConnectionManager`

它们不是一个层次。

### 5.2 `McpManager` 负责“决定有哪些服务器”

`McpManager` 的职责是：

- 从 config + plugin 合并 MCP server 配置
- 决定 effective servers
- 给工具补 plugin provenance

```mermaid
flowchart TD
    A["Config.mcp_servers"] --> D["McpManager::configured_servers"]
    B["PluginsManager.effective_mcp_servers"] --> D
    D --> E["effective_servers(config, auth)"]
    E --> F["必要时附加 codex_apps MCP"]
    F --> G["最终 MCP server map"]
```

### 5.3 `McpConnectionManager` 负责“真正连起来”

真正启动 MCP client 的，是 `McpConnectionManager::new(...)`。

它会：

1. 遍历每个启用的 MCP server
2. 为每个 server 创建 `AsyncManagedClient`
3. 后台并发做握手初始化
4. 发 `McpStartupUpdate` / `McpStartupComplete` 事件
5. 在 ready 后立刻通知 sandbox state

```mermaid
sequenceDiagram
    participant Sess as Session::new
    participant MM as McpManager
    participant MCM as McpConnectionManager
    participant AMC as AsyncManagedClient
    participant RMCP as RmcpClient

    Sess->>MM: effective_servers(config, auth)
    MM-->>Sess: mcp_servers
    Sess->>MCM: new(mcp_servers,...)

    loop 对每个 enabled server
        MCM->>AMC: AsyncManagedClient::new(server,cfg,...)
        AMC->>RMCP: 初始化底层 RMCP client
        RMCP-->>AMC: 握手完成 / 失败
        AMC-->>MCM: ManagedClient or error
    end

    MCM-->>Sess: (manager, cancel_token)
    Sess->>Sess: 用新 manager 替换未初始化占位 manager
```

### 5.4 Session 初始化时的 MCP manager 替换流程

`SessionServices` 一开始会先放一个未初始化的 `McpConnectionManager` 占位对象。  
等真正的 `McpConnectionManager::new(...)` 完成后，再替换进去。

```mermaid
flowchart TD
    A["SessionServices 创建"] --> B["mcp_connection_manager = new_uninitialized(...)"]
    B --> C["Session::new 继续初始化其它服务"]
    C --> D["McpManager::effective_servers(...)"]
    D --> E["McpConnectionManager::new(...)"]
    E --> F["拿到真正 manager"]
    F --> G["写回 services.mcp_connection_manager"]
```

### 5.5 MCP 也会在 turn 开始前刷新

当有待处理的 MCP 刷新配置时，`user_input_or_turn` 在 `spawn_task(...)` 前会调用：

- `refresh_mcp_servers_if_requested(&current_context)`

也就是说，MCP server 配置变化后，不一定要重建整个 session，某些情况下可以在 turn 边界刷新。

## 6. MCP tools 是怎么暴露进 tool 系统的

### 6.1 `built_tools(...)` 是总装配入口

每次真正向模型发请求前，`run_sampling_request(...)` 都会调用：

- `built_tools(...)`

这个函数会把当前 turn 的全部工具来源汇总起来。

```mermaid
flowchart TD
    A["built_tools(...)"] --> B["读取 mcp_connection_manager.list_all_tools()"]
    A --> C["读取 plugins_for_config(...)"]
    A --> D["计算 accessible connectors"]
    A --> E["处理 explicitly enabled connectors"]
    A --> F["筛选 codex_apps MCP tools"]
    A --> G["决定 app tools 是直接暴露还是走 tool_search"]
    B --> H["ToolRouter::from_config(...)"]
    C --> H
    D --> H
    E --> H
    F --> H
    G --> H
```

### 6.2 `McpConnectionManager::list_all_tools()`

`McpConnectionManager` 会把所有 MCP server 的工具聚合起来，返回一个：

- `HashMap<String, ToolInfo>`

其中 key 是 fully-qualified name，例如：

- `mcp__server__tool`

这样后面 tool router 就能把不同 MCP server 的同名工具区分开。

### 6.3 MCP tool 真正注册到 ToolRouter

在 `tools/spec.rs` 的 `build_specs_with_discoverable_tools(...)` 里：

- 如果有 `mcp_tools`
- 就会把每个 MCP tool 转成 `ToolSpec::Function`
- 再把 handler 统一注册成 `McpHandler`

```mermaid
sequenceDiagram
    participant Build as build_specs_with_discoverable_tools
    participant Conv as mcp_tool_to_openai_tool
    participant Router as ToolRegistryBuilder
    participant Handler as McpHandler

    Build->>Build: 遍历 mcp_tools
    Build->>Conv: MCP schema -> OpenAI tool schema
    Conv-->>Build: ToolSpec::Function
    Build->>Router: push_tool_spec(...)
    Build->>Router: register_handler(name, McpHandler)
```

### 6.4 MCP tool 真正被调用时怎么走

当模型发出一个 MCP tool call：

1. `ToolRouter::build_tool_call(...)` 识别出它是 MCP payload
2. `ToolCallRuntime` 调度到 `McpHandler`
3. `McpHandler` 调 `handle_mcp_tool_call(...)`
4. 这里会做审批、记 telemetry、发 begin/end event
5. 最终调用 `Session::call_tool(...)`
6. 再转到 `McpConnectionManager::call_tool(...)`
7. 再到底层 `RmcpClient::call_tool(...)`

```mermaid
sequenceDiagram
    participant Model as 模型
    participant Router as ToolRouter
    participant Runtime as ToolCallRuntime
    participant Handler as McpHandler
    participant McpCall as handle_mcp_tool_call
    participant Sess as Session
    participant MCM as McpConnectionManager
    participant RMCP as RmcpClient

    Model->>Router: 发起 mcp__server__tool call
    Router-->>Runtime: ToolCall{payload=Mcp}
    Runtime->>Handler: dispatch
    Handler->>McpCall: handle_mcp_tool_call(...)
    McpCall->>McpCall: 审批 / 监控 / 事件
    McpCall->>Sess: call_tool(server,tool,args,meta)
    Sess->>MCM: call_tool(...)
    MCM->>RMCP: call_tool(...)
    RMCP-->>MCM: CallToolResult
    MCM-->>Sess: CallToolResult
    Sess-->>McpCall: CallToolResult
    McpCall-->>Runtime: 工具输出
```

## 7. Tool 是怎么构造出来的

### 7.1 ToolRouter 不是只管 MCP

`ToolRouter::from_config(...)` 会把很多来源的工具统一装进来：

- shell / unified_exec
- apply_patch
- plan
- request_user_input
- request_permissions
- web_search
- image_generation
- artifacts
- multi-agent
- MCP tools
- dynamic tools
- app tools / tool_search / tool_suggest

### 7.2 ToolRouter 产出两份东西

它内部会保留：

- `specs`
- `model_visible_specs`

区别是：

- `specs`：完整已注册工具
- `model_visible_specs`：真正要发给模型看的工具清单

这就是为什么某些工具虽然能在 runtime 里被调用，但未必会直接暴露给模型。

### 7.3 dynamic tools 的特殊点

`dynamic_tools` 也会被注册进 router。  
如果某个 dynamic tool 设置了：

- `defer_loading = true`

那么它会：

- 被注册进 runtime
- 但在 `build_prompt(...)` 时从模型可见工具列表里过滤掉

```mermaid
flowchart TD
    A["turn_context.dynamic_tools"] --> B["ToolRouter 注册 dynamic tools"]
    B --> C{"defer_loading?"}
    C -->|false| D["对模型可见"]
    C -->|true| E["runtime 可用，但 build_prompt 时隐藏"]
```

## 8. 最终如何和大模型交互

### 8.1 `run_sampling_request(...)` 是交汇点

skill、MCP、tool 最终都会在这里汇合：

1. `built_tools(...)` 生成 `ToolRouter`
2. `build_prompt(...)` 生成 `Prompt`
3. `ToolCallRuntime::new(...)`
4. `ModelClientSession::stream(prompt, ...)`

```mermaid
sequenceDiagram
    participant Turn as run_turn
    participant Build as built_tools
    participant Router as ToolRouter
    participant Prompt as build_prompt
    participant Runtime as ToolCallRuntime
    participant Model as ModelClientSession

    Turn->>Build: built_tools(sess, turn_context,...)
    Build-->>Turn: Arc<ToolRouter>
    Turn->>Prompt: build_prompt(input, router, turn_context,...)
    Prompt-->>Turn: Prompt
    Turn->>Runtime: ToolCallRuntime::new(router, session, turn_context,...)
    Turn->>Model: stream(prompt, model_info,...)
```

### 8.2 Prompt 里到底有什么

`Prompt` 结构里最关键的字段是：

- `input`
- `tools`
- `parallel_tool_calls`
- `base_instructions`
- `personality`
- `output_schema`

所以发送给模型的不是一段普通字符串，而是：

```mermaid
flowchart LR
    A["历史输入 input"] --> Z["Prompt"]
    B["模型可见工具 tools"] --> Z
    C["基础指令 base_instructions"] --> Z
    D["personality"] --> Z
    E["output_schema"] --> Z
    F["parallel_tool_calls"] --> Z
```

### 8.3 skill 如何影响模型

skill 影响模型的方式是：

- 把 `SKILL.md` 内容变成 `ResponseItem`
- 记录进会话历史
- 这些历史项进入 `Prompt.input`

所以 skill 不是一个单独的模型参数，而是通过：

- `input history`

影响模型。

### 8.4 tool 如何影响模型

tool 影响模型的方式是：

- `build_prompt(...)` 把 `router.model_visible_specs()` 放进 `Prompt.tools`

所以 tool 不是历史文本，而是能力声明。

### 8.5 MCP 如何影响模型

MCP 有两层影响：

1. 它能提供 MCP tools，进入 `Prompt.tools`
2. 它还能提供 MCP resources/resource templates，通过专门工具再被模型读取

## 9. 模型响应后如何回环到工具

这部分是整个系统最关键的闭环。

```mermaid
sequenceDiagram
    participant Model as ModelClientSession
    participant Core as try_run_sampling_request
    participant Runtime as ToolCallRuntime
    participant Router as ToolRouter

    Model-->>Core: ResponseEvent::OutputItemAdded
    Core->>Core: handle_non_tool_response_item

    Model-->>Core: ResponseEvent::OutputTextDelta
    Core->>Core: send_event(AgentMessageContentDelta)

    Model-->>Core: ResponseEvent::OutputItemDone(item)
    Core->>Router: build_tool_call(item)

    alt 这是普通 assistant/item
        Router-->>Core: None
    else 这是 tool call
        Router-->>Core: ToolCall
        Core->>Runtime: handle_tool_call(...)
        Runtime-->>Core: ResponseInputItem
        Core->>Model: 下一轮 sampling 时把工具输出送回去
    end

    Model-->>Core: ResponseEvent::Completed
    Core->>Core: send_event(TurnComplete)
```

### 这里的本质

整个交互不是：

- 先把工具算好，再问模型

而是：

- 先问模型
- 模型中途决定要不要调工具
- 调完工具把结果回送给模型
- 模型继续生成

所以它是一个：

- `模型 -> 工具 -> 模型 -> 工具 -> 模型`

的回环系统。

## 10. 四条链路合并后的最终理解

```mermaid
flowchart TD
    A["Session 启动"] --> B["SkillsManager 加载 skill metadata"]
    A --> C["McpManager 解析 effective MCP servers"]
    A --> D["McpConnectionManager 启动 MCP clients"]

    E["Turn 开始"] --> F["识别输入里的 skill mentions"]
    F --> G["读取 SKILL.md 并注入历史"]
    F --> H["处理 skill 的 env / MCP 依赖"]

    I["run_sampling_request"] --> J["built_tools"]
    J --> K["读取 MCP tools + app tools + dynamic tools + builtin tools"]
    K --> L["ToolRouter"]
    L --> M["build_prompt"]
    G --> M

    M --> N["ModelClientSession::stream"]
    N --> O["模型文本输出"]
    N --> P["模型 tool call"]
    P --> Q["ToolCallRuntime"]
    Q --> R["McpHandler / ShellHandler / ApplyPatchHandler / ..."]
    R --> S["工具结果"]
    S --> N
```

## 11. 一句话总结

如果只用一句话总结：

`skill` 在 `core` 里本质上是“注入到输入历史的指令上下文”，`MCP client` 本质上是“把外部 MCP 服务器接成可调用能力源”，`tool` 本质上是“把内建能力、MCP 能力、动态能力统一注册成模型可见/运行时可调度工具”，而 `run_sampling_request -> build_prompt -> ModelClientSession::stream` 则是把这三者真正带进大模型交互闭环的总入口。

## 12. 推荐源码阅读顺序

如果你要顺着这篇文档看源码，建议按下面顺序：

1. `core/src/skills/manager.rs`
2. `core/src/skills/loader.rs`
3. `core/src/codex.rs`
   - `spawn_internal`
   - `new_turn_with_sub_id`
   - `run_turn`
   - `built_tools`
   - `run_sampling_request`
   - `try_run_sampling_request`
4. `core/src/mcp/mod.rs`
5. `core/src/mcp_connection_manager.rs`
6. `core/src/tools/spec.rs`
7. `core/src/tools/router.rs`
8. `core/src/tools/parallel.rs`
9. `core/src/mcp_tool_call.rs`
