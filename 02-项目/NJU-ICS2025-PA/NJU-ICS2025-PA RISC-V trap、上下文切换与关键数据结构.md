# NJU-ICS2025-PA RISC-V trap、上下文切换与关键数据结构

## 说明

- 这份笔记对应当前仓库里的真实代码状态，重点参考以下文件：
  - `abstract-machine/am/include/arch/riscv.h`
  - `abstract-machine/am/include/am.h`
  - `abstract-machine/am/src/riscv/nemu/trap.S`
  - `abstract-machine/am/src/riscv/nemu/cte.c`
  - `abstract-machine/am/src/riscv/nemu/vme.c`
  - `nanos-lite/include/proc.h`
  - `nanos-lite/src/proc.c`
  - `nanos-lite/src/irq.c`
  - `nanos-lite/src/loader.c`
  - `nanos-lite/src/syscall.c`
- 这份笔记把你前面问的几个问题一并放进来了：
  - `U` 模式和 `M` 模式执行指令时，流水线是不是一样？
  - CPU 怎么区分当前到底在 `U`、`S` 还是 `M`？
  - 内核态有没有虚拟地址？
  - 这个项目里 `Context / PCB / AddrSpace` 等结构到底扮演什么角色？

---

## 1. 先回答几个核心问题

### 1.1 `U` 模式和 `M` 模式执行指令，取址/译码/执行/访存/写回是一样的吗？

大体上是一样的。

`U`、`S`、`M` 不是三套不同的 CPU，而是同一套硬件在不同特权级下运行。对一条普通算术指令来说，比如：

```asm
add a0, a1, a2
```

它在 `U` 模式和 `M` 模式里，ALU 的加法动作本身没有本质区别。真正不同的是执行过程中附带的权限检查。

CPU 会在几个关键点做模式相关的判定：

1. 取指阶段
   - 当前模式能不能从这个地址取到指令？
   - 如果开启了虚拟内存，还要做地址翻译和执行权限检查。
2. 执行阶段
   - 这条是不是特权指令？
   - 例如 `csrw mstatus, ...`、`mret` 这类指令，低特权级不能随便执行。
3. 访存阶段
   - 当前模式能不能访问这个虚拟页或物理页？
   - 用户态访问内核页时，通常会触发异常。

所以更准确的说法是：

> 流水线主体相同，但不同特权级会触发不同的权限检查、地址翻译规则和 trap 行为。

### 1.2 CPU 怎么区分当前在 `U` 还是 `M`？

CPU 内部一直维护着“当前特权级”状态。你可以把它理解成一个内部模式位，只是这个模式位并不等于某个普通通用寄存器。

它的变化通常发生在这些时刻：

1. 复位后进入最高特权级，RISC-V 通常先从 `M` 模式开始。
2. 执行 `ecall`、发生异常、响应中断时，硬件自动切到更高特权级的 trap 入口。
3. 执行 `mret` 或 `sret` 时，返回到先前保存的特权级。

在 RISC-V 里，`mstatus`、`sstatus` 这些状态寄存器里会保存“trap 前的特权级”和“trap 返回时该恢复到哪里”所需的信息，但“当前正在运行在哪个特权级”本质上是 CPU 的体系结构状态，而不是靠某个 C 结构体字段来判断。

### 1.3 内核态也有虚拟地址吗？

有，但要分清“真实 RISC-V 系统”和“PA 里的教学简化”。

#### 真实 RISC-V 操作系统里

通常是：

- `U` 模式跑用户程序
- `S` 模式跑操作系统内核
- `M` 模式跑固件、SBI 或最底层机器级运行时

这时通常：

- 用户态有虚拟地址
- 内核态也有虚拟地址
- 同一套页表里往往同时映射用户空间和内核空间
- 只是用户页和内核页权限不同

#### 这个 PA 项目里

这个项目为了简化实现，很多 trap 相关代码直接使用：

- `mtvec`
- `mstatus`
- `mepc`
- `mcause`
- `mscratch`
- `mret`

这说明 trap 主线是按 `M` 模式来做的。

但与此同时，项目的 `vme.c` 又确实实现了分页和地址空间：

- `vme_init()` 创建了内核页表 `kas`
- `protect()` 会给每个进程新建用户页目录，并复制内核映射
- `ucontext()` 把用户进程的页表根存进 `Context.pdir`
- `__am_switch()` 会把 `Context.pdir` 写回 `satp`

也就是说，在这个项目里：

