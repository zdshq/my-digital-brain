# NJU-ICS2025-PA 运行流程与结构 Mermaid

## 说明

- 这份图按当前仓库的实际主链路来画，不是课本抽象版。
- 重点关注当前最核心的运行组合：`navy-apps -> nanos-lite -> abstract-machine -> NEMU`。
- 代码层面以当前仓库里的 `riscv32-nemu` 路径为主。
- 第 10 节把前面各张图里真正落地的关键函数单独列出来，并补一句“它在这个仓库里具体做什么”。
- 当前 `nanos-lite` 的进程初始化不是只跑 `nterm`，而是：
  - `pcb[0]`: 内核线程 `hello_fun`
  - `pcb[1]`: `/bin/nslider`
  - `pcb[2]`: `/bin/pal`
  - `pcb[3]`: `/bin/bird`
  - `fg_pcb` 初始指向 `pcb[1]`
  - `F1/F2/F3` 可切换前台应用

---

## 1. 全局结构总览

```mermaid
flowchart TD
  Repo["NJU-ICS2025-PA"]

  Repo --> NEMU["nemu<br/>模拟 CPU / 内存 / MMIO / 中断 / 调试器"]
  Repo --> AM["abstract-machine<br/>把硬件能力抽象成 TRM / IOE / CTE / VME"]
  Repo --> NL["nanos-lite<br/>内核初始化 / 调度 / 文件系统 / 装载器 / 系统调用"]
  Repo --> Navy["navy-apps<br/>应用程序 + libc/libos/libndl/libminiSDL + fsimg"]

  subgraph NavyLocal["navy-apps 局部结构"]
    Navy --> NavyApps["apps/ tests/"]
    Navy --> NavyLibs["libs/libos libndl libminiSDL ..."]
    Navy --> NavyFs["fsimg/ -> build/ramdisk.img + ramdisk.h"]
  end

  subgraph NLLocal["nanos-lite 局部结构"]
    NL --> NLMain["main.c"]
    NL --> NLProc["proc.c"]
    NL --> NLLoader["loader.c"]
    NL --> NLFS["fs.c"]
    NL --> NLMM["mm.c"]
    NL --> NLDev["device.c"]
    NL --> NLIrq["irq.c + syscall.c"]
  end

  subgraph AMLocal["abstract-machine 局部结构"]
    AM --> AMTRM["trm.c<br/>启动 main / halt"]
    AM --> AMCTE["cte.c<br/>异常与上下文切换"]
    AM --> AMVME["vme.c<br/>页表与地址空间"]
    AM --> AMIOE["platform/nemu/ioe/*.c<br/>设备寄存器读写"]
  end

  subgraph NEMULocal["nemu 局部结构"]
    NEMU --> Monitor["monitor/<br/>参数解析 / 镜像加载 / SDB"]
    NEMU --> CPU["cpu/<br/>cpu_exec / trace / difftest"]
    NEMU --> ISA["isa/riscv32/<br/>取指 / 译码 / 执行 / CSR / 中断 / MMU"]
    NEMU --> Mem["memory/<br/>vaddr / paddr / pmem"]
    NEMU --> Dev["device/<br/>timer / vga / keyboard / audio / mmio"]
  end

  NavyFs --> NLFS
  NL --> AM
  AM --> NEMU
```

---

## 2. 全局构建与启动链路

> 这里画的是“典型使用流程”，也就是先准备 ramdisk，再启动 `nanos-lite`。

```mermaid
flowchart LR
  U["开发者"] --> U1["在 navy-apps 执行<br/>make ISA=riscv32 ramdisk"]
  U1 --> N1["构建应用与库"]
  N1 --> N2["fsimg/bin/*"]
  N2 --> N3["build/ramdisk.img<br/>build/ramdisk.h"]

  U --> U2["在 nanos-lite 执行<br/>make update"]
  N3 --> U2
  U2 --> L1["建立符号链接<br/>build/ramdisk.img<br/>src/files.h<br/>src/syscall.h"]

  U --> U3["在 nanos-lite 执行<br/>make ARCH=riscv32-nemu run"]
  L1 --> U3
  U3 --> A1["AM Makefile 编译 nanos-lite"]
  A1 --> A2["生成 nanos-lite-riscv32-nemu.elf"]
  A2 --> A3["objcopy -> nanos-lite-riscv32-nemu.bin"]
  A3 --> A4["AM run 调用<br/>make -C nemu run IMG=...bin"]

  A4 --> M1["NEMU am_init_monitor()<br/>当前 ARCH=riscv32-nemu 实际路径"]
  M1 --> M2["init_rand / init_mem / init_isa / load_img / init_device"]
  M2 --> M3["engine_start()"]
  M3 --> M4["cpu_exec(-1)"]
```

