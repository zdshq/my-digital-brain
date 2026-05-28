# NJU-ICS2025-PA pa2 运行流程与结构 Mermaid

## 说明

- 这份笔记只对应当前 `pa2` 分支的真实代码状态。
- 当前仓库虽然同时包含 `abstract-machine`，但默认的本地运行主线是 `nemu` 的 native 路径。
- 图按“先全局、后局部”的顺序组织。
- `GUEST_ISA` 由 `.config` 和 `nemu/Makefile` 共同选择；需要举局部例子时，本文用 `riscv32` 的执行路径说明 `isa_exec_once()` 的形状，其他 ISA 的接入方式相同。

---

## 1. 全局结构总览

```mermaid
flowchart TD
  Repo["NJU-ICS2025-PA 仓库"]

  Repo --> NEMU["nemu<br/>当前 pa2 的主运行体"]
  Repo --> AM["abstract-machine<br/>AM 目标支持与后续实验基础"]

  subgraph NEMULocal["nemu 层次"]
    NEMU --> Monitor["monitor/<br/>参数解析 / 镜像加载 / SDB"]
    NEMU --> Engine["engine/interpreter/<br/>运行模式入口"]
    NEMU --> CPU["cpu/<br/>cpu_exec / trace / difftest / iringbuf"]
    NEMU --> ISA["isa/按配置选择的 ISA<br/>init / reg / inst / system"]
    NEMU --> Mem["memory/<br/>vaddr / paddr / pmem"]
    NEMU --> Dev["device/<br/>MMIO / SDL / timer / VGA / keyboard"]
    NEMU --> Utils["utils/<br/>state / log / timer / disasm"]
  end

  subgraph AMLocal["abstract-machine 层次"]
    AM --> AMCore["am/<br/>TRM / IOE / CTE / VME"]
    AM --> Klib["klib/<br/>基础运行库"]
    AM --> AMScripts["scripts/<br/>不同平台构建规则"]
  end

  Monitor --> CPU
  CPU --> ISA
  ISA --> Mem
  Mem --> Dev
  CPU --> Utils
```

> 当前 `pa2` 分支真正跑起来时，关注重点应该放在 `nemu` 上；`abstract-machine` 在这个分支更多是仓库里的并列组件，而不是默认 native 运行主线的一部分。

---

## 2. 全局构建与启动链路

```mermaid
flowchart LR
  U["开发者"] --> Cfg["make menuconfig / *defconfig<br/>生成 .config 和 include/generated/autoconf.h"]
  Cfg --> M1["nemu/Makefile<br/>提取 CONFIG_ISA / CONFIG_ENGINE"]
  M1 --> M2["合并 src/filelist.mk<br/>和 src/isa/filelist.mk"]
  M2 --> M3["编译公共模块 + 选中的 ISA 目录"]
  M3 --> Bin["build/ISA-nemu-ENGINE"]

  U --> Run["make run IMG=... [ARGS]"]
  Bin --> Run
  Run --> Main["src/nemu-main.c: main(argc, argv)"]
```

`ARGS` 这条线上，当前代码重点支持这些控制项：

- `-b`：batch mode，直接执行 `c`
- `-l FILE`：设置日志文件
- `-d REF_SO` / `-p PORT`：difftest
- `-f ELF` / `-F FILE`：ftrace 所需 ELF 和输出日志
- `IMAGE`：把外部镜像装到 `RESET_VECTOR`

---

## 3. 全局初始化主线

```mermaid
flowchart TD
  A["main(argc, argv)"] --> B{"CONFIG_TARGET_AM ?"}

  B -- 否 --> C["init_monitor(argc, argv)"]
  B -- 是 --> C2["am_init_monitor()"]

  C --> D["parse_args()<br/>解析命令行参数"]
  D --> E["init_rand()"]
  E --> F["init_log()"]
  F --> G["init_mem()"]
  G --> H["init_device() 可选"]
  H --> I["init_isa()<br/>先装载内建镜像并设置 cpu.pc"]
  I --> J["load_img()<br/>若给定 IMG 则覆盖 RESET_VECTOR"]
  J --> K["init_difftest() 可选"]
  K --> L["init_sdb()"]
  L --> M["init_disasm() 可选"]
  M --> N["init_ftrace() 可选"]
  N --> O["welcome()"]
  O --> P["engine_start()"]

  C2 --> E2["init_rand -> init_mem -> init_isa<br/>-> load_img -> init_device -> welcome"]
  E2 --> P
```