> trap 处理使用了机器态寄存器和 `mret`，但虚拟内存同样是存在的，而且内核映射也在页表中。

所以“内核态有没有虚拟地址”的答案在这个仓库里依然是：

> 有。`kas` 就是在管理内核虚拟地址空间。

---

## 2. 这个仓库里从用户态到 trap 再返回的完整路径

下面按一条最关键的主线来讲：

> 用户程序执行 `ecall` -> 进入 AM 的 trap 入口 -> 保存 `Context` -> C 代码分发事件 -> `schedule()`/`do_syscall()` -> 恢复上下文 -> `mret`

### 2.1 用户程序发起系统调用

在 `navy-apps/libs/libos/src/syscall.c` 里，库最终会执行：

```asm
ecall
```

对 RISC-V 32 来说，系统调用约定通常是：

- `a7` 放 syscall 编号
- `a0`、`a1`、`a2` 放前几个参数
- 返回值写回 `a0`

而当前仓库在 `abstract-machine/am/include/arch/riscv.h` 里把这些映射为了：

- `GPR1 = gpr[17] = a7`
- `GPR2 = gpr[10] = a0`
- `GPR3 = gpr[11] = a1`
- `GPR4 = gpr[12] = a2`
- `GPRx = gpr[10] = a0`

所以在内核里看到：

```c
a[0] = c->GPR1; // syscall id
a[1] = c->GPR2; // arg0
a[2] = c->GPR3; // arg1
a[3] = c->GPR4; // arg2
```

本质上就是在取 `a7/a0/a1/a2`。

### 2.2 NEMU 收到 `ecall`

在 `nemu/src/isa/riscv32/inst.c` 里：

```c
INSTPAT("0000000 00000 00000 000 00000 1110011", ecall, N, s->dnpc = isa_raise_intr(11, s->pc));
```

这里当前实现直接把所有 `ecall` 都按异常号 `11` 处理。严格来说，真实 RISC-V 会区分：

- `ecall from U-mode`
- `ecall from S-mode`
- `ecall from M-mode`

但当前教学实现没有精细区分，统一走 `11`，这样 AM 层就能把它识别为 syscall / yield 事件。

### 2.3 硬件 trap 入口：`__am_asm_trap`

核心汇编在 `abstract-machine/am/src/riscv/nemu/trap.S`。

一开始最关键的一句是：

```asm
csrrw sp, mscratch, sp
```

它把 `sp` 和 `mscratch` 交换。

这个设计非常巧妙：

- 如果 trap 发生在内核态，那么 `mscratch = 0`，交换后 `sp = 0`，于是知道“来自内核态”
- 如果 trap 发生在用户态，那么 `mscratch` 里先放着该进程的内核栈顶 `ksp`，交换后 `sp` 就直接切到了内核栈，于是知道“来自用户态”

所以 `mscratch` 在这个项目中并不是随便用的，它扮演的是：

> 用户态 trap 时临时停放内核栈指针的机器寄存器。

### 2.4 区分来自内核还是用户

`trap.S` 里分成两条路径：

#### 来自内核：`from_kernel`

- 继续使用当前内核栈
- 在栈上分配 `Context`
- 保存通用寄存器
- `np = KERNEL`
- `gpr[2]` 保存“trap 前的内核栈 sp”

#### 来自用户：`from_user`

- 已经切换到了对应线程的内核栈
- 在内核栈上分配 `Context`
- 保存通用寄存器
- `np = USER`
- `gpr[2]` 保存“trap 前的用户栈 sp”
- 再把 `mscratch` 清零，表示自己已经在内核态了

### 2.5 在栈上构造 `Context`

接着汇编代码会把：

- `x1, x3 ... x31`
- `mcause`
- `mstatus`
- `mepc`
- `np`

都存到当前栈帧里。

注意这里没有真的保存 `x0`，因为 `x0` 永远等于 0。于是 AM 在 C 结构里借用了这个槽位：

```c
uintptr_t *pdir; // 借用 gpr[0] 的位置
```

所以你看到的 `Context` 不是“硬件自动给你准备好的”，而是：

> trap.S 按照 `struct Context` 的内存布局，手工在内核栈上拼出来的一份寄存器快照。

### 2.6 进入 C 代码：`__am_irq_handle`

`trap.S` 在把 `Context *` 放到 `a0` 后调用：

```c
__am_irq_handle(c)
```

它的工作主要有 4 件事。

#### 第 1 件：获取当前地址空间

```c
__am_get_cur_as(c);
```