---

## 3. 全局运行主线

```mermaid
sequenceDiagram
  participant NEMU as NEMU
  participant AM as AbstractMachine
  participant NL as Nanos-lite
  participant PCB as PCB/Context
  participant APP as Navy App

  NEMU->>AM: 载入镜像后，从 _start 进入 _trm_init()
  AM->>NL: main()
  NL->>NL: init_mm()
  NL->>NL: init_device()
  NL->>NL: init_ramdisk()
  NL->>NL: init_irq()
  NL->>NL: init_fs()
  NL->>PCB: init_proc() 创建 PCB 和上下文
  NL->>AM: yield()
  AM->>NEMU: ecall(a7=-1)
  NEMU->>AM: 按 mtvec 进入陷阱处理
  AM->>NL: do_event(EVENT_YIELD)
  NL->>NL: schedule() 选择当前进程
  NL-->>AM: 返回目标 Context
  AM->>NEMU: __am_switch() + mret
  NEMU->>APP: 从新 PC 恢复执行
```

---

## 4. Nanos-lite 初始化与调度

### 4.1 初始化流程

```mermaid
flowchart TD
  S["nanos-lite/main.c: main()"] --> M1["init_mm()<br/>初始化页分配器 / vme_init"]
  M1 --> M2["init_device()<br/>ioe_init"]
  M2 --> M3["init_ramdisk()<br/>准备镜像访问"]
  M3 --> M4["init_irq()<br/>cte_init(do_event)"]
  M4 --> M5["init_fs()<br/>初始化 file_table 与 fb 大小"]
  M5 --> M6["init_proc()<br/>创建 PCB / 地址空间 / 用户栈"]
  M6 --> M7["yield()<br/>主动触发第一次调度"]
```

### 4.2 当前仓库里的进程布局

```mermaid
flowchart LR
  Boot["boot pcb"] --> Y["yield 后进入 schedule()"]

  subgraph PCBTable["PCB 表"]
    P0["pcb[0]<br/>hello_fun 内核线程"]
    P1["pcb[1]<br/>/bin/nslider"]
    P2["pcb[2]<br/>/bin/pal"]
    P3["pcb[3]<br/>/bin/bird"]
  end

  Y --> S0["current->cp = prev"]
  S0 --> S1{"current == pcb[0] ?"}
  S1 -- 否 --> P0
  S1 -- 是 --> FG["fg_pcb"]
  FG --> P1
  FG --> P2
  FG --> P3

  Key["F1 / F2 / F3"] --> FG
```

### 4.3 调度与异常分发

```mermaid
flowchart TD
  Trap["AM __am_irq_handle(Context)"] --> E1{"mcause / GPR1"}
  E1 -->|ecall 且 a7=-1| Y1["EVENT_YIELD"]
  E1 -->|ecall 且 a7!= -1| S1["EVENT_SYSCALL"]
  E1 -->|timer irq| T1["EVENT_IRQ_TIMER"]

  Y1 --> D["nanos-lite/irq.c do_event()"]
  S1 --> D
  T1 --> D

  D -->|EVENT_YIELD| Sch["schedule(prev)"]
  D -->|EVENT_IRQ_TIMER| Sch
  D -->|EVENT_SYSCALL| Sys["do_syscall(c)"]

  Sch --> Ret["返回新的 Context"]
  Sys --> Ret
```

---

## 5. 系统调用主链路

