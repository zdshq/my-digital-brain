# NJU-ICS2025-PA 用户态指令到 exec_once 的路径

## 说明

- 这份笔记回答的问题是：
  - 在这个项目里，“用户态执行一条指令”这件事，和 `NEMU` 的 `exec_once()` 之间到底是什么关系？
  - 第一条真正的用户态指令，是怎样最终进入 `exec_once()` 的？
  - 后续每一条普通用户态指令，又是怎样被 `exec_once()` 模拟执行的？
- 这份笔记对应当前仓库代码状态，重点参考文件如下：
  - `nemu/src/nemu-main.c`
  - `nemu/src/engine/interpreter/init.c`
  - `nemu/src/cpu/cpu-exec.c`
  - `nemu/include/cpu/ifetch.h`
  - `nemu/src/memory/vaddr.c`
  - `nemu/src/isa/riscv32/inst.c`
  - `nemu/src/isa/riscv32/system/intr.c`
  - `abstract-machine/am/src/platform/nemu/trm.c`
  - `abstract-machine/am/src/riscv/nemu/start.S`
  - `abstract-machine/am/src/riscv/nemu/trap.S`
  - `abstract-machine/am/src/riscv/nemu/cte.c`
  - `abstract-machine/am/src/riscv/nemu/vme.c`
  - `nanos-lite/src/main.c`
  - `nanos-lite/src/proc.c`
  - `nanos-lite/src/loader.c`
  - `navy-apps/libs/libos/src/crt0/start.S`
  - `navy-apps/libs/libos/src/crt0/crt0.c`

---

## 1. 先给最关键的结论

严格来说：

> 用户态指令并不会“调用” `exec_once()`；真正发生的事是，宿主机上的 `NEMU` 解释器主循环不断调用 `exec_once(cpu.pc)`，而当 `cpu.pc` 恰好指向某条用户态虚拟地址上的指令时，这次 `exec_once()` 就是在模拟执行一条用户态指令。

也就是说：

- `exec_once()` 是宿主机上的 C 函数
- 用户程序指令是客体机上的 RISC-V 指令
- 两者不在同一个调用栈里

这两个世界一定要分开看。

---

## 2. `NEMU`、`AM`、`nanos-lite` 和 `navy-apps` 在现实世界中分别像什么

这部分是理解整条链路时非常重要的一层。

如果只看代码目录，很容易把它们当成“仓库里平铺的四个子项目”。  
但如果放到现实世界的计算机系统里看，它们其实对应的是不同层级的角色。

### 2.1 一句话版对应关系

可以先粗略记成：

- `NEMU`：模拟出来的硬件平台
- `AM`：硬件抽象层 / 架构相关运行时
- `nanos-lite`：内核
- `navy-apps`：用户态应用和用户态运行库

但这里面有一个特别容易说错的点：

> `NEMU` 不只是 CPU。

更准确地说：

- `NEMU` 里面当然有 CPU 执行器
- 但它作为整体，更像“一台被模拟的计算机/SoC 平台”

### 2.2 `NEMU` 在现实世界里对应什么

如果细分来看，`NEMU` 里不同目录分别对应现实硬件的不同部分：

| `NEMU` 中的部分 | 更像现实世界里的什么 |
| --- | --- |
| `cpu-exec.c`、`isa/*/inst.c` | CPU 核心的取指、译码、执行单元 |
| `memory/vaddr.c`、`memory/paddr.c`、`isa/*/system/mmu.c` | MMU、地址翻译逻辑、内存系统 |
| `device/*` | 外设和 MMIO 设备 |
| `isa/*/system/intr.c` | 中断/异常控制逻辑的一部分 |
| `monitor/*` | 调试器、加载器、仿真控制台 |

所以如果把整个 `NEMU` 当成一个整体，它更像：

- `QEMU`
- `Bochs`
- `gem5` 里的某个仿真平台

也就是：

> 一套在宿主机上运行的软件，但它在功能上扮演的是“客体机器硬件”。

因此更精确的说法是：

