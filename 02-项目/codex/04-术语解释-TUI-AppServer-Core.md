# Codex 术语解释：TUI、tui_app_server、app-server、core

更新时间：2026-03-24

这篇文档专门解释几个最容易混淆的概念：

- `CLI`
- `TUI`
- `tui`
- `tui_app_server`
- `app-server-client`
- `app-server`
- `exec`
- `core`
- `protocol`
- `app-server-protocol`

## 1. 先看总关系图

```mermaid
flowchart LR
    U["你"] --> CLI["cli<br/>总入口"]

    CLI --> TUI["tui<br/>旧版终端界面"]
    CLI --> TUIAS["tui_app_server<br/>新版终端界面"]
    CLI --> EXEC["exec<br/>无界面执行入口"]
    CLI --> ASBIN["app-server<br/>独立服务入口"]

    TUI --> CORE["core<br/>核心 agent 引擎"]

    TUIAS --> ASC["app-server-client"]
    EXEC --> ASC
    ASC --> AS["app-server<br/>服务中枢"]
    ASBIN --> AS
    AS --> CORE

    CORE --> MODEL["模型调用"]
    CORE --> TOOLS["工具调用"]
    CORE --> STATE["状态/线程/rollout"]
```

## 2. 最短定义

### 2.1 `CLI` 是什么

`CLI = Command Line Interface`

就是命令行入口。  
在这个项目里，`cli` 负责：

- 解析命令行参数
- 判断你要走哪种模式
- 分发到 `tui`、`exec`、`app-server`、`mcp-server` 等子命令

你可以把它理解成“总调度台”。

## 3. `TUI` 到底是什么意思

### 3.1 `TUI` 不是图形窗口

`TUI = Text User Interface`

中文可以理解成“文本用户界面”或者“终端界面”。

它的特点是：

- 有界面
- 可以交互
- 但界面画在终端里
- 不是网页
- 不是桌面 GUI 窗口

典型例子：

- `vim`
- `htop`
- `lazygit`

所以你前面问“是不是界面的意思”，答案是：

- 是，它是界面
- 但更准确地说，是“终端里的界面”

### 3.2 这个项目里的 `tui`

在这个仓库里：

- `TUI` 是一个概念
- `tui` 是具体模块名 / crate 名

也就是说：

- `TUI` 是类别
- `codex-rs/tui` 是这个类别的一种实现

## 4. `tui` 和 `tui_app_server` 有什么区别

```mermaid
flowchart TD
    A["用户输入"] --> B{"走哪套终端界面"}
    B -->|旧链路| C["tui"]
    B -->|新链路| D["tui_app_server"]

    C --> E["更直接连到 core"]
    D --> F["先连 app-server"]
    F --> G["再由 app-server 连 core"]
```

### 4.1 `tui`

`tui` 是旧一点的终端界面实现。

它可以理解成：

- 终端前端
- 更直接地连接 `core`
- UI 和底层业务之间距离更短

你可以把它想成“老的直连模式”。

### 4.2 `tui_app_server`

`tui_app_server` 也是终端界面，但它不是直接调 `core`，而是通过 `app-server`。

可以把这个名字拆开看：

- `tui` = 终端界面
- `app_server` = 基于 app-server 通信

所以它的真实意思是：

“一套通过 app-server 协议工作的终端界面实现”

它负责的事情主要是：

- 画终端 UI
- 接用户输入
- 发起 `thread/start`
- 发起 `turn/start`
- 接收服务端事件
- 把事件渲染成聊天记录、工具输出、审批提示

### 4.3 为什么要有 `tui_app_server`

因为这样可以把界面层和核心执行层拆开：

- 前端只管显示和交互
- 服务层负责 RPC、线程、事件
- `core` 只负责真正的 agent 执行

这会让架构更统一，因为：

- `exec` 也能走同一套 `app-server`
- 以后别的客户端也能复用同样的服务层

## 5. `app-server-client` 是什么

`app-server-client` 是前端访问 `app-server` 的客户端封装层。

它的作用不是做业务，而是负责：