在 `vme.c` 里，这一步会把当前 `satp` 读出来，保存到：

```c
c->pdir
```

于是这份 `Context` 就不仅包含寄存器，还包含“这个上下文属于哪个页表”。

#### 第 2 件：根据 `mcause` 识别事件

当前代码里主要识别：

- `11` -> `EVENT_SYSCALL` 或 `EVENT_YIELD`
- `12/13/15` -> `EVENT_PAGEFAULT`
- `0x80000007` -> `EVENT_IRQ_TIMER`

尤其是 `mcause == 11` 时，会进一步看：

```c
if (c->GPR1 == -1) EVENT_YIELD;
else EVENT_SYSCALL;
```

也就是：

- `a7 == -1` 当成 yield
- 否则按普通 syscall 处理

#### 第 3 件：修正 `mepc`

对 `ecall` 来说：

```c
c->mepc += 4;
```

否则 `mret` 回去以后还会重新执行同一条 `ecall`，陷入死循环。

#### 第 4 件：调用上层事件处理函数

```c
c = user_handler(ev, c);
```

当前这个 `user_handler` 是 `nanos-lite/src/irq.c` 里注册的 `do_event()`。

### 2.7 `nanos-lite` 里如何处理事件

`do_event()` 的逻辑非常直接：

- `EVENT_YIELD` -> `schedule(c)`
- `EVENT_IRQ_TIMER` -> `schedule(c)`
- `EVENT_SYSCALL` -> `do_syscall(c)`

这里最关键的是：

> `schedule()` 可以返回一个新的 `Context *`，从而实现上下文切换。

于是，trap 不是“只能返回到原来的现场”，而是可以“借着一次 trap 切换到另一个进程”。

### 2.8 恢复地址空间与寄存器

`__am_irq_handle()` 返回前还会做：

```c
__am_switch(c);
```

在 `vme.c` 里，这一步如果发现：

- VME 已开启
- `c->pdir != NULL`

就会把 `c->pdir` 写到 `satp` 里。

这意味着：

> 一旦 `schedule()` 返回的是另一个进程的 `Context`，返回前就会顺便切换到对应的页表。

随后回到 `trap.S`：

- 恢复 `mstatus`
- 恢复 `mepc`
- 根据 `np` 判断下一次要回用户态还是内核态
- 若回用户态，就把“Context 之上的内核栈顶”重新写回 `mscratch`
- 恢复通用寄存器
- `mret`

到这里，一次 trap 就完整结束了。

---

## 3. 一张图看懂这条链路

```mermaid
sequenceDiagram
  participant U as 用户程序
  participant NEMU as NEMU
  participant Trap as AM trap.S
  participant CTE as __am_irq_handle
  participant NL as nanos-lite
  participant VME as __am_switch

  U->>NEMU: ecall
  NEMU->>NEMU: isa_raise_intr(11, pc)
  NEMU->>Trap: 跳到 mtvec = __am_asm_trap
  Trap->>Trap: 用 mscratch / sp 区分 from_user 或 from_kernel
  Trap->>Trap: 在内核栈上保存 Context
  Trap->>CTE: __am_irq_handle(Context *)
  CTE->>CTE: 读取 satp -> c->pdir
  CTE->>CTE: 根据 mcause 识别事件
  CTE->>NL: do_event(ev, c)
  NL->>NL: do_syscall(c) 或 schedule(c)
  NL-->>CTE: 返回原 Context 或新的 Context
  CTE->>VME: __am_switch(c)
  VME->>VME: 必要时写 satp 切页表
  CTE-->>Trap: 返回 c
  Trap->>Trap: 恢复寄存器、mstatus、mepc
  Trap-->>U: mret
```

---

## 4. 关键数据结构

这一部分是理解 PA 的核心。很多流程看起来复杂，其实都是这些结构在相互传递。

### 4.1 `Context`: 一次 trap 或一次可恢复执行现场的快照

定义在 `abstract-machine/am/include/arch/riscv.h`：

```c
struct Context {
  union {
    struct {
      uintptr_t *pdir;
      uintptr_t gpr_body[NR_REGS - 1];
    };
    uintptr_t gpr[NR_REGS];
  };
  uintptr_t mcause;
  uintptr_t mstatus;
  uintptr_t mepc;
  uintptr_t np;
};
```

各字段意义如下。