- `NEMU` 整体代表“硬件平台”
- `NEMU` 里的 `cpu_exec/exec_once/isa_exec_once` 这一条线，才更直接代表“CPU 正在执行指令”

### 2.3 `AM` 在现实世界里对应什么

`AM` 全称是 `Abstract Machine`。  
它在这个项目里不是一个“真实世界中有完全同名对应物”的单一部件，而更像几类现实组件的混合体：

- 架构相关启动代码
- 内核移植层
- 硬件抽象层 HAL
- 板级支持包 BSP
- 一部分极简运行时
- 一部分 trap/上下文切换胶水代码

在当前项目里，`AM` 负责提供统一接口：

- `TRM`
- `CTE`
- `IOE`
- `VME`

这些接口在现实系统里，往往会分散在：

- 内核的 `arch/riscv/...`
- boot code
- trap entry 汇编
- 设备访问封装
- 页表切换和上下文切换代码

所以更贴切地说：

> `AM` 更像“操作系统和硬件之间那层与体系结构强相关的适配层”。

如果非要找现实类比，它最像：

- 一个非常精简的 `arch porting layer`
- 再加一点 boot/runtime 支持

### 2.4 `nanos-lite` 在现实世界里对应什么

`nanos-lite` 最直接，对应的就是：

> 一个极简内核。

它在当前项目里做的事情包括：

- 初始化内存管理
- 初始化中断
- 建立/切换进程上下文
- 处理系统调用
- 维护文件系统抽象
- 装载 ELF
- 管理地址空间

这和现实中的操作系统内核职责高度一致。

当然它不是完整 Linux，也不是完整 Unix，而是：

- 一个教学化、裁剪后的微型内核

如果找现实类比，它最像：

- Linux 内核里最核心的一小部分
- 再加上一点简化过的用户程序装载器

### 2.5 `navy-apps` 在现实世界里对应什么

`navy-apps` 这一层对应的是：

- 用户态应用程序
- 用户态运行库
- 一些图形/输入封装库
- 打包后的应用镜像内容

可以进一步拆开看：

| `navy-apps` 中的部分 | 更像现实世界里的什么 |
| --- | --- |
| `apps/*` | `/bin`、`/usr/bin` 里的应用程序 |
| `libs/libos` | `crt0`、libc syscall stub、最薄的一层用户态运行时 |
| `libs/libndl`、`libs/libminiSDL` | 用户态图形/输入/多媒体库 |
| `build/ramdisk.img` | 根文件系统镜像 / initramfs / 应用打包镜像 |

所以从系统分层上看：

> `navy-apps` 代表的是“用户空间世界”。

### 2.6 把四层放在一张图里

如果你问“这些模块在现实世界里各是谁”，最清楚的理解方式其实是分层：

```text
navy-apps
  = 用户程序 + 用户库 + 应用镜像

nanos-lite
  = 内核

AM
  = 架构相关硬件抽象/适配层

NEMU
  = 被软件模拟出来的硬件平台
```

于是当你在看“用户态一条指令怎么走到 `exec_once()`”时，这条链可以翻译成：

1. `navy-apps` 产生用户 ELF
2. `nanos-lite` 把这个 ELF 装进地址空间并建立用户上下文
3. `AM` 负责 trap 入口、上下文恢复、页表切换，把控制流真正送回用户态
4. `NEMU` 则在宿主机上通过 `exec_once()` 一条一条模拟这些客体指令

### 2.7 最值得记住的纠偏

如果以后你想用一句特别短的话讲给别人听，最好这样说：

- `NEMU` 不是单纯“CPU”，而是“模拟硬件的平台”，其中 `exec_once()` 那一段最像 CPU 的执行过程
- `AM` 不是内核本体，而是“内核和硬件之间的架构适配层”
- `nanos-lite` 是内核
- `navy-apps` 是用户空间

---

## 3. 两套“路径”必须分开理解

理解这件事时，最容易混淆两条链：

### 3.1 宿主机上的真实函数调用链

这是 Linux 上真正执行的 C 函数调用：

