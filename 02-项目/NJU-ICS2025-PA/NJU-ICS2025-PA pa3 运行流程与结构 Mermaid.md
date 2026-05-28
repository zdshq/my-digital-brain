# NJU-ICS2025-PA pa3 运行流程与结构 Mermaid

## 说明

- 这份笔记只对应当前 `pa3` 分支的真实代码状态。
- 图会按“先全局、后局部”的顺序来写。
- 重点主线不是完整多进程操作系统，而是当前已经跑通的这条链：
  `navy-apps -> nanos-lite -> abstract-machine -> NEMU -> 宿主 SDL`
- 当前 `pa3` 分支里，`schedule()`、`new_page()`、`pg_alloc()`、`map()`、`ucontext()`、`kcontext()` 等仍未完成，所以文档不会把后续阶段的完成态强行画进来。

---

## 1. 全局结构总览

```mermaid
flowchart TD
  Repo["NJU-ICS2025-PA 仓库"]

  Repo --> Navy["navy-apps<br/>应用程序、运行库、ramdisk"]
  Repo --> NL["nanos-lite<br/>简化内核"]
  Repo --> AM["abstract-machine<br/>TRM / CTE / IOE / VME 抽象层"]
  Repo --> NEMU["nemu<br/>CPU / 内存 / MMIO / 设备模拟器"]

  subgraph NavyLocal["navy-apps"]
    Navy --> Apps["apps/<br/>如 /bin/nterm"]
    Navy --> LibOS["libs/libos<br/>_syscall_ 封装"]
    Navy --> NDL["libs/libndl<br/>事件/帧缓冲/计时"]
    Navy --> SDL["libs/libminiSDL<br/>更高层图形与输入"]
    Navy --> Ramdisk["build/ramdisk.img<br/>build/ramdisk.h"]
  end

  subgraph NLLocal["nanos-lite"]
    NL --> Main["main.c<br/>初始化入口"]
    NL --> Proc["proc.c<br/>init_proc / schedule"]
    NL --> Loader["loader.c<br/>naive_uload / ELF 装载"]
    NL --> FS["fs.c<br/>统一文件接口"]
    NL --> Dev["device.c<br/>设备文件实现"]
    NL --> IRQ["irq.c + syscall.c<br/>异常分发与系统调用"]
    NL --> MM["mm.c<br/>物理页接口骨架"]
  end

  subgraph AMLocal["abstract-machine"]
    AM --> TRM["trm.c<br/>_trm_init -> main"]
    AM --> CTE["cte.c<br/>trap 解析 / yield"]
    AM --> IOE["platform/nemu/ioe/*.c<br/>设备寄存器抽象"]
    AM --> VME["vme.c<br/>地址空间骨架"]
  end

  subgraph NEMULocal["NEMU"]
    NEMU --> Monitor["monitor.c<br/>init_monitor / load_img"]
    NEMU --> CPU["cpu-exec.c<br/>取指执行主循环"]
    NEMU --> ISA["isa/riscv32/*.c<br/>译码执行 / ecall"]
    NEMU --> Mem["memory/*.c<br/>vaddr / paddr"]
    NEMU --> Device["device/*.c<br/>timer / keyboard / vga"]
  end

  Ramdisk --> FS
  Apps --> LibOS
  LibOS --> NL
  NL --> AM
  AM --> NEMU
```

---

## 2. 全局构建与启动链路