这里有两个很容易混淆的点：

- `init_isa()` 已经会把一个内建小镜像写到 `RESET_VECTOR`，并把 `cpu.pc` 设到 reset vector。
- 只有传入外部 `IMAGE` 时，`load_img()` 才会把该镜像覆盖到同一位置；如果没传，就继续跑内建镜像。

---

## 4. 从 `engine_start()` 到 SDB/执行器

```mermaid
flowchart TD
  A["engine_start()"] --> B{"CONFIG_TARGET_AM ?"}

  B -- 是 --> C["cpu_exec(-1)"]
  B -- 否 --> D["sdb_mainloop()"]

  D --> E{"batch mode ?"}
  E -- 是 --> C
  E -- 否 --> F["readline('(nemu) ')"]
  F --> G["strtok 拆分 cmd / args"]
  G --> H{"命令分发"}

  H --> H1["help"]
  H --> H2["c / si -> cpu_exec()"]
  H --> H3["info r / info w"]
  H --> H4["x N EXPR -> paddr_read()"]
  H --> H5["p EXPR -> expr()"]
  H --> H6["w EXPR / d N"]
  H --> H7["q -> NEMU_QUIT"]

  H1 --> F
  H3 --> F
  H4 --> F
  H5 --> F
  H6 --> F
  H2 --> F
```

SDB 这一层可以理解成“执行器的外壳”：

- `c`、`si` 把控制权交给 `cpu_exec()`
- `p`、`x`、`w`、`d` 走的是“调试与观测”支线
- `info r` 读取寄存器，`info w` 读取监视点链表

---

## 5. NEMU 运行状态机

```mermaid
flowchart LR
  S0["NEMU_STOP<br/>初始态"] -->|c / si| S1["NEMU_RUNNING"]
  S1 -->|正常执行完指定步数| S0
  S1 -->|watchpoint 变化| S0
  S1 -->|ebreak / nemu_trap| S2["NEMU_END"]
  S1 -->|invalid instruction| S3["NEMU_ABORT"]
  S1 -->|q / SDL_QUIT| S4["NEMU_QUIT"]
```

`nemu_state` 的初始值就是 `NEMU_STOP`，所以 monitor 起起来以后会先停在命令行，而不是自动跑。

---

## 6. CPU 执行主循环

```mermaid
flowchart TD
  A["cpu_exec(n)"] --> B["根据 n 设置 g_print_step"]
  B --> C{"当前状态是否已结束?"}
  C -- 是 --> Z["直接返回"]
  C -- 否 --> D["nemu_state = NEMU_RUNNING"]
  D --> E["timer_start = get_time()"]
  E --> F["execute(n)"]

  subgraph Loop["execute(n) 内部循环"]
    F --> G["exec_once(&s, cpu.pc)"]
    G --> H["s.pc = cpu.pc<br/>s.snpc = pc"]
    H --> I["isa_exec_once(&s)"]
    I --> J["cpu.pc = s.dnpc"]
    J --> K["生成 ITRACE 文本"]
    K --> L["writeIringbuf(&s) 可选"]
    L --> M["trace_and_difftest(&s, cpu.pc)"]
    M --> N{"nemu_state == RUNNING ?"}
    N -- 是 --> O["device_update() 可选"]
    O --> G
  end

  N -- 否 --> P["跳出循环"]
  P --> Q["timer_end = get_time()"]
  Q --> R["累计 g_timer"]
  R --> S{"结束后的状态"}
  S -->|仍是 RUNNING| T["改回 NEMU_STOP"]
  S -->|END / ABORT / QUIT| U["打印统计信息"]
```

这条链是整个 `pa2` 分支最核心的运行骨架，几乎所有功能都是往这里挂：

- 指令执行挂在 `isa_exec_once()`
- 指令跟踪挂在 `ITRACE`
- 环形缓冲挂在 `IRINGBUF`
- 差分测试挂在 `difftest_step()`
- 函数跟踪挂在 `ftrace_trace()`
- 监视点停机挂在 `trace_and_difftest()` 末尾