```text
nemu main
  -> am_init_monitor / init_monitor
  -> engine_start
  -> cpu_exec
  -> execute
  -> exec_once
  -> isa_exec_once
  -> inst_fetch / decode_exec / ...
```

### 3.2 客体机上的被模拟控制流

这是被 NEMU 模拟出来的 RISC-V 程序控制流：

```text
RESET_VECTOR
  -> _start
  -> _trm_init
  -> nanos-lite main
  -> init_mm/init_irq/init_proc/...
  -> yield/ecall
  -> trap
  -> schedule
  -> mret
  -> 用户 ELF 入口
  -> 用户 _start
  -> call_main
  -> 用户 main
```

所以：

> `exec_once()` 是“外层解释器的一步”，而 `_start/main/ecall/mret/...` 是“被这一步一步解释出来的客体行为”。

---

## 4. 宿主机上的函数调用总路径

先只看宿主函数调用，不看客体寄存器。

### 4.1 从 `main()` 开始

在 `nemu/src/nemu-main.c` 中：

1. `main()`
2. 调用 `am_init_monitor()` 或 `init_monitor()`
3. 调用 `engine_start()`

当前跑 `nanos-lite-riscv32-nemu` 时，属于 `CONFIG_TARGET_AM` 路径，因此：

```c
void engine_start() {
  cpu_exec(-1);
}
```

也就是说，当前项目不是靠 SDB 命令一条条推进，而是一启动就直接：

> 进入 `cpu_exec(-1)`，无限执行客体指令。

### 4.2 `cpu_exec()` 到 `execute()`

在 `nemu/src/cpu/cpu-exec.c` 里：

```c
void cpu_exec(uint64_t n) {
  ...
  execute(n);
  ...
}
```

而 `execute(n)` 里有最核心的循环：

```c
for (; n > 0; n --) {
  exec_once(&s, cpu.pc);
  ...
}
```

这句几乎就是整件事的核心：

> 每次循环，用当前 `cpu.pc` 作为客体 PC，调用一次 `exec_once()`，模拟执行一条客体指令。

### 4.3 `exec_once()` 到 `isa_exec_once()`

`exec_once()` 做的事情很简洁：

```c
static void exec_once(Decode *s, vaddr_t pc) {
  s->pc = pc;
  s->snpc = pc;
  isa_exec_once(s);
  cpu.pc = s->dnpc;
}
```

它有 4 个关键动作：

1. `s->pc = pc`
   - 记录“这条要执行的指令起始地址”
2. `s->snpc = pc`
   - 初始化静态下一条 PC
3. `isa_exec_once(s)`
   - 让具体 ISA 去取指、译码、执行
4. `cpu.pc = s->dnpc`
   - 把执行结果得到的下一条 PC 写回 CPU 状态

这说明：

> `exec_once()` 本身不直接懂 RISC-V 指令含义，它只是驱动“一次客体指令执行”的框架函数。

---

## 5. `exec_once()` 内部到底怎么把一条用户态指令取出来

这部分解释“当当前 PC 已经是用户态地址时，`exec_once()` 做了什么”。

### 5.1 `isa_exec_once()`

在 `nemu/src/isa/riscv32/inst.c` 中：

```c
int isa_exec_once(Decode *s) {
  s->isa.inst = inst_fetch(&s->snpc, 4);
  return decode_exec(s);
}
```

所以 RISC-V 的一步执行是：

1. 取 4 字节指令
2. 对这 4 字节译码并执行

### 5.2 `inst_fetch()`

在 `nemu/include/cpu/ifetch.h` 中：

```c
static inline uint32_t inst_fetch(vaddr_t *pc, int len) {
  uint32_t inst = vaddr_ifetch(*pc, len);
  (*pc) += len;
  return inst;
}
```

这里的 `pc` 不是全局 `cpu.pc`，而是：

- `Decode.s->snpc`

因此它的含义是：

- 先从当前虚拟地址取出指令
- 再把“静态下一条 PC”加 4

所以执行完 `inst_fetch()` 后：