```mermaid
sequenceDiagram
  participant App as App/libc/NDL/SDL
  participant LibOS as libos::_syscall_
  participant NEMU as NEMU
  participant AM as AM cte
  participant NL as Nanos-lite
  participant FS as fs/mm/loader/device

  App->>LibOS: open/read/write/lseek/brk/gettimeofday/execve
  LibOS->>NEMU: ecall
  NEMU->>AM: isa_raise_intr(11, pc) -> mtvec
  AM->>NL: do_event(EVENT_SYSCALL)
  NL->>NL: do_syscall(c)

  alt 文件类
    NL->>FS: fs_open / fs_read / fs_write / fs_lseek / fs_close
  else 内存类
    NL->>FS: mm_brk()
  else 时间类
    NL->>FS: io_read(AM_TIMER_UPTIME)
  else 程序替换
    NL->>FS: context_uload(current, filename, argv, envp)
    NL->>NL: switch_boot_pcb()
    NL->>NL: yield()
  end

  FS-->>NL: 返回结果
  NL-->>AM: 改写 c->GPRx 或返回新 Context
  AM-->>NEMU: __am_switch + mret
  NEMU-->>App: 回到用户态继续执行
```

### 当前仓库里实际处理的 syscall

```mermaid
flowchart LR
  SYS["do_syscall()"] --> Y["SYS_yield -> yield()"]
  SYS --> E["SYS_exit -> 重新装载 /bin/nterm"]
  SYS --> B["SYS_brk -> mm_brk()"]
  SYS --> O["SYS_open -> fs_open()"]
  SYS --> R["SYS_read -> fs_read()"]
  SYS --> W["SYS_write -> fs_write()"]
  SYS --> L["SYS_lseek -> fs_lseek()"]
  SYS --> C["SYS_close -> fs_close()"]
  SYS --> T["SYS_gettimeofday -> io_read(AM_TIMER_UPTIME)"]
  SYS --> X["SYS_execve -> context_uload() + yield()"]
  SYS --> P["SYS_getpid / SYS_kill -> 返回伪值"]
```

---

## 6. ELF 装载、用户栈与地址空间

```mermaid
flowchart TD
  U0["context_uload(pcb, filename, argv, envp)"] --> U1["protect(&pcb->as)<br/>复制内核页表到用户地址空间"]
  U1 --> U2["为用户栈分配 8 个页框"]
  U2 --> U3["map() 到用户栈虚拟区间"]
  U3 --> U4["constructUserArgs()<br/>倒着压入 argc/argv/envp/字符串"]
  U4 --> L0["loader(pcb, filename)"]

  L0 --> L1["fs_open + fs_read ELF 头"]
  L1 --> L2["检查 magic 与 e_machine"]
  L2 --> L3["读取 Program Header 表"]
  L3 --> L4{"遍历每个 PT_LOAD 段"}
  L4 --> L5["按页对齐计算段覆盖范围"]
  L5 --> L6["new_page(nr_pg)"]
  L6 --> L7["map(as, vaddr_page, phys_page, R/W/X)"]
  L7 --> L8["fs_read 段文件内容到映射后的物理页"]
  L8 --> L9["memset 清零 bss"]
  L9 --> L10["更新 pcb->max_brk"]

  L10 --> U5["ucontext(&pcb->as, kstack, entry)"]
  U5 --> U6["pcb->cp->GPRx = 用户栈顶"]
  U6 --> Ready["PCB 就绪，等待 schedule 切入"]
```

### 虚拟地址到物理地址的落地路径

```mermaid
flowchart LR
  V0["用户代码访存/取指"] --> V1["NEMU vaddr_ifetch / vaddr_read / vaddr_write"]
  V1 --> V2{"satp 是否开启分页"}
  V2 -- 否 --> P0["直接使用虚拟地址作为物理地址"]
  V2 -- 是 --> V3["isa_mmu_translate()<br/>两级页表翻译"]
  V3 --> P1["得到 paddr"]
  P0 --> P2["paddr_read / paddr_write"]
  P1 --> P2
  P2 --> P3{"落在 pmem ?"}
  P3 -- 是 --> PMEM["读写 pmem"]
  P3 -- 否 --> MMIO["转到 mmio_read / mmio_write"]
```

---

## 7. 文件系统与设备链路

### 7.1 文件系统分层