### 6.1 执行后处理钩子

```mermaid
flowchart LR
  A["trace_and_difftest()"] --> B["ITRACE_COND 成立则 log_write"]
  B --> C["si 小步执行时 puts(logbuf)"]
  C --> D["difftest_step() 可选"]
  D --> E["ftrace_trace() 可选"]
  E --> F["遍历 watchpoint_head 可选"]
  F --> G{"表达式值变化?"}
  G -- 是 --> H["打印 old/new<br/>nemu_state = NEMU_STOP"]
  G -- 否 --> I["返回"]
```

> 注意一个当前代码里的细节：`w`/`d` 命令和监视点池本身始终存在，但“每条指令后自动检查监视点”这一步是在 `CONFIG_WATCHPOINT` 打开时才真正接入执行环。

---

## 7. 指令、内存与设备访问通路

### 7.1 取指路径

```mermaid
flowchart LR
  A["exec_once()"] --> B["isa_exec_once()"]
  B --> C["inst_fetch(&s->snpc, len)"]
  C --> D["vaddr_ifetch(addr, len)"]
  D --> E["paddr_read(addr, len)"]
  E --> F["pmem_read()<br/>落在 pmem 范围内"]
  E --> G["mmio_read()<br/>落在设备映射区"]
```

### 7.2 读写数据路径

```mermaid
flowchart LR
  A["ISA 执行语义"] --> B["Mr / Mw 宏"]
  B --> C["vaddr_read / vaddr_write"]
  C --> D["paddr_read / paddr_write"]
  D --> E["pmem"]
  D --> F["MMIO"]
  F --> G["map_read / map_write"]
  G --> H["具体设备回调"]
```

这部分体现了当前 `pa2` 的地址模型特点：

- `vaddr_*` 目前基本就是直接转发到 `paddr_*`
- `paddr_*` 负责做边界检查
- 设备访问不是直接写设备模块，而是先通过 `MMIO -> IOMap -> callback`

---

## 8. ISA 层的局部执行流

下面这张图用 `riscv32` 的 `isa_exec_once()` 说明当前执行器是怎么嵌进公共主循环的。

```mermaid
flowchart TD
  A["riscv32: isa_exec_once(s)"] --> B["s->isa.inst = inst_fetch(&s->snpc, 4)"]
  B --> C["decode_exec(s)"]
  C --> D["decode_operand()<br/>拆 rs1 / rs2 / rd / imm"]
  D --> E["INSTPAT 从上到下匹配"]
  E --> F["执行 add/lw/sw/branch/jal/mul/div ..."]
  F --> G["必要时改写 s->dnpc"]
  G --> H["ebreak -> NEMUTRAP(s->pc, a0)"]
  H --> I["无匹配 -> INV(s->pc)"]
  I --> J["R(0) = 0"]
  J --> K["返回 exec_once()"]
```

对这层可以这样理解：

- 公共层只知道“给我执行一条指令”
- 真正的取字段、译码和语义执行，都在 `src/isa/$(GUEST_ISA)/inst.c`
- `NEMUTRAP()` 会把状态置成 `NEMU_END`
- `INV()` 会把状态置成 `NEMU_ABORT`

---

## 9. 表达式求值器 `expr()` 的局部结构

### 9.1 总体流程

```mermaid
flowchart TD
  A["expr(e, &success)"] --> B["make_token(e)<br/>用 regex 逐段切词"]
  B --> C{"全部匹配成功?"}
  C -- 否 --> X["success = false"]
  C -- 是 --> D["一元运算修正<br/>- -> TK_NEGATIVE<br/>* -> TK_DEREF"]
  D --> E["val(0, nr_token - 1, &success)"]
  E --> F["返回表达式值"]
```

### 9.2 递归求值内部