- `s->pc` 还是旧 PC
- `s->snpc` 通常已经变成 `pc + 4`

### 5.3 `vaddr_ifetch()`

在 `nemu/src/memory/vaddr.c` 中：

```c
word_t vaddr_ifetch(vaddr_t addr, int len) {
  if (isa_mmu_check(addr, len, MEM_TYPE_IFETCH) == MMU_TRANSLATE) {
    addr = isa_mmu_translate(addr, len, MEM_TYPE_IFETCH);
  }
  return paddr_read(addr, len);
}
```

这说明指令抓取会先经过：

1. `isa_mmu_check()`
   - 看分页有没有开启
2. `isa_mmu_translate()`
   - 如果开启，就把用户虚拟地址翻译成物理地址
3. `paddr_read()`
   - 从物理内存里读出 4 字节指令

因此：

> 即使是一条普通用户态 `addi` 指令，真正到 `exec_once()` 时，也已经隐含经过了“用户虚拟地址取指 -> 页表翻译 -> 物理内存读取”这条链。

### 5.4 `decode_exec()`

`decode_exec()` 里会：

1. 先默认：

```c
s->dnpc = s->snpc;
```

也就是默认下一条指令是顺序执行。

2. 然后用 `INSTPAT` 对 32 位机器码进行模式匹配
3. 执行对应语义

例如：

- 算术指令会改寄存器
- `lw/sw` 会调用 `vaddr_read/vaddr_write`
- `jal/jalr/branch` 会改 `s->dnpc`
- `ecall` 会改 `s->dnpc = isa_raise_intr(...)`
- `mret` 会改 `s->dnpc = cpu.mepc`

### 5.5 一次 `exec_once()` 执行结束后

`exec_once()` 返回前：

```c
cpu.pc = s->dnpc;
```

然后外层 `execute()` 下一轮会继续：

```c
exec_once(&s, cpu.pc);
```

所以“连续执行多条用户态指令”的本质就是：

> 宿主机上的 `execute()` 循环，一轮一轮地用新的 `cpu.pc` 重复调用 `exec_once()`。

---

## 6. 第一条用户态指令是怎样最终进入 `exec_once()` 的

这部分是最容易绕的地方。  
要解释“用户态指令到 `exec_once()`”，首先要解释：

> 当前仓库里 `cpu.pc` 是怎么第一次被切到用户 ELF 入口的。

### 6.1 NEMU 先从内核镜像开始跑，不是直接从用户程序开始

在 `nemu/src/isa/riscv32/init.c`：

```c
cpu.pc = RESET_VECTOR;
```

镜像被加载到 `RESET_VECTOR` 之后，NEMU 一开始执行的是：

- AM 的 `_start`
- 然后 `_trm_init`
- 然后 `nanos-lite` 的 `main`

也就是说，最开始的很多次 `exec_once()` 都是在模拟：

- 内核/运行时启动代码

而不是用户程序。

### 6.2 客体启动链

当前项目的客体启动控制流是：

```text
RESET_VECTOR
  -> abstract-machine/am/src/riscv/nemu/start.S:_start
  -> _trm_init()
  -> nanos-lite/src/main.c:main()
  -> init_mm()
  -> init_device()
  -> init_ramdisk()
  -> init_irq()
  -> init_fs()
  -> init_proc()
```

这整条链路中的每一条机器指令，都是通过：

```text
execute -> exec_once -> isa_exec_once
```

一条一条模拟出来的。

---

## 7. 当前仓库里，“第一次真正进入用户态”前还有一步内核线程切换

这一点非常重要，因为它是当前 `proc.c` 的真实行为。

### 7.1 `init_proc()` 里做了什么

在 `nanos-lite/src/proc.c`：

1. `pcb[0]` 被做成内核线程 `hello_fun`
2. `pcb[1]`、`pcb[2]`、`pcb[3]` 被做成用户进程
   - 当前前台进程 `fg_pcb = &pcb[1]`
   - 即 `/bin/nslider`