```mermaid
flowchart TD
  A["App"] --> B["libc/libos"]
  B --> C["SYS_open/read/write/lseek/close"]
  C --> D["nanos-lite fs.c"]
  D --> E{"file_table 命中哪类文件"}

  E --> DevFile["设备文件<br/>/dev/events /dev/fb /dev/sb /dev/sbctl /proc/dispinfo"]
  E --> RamFile["普通文件<br/>files.h 中列出的 ramdisk 文件"]

  DevFile --> DevReadWrite["调用 device.c 中的 read/write 函数"]
  RamFile --> RamDisk["ramdisk_read / ramdisk_write"]
```

### 7.2 图形、输入、音频如何一路到底

```mermaid
flowchart LR
  App["App / SDL / NDL"] --> DevOpen["打开 /proc/dispinfo /dev/fb /dev/events /dev/sbctl /dev/sb"]
  DevOpen --> FS["nanos-lite fs.c"]
  FS --> Dev["nanos-lite device.c"]
  Dev --> IO["io_read / io_write(AM_*)"]
  IO --> AMIOE["AM platform/nemu/ioe/*.c"]
  AMIOE --> MMIO["访问 NEMU 设备寄存器/MMIO"]
  MMIO --> Host["宿主 SDL 窗口 / 键盘事件 / 音频缓冲"]
```

### 7.3 输入事件与前台进程切换

```mermaid
sequenceDiagram
  participant Host as 宿主 SDL
  participant NEMU as NEMU keyboard/timer
  participant AM as AM input
  participant NL as nanos-lite events_read
  participant App as 前台 App

  Host->>NEMU: 键盘按下/松开
  NEMU->>AM: KBD_ADDR 可读
  AM->>NL: io_read(AM_INPUT_KEYBRD)
  NL->>NL: events_read()

  alt F1/F2/F3
    NL->>NL: change_fg_pcb(1/2/3)
  else 普通按键
    NL-->>App: 返回 "kd KEY" / "ku KEY"
  end
```

---

## 8. NEMU 局部执行流

### 8.1 NEMU 主循环

```mermaid
flowchart TD
  N0["nemu-main.c: main()"] --> N1["am_init_monitor()<br/>当前 nanos-lite/AM 运行路径"]
  N1 --> N2["init_rand()"]
  N2 --> N3["init_mem()"]
  N3 --> N4["init_isa()"]
  N4 --> N5["load_img()"]
  N5 --> N6["init_device()"]
  N6 --> N7["welcome()"]
  N7 --> N8["engine_start()"]
  N8 --> N9["cpu_exec(-1)"]
```

### 8.2 单条指令的一拍

```mermaid
flowchart TD
  C0["cpu_exec(n)"] --> C1["execute() 循环"]
  C1 --> C2["exec_once(&s, cpu.pc)"]
  C2 --> C3["inst_fetch -> vaddr_ifetch"]
  C3 --> C4["isa_exec_once()"]
  C4 --> C5["decode_exec()<br/>按 INSTPAT 译码并执行"]
  C5 --> C6["更新 s->dnpc / cpu.pc"]
  C6 --> C7["trace_and_difftest()"]
  C7 --> C8["device_update()"]
  C8 --> C9["isa_query_intr()"]
  C9 --> C10{"有中断 ?"}
  C10 -- 否 --> C1
  C10 -- 是 --> C11["cpu.pc = isa_raise_intr(intr, cpu.pc)"]
  C11 --> C1
```

### 8.3 ecall / yield / timer irq 在 NEMU 内部怎么流

```mermaid
flowchart LR
  E0["用户代码执行 ecall"] --> E1["riscv32/inst.c<br/>ecall -> isa_raise_intr(11, pc)"]
  E1 --> E2["保存 mepc / mcause / 更新 mstatus"]
  E2 --> E3["跳到 mtvec"]
  E3 --> E4["AM trap.S -> __am_irq_handle"]

  T0["device_update()/timer"] --> T1["dev_raise_intr() -> cpu.INTR = true"]
  T1 --> T2["isa_query_intr()"]
  T2 --> T3["isa_raise_intr(IRQ_TIMER, cpu.pc)"]
  T3 --> E3
```

---

## 9. 从全局到局部的一句话总结