| 字段 | 是不是硬件寄存器 | 作用 |
| --- | --- | --- |
| `gpr[1..31]` | 是 | 保存通用整数寄存器 `x1..x31` |
| `gpr[0]` 这个槽位 | 原本对应 `x0`，但被借用了 | 因为 `x0` 恒为 0，所以这里拿来放 `pdir` |
| `pdir` | 不是 | 当前上下文对应的页表根，供 `__am_switch()` 恢复地址空间 |
| `mcause` | 是 CSR | trap 原因 |
| `mstatus` | 是 CSR | 机器状态，含中断使能、trap 返回相关控制位 |
| `mepc` | 是 CSR | trap 前将要执行或正在执行的 PC |
| `np` | 不是 | 软件记录“下次要返回到用户态还是内核态” |

#### 为什么 `Context` 很重要？

因为调度器并不直接“切 CPU”，它只是：

1. 保存旧进程的 `Context *`
2. 选出一个新的 `Context *`
3. 让 trap 返回路径去恢复它

所以：

> `Context` 是调度和异常处理共用的统一状态容器。

### 4.2 `Area`: 一个半开区间内存范围

定义在 `abstract-machine/am/include/am.h`：

```c
typedef struct {
  void *start, *end;
} Area;
```

表示 `[start, end)`。

这个结构很小，但非常常见，用来描述：

- 栈空间
- 堆空间
- 地址空间边界
- MMIO 或内存段范围

例如：

- `kcontext()` 接收一个 `Area kstack`
- `AddrSpace.area` 表示用户虚拟地址范围

### 4.3 `Event`: trap 解析后的抽象事件

定义在 `abstract-machine/am/include/am.h`：

```c
typedef struct {
  enum {
    EVENT_NULL = 0,
    EVENT_YIELD, EVENT_SYSCALL, EVENT_PAGEFAULT, EVENT_ERROR,
    EVENT_IRQ_TIMER, EVENT_IRQ_IODEV,
  } event;
  uintptr_t cause, ref;
  const char *msg;
} Event;
```

`mcause` 是底层机器异常号，而 `Event` 是上层更容易理解的抽象：

- `11 + a7==-1` -> `EVENT_YIELD`
- `11 + a7!= -1` -> `EVENT_SYSCALL`
- `12/13/15` -> `EVENT_PAGEFAULT`

这层抽象的价值是：

> 上层内核逻辑不必直接和硬件异常号耦合。

### 4.4 `AddrSpace`: 一个进程的地址空间描述

定义在 `abstract-machine/am/include/am.h`：

```c
typedef struct {
  int pgsize;
  Area area;
  void *ptr;
} AddrSpace;
```

字段含义：

| 字段 | 含义 |
| --- | --- |
| `pgsize` | 页大小，通常是 `PGSIZE` |
| `area` | 允许给用户程序使用的虚拟地址范围 |
| `ptr` | 页表根指针，在 RISC-V/NEMU 下就是页目录基址 |

在当前 `vme.c` 里：

- `protect(&pcb->as)` 会创建用户页目录
- `as->area` 被设为 `0x40000000 ~ 0x80000000`
- `as->ptr` 指向该进程的页表根
- 同时复制内核映射进去

所以用户态和内核态并不是完全隔离在两张毫不相干的页表里，而是：

> 每个进程的页表都包含“用户区映射 + 一份共享的内核映射”。

### 4.5 `PCB`: 进程控制块

定义在 `nanos-lite/include/proc.h`：

```c
typedef union {
  uint8_t stack[STACK_SIZE] PG_ALIGN;
  struct {
    Context *cp;
    AddrSpace as;
    uintptr_t max_brk;
  };
} PCB;
```

这里用了 `union`，很有意思。

#### 为什么 `PCB` 既像栈，又像结构体？

因为这个实现把：

- 进程的内核栈
- 进程的元数据

放在了同一块对象里。

你可以把它理解为：

- `stack[]` 是这块 PCB 占据的原始内存
- 这块内存的低地址处又复用成 `cp/as/max_brk`
- `Context` 则通常放在这块栈空间的高地址往下压

这是一种教学代码里很常见的“把栈和进程描述放在一起”的做法，好处是简单，调试时也容易从栈顶直接找到 PCB。

字段含义：

| 字段 | 含义 |
| --- | --- |
| `cp` | 当前可恢复的上下文指针，即这个进程下次被调度时要恢复的 `Context` |
| `as` | 地址空间描述，负责页表和用户虚拟地址范围 |
| `max_brk` | 当前进程程序 break 的上界，用于 `brk` / 堆扩展 |

### 4.6 页表虽然没单独写成结构体，但它也是关键“隐式数据结构”