3. `switch_boot_pcb()`
   - 令 `current = &pcb_boot`
4. 立刻 `yield()`

### 7.2 为什么第一次 `yield()` 不会直接进用户进程

看 `schedule()`：

```c
current->cp = prev;
current = (current == &pcb[0] ? fg_pcb : &pcb[0]);
return current->cp;
```

第一次 `yield()` 时：

- `current == &pcb_boot`

因此条件为假，所以会切到：

- `pcb[0]`

也就是内核线程 `hello_fun`。

所以当前仓库里的真实顺序是：

1. boot pcb 先 `yield`
2. 切到 `pcb[0]` 内核线程
3. `hello_fun()` 再 `yield`
4. 才切到 `fg_pcb`
5. `fg_pcb` 当前是 `pcb[1] = /bin/nslider`

因此：

> 当前仓库里，第一条真正的用户态指令，不是在第一次 `yield()` 后马上执行，而是在第二次调度切换后才开始执行。

---

## 8. 用户进程的入口 PC 和用户栈是怎么准备好的

### 8.1 `context_uload()`

在 `nanos-lite/src/loader.c`：

1. `protect(&pcb->as)`
   - 建立该进程地址空间
2. 为用户栈分配并映射物理页
3. `constructUserArgs()`
   - 在用户栈上布置 `argc/argv/envp`
4. `loader(pcb, filename)`
   - 解析 ELF，返回入口地址 `entry`
5. `pcb->cp = ucontext(&pcb->as, ..., entry)`
6. `pcb->cp->GPRx = usrsp_v`
   - 把用户栈顶写进上下文

### 8.2 `ucontext()`

在 `abstract-machine/am/src/riscv/nemu/vme.c`：

```c
Context *ucontext(AddrSpace *as, Area kstack, void *entry) {
  Context *c = (Context *)kstack.end - 1;
  c->mepc = (uintptr_t)entry;
  c->mstatus = 0x1888;
  c->gpr[2] = (uintptr_t)c;
  c->pdir = as->ptr;
  c->np = USER;
  return c;
}
```

这说明对一个用户进程来说，最关键的初始状态是：

- `mepc = entry`
  - trap 返回时将跳到 ELF 入口
- `pdir = as->ptr`
  - trap 返回前会切到该进程页表
- `np = USER`
  - trap 返回路径知道要回用户态

也就是说：

> 用户态第一条指令的 PC，早在 `ucontext()` 里就已经被预装进 `Context.mepc` 了。

### 8.3 这个入口通常不是用户 `main()`，而是用户态 `_start`

`loader()` 用的是 ELF 头里的 `e_entry`。  
对当前 `navy-apps + libos` 来说，这个入口通常是：

- `navy-apps/libs/libos/src/crt0/start.S` 里的 `_start`

在 RISC-V 下，这个 `_start` 会：

```asm
mv s0, zero
mv sp, a0
jal call_main
```

而 `call_main()` 在 `crt0.c` 中会：

1. 解析 `argc/argv/envp`
2. 调用用户程序的 `main(argc, argv, envp)`

所以当前仓库里：

> 第一条进入用户态的指令，更准确地说是“用户 ELF 启动入口 `_start` 的第一条指令”，而不是应用自己的 `main()` 第一条指令。

---

## 9. 从第二次 `yield()` 到第一条用户指令进入 `exec_once()` 的完整路径

下面把最关键的一段一步一步写清楚。

### 9.1 `hello_fun()` 中执行 `yield()`

`yield()` 会展开成：

```asm
li a7, -1
ecall
```

这两条当然也都是通过 `exec_once()` 模拟执行的。  
真正触发切换的是 `ecall` 这条指令。

### 9.2 `ecall` 在 `isa_exec_once()` 里被识别

在 `nemu/src/isa/riscv32/inst.c`：

```c
INSTPAT("...1110011", ecall, N, s->dnpc = isa_raise_intr(11, s->pc));
```

于是当前这次 `exec_once()` 不再顺序执行下一条，而是：

- 调用 `isa_raise_intr(11, s->pc)`
- 把 `s->dnpc` 改成 `mtvec`