```mermaid
flowchart LR
  G0["全局：navy-apps 产出应用和 ramdisk"] --> G1["中层：nanos-lite 提供 syscall / fs / loader / schedule"]
  G1 --> G2["抽象层：AM 统一 trap / vme / ioe 接口"]
  G2 --> G3["底层：NEMU 执行指令、翻译地址、模拟设备与中断"]
  G3 --> G4["结果：应用像运行在一台有 OS 的机器上"]
```

---

## 10. 关键函数标注与作用说明

> 这一节不是再列“有哪些文件”，而是把前面各张图真正关键的函数拎出来，并说明它们在**当前这个仓库**里具体负责什么。

### 10.1 Navy Apps / 用户态发起端

- `navy-apps/libs/libos/src/syscall.c:_syscall_()`：用户态系统调用总出口；在 `riscv32` 下把 syscall 号放进 `a7`，参数放进 `a0/a1/a2`，然后执行 `ecall`。
- `navy-apps/libs/libos/src/syscall.c:_open()/_read()/_write()/_lseek()/_close()`：对文件类 syscall 的轻量封装，最后都会落到 `_syscall_()`。
- `navy-apps/libs/libos/src/syscall.c:_sbrk()`：通过 `SYS_brk` 向内核申请扩堆，对接 `nanos-lite/src/mm.c:mm_brk()`。
- `navy-apps/libs/libos/src/syscall.c:_execve()`：请求用新程序替换当前用户程序，对接 `nanos-lite/src/syscall.c:do_syscall()` 里的 `SYS_execve` 分支。
- `navy-apps/libs/libndl/NDL.c:NDL_Init()`：打开 `/dev/events` 和 `/dev/fb`，把输入和帧缓冲设备准备好。
- `navy-apps/libs/libndl/NDL.c:NDL_OpenCanvas()`：读取 `/proc/dispinfo` 获取屏幕宽高，并决定应用画布在屏幕中的位置。
- `navy-apps/libs/libndl/NDL.c:NDL_DrawRect()`：通过 `lseek() + write(/dev/fb)` 把像素写进帧缓冲。
- `navy-apps/libs/libndl/NDL.c:NDL_PollEvent()`：通过读取 `/dev/events` 获取按键事件字符串。

### 10.2 Nanos-lite 初始化与调度

- `nanos-lite/src/main.c:main()`：内核启动入口，按 `init_mm -> init_device -> init_ramdisk -> init_irq -> init_fs -> init_proc -> yield` 的顺序完成初始化。
- `nanos-lite/src/mm.c:init_mm()`：设置空闲物理页起点 `pf`，并在 `HAS_VME` 打开时调用 `vme_init()` 建立内核页表。
- `nanos-lite/src/mm.c:new_page()`：从物理堆里线性分配页框并清零；`loader()`、`mm_brk()`、用户栈建立都依赖它。
- `nanos-lite/src/device.c:init_device()`：调用 `ioe_init()`，把 `nanos-lite` 侧的设备访问接到 AM。
- `nanos-lite/src/ramdisk.c:init_ramdisk()`：记录 ramdisk 起止地址与大小，让后续普通文件访问有基础数据源。
- `nanos-lite/src/irq.c:init_irq()`：调用 `cte_init(do_event)` 注册异常/中断总入口。
- `nanos-lite/src/fs.c:init_fs()`：初始化 `file_table`，并根据 `AM_GPU_CONFIG` 动态设置 `/dev/fb` 的大小。
- `nanos-lite/src/proc.c:init_proc()`：当前仓库实际创建 4 个执行体：`hello_fun`、`/bin/nslider`、`/bin/pal`、`/bin/bird`；并把 `fg_pcb` 初始设为 `pcb[1]`。
- `nanos-lite/src/proc.c:context_kload()`：为 `hello_fun` 这种内核线程创建 `kcontext`。
- `nanos-lite/src/proc.c:switch_boot_pcb()`：把 `current` 暂时切回 `pcb_boot`，让下一次 `schedule()` 能从 boot 上下文切到真正任务。
- `nanos-lite/src/proc.c:hello_fun()`：会不断打印日志并 `yield()` 的内核线程，是当前仓库调度轮换中的一个固定参与者。
- `nanos-lite/src/proc.c:change_fg_pcb()`：把前台进程切成 `pcb[1]/pcb[2]/pcb[3]` 中的一个，供 `F1/F2/F3` 使用。
- `nanos-lite/src/proc.c:schedule()`：保存旧 `Context` 到 `current->cp`，然后在 `pcb[0]` 和 `fg_pcb` 之间切换，返回下一次要恢复的 `Context`。