```mermaid
flowchart LR
  U["开发者"] --> U1["在 navy-apps 执行<br/>make ISA=riscv32 ramdisk"]
  U1 --> N1["编译应用和运行库"]
  N1 --> N2["生成 /bin/nterm 等文件"]
  N2 --> N3["生成 build/ramdisk.img<br/>和 build/ramdisk.h"]

  U --> U2["在 nanos-lite 执行<br/>make update"]
  N3 --> U2
  U2 --> L1["链接 ramdisk.img -> build/ramdisk.img"]
  U2 --> L2["链接 ramdisk.h -> src/files.h"]
  U2 --> L3["链接 syscall.h -> src/syscall.h"]

  U --> U3["在 nanos-lite 执行<br/>make ARCH=riscv32-nemu run"]
  L1 --> U3
  U3 --> A1["通过 abstract-machine/Makefile 编译"]
  A1 --> A2["链接 am + klib + nanos-lite"]
  A2 --> A3["生成 nanos-lite-riscv32-nemu.elf"]
  A3 --> A4["调用 NEMU 运行镜像"]

  A4 --> M1["NEMU init_monitor()"]
  M1 --> M2["init_mem / init_device / init_isa / load_img"]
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
  participant Loader as Loader
  participant APP as /bin/nterm
  participant LIB as libos+NDL+SDL

  NEMU->>AM: 载入镜像后从 reset vector 开始执行
  AM->>AM: _trm_init()
  AM->>NL: main()
  NL->>NL: init_mm()
  NL->>NL: init_device()
  NL->>NL: init_ramdisk()
  NL->>NL: init_irq()
  NL->>NL: init_fs()
  NL->>NL: init_proc()
  NL->>Loader: naive_uload(NULL, "/bin/nterm")
  Loader->>Loader: 解析 ELF 并把 PT_LOAD 段拷入 p_vaddr
  Loader->>APP: 直接跳转到 ELF entry
  APP->>LIB: SDL_Init / SDL_SetVideoMode / 读写设备文件
  LIB->>NL: 通过 ecall 发起 syscall
  NL->>AM: 通过 AM 的 trap/ioe 接口访问硬件抽象
  AM->>NEMU: 落到 MMIO / 设备 / 指令执行
```

> 当前 `pa3` 的关键点：`init_proc()` 并没有真正创建可切换的用户上下文，而是直接 `naive_uload("/bin/nterm")`，所以实际主线是“装载后直接跳转执行”。

---

## 4. 全局到局部的分层理解

```mermaid
flowchart LR
  G0["全局输入<br/>应用、库、ramdisk"] --> G1["内核层<br/>nanos-lite 提供 syscall / fs / loader"]
  G1 --> G2["抽象层<br/>AM 提供 trap / ioe / 启动入口"]
  G2 --> G3["执行层<br/>NEMU 负责 CPU / 内存 / 设备"]
  G3 --> G4["宿主表现<br/>SDL 窗口、键盘事件、音频设备"]
```

---

## 5. Nanos-lite 局部结构

### 5.1 模块结构

```mermaid
flowchart TD
  NL["nanos-lite"]

  NL --> Main["main.c"]
  Main --> MM["init_mm()"]
  Main --> Dev["init_device()"]
  Main --> Ramdisk["init_ramdisk()"]
  Main --> IRQ["init_irq()"]
  Main --> FS["init_fs()"]
  Main --> Proc["init_proc()"]

  Proc --> Loader["naive_uload()"]
  IRQ --> Sys["do_syscall()"]
  Sys --> FS
  FS --> DevFile["设备文件"]
  FS --> RamFile["ramdisk 普通文件"]
```

### 5.2 初始化流程

```mermaid
flowchart TD
  S["nanos-lite/main.c: main()"] --> M1["init_mm()<br/>记录空闲物理页起点 pf"]
  M1 --> M2["init_device()<br/>ioe_init()"]
  M2 --> M3["init_ramdisk()<br/>准备 ramdisk 访问"]
  M3 --> M4["init_irq()<br/>cte_init(do_event)"]
  M4 --> M5["init_fs()<br/>根据 GPU 配置设置 /dev/fb 大小"]
  M5 --> M6["init_proc()<br/>switch_boot_pcb()"]
  M6 --> M7["naive_uload(NULL, \"/bin/nterm\")"]
  M7 --> M8["直接进入用户程序入口"]
```

### 5.3 当前分支的进程状态

```mermaid
flowchart TD
  Boot["当前真实状态"] --> B0["只有 pcb_boot 被设为 current"]
  Boot --> B1["init_proc() 直接 naive_uload('/bin/nterm')"]
  Boot --> B2["schedule(prev) 目前返回 NULL"]
  Boot --> B3["不是完整多进程切换模型"]
```