### 9.3 `exec_once()` 返回后，下一轮开始执行 trap 入口

因为：

```c
cpu.pc = s->dnpc;
```

所以 `cpu.pc` 被改成 trap 向量入口地址。  
然后 `execute()` 下一轮再次调用：

```c
exec_once(&s, cpu.pc);
```

这时执行的已经不是用户/内核普通代码，而是：

- `__am_asm_trap`

### 9.4 trap 路径里选出用户进程上下文

trap 汇编会保存现场并调用：

- `__am_irq_handle(c)`

然后：

- `do_event(EVENT_YIELD)`
- `schedule(prev)`

因为此时 `current == &pcb[0]`，所以：

```c
current = fg_pcb;
```

当前 `fg_pcb == &pcb[1]`，即 `/bin/nslider`。

于是 `schedule()` 返回：

- `pcb[1].cp`

也就是那个由 `ucontext()` 准备好的用户上下文。

### 9.5 trap 返回前切页表

`__am_irq_handle()` 返回前会做：

```c
__am_switch(c);
```

对用户上下文来说：

- `c->pdir = pcb[1].as.ptr`

所以这一步会把：

- `satp <- pcb[1]` 的页表根

### 9.6 `mret` 让下一条 PC 指向用户入口

trap 汇编恢复好寄存器后会执行：

```asm
mret
```

而 `mret` 在 NEMU 里的实现是：

```c
s->dnpc = cpu.mepc;
```

注意这里非常关键：

- `cpu.mepc` 已经在 trap 返回前被恢复成所选 `Context` 里的 `mepc`
- 对用户进程来说，这个 `mepc` 就是 `entry`

因此执行完 `mret` 这条指令的那一次 `exec_once()` 之后：

- `cpu.pc = user_entry`

### 9.7 下一轮 `exec_once()` 才是“第一条用户态指令进入解释器”

接着 `execute()` 循环再次迭代：

```c
exec_once(&s, cpu.pc);
```

此时的 `cpu.pc` 已经等于：

- 用户 ELF 入口 `_start`

这时：

> 才真正开始执行第一条用户态指令，并且它就是通过这次 `exec_once()` 被模拟出来的。

---

## 10. 用一张图看“第一条用户指令进入 exec_once()”

```mermaid
sequenceDiagram
  participant Host as 宿主 NEMU
  participant Loop as execute 循环
  participant CPU as cpu.pc
  participant Trap as trap 路径
  participant Sched as schedule()
  participant User as 用户 entry

  Host->>Loop: cpu_exec(-1)
  Loop->>CPU: exec_once(cpu.pc) 反复执行内核启动代码
  CPU->>CPU: 执行到 init_proc()
  CPU->>CPU: boot pcb yield -> 先切到 pcb[0]
  CPU->>CPU: pcb[0]/hello_fun 执行 yield
  Loop->>CPU: exec_once(ecall 所在 pc)
  CPU->>Trap: ecall -> isa_raise_intr -> mtvec
  Loop->>CPU: 下一轮 exec_once(mtvec)
  Trap->>Sched: schedule(prev)
  Sched-->>Trap: 返回 fg_pcb 的用户 Context
  Trap->>Trap: __am_switch(c) 切 satp
  Trap->>CPU: mret，令下一条 pc = c->mepc
  Loop->>CPU: 下一轮 exec_once(user_entry)
  CPU->>User: 开始模拟第一条用户态指令
```

---

## 11. 后续任意一条普通用户态指令到 `exec_once()` 的稳定路径

一旦已经进入用户态，后续每条普通用户态指令的路径就稳定了很多。

### 11.1 外层循环

```text
execute()
  -> exec_once(cpu.pc)
```

这里的 `cpu.pc` 已经是用户虚拟地址。

### 11.2 取指

```text
exec_once
  -> isa_exec_once
  -> inst_fetch(&s->snpc, 4)
  -> vaddr_ifetch(user_pc, 4)
  -> isa_mmu_check
  -> isa_mmu_translate
  -> paddr_read
```

