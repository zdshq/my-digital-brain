# Codex Skill、Function Calling 与 MCP 工作原理

## 一句话总结

- `skill` 是给模型补充流程规则和领域知识的上下文机制。
- `function calling` 是让模型请求调用某个函数或工具的结构化接口。
- `MCP` 不是单一 JSON 回答格式，而是一套客户端与工具服务之间的标准通信协议。
- 我们项目里让 `planner / task-builder / coder / validator` 输出 JSON，是应用层自己的解析约定，不等于 `skill` 或 `MCP` 本身。

## 先区分三层

### 1. Skill

`skill` 的本质是提示增强。

它负责告诉模型：

- 什么时候应该使用某套流程
- 遇到某类任务时优先做什么
- 有哪些重要边界条件
- 推荐先调用哪些工具

`skill` 本身不是函数，也不是协议。

它不会以“调用命令”的形式进入我们项目代码，而是先被 Codex runtime 读取，然后作为额外上下文提供给模型。

### 2. Function Calling

`function calling` 的本质是结构化工具调用。

典型流程是：

1. 应用把可用函数或工具定义告诉模型
2. 模型返回一个结构化的工具调用请求
3. runtime 执行对应函数
4. runtime 再把执行结果返回给模型
5. 模型继续生成最终回答

这里的关键不是“模型随便输出 JSON”，而是 API 和 runtime 已经约定了工具调用结构。

### 3. MCP

`MCP` 的本质是标准化工具协议。

它不只是定义函数名，而是定义：

- 如何初始化连接
- 如何声明工具列表
- 如何按名字调用工具
- 如何返回结果
- 客户端和服务端之间如何用 JSON 消息来回通信

所以：

- `MCP` 用 JSON
- 但 `MCP` 不等于“一个固定 JSON 回答模板”
- 更准确地说，`MCP` 是一套基于 JSON 的协议

## Skill 是怎么工作的

在 Codex 中，skill 通常来自仓库内或全局 skill 目录里的 `SKILL.md`。

Codex runtime 会先读取：

- `name`
- `description`

用来判断这个 skill 是否应该触发。

一旦触发，`SKILL.md` 正文会作为额外上下文注入模型。

所以 skill 的运行本质是：

- runtime 发现 skill
- runtime 判断是否匹配当前任务
- runtime 把 skill 说明文档注入模型上下文
- 模型按照 skill 建议来思考和决策

注意：

- skill 不会被我们项目里的 Python 代码直接解析
- skill 也不会以“某个固定命令”形式被我们仓库捕获
- skill 影响的是模型决策，而不是本地函数调用分发

## MCP 是怎么工作的

MCP 的核心角色有两个：

- `MCP client`
  一般是 Codex runtime
- `MCP server`
  是我们自己实现的工具服务

两边通过标准协议通信。

在我们的 toy-agent 项目里，本地 MCP server 是：

- `src/toy_agent/mcp_server.py`

项目级 MCP 配置是：

- `.codex/config.toml`

### MCP 典型时序

1. Codex runtime 根据 `.codex/config.toml` 启动 MCP server
2. runtime 发送 `initialize`
3. server 返回初始化结果
4. runtime 发送 `notifications/initialized`
5. runtime 发送 `tools/list`
6. server 返回工具定义
7. 模型决定需要调用哪个工具
8. runtime 发送 `tools/call`
9. server 执行本地逻辑
10. server 返回 tool result
11. runtime 再把工具结果交还模型继续推理

## initialize、tools/list、tools/call 是什么

### initialize

`initialize` 是建立 MCP 会话的第一步。

客户端发：

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "initialize",
  "params": {}
}
```

服务端回：

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "protocolVersion": "2024-11-05",
    "capabilities": {
      "tools": {
        "listChanged": false
      }
    },
    "serverInfo": {
      "name": "toy-agent-mcp",
      "version": "0.1.0"
    }
  }
}
```

它的作用是：