---

## 6. Nanos-lite 的 syscall、文件与设备链路

### 6.1 系统调用主链路

```mermaid
sequenceDiagram
  participant App as App
  participant LibOS as libos::_syscall_
  participant NEMU as NEMU
  participant AM as AM cte
  participant NL as nanos-lite

  App->>LibOS: open/read/write/lseek/gettimeofday/execve
  LibOS->>NEMU: ecall
  NEMU->>NEMU: isa_raise_intr(11, pc)
  NEMU->>AM: 跳到 mtvec
  AM->>AM: __am_irq_handle()
  AM->>NL: do_event(EVENT_SYSCALL)
  NL->>NL: do_syscall(c)
  NL-->>AM: 在 c->GPRx 中写返回值
  AM-->>NEMU: 返回 trap
  NEMU-->>App: 继续执行用户代码
```

### 6.2 当前 `do_syscall()` 的分支

```mermaid
flowchart LR
  SYS["do_syscall()"] --> Y["SYS_yield -> yield()"]
  SYS --> E["SYS_exit -> naive_uload('/bin/nterm')"]
  SYS --> B["SYS_brk -> 直接返回 0"]
  SYS --> O["SYS_open -> fs_open()"]
  SYS --> R["SYS_read -> fs_read()"]
  SYS --> W["SYS_write -> fs_write()"]
  SYS --> L["SYS_lseek -> fs_lseek()"]
  SYS --> C["SYS_close -> fs_close()"]
  SYS --> T["SYS_gettimeofday -> io_read(AM_TIMER_UPTIME)"]
  SYS --> X["SYS_execve -> naive_uload(filename)"]
  SYS --> P["SYS_getpid / SYS_kill -> 返回伪值"]
```

### 6.3 `yield` 在当前分支里的真实行为

```mermaid
flowchart TD
  A["用户或内核调用 yield()"] --> B["AM: li a7,-1 ; ecall"]
  B --> C["NEMU: ecall -> isa_raise_intr(11, pc)"]
  C --> D["AM: __am_irq_handle()"]
  D --> E["识别 GPR1 == -1 -> EVENT_YIELD"]
  E --> F["nanos-lite: do_event(EVENT_YIELD)"]
  F --> G["打印 'yield recognized'"]
  G --> H["返回原 Context"]
```

> 也就是说，当前 `pa3` 里 `yield()` 已经能走通异常链路，但还没有真正切换到其他进程。

### 6.4 文件系统分层

```mermaid
flowchart TD
  A["App"] --> B["libc / libos"]
  B --> C["SYS_open/read/write/lseek/close"]
  C --> D["nanos-lite/fs.c"]
  D --> E{"file_table 命中类型"}

  E --> F["普通文件<br/>来自 files.h / ramdisk"]
  E --> G["设备文件<br/>/dev/events /dev/fb /proc/dispinfo /dev/sbctl /dev/sb"]

  F --> H["ramdisk_read / ramdisk_write"]
  G --> I["device.c 中的 read/write 函数"]
```

### 6.5 图形、输入、时间的一路到底

```mermaid
flowchart LR
  App["nterm / SDL / NDL"] --> S1["open/read/write/lseek"]
  S1 --> FS["nanos-lite fs.c"]
  FS --> DEV["nanos-lite device.c"]
  DEV --> IO["io_read / io_write(AM_*)"]
  IO --> AMIOE["AM platform/nemu/ioe/*.c"]
  AMIOE --> MMIO["NEMU MMIO / 端口映射"]
  MMIO --> Host["宿主 SDL 窗口 / 键盘 / 计时器"]
```

---

## 7. ELF 装载与程序进入

### 7.1 `naive_uload()` 主链路