```mermaid
flowchart TD
  A["val(p, q, &success)"] --> B{"p > q ?"}
  B -- 是 --> X["失败"]
  B -- 否 --> C{"p == q ?"}
  C -- 是 --> D["单 token 求值<br/>十进制/十六进制/寄存器"]
  C -- 否 --> E{"外层是一对完整括号?"}
  E -- 是 --> F["递归求 val(p+1, q-1)"]
  E -- 否 --> G{"前缀是负号或解引用?"}
  G -- 是 --> H["递归求子表达式"]
  G -- 否 --> I["扫描主运算符<br/>按括号深度和优先级选 op"]
  I --> J["递归求左右子式"]
  J --> K["计算 + - * / == != &&"]
```

当前这份 `expr.c` 的几个关键特点：

- token 规则支持空格、十进制、十六进制、寄存器、括号、`+ - * / == != &&`
- 寄存器通过 `isa_reg_str2val()` 读取，例如 `$ra`、`$pc`
- 解引用最终会走到 `paddr_read(addr, 4)`
- 代码注释已经说明，当前实现不打算支持“双负号”和“双重解引用”这类更复杂写法

---

## 10. 监视点 `watchpoint` 的结构与运行流

### 10.1 数据结构与生命周期

```mermaid
flowchart TD
  A["init_sdb()"] --> B["init_regex()"]
  A --> C["init_wp_pool()"]
  C --> D["wp_pool[32] 串成 free_ 空闲链"]

  E["命令 w EXPR"] --> F["expr(EXPR) 先求初值"]
  F --> G["new_wp() 从 free_ 取节点"]
  G --> H["写入 expr 和 last_value"]
  H --> I["头插到 watchpoint_head"]

  J["命令 d N"] --> K["free_wp(wp)"]
  K --> L["从 watchpoint_head 摘下"]
  L --> M["挂回 free_ 空闲链"]
```

### 10.2 与执行循环的耦合点

```mermaid
flowchart TD
  A["每执行一条指令后"] --> B["trace_and_difftest()"]
  B --> C["遍历 watchpoint_head"]
  C --> D["expr(wp->expr) 重新求值"]
  D --> E{"new_val != last_value ?"}
  E -- 否 --> F["继续检查下一个"]
  E -- 是 --> G["打印 watchpoint 变化"]
  G --> H["nemu_state = NEMU_STOP"]
  H --> I["更新 last_value"]
```

所以监视点的本质不是“提前拦截写寄存器/写内存”，而是：

- 先把表达式保存起来
- 每条指令执行完后重新计算
- 只要结果变了，就在指令边界上把 NEMU 停住

---

## 11. 当前分支里 `abstract-machine` 和 NEMU 的关系

```mermaid
flowchart LR
  A["同一仓库"] --> B["native NEMU 路径<br/>main -> init_monitor -> sdb/cpu_exec"]
  A --> C["TARGET_AM 路径<br/>main -> am_init_monitor -> cpu_exec(-1)"]

  C --> D["abstract-machine 提供 AM 程序运行环境"]
  B --> E["当前 pa2 文档的主分析对象"]
```

这也是为什么这个 `pa2` 文档会把重点放在 `nemu`：

- 当前真正展开的功能链是 monitor、SDB、表达式求值、监视点、指令执行和内存/MMIO
- `abstract-machine` 在这个分支里更像“仓库中已存在、但不是默认 native 主线入口的配套组件”

---

## 12. 一张图串起当前 pa2 的主链

```mermaid
flowchart TD
  U["用户输入命令"] --> SDB["sdb_mainloop()"]
  SDB -->|c / si| CPU["cpu_exec()"]
  SDB -->|p / x / w / d| Debug["expr() / paddr_read() / watchpoint"]

  CPU --> Exec["exec_once()"]
  Exec --> ISA["isa_exec_once()"]
  ISA --> Fetch["inst_fetch / vaddr_* / paddr_*"]
  Fetch --> PMEM["pmem"]
  Fetch --> MMIO["MMIO / 设备"]

  ISA --> Trace["itrace / iringbuf / difftest / ftrace"]
  Trace --> WP["watchpoint 检查"]
  WP --> State["修改 nemu_state"]
  State --> SDB
```

如果只记一条线，可以记成：

`SDB 命令入口 -> cpu_exec 主循环 -> isa_exec_once 执行单条指令 -> 内存/设备访问 -> trace/watchpoint 收尾 -> 根据 nemu_state 决定继续还是停下`