在 `abstract-machine/am/src/riscv/nemu/vme.c` 里，`map()` 用的是两级页表逻辑：

- `PDX(va)` 取一级索引
- `PTX(va)` 取二级索引
- `pte1` 指向页目录项
- `pte0` 指向页表项

它虽然没有写成：

```c
struct PTE { ... }
```

但从实现上看，实际依然在维护一个标准的页表树结构。

这里最重要的关系是：

- `AddrSpace.ptr` 指向页表根
- `Context.pdir` 保存当前上下文对应的页表根
- `satp` 是 CPU 当前生效的页表根寄存器

于是切换上下文的时候，实际上也在切换地址空间。

---

## 5. 这些结构是怎么连起来的

### 5.1 创建用户进程时

`context_uload()` 的关键步骤：

1. `protect(&pcb->as)`  
   为进程建立地址空间，并复制内核映射。
2. 给用户栈分配物理页并映射到用户虚拟地址顶端。
3. `loader()`  
   解析 ELF，把程序段映射进 `pcb->as`。
4. `ucontext(&pcb->as, kstack, entry)`  
   在内核栈顶构造一份初始 `Context`：
   - `mepc = entry`
   - `pdir = as->ptr`
   - `np = USER`
5. 把用户栈顶写进 `cp->GPRx`，也就是 `a0/sp` 所对应的位置，作为用户程序启动时的栈。

### 5.2 进程被调度出去时

当 trap 发生时，当前 CPU 现场会被保存成 `prev Context`，然后：

```c
current->cp = prev;
```

这表示“把当前进程的新现场记住”。

### 5.3 进程被调度回来时

调度器返回：

```c
return current->cp;
```

然后 trap 返回路径就会恢复这份 `Context`，包括：

- 通用寄存器
- `mepc`
- `mstatus`
- `pdir -> satp`

这时进程就“继续跑”了。

---

## 6. 结合这个项目，怎样理解“模式切换 + 地址空间切换”

最容易混淆的是这两件事：

1. 特权级切换
2. 地址空间切换

它们不是一回事。

### 6.1 特权级切换

这是：

- `ecall`
- 中断
- 异常
- `mret`

这些指令和 trap 机制在做的事。

本质上是 CPU 当前执行权限从一个级别切到另一个级别。

### 6.2 地址空间切换

这是：

- `satp` 改了没
- 当前页表根换了没

在做的事。

本质上是：

> 同一个虚拟地址，在不同页表下会映射到不同物理页。

### 6.3 在这个仓库里，两者通常绑在一次 trap 返回里一起发生

例如：

1. 用户进程 A 执行 `yield`
2. trap 进入内核
3. `schedule()` 选中进程 B
4. `__am_switch()` 把 `satp` 改成 B 的页表
5. `mret` 返回到 B 的 `mepc`

于是看起来像“一次 trap 就完成了一切”，但其实内部做了两层恢复：

- 权限/控制流恢复：`mret`
- 虚拟地址空间恢复：`satp <- c->pdir`

---

## 7. 一个最小的脑图模型

如果只保留最重要的理解，可以记住下面这几句话：

1. `Context` 是“CPU 现场 + 页表根 + 返回模式”的打包快照。
2. `PCB` 是“进程自己的内核栈 + 地址空间 + 当前上下文指针”的容器。
3. `AddrSpace` 描述一套页表和一段用户虚拟地址范围。
4. trap 进入时由 `trap.S` 在内核栈上构造 `Context`。
5. `__am_irq_handle()` 把底层异常翻译成 `Event`。
6. `do_syscall()` 和 `schedule()` 决定“接下来应该返回到谁”。
7. `__am_switch()` 负责把 `Context.pdir` 写回 `satp`。
8. `mret` 最终把控制流送回被恢复的那份上下文。

---

## 8. 这份笔记对应你前面那个 `Context` 提问的最终总结

你前面看到的：

```c
struct Context {
  union {
    struct {
      uintptr_t *pdir;
      uintptr_t gpr_body[NR_REGS - 1];
    };
    uintptr_t gpr[NR_REGS];
  };
  uintptr_t mcause;
  uintptr_t mstatus;
  uintptr_t mepc;
  uintptr_t np;
};
```

可以用一句话总结成：

> 它不是“寄存器本体”，而是一份由 trap 入口构造出来的、足以恢复一个 RISC-V 执行现场的快照，其中既包含真正的寄存器值，也包含软件额外保存的页表和返回模式信息。