### 10.3 异常分发与系统调用

- `abstract-machine/am/src/riscv/nemu/cte.c:__am_irq_handle()`：AM 侧 trap 总入口；根据 `mcause` 和 `GPR1(a7)` 把异常识别为 `EVENT_YIELD`、`EVENT_SYSCALL`、`EVENT_IRQ_TIMER` 等。
- `nanos-lite/src/irq.c:do_event()`：Nanos-lite 侧事件分发器；`YIELD/TIMER` 走 `schedule()`，`SYSCALL` 走 `do_syscall()`。
- `abstract-machine/am/src/riscv/nemu/cte.c:yield()`：主动让出 CPU 的统一入口；本质是执行一个 `a7 = -1` 的 `ecall`。
- `nanos-lite/src/syscall.c:do_syscall()`：系统调用总分发函数，负责把 `SYS_open/read/write/lseek/close/brk/gettimeofday/execve/...` 分别转到文件系统、内存管理或装载器。
- `nanos-lite/src/syscall.c:do_syscall()` 里的 `SYS_exit`：当前仓库不是“真正退出进程”，而是重新装载 `/bin/nterm`，再切回 `boot pcb` 并 `yield()`。
- `nanos-lite/src/syscall.c:do_syscall()` 里的 `SYS_execve`：直接用 `context_uload()` 覆盖当前 PCB 的用户程序镜像，而不是创建新 PCB。
- `nanos-lite/src/mm.c:mm_brk()`：处理堆顶增长；按页分配新页框、建立映射，并更新 `current->max_brk`。

### 10.4 装载器、用户栈与地址空间

- `nanos-lite/src/loader.c:context_uload()`：用户程序装载总入口；先 `protect()` 建地址空间，再建用户栈、压参数、调用 `loader()` 读取 ELF，最后用 `ucontext()` 生成用户态上下文。
- `nanos-lite/src/loader.c:constructUserArgs()`：把 `argc/argv/envp` 和字符串内容倒序压到用户栈顶，返回新的用户栈指针。
- `nanos-lite/src/loader.c:loader()`：解析 ELF 头和 Program Header；对每个 `PT_LOAD` 段分配页、做 `map()`、把段内容读入内存，并清零 `bss`，最后更新 `pcb->max_brk`。
- `abstract-machine/am/src/riscv/nemu/vme.c:protect()`：为某个 PCB 新建页目录，并复制内核已有映射，得到用户地址空间骨架。
- `abstract-machine/am/src/riscv/nemu/vme.c:map()`：在 Sv32 两级页表中建立 `va -> pa` 的页表项。
- `nanos-lite/src/loader.c:query_pa()`：查询某个虚拟地址当前已经映射到了哪个物理地址，`loader()` 用它避免重复映射，并拿到真正可写的物理地址。
- `abstract-machine/am/src/riscv/nemu/vme.c:ucontext()`：创建用户态 `Context`，设置入口 `mepc`、内核栈以及 `pdir`。
- `abstract-machine/am/src/riscv/nemu/cte.c:kcontext()`：创建内核线程使用的 `Context`。
- `abstract-machine/am/src/riscv/nemu/vme.c:__am_switch()`：在真正返回用户态/内核态前切换 `satp`，把 CPU 绑定到目标地址空间。

### 10.5 文件系统与设备文件