- 确认协议版本
- 告诉 client 这个 server 有哪些能力
- 标识 server 名称和版本

### notifications/initialized

这是初始化后的通知消息，一般不要求返回值。

作用是告诉 server：

- client 已经完成初始化流程
- 后续可以开始正常工具调用

### tools/list

`tools/list` 用来列出当前 server 暴露的工具。

客户端发：

```json
{
  "jsonrpc": "2.0",
  "id": 2,
  "method": "tools/list",
  "params": {}
}
```

服务端回一个工具数组，每个工具通常带有：

- `name`
- `description`
- `inputSchema`

这一步的作用是：

- 让 runtime 知道有哪些工具
- 让模型知道工具名、用途和参数格式

### tools/call

`tools/call` 用来真正执行某个工具。

例如：

```json
{
  "jsonrpc": "2.0",
  "id": 3,
  "method": "tools/call",
  "params": {
    "name": "tool_list",
    "arguments": {
      "roles": ["coder"]
    }
  }
}
```

服务端收到后：

- 找到叫 `tool_list` 的工具
- 校验参数
- 执行本地函数
- 返回结果

返回示例：

```json
{
  "jsonrpc": "2.0",
  "id": 3,
  "result": {
    "content": [
      {
        "type": "text",
        "text": "- read_documents: ...\n- inspect_workspace: ..."
      }
    ],
    "isError": false
  }
}
```

## 在 toy-agent 项目里分别对应什么

### Skill 的位置

- `.agents/skills/toy-agent-workflow/SKILL.md`
- `AGENTS.md`

这两类文件的作用是：

- 告诉 Codex 何时优先使用 `toy_agent` 的能力
- 告诉模型不要自己手搓流程，而应优先走 MCP 工具

它们不直接参与 Python runtime 的函数分发。

### MCP 的位置

- `.codex/config.toml`
- `src/toy_agent/mcp_server.py`

其中：

- `.codex/config.toml` 定义如何启动 MCP server
- `mcp_server.py` 负责解析 `initialize / tools/list / tools/call`

### 应用层 JSON 输出协议的位置

除了 MCP 协议之外，我们项目自己还定义了一层“模型输出 JSON”的约定。

例如：

- planner 输出 plan JSON
- task-builder 输出 task_cards JSON
- coder 输出 commands JSON
- validator 输出 pass/category/details JSON

这部分是我们自己的应用层协议，不是 MCP 协议本身。

它由下面这层负责解析：

- `src/toy_agent/llm.py`

这里的作用是：

- 从模型的 `message.content` 中提取 JSON
- 转成 Python 对象
- 再让上层业务逻辑消费

## 最容易混淆的点

### 误区 1：skill 就是函数调用

不是。

skill 更像“把一套方法论和约束塞进模型脑子里”。

### 误区 2：MCP 就是固定 JSON 输出模板

不是。

MCP 是协议，协议里会有很多 JSON 消息，但它不只是一个模板。

### 误区 3：模型直接向我们项目输出 initialize/tools/list/tools/call

不是。

真正发这些协议消息的是 runtime，不是普通对话里的 `message.content`。

### 误区 4：我们项目里 planner/coder/validator 的 JSON 输出就是 MCP

不是。

它们只是我们自己定义的“结构化业务输出”。

## 最终可记忆版本

- `skill`：告诉模型怎么做
- `function calling`：让模型请求调用某个函数
- `MCP`：让 runtime 按标准协议和工具服务交互
- `业务 JSON 输出`：让我们自己的 runtime 更容易解析模型答案

## 一张简化时序图

```text
用户
  -> Codex runtime
  -> 读取 skill / AGENTS.md
  -> 模型决定要不要用工具
  -> runtime 向 MCP server 发 initialize
  -> runtime 向 MCP server 发 tools/list
  -> 模型选择工具
  -> runtime 发 tools/call
  -> MCP server 执行本地逻辑
  -> 返回 tool result
  -> runtime 把结果交给模型
  -> 模型继续回答
```