```mermaid
flowchart TD
  U0["naive_uload(pcb, filename)"] --> L0["loader(pcb, filename)"]
  L0 --> L1["fs_open(filename)"]
  L1 --> L2["fs_read ELF header"]
  L2 --> L3["检查 ELF magic 和 e_machine"]
  L3 --> L4["fs_lseek 到 Program Header 表"]
  L4 --> L5["读取所有 Program Header"]
  L5 --> L6{"遍历每个段"}
  L6 -->|PT_LOAD| L7["fs_lseek 到段偏移"]
  L7 --> L8["fs_read 到 p_vaddr"]
  L8 --> L9["memset 清零 bss 尾部"]
  L9 --> L10["返回 e_entry"]
  L10 --> U1["((void(*)())entry)()"]
```

### 7.2 应用入口如何落到 `main()`

```mermaid
flowchart LR
  E0["ELF entry"] --> E1["libos/crt0.c: call_main()"]
  E1 --> E2["__libc_init_array()"]
  E2 --> E3["main(0, empty, empty)"]
  E3 --> E4["exit(main 返回值)"]
  E4 --> E5["SYS_exit"]
  E5 --> E6["nanos-lite 重新 naive_uload('/bin/nterm')"]
```

> 当前 `naive_uload()` 是“把程序段拷到目标地址后直接跳进去”，没有单独建立用户栈和用户上下文。

---

## 8. nterm 在当前分支里的局部运行流

### 8.1 `nterm` 程序内的主结构

```mermaid
flowchart TD
  N0["nterm main()"] --> N1["SDL_Init(0)"]
  N1 --> N2["加载 BDF 字体"]
  N2 --> N3["SDL_SetVideoMode()"]
  N3 --> N4["new Terminal(W, H)"]
  N4 --> N5{"argc < 2 ?"}
  N5 -- 是 --> N6["builtin_sh_run()"]
  N5 -- 否 --> N7["extern_app_run(argv[1])"]
```

### 8.2 输入链路

```mermaid
sequenceDiagram
  participant Host as 宿主键盘
  participant NEMU as NEMU keyboard
  participant AM as AM input.c
  participant NL as nanos-lite events_read
  participant NDL as NDL_PollEvent
  participant SDL as SDL_PollEvent
  participant NTerm as nterm

  Host->>NEMU: SDL_KEYDOWN / SDL_KEYUP
  NEMU->>NEMU: send_key() 入队
  NTerm->>SDL: SDL_PollEvent()
  SDL->>NDL: NDL_PollEvent()
  NDL->>NL: read('/dev/events')
  NL->>AM: io_read(AM_INPUT_KEYBRD)
  AM->>NEMU: inl(KBD_ADDR)
  NL-->>NDL: 返回 'kd KEY' / 'ku KEY'
  NDL-->>SDL: 原始字符串
  SDL-->>NTerm: SDL_Event
```

### 8.3 绘图链路

```mermaid
flowchart LR
  NTerm["nterm 刷新终端"] --> SDL1["SDL_BlitSurface / SDL_UpdateRect"]
  SDL1 --> NDL1["NDL_DrawRect()"]
  NDL1 --> FS1["lseek('/dev/fb') + write('/dev/fb')"]
  FS1 --> NL1["fs_lseek / fs_write"]
  NL1 --> DEV1["fb_write()"]
  DEV1 --> AM1["io_write(AM_GPU_FBDRAW, ...)"]
  AM1 --> NEMU1["写入 FB_ADDR / VGACTL_ADDR"]
  NEMU1 --> Host1["宿主 SDL 窗口显示"]
```

### 8.4 时间链路

```mermaid
flowchart LR
  App["SDL_GetTicks / NDL_GetTicks"] --> T0["gettimeofday()"]
  T0 --> T1["SYS_gettimeofday"]
  T1 --> T2["nanos-lite do_syscall()"]
  T2 --> T3["io_read(AM_TIMER_UPTIME)"]
  T3 --> T4["AM timer.c 读取 RTC_ADDR"]
  T4 --> T5["NEMU timer 设备返回 us"]
```

---

## 9. Abstract-Machine 局部结构与 trap 流