- `nanos-lite/src/fs.c:fs_open()`：在 `file_table` 中查路径；普通文件会懒绑定到 `ramdisk_read/ramdisk_write`，设备文件则绑定到 `device.c` 里的专用读写函数。
- `nanos-lite/src/fs.c:fs_read()`：依据 `open_offset` 和文件大小裁剪长度，再调用底层 `read` 函数。
- `nanos-lite/src/fs.c:fs_write()`：依据 `open_offset` 和文件大小裁剪长度，再调用底层 `write` 函数。
- `nanos-lite/src/fs.c:fs_lseek()`：更新文件当前偏移，支持 `SEEK_SET/SEEK_CUR/SEEK_END`。
- `nanos-lite/src/device.c:serial_write()`：把输出逐字符写到串口，对应标准输出/标准错误。
- `nanos-lite/src/device.c:events_read()`：从 `AM_INPUT_KEYBRD` 读取按键；如果是 `F1/F2/F3`，会直接调用 `change_fg_pcb()` 切前台，而不是把事件继续交给应用。
- `nanos-lite/src/device.c:dispinfo_read()`：生成 `/proc/dispinfo` 的文本内容，告诉用户态屏幕宽高。
- `nanos-lite/src/device.c:fb_write()`：把对 `/dev/fb` 的写请求转换成 `io_write(AM_GPU_FBDRAW, ...)`。
- `nanos-lite/src/device.c:sbctl_read()/sbctl_write()/sb_write()`：分别负责查询音频缓冲空闲大小、配置音频参数、向音频缓冲写入播放数据。
- `nanos-lite/src/ramdisk.c:ramdisk_read()/ramdisk_write()`：普通文件最终落到这里，从内存中的 ramdisk 镜像读写字节。

### 10.6 AM: Trap / VME / IOE

- `abstract-machine/am/src/platform/nemu/trm.c:_trm_init()`：AM 启动后的 C 入口；直接调用 `nanos-lite` 的 `main()`，返回后再 `halt()`。
- `abstract-machine/am/src/riscv/nemu/cte.c:cte_init()`：把 `mtvec` 指到 AM 的 trap 汇编入口，并注册 C 层 `user_handler`。
- `abstract-machine/am/src/platform/nemu/ioe/ioe.c:ioe_init()`：初始化 GPU、timer、audio，并建立 `ioe_read/ioe_write` 使用的寄存器处理函数查找表。
- `abstract-machine/am/src/platform/nemu/ioe/input.c:__am_input_keybrd()`：从 `KBD_ADDR` 读取键盘扫描码并转成 `AM_INPUT_KEYBRD_T`。
- `abstract-machine/am/src/platform/nemu/ioe/timer.c:__am_timer_uptime()`：从 `RTC_ADDR` 读取当前运行时间，给 `gettimeofday()` 和定时逻辑使用。
- `abstract-machine/am/src/platform/nemu/ioe/gpu.c:__am_gpu_config()`：读取屏幕宽高与显存大小。
- `abstract-machine/am/src/platform/nemu/ioe/gpu.c:__am_gpu_fbdraw()`：把像素块写入 NEMU 帧缓冲，并在需要时触发屏幕同步。

### 10.7 NEMU 启动、执行与中断