### 11.3 译码执行

```text
decode_exec
  -> 匹配 addi/lw/sw/jal/... 的 INSTPAT
  -> 修改寄存器或内存
  -> 得到 s->dnpc
```

### 11.4 提交下一条 PC

```text
exec_once 返回
  -> cpu.pc = s->dnpc
  -> 下一轮 execute 再调 exec_once(cpu.pc)
```

所以在稳态下，可以压缩成：

```text
用户虚拟地址 PC
  -> exec_once
  -> isa_exec_once
  -> 取指/译码/执行
  -> 写回 cpu.pc
  -> 下一条再次 exec_once
```

---

## 12. 如果这条用户态指令不是普通指令，而是 `ecall`

普通算术指令和 `ecall` 的路径差别很大，这里单独列出来。

### 12.1 普通指令

例如：

- `addi`
- `lw`
- `sw`
- `jal`

这类指令通常在一次 `exec_once()` 内完成：

- 取指
- 译码
- 执行
- 更新 `cpu.pc`

### 12.2 `ecall`

`ecall` 会在当前这次 `exec_once()` 里把：

- `s->dnpc` 改成 `mtvec`

于是之后的路径变成：

1. 当前 `exec_once()` 结束
2. `cpu.pc = mtvec`
3. 下一轮 `exec_once()` 开始执行 trap 入口
4. trap 中保存 `Context`
5. `__am_irq_handle()` 识别为 `EVENT_SYSCALL` 或 `EVENT_YIELD`
6. `do_syscall()` 或 `schedule()`
7. 最终通过 `mret`
8. 下一轮 `exec_once()` 再回到用户态或切到别的上下文

所以：

> `ecall` 不只是“执行一条指令”，而是“借由一条指令把后续多轮 `exec_once()` 的执行地点切到 trap 路径，再最终回到用户态”。

---

## 13. 一个很容易误解但很重要的点

很多人第一次看会误以为：

- 用户程序执行 `main()`
- `main()` 里某个函数“走到” `exec_once()`

这其实是反过来的。

准确说法应该是：

> 宿主机上的 `NEMU` 一直在反复调用 `exec_once()`；客体上的用户程序 `main()` 之所以能“运行起来”，是因为它的每一条机器指令都被某次 `exec_once()` 解释执行了。

也就是说：

- 不是用户程序调用了 `exec_once()`
- 而是 `exec_once()` 在模拟用户程序

---

## 14. 如果只保留最短答案

可以把整件事压缩成下面这句话：

1. `nemu main -> engine_start -> cpu_exec -> execute` 是宿主上的真实调用链。
2. `execute` 每轮调用一次 `exec_once(cpu.pc)` 来模拟一条客体指令。
3. 当 trap 返回把 `cpu.pc` 设为用户 ELF 入口后，下一轮 `exec_once()` 就开始模拟第一条用户态指令。
4. 之后每条用户态指令都重复经过 `exec_once -> isa_exec_once -> inst_fetch -> vaddr_ifetch -> decode_exec -> cpu.pc = dnpc` 这条路径。

---

## 15. 当前仓库里最精确的“第一次用户态指令”路径总结

按当前 `proc.c` 的真实行为，顺序是：

1. `NEMU` 从 `RESET_VECTOR` 开始，通过很多轮 `exec_once()` 执行内核启动代码。
2. `init_proc()` 创建 `pcb[0]` 内核线程和多个用户进程。
3. 第一次 `yield()` 先从 `boot pcb` 切到 `pcb[0] = hello_fun`。
4. `hello_fun` 再次 `yield()`。
5. trap 路径中 `schedule()` 选中 `fg_pcb = pcb[1] = /bin/nslider`。
6. `__am_switch()` 切到该用户进程页表。
7. `mret` 把下一条 PC 设为该 ELF 的 `entry`。
8. 下一轮 `exec_once(cpu.pc)` 中，`cpu.pc` 已是用户入口，因此这轮开始真正模拟第一条用户态指令。