### 9.1 模块结构

```mermaid
flowchart TD
  AM["abstract-machine/am"]

  AM --> TRM["platform/nemu/trm.c<br/>_trm_init / halt / putch"]
  AM --> CTE["riscv/nemu/cte.c<br/>cte_init / __am_irq_handle / yield"]
  AM --> IOE["platform/nemu/ioe/*.c<br/>timer / input / gpu / audio"]
  AM --> VME["riscv/nemu/vme.c<br/>vme_init / protect / map 骨架"]
```

### 9.2 trap 分发

```mermaid
flowchart TD
  T0["NEMU 跳到 mtvec"] --> T1["__am_irq_handle(Context *c)"]
  T1 --> T2{"c->mcause"}
  T2 -->|11| T3{"c->GPR1 == -1 ?"}
  T3 -- 是 --> T4["EVENT_YIELD"]
  T3 -- 否 --> T5["EVENT_SYSCALL"]
  T2 -->|12/13/15| T6["EVENT_PAGEFAULT"]
  T2 -->|其他| T7["EVENT_ERROR"]
  T4 --> T8["user_handler(ev, c)"]
  T5 --> T8
  T6 --> T8
  T7 --> T8
  T8 --> T9["返回 Context"]
```

### 9.3 `ioe_init()` 与设备抽象

```mermaid
flowchart LR
  I0["ioe_init()"] --> I1["填充设备寄存器查找表 lut"]
  I1 --> I2["__am_gpu_init()"]
  I2 --> I3["__am_timer_init()"]
  I3 --> I4["__am_audio_init()"]
  I4 --> I5["后续 io_read/io_write 按 reg 分发到对应 handler"]
```

---

## 10. NEMU 局部执行流

### 10.1 启动流程

```mermaid
flowchart TD
  N0["nemu-main.c: main()"] --> N1["init_monitor(argc, argv)"]
  N1 --> N2["parse_args()"]
  N2 --> N3["init_rand()"]
  N3 --> N4["init_log()"]
  N4 --> N5["init_mem()"]
  N5 --> N6["init_device()"]
  N6 --> N7["init_isa()"]
  N7 --> N8["load_img()"]
  N8 --> N9["init_sdb() / init_disasm()"]
  N9 --> N10["engine_start()"]
  N10 --> N11["cpu_exec(-1)"]
```

### 10.2 单条指令的一拍

```mermaid
flowchart TD
  C0["cpu_exec(n)"] --> C1["execute() 循环"]
  C1 --> C2["exec_once(&s, cpu.pc)"]
  C2 --> C3["inst_fetch()"]
  C3 --> C4["vaddr_ifetch()"]
  C4 --> C5["paddr_read()"]
  C5 --> C6["isa_exec_once()"]
  C6 --> C7["decode_exec() 按 INSTPAT 执行"]
  C7 --> C8["更新 s->dnpc 和 cpu.pc"]
  C8 --> C9["trace_and_difftest()"]
  C9 --> C10["device_update()"]
  C10 --> C11["进入下一条指令"]
```

### 10.3 当前分支里的地址访问关系

```mermaid
flowchart LR
  V0["取指/访存虚拟地址"] --> V1["vaddr_ifetch / vaddr_read / vaddr_write"]
  V1 --> V2["当前直接调用 paddr_read / paddr_write"]
  V2 --> V3{"地址在 pmem 内?"}
  V3 -- 是 --> V4["读写 pmem"]
  V3 -- 否 --> V5["mmio_read / mmio_write"]
```

> 也就是说，在当前 `pa3` 代码里，虚拟地址翻译还没有真正接上 MMU。

### 10.4 `ecall` 在 NEMU 内部的流向

```mermaid
flowchart TD
  E0["用户代码执行 ecall"] --> E1["riscv32/inst.c: ecall"]
  E1 --> E2["isa_raise_intr(11, s->pc)"]
  E2 --> E3["cpu.mepc = epc"]
  E3 --> E4["cpu.mcause = 11"]
  E4 --> E5["返回 cpu.mtvec"]
  E5 --> E6["下一条 pc 切到 trap 入口"]
  E6 --> E7["AM __am_irq_handle()"]
```