- `nemu/src/nemu-main.c:main()`：NEMU 入口；在当前 `riscv32-am_defconfig` 下实际走 `am_init_monitor()`，然后 `engine_start()`。
- `nemu/src/monitor/monitor.c:am_init_monitor()`：当前项目跑 `nanos-lite` 时的 NEMU 初始化总控；依次执行 `init_rand()`、`init_mem()`、`init_isa()`、`load_img()`、`init_device()`。
- `nemu/src/monitor/monitor.c:init_monitor()`：普通交互版 NEMU 的初始化路径；当前 `ARCH=riscv32-nemu` 跑内核时不是主路径，但文档里仍常会看到它。
- `nemu/src/monitor/monitor.c:load_img()`：把二进制镜像拷贝到 `RESET_VECTOR`，供 CPU 从复位地址开始执行。
- `nemu/src/engine/interpreter/init.c:engine_start()`：在 `CONFIG_TARGET_AM` 下直接调用 `cpu_exec(-1)` 持续运行，不进入 `sdb_mainloop()`。
- `nemu/src/cpu/cpu-exec.c:cpu_exec()`：执行器总入口，负责切换 NEMU 状态、计时统计，并调用 `execute()`。
- `nemu/src/cpu/cpu-exec.c:execute()`：逐条执行指令；每轮都会做 `trace_and_difftest()`、`device_update()` 和 `isa_query_intr()`。
- `nemu/src/cpu/cpu-exec.c:exec_once()`：执行单条指令，并准备反汇编/itrace 所需信息。
- `nemu/src/isa/riscv32/inst.c:isa_exec_once()`：先 `inst_fetch()` 取指，再进入 `decode_exec()`。
- `nemu/src/isa/riscv32/inst.c:decode_exec()`：RISC-V 指令译码与执行核心；整数运算、访存、跳转、`ecall`、`mret`、CSR 都在这里真正生效。
- `nemu/src/cpu/cpu-exec.c:trace_and_difftest()`：做 itrace、difftest、ftrace 和 watchpoint 检查。
- `nemu/src/device/device.c:device_update()`：周期性刷新设备，并把宿主 SDL 的键盘/窗口事件喂给 NEMU 设备模型。
- `nemu/src/isa/riscv32/system/intr.c:isa_query_intr()`：检查 `cpu.INTR` 和 `mstatus.MIE`，判断是否应当注入时钟中断。
- `nemu/src/isa/riscv32/system/intr.c:isa_raise_intr()`：保存 `mepc/mcause`、更新 `mstatus`，并返回 `mtvec` 作为 trap 入口。
- `nemu/src/device/timer.c:rtc_io_handler()`：处理对 RTC 寄存器的读取，同时在时间间隔到达时触发 `timer_intr()`。
- `nemu/src/device/timer.c:init_timer()`：注册 RTC 的 MMIO/PIO 区域。
- `nemu/src/device/keyboard.c:send_key()`：把宿主 SDL 键盘事件转换成 NEMU/AM 认识的扫描码，放进键盘队列。
- `nemu/src/device/keyboard.c:init_i8042()`：注册键盘数据端口，使 AM/Nanos-lite 能从 `KBD_ADDR` 读到按键。

### 10.8 访存与 MMU

- `nemu/src/memory/vaddr.c:vaddr_ifetch()`：取指统一入口；必要时先做页表翻译，再转成物理地址读取。
- `nemu/src/memory/vaddr.c:vaddr_read()/vaddr_write()`：数据访存统一入口；决定是直接访存还是先走 MMU。
- `nemu/src/isa/riscv32/system/mmu.c:isa_mmu_check()`：检查 `satp` 是否开启分页，决定 `MMU_DIRECT` 还是 `MMU_TRANSLATE`。
- `nemu/src/isa/riscv32/system/mmu.c:isa_mmu_translate()`：按 Sv32 两级页表把虚拟地址翻译成物理地址。
- `nemu/src/memory/paddr.c:paddr_read()/paddr_write()`：物理地址读写统一入口；命中 `pmem` 就访问内存，否则转到 `mmio_read/mmio_write`。
- `nemu/src/device/io/mmio.c:mmio_read()/mmio_write()`：把设备访问分发到具体的 MMIO 映射区域。

### 10.9 关键源码文件

- `nanos-lite/src/main.c`
- `nanos-lite/src/proc.c`
- `nanos-lite/src/irq.c`
- `nanos-lite/src/syscall.c`
- `nanos-lite/src/loader.c`
- `nanos-lite/src/fs.c`
- `nanos-lite/src/device.c`
- `nanos-lite/src/mm.c`
- `nanos-lite/src/ramdisk.c`
- `abstract-machine/am/src/platform/nemu/trm.c`
- `abstract-machine/am/src/riscv/nemu/cte.c`
- `abstract-machine/am/src/riscv/nemu/vme.c`
- `abstract-machine/am/src/platform/nemu/ioe/*.c`
- `nemu/src/monitor/monitor.c`
- `nemu/src/engine/interpreter/init.c`
- `nemu/src/cpu/cpu-exec.c`
- `nemu/src/isa/riscv32/inst.c`
- `nemu/src/isa/riscv32/system/intr.c`
- `nemu/src/isa/riscv32/system/mmu.c`
- `nemu/src/memory/vaddr.c`
- `nemu/src/memory/paddr.c`
- `nemu/src/device/device.c`
- `nemu/src/device/timer.c`
- `nemu/src/device/keyboard.c`
- `nemu/src/device/io/mmio.c`
- `navy-apps/libs/libos/src/syscall.c`
- `navy-apps/libs/libndl/NDL.c`