- 启动内嵌 app-server
- 建立通信通道
- 发送 typed request
- 接收服务端事件
- 管理生命周期和关闭流程

谁会用它：

- `tui_app_server`
- `exec`

你可以把它理解成：

“前端到 app-server 的通信适配器”

## 6. `app-server` 是什么

### 6.1 直觉理解

`app-server` 可以理解成这个项目里的“后端服务层”。

它位于：

- 前端入口
- 和
- 真正核心执行引擎 `core`

之间。

### 6.2 它主要做什么

它负责：

- 接收外部请求
- 创建或恢复 thread
- 启动 turn
- 管理连接和订阅
- 向前端推送事件
- 把 RPC 请求翻译成 `core::Op`

最关键的请求通常是：

- `thread/start`
- `thread/resume`
- `turn/start`
- `turn/interrupt`

### 6.3 一句话

你可以把 `app-server` 理解成：

“统一的服务中枢”

## 7. `exec` 是什么

`exec` 是另一种入口，但它不是界面，而是无界面执行模式。

它适合：

- 自动化
- 脚本调用
- CI
- 非交互式任务

和 `tui` 的区别：

- `tui` / `tui_app_server`：有终端界面
- `exec`：没有终端界面，直接跑任务并输出结果

在架构上，`exec` 更像：

- “无界面的前端”
- 它同样会通过 `app-server-client -> app-server -> core`

## 8. `core` 是什么

`core` 是整个项目真正的核心引擎。

如果把整个项目比作一台机器：

- `cli` 是开关和模式选择
- `tui` / `exec` 是操作面板
- `app-server` 是中控层
- `core` 就是发动机

`core` 主要负责：

- 管理 thread / session / turn
- 处理用户输入
- 构建 prompt
- 调模型
- 处理工具调用
- 处理审批与打断
- 写 rollout 和状态

无论从哪个入口进来，真正执行任务的最终都会落到 `core`。

## 9. `protocol` 和 `app-server-protocol` 的区别

这两个名字很像，但层次不同。

### 9.1 `protocol`

`protocol` 更偏 `core` 内部协议。

关键对象包括：

- `Op`
- `Event`

你可以理解成：

“core 内部执行系统的语言”

### 9.2 `app-server-protocol`

这是 `app-server` 对外提供的 RPC 协议。

关键对象包括：

- `thread/start`
- `thread/resume`
- `turn/start`
- 各种 request / response / notification

你可以理解成：

“前端和服务层之间的语言”

### 9.3 一句话区分

- `app-server-protocol`：前端和服务层说话
- `protocol`：服务层和 `core` 内部执行系统说话

## 10. 一次请求怎么穿过去

```mermaid
sequenceDiagram
    participant User as 用户
    participant CLI as cli
    participant Front as tui_app_server / exec
    participant Client as app-server-client
    participant AS as app-server
    participant Core as core

    User->>CLI: 输入命令
    CLI->>Front: 选择具体前端模式
    Front->>Client: 发起请求
    Client->>AS: thread/start 或 turn/start
    AS->>Core: 翻译成 core::Op
    Core-->>AS: 返回事件/输出/审批
    AS-->>Client: 推送 notification / request
    Client-->>Front: 事件流
    Front-->>User: 渲染界面或打印结果
```

## 11. 你可以怎么记

如果只记最短版本，可以记成下面这样：

- `cli`：总入口
- `tui`：旧版终端界面
- `tui_app_server`：新版终端界面
- `app-server-client`：前端访问服务的客户端
- `app-server`：服务中枢
- `exec`：无界面前端
- `core`：真正干活的引擎

## 12. 当前项目里的推荐理解顺序

如果以后你再看这套代码，建议按这个顺序理解：

1. 先把 `CLI / TUI / exec / app-server / core` 的层次搞清楚
2. 再看 `tui_app_server` 为什么要通过 `app-server`
3. 再看 `app-server` 如何把请求翻译成 `core::Op`
4. 最后再深入 `core` 的线程、turn、工具、模型执行流程

这样最不容易绕晕。