### 10.5 键盘和显示设备在 NEMU 里的位置

```mermaid
flowchart LR
  K0["宿主 SDL 事件"] --> K1["device_update()"]
  K1 --> K2["send_key(scancode, is_keydown)"]
  K2 --> K3["键盘队列"]
  K3 --> K4["读 KBD_ADDR 时出队"]

  G0["写 FB_ADDR / VGACTL_ADDR"] --> G1["vmem / vgactl_port_base"]
  G1 --> G2["vga_update_screen()"]
  G2 --> G3["宿主 SDL 纹理刷新"]
```

---

## 11. 当前 `pa3` 的完成态与未完成态

```mermaid
flowchart TD
  P["pa3 当前状态"] --> Done["已经串起来的部分"]
  P --> Todo["还没补完的部分"]

  Done --> D1["NEMU 可执行 RV32 指令"]
  Done --> D2["AM 可完成 _trm_init / yield / ioe 访问"]
  Done --> D3["nanos-lite 可初始化并装载 /bin/nterm"]
  Done --> D4["syscall / fs / device 基本链路已接通"]
  Done --> D5["nterm 可通过 SDL/NDL 访问键盘、显示、时间"]

  Todo --> T1["schedule() 仍未实现"]
  Todo --> T2["new_page() / pg_alloc() 未实现"]
  Todo --> T3["map() / ucontext() / kcontext() 未实现"]
  Todo --> T4["当前仍是 naive_uload 直接跳转模型"]
  Todo --> T5["虚拟内存与真正进程切换尚未接通"]
```

---

## 12. 一句话总结

```mermaid
flowchart LR
  S0["pa3 的真实主线"] --> S1["nanos-lite 启动后直接 naive_uload('/bin/nterm')"]
  S1 --> S2["nterm 通过 libos 发 syscall"]
  S2 --> S3["nanos-lite 用 fs/device 处理请求"]
  S3 --> S4["AM 把访问翻译成统一硬件接口"]
  S4 --> S5["NEMU 执行指令并模拟键盘/显示/计时器"]
```

---

## 13. 关键源码定位

- `nanos-lite/src/main.c`
- `nanos-lite/src/proc.c`
- `nanos-lite/src/irq.c`
- `nanos-lite/src/syscall.c`
- `nanos-lite/src/loader.c`
- `nanos-lite/src/fs.c`
- `nanos-lite/src/device.c`
- `nanos-lite/src/mm.c`
- `abstract-machine/am/src/platform/nemu/trm.c`
- `abstract-machine/am/src/riscv/nemu/cte.c`
- `abstract-machine/am/src/riscv/nemu/vme.c`
- `abstract-machine/am/src/platform/nemu/ioe/ioe.c`
- `abstract-machine/am/src/platform/nemu/ioe/input.c`
- `abstract-machine/am/src/platform/nemu/ioe/gpu.c`
- `abstract-machine/am/src/platform/nemu/ioe/timer.c`
- `nemu/src/monitor/monitor.c`
- `nemu/src/engine/interpreter/init.c`
- `nemu/src/cpu/cpu-exec.c`
- `nemu/src/isa/riscv32/inst.c`
- `nemu/src/isa/riscv32/system/intr.c`
- `nemu/src/memory/vaddr.c`
- `nemu/src/memory/paddr.c`
- `nemu/src/device/device.c`
- `nemu/src/device/keyboard.c`
- `nemu/src/device/timer.c`
- `nemu/src/device/vga.c`
- `navy-apps/libs/libos/src/syscall.c`
- `navy-apps/libs/libos/src/crt0/crt0.c`
- `navy-apps/libs/libndl/NDL.c`
- `navy-apps/libs/libminiSDL/src/event.c`
- `navy-apps/libs/libminiSDL/src/video.c`
- `navy-apps/apps/nterm/src/main.cpp`
