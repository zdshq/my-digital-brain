# NJU-ICS2025-PA x86 寄存器详解

## 说明

- 这份笔记按“先 32/64 位通用主线，再看系统寄存器和项目里的 trap 上下文”来组织。
- 当前仓库与 x86 最相关的文件有：
  - `abstract-machine/am/include/arch/x86-nemu.h`
  - `abstract-machine/am/src/x86/nemu/cte.c`
  - `abstract-machine/am/src/x86/nemu/trap.S`
  - `abstract-machine/am/src/x86/x86.h`
- x86 的寄存器体系比 RISC-V 历史包袱更重，名字更多，类别也更多。

---

## 1. 先建立一个整体印象

x86 寄存器大致可以分为：

1. 通用寄存器
2. 指令指针寄存器
3. 标志寄存器
4. 段寄存器
5. 控制寄存器
6. 描述符表相关寄存器
7. 调试寄存器
8. 浮点 / SIMD / 向量寄存器
9. 模型专用寄存器 MSR

如果你是从 RISC-V 过来的，可以先记住一个最大的区别：

> RISC-V 的寄存器体系更规整，x86 的寄存器体系则更“历史演化型”，兼容包袱很重，但系统软件细节也因此更多。

---

## 2. x86 通用寄存器

### 2.1 经典 8 个通用寄存器

从 16 位时代到 32 位，再到 64 位，这 8 个寄存器一直都在。

| 16 位名 | 32 位名 | 64 位名 | 常见用途 |
| --- | --- | --- | --- |
| `AX` | `EAX` | `RAX` | 累加器，很多指令默认使用；函数返回值常放这里 |
| `BX` | `EBX` | `RBX` | 基址寄存器，历史上常用于地址计算 |
| `CX` | `ECX` | `RCX` | 计数寄存器，循环、移位、字符串指令常用 |
| `DX` | `EDX` | `RDX` | 数据寄存器，乘除法、I/O 端口操作常见 |
| `SI` | `ESI` | `RSI` | 源索引寄存器，字符串/内存拷贝常用 |
| `DI` | `EDI` | `RDI` | 目标索引寄存器，字符串/内存拷贝常用 |
| `BP` | `EBP` | `RBP` | 基址/帧指针，常作栈帧基址 |
| `SP` | `ESP` | `RSP` | 栈指针 |

### 2.2 64 位时代新增的寄存器

x86-64 又增加了：

- `R8`
- `R9`
- `R10`
- `R11`
- `R12`
- `R13`
- `R14`
- `R15`

这让 x86-64 的寄存器数量比 32 位时代充裕很多，也显著改善了编译器生成代码的自由度。

### 2.3 低位别名

x86 还有一个很“祖传”的特点：同一个寄存器有多个低位别名。

以 `RAX` 为例：

- `RAX`：64 位
- `EAX`：低 32 位
- `AX`：低 16 位
- `AH`：低 8 位高半字节
- `AL`：低 8 位低半字节

类似地还有：

- `RBX/EBX/BX/BH/BL`
- `RCX/ECX/CX/CH/CL`
- `RDX/EDX/DX/DH/DL`

在 64 位模式里还新增了很多 8 位别名，如：

- `SIL`
- `DIL`
- `BPL`
- `SPL`
- `R8B` 到 `R15B`

### 2.4 函数调用中最关键的几个

#### `RSP/ESP`

- 当前栈顶
- `call` 会把返回地址压栈
- `ret` 会从栈顶取返回地址

#### `RBP/EBP`

- 经常被当成帧指针
- 尤其在调试信息友好、禁用某些优化时更常见

#### `RAX/EAX`

- 返回值常放这里
- 乘除法、某些特殊指令也经常隐式使用它

#### `RSI/RDI`

- 在字符串指令和很多 ABI 里都很重要
- 例如 x86-64 SysV ABI 中，前几个参数会放在：
  - `RDI`
  - `RSI`
  - `RDX`
  - `RCX`
  - `R8`
  - `R9`

---

## 3. 指令指针寄存器

### 3.1 `IP / EIP / RIP`

这就是 x86 的程序计数器：

- `IP`：16 位
- `EIP`：32 位
- `RIP`：64 位

作用：

- 指向下一条将要执行的指令

和 RISC-V 的 `pc` 一样，它不是一个普通 GPR。

#### 为什么它很重要？

因为：

- 跳转会改它
- `call` 会把“下一条地址”压栈再跳走
- trap / interrupt 会把当前控制流现场保存起来
- `iret/iretq` 会恢复它

---

## 4. 标志寄存器 `FLAGS/EFLAGS/RFLAGS`

### 4.1 它是什么

这是 x86 的状态与控制寄存器：

- `FLAGS`：16 位
- `EFLAGS`：32 位
- `RFLAGS`：64 位

它同时承担两件事：

1. 保存算术/逻辑运算结果状态
2. 保存处理器控制位

### 4.2 最常见的标志位

| 标志位 | 含义 |
| --- | --- |
| `CF` | Carry Flag，进位/借位 |
| `PF` | Parity Flag，低字节奇偶校验 |
| `AF` | Auxiliary Carry，BCD 等历史用途 |
| `ZF` | Zero Flag，结果是否为 0 |
| `SF` | Sign Flag，结果符号位 |
| `TF` | Trap Flag，单步调试 |
| `IF` | Interrupt Flag，是否允许可屏蔽中断 |
| `DF` | Direction Flag，字符串指令方向 |
| `OF` | Overflow Flag，有符号溢出 |
| `IOPL` | I/O privilege level |
| `NT` | Nested Task，任务切换相关历史位 |
| `RF` | Resume Flag，调试相关 |
| `VM` | Virtual-8086 mode |
| `AC` | Alignment Check |
| `ID` | 是否支持 `CPUID` |

### 4.3 和系统软件最相关的几个

#### `IF`

- 类似“全局中断开关”
- 在系统内核里非常重要

#### `ZF/SF/CF/OF`

- 很多条件跳转直接依赖这些位
- 例如：
  - `jz/je`
  - `jnz/jne`
  - `jc`
  - `jo`

---

## 5. 段寄存器

x86 的段寄存器有：

- `CS`
- `DS`
- `SS`
- `ES`
- `FS`
- `GS`

### 5.1 它们原本是做什么的

早期 x86 没有今天这种统一平坦地址空间时，内存访问要靠“段 + 偏移”组合形成线性地址。

因此会有：

- 代码段 `CS`
- 数据段 `DS`
- 栈段 `SS`
- 额外段 `ES`

### 5.2 现代系统里为什么还要知道它们

虽然现代 32/64 位系统通常使用“平坦内存模型”，分段的作用被弱化了，但这些寄存器在系统层面仍然重要：

- `CS` 依然决定当前代码段属性和当前特权级 CPL
- `SS` 仍和栈语义相关
- `FS/GS` 常用于线程局部存储 TLS、每 CPU 数据等

### 5.3 `CS` 为什么特别重要

x86 区分 ring0/ring3，当前特权级 CPL 通常从：

- 当前 `CS` 选择子的最低两位

体现出来。

也就是说：

> x86 不是靠一个专门叫“mode”的普通寄存器来区分用户态/内核态，而是通过段选择子和描述符权限等级共同体现当前 ring。

---

## 6. 控制寄存器

这是 x86 内核最离不开的一类寄存器。

### 6.1 `CR0`

功能很多，最关键的两个位是：

| 位 | 含义 |
| --- | --- |
| `PE` | Protection Enable，开启保护模式 |
| `PG` | Paging，开启分页 |

所以：

- 没开 `PE`，就不是保护模式
- 没开 `PG`，就没有分页地址翻译

### 6.2 `CR2`

发生 page fault 时，CPU 会把出错线性地址写到 `CR2`。

这和 RISC-V 的 `mtval/stval` 有一点类似，都是“出错地址线索”。

### 6.3 `CR3`

这是最重要的分页寄存器之一：

- 指向当前页表根

所以：

> x86 切换进程地址空间时，最常见的动作之一就是改 `CR3`。

当前仓库的 `abstract-machine/am/include/arch/x86-nemu.h` 里，`Context` 就显式放了：

```c
void *cr3;
```

这跟 RISC-V `Context` 里放 `pdir/satp` 是同类事情。

### 6.4 `CR4`

用于控制一堆扩展特性，例如：

- `PAE`
- `PSE`
- `SMEP`
- `SMAP`
- `OSFXSR`
- `OSXSAVE`

当前仓库的 `x86.h` 里至少定义了：

- `CR4_PAE`

说明分页扩展相关能力和它直接相关。

### 6.5 `CR8`

主要出现在 x86-64，用于中断优先级控制。

不是所有学习阶段都会马上用到，但系统编程里会见到。

---

## 7. 描述符表相关寄存器

x86 的系统编程还离不开这些寄存器：

- `GDTR`
- `IDTR`
- `LDTR`
- `TR`

### 7.1 `GDTR`

Global Descriptor Table Register。

它指向 GDT，里面存全局段描述符。

### 7.2 `IDTR`

Interrupt Descriptor Table Register。

它指向 IDT，里面存中断/异常入口描述符。

当前仓库的 `x86/nemu/cte.c` 里就做了：

- 构造 `idt[256]`
- `set_idt(idt, sizeof(idt))`

这就是在初始化 `IDTR` 指向的中断描述符表。

### 7.3 `LDTR`

Local Descriptor Table Register。

现代普通内核不会像早期那样频繁使用，但体系结构里仍然存在。

### 7.4 `TR`

Task Register。

它指向 TSS。

即使现代 OS 很少使用“硬件任务切换”，TSS 仍常用于：

- ring 切换时指定内核栈

---

## 8. 调试寄存器

主要包括：

- `DR0`
- `DR1`
- `DR2`
- `DR3`
- `DR6`
- `DR7`

典型用途：

- 设置硬件断点
- 跟踪调试

其中：

- `DR0 ~ DR3` 常放断点地址
- `DR6` 记录调试状态
- `DR7` 控制断点使能和条件

---

## 9. 浮点与 SIMD/向量寄存器

### 9.1 x87 FPU 栈寄存器

经典 x87 有 8 个栈式浮点寄存器：

- `ST(0) ~ ST(7)`

这是一套比较老的机制，现在更多作为兼容存在。

### 9.2 MMX

- 复用了 x87 的物理资源
- 主要做早期多媒体整数向量运算

### 9.3 SSE/AVX 系列

现代最常见的是：

- `XMM0 ~ XMM15/31`
- `YMM0 ~ YMM15/31`
- `ZMM0 ~ ZMM31`

以及配套控制寄存器：

- `MXCSR`

这些寄存器广泛用于：

- 浮点计算
- 向量化
- 加密
- 图像处理
- AI/数值计算中的 SIMD 优化

如果内核支持这些扩展，就必须在上下文切换时考虑对应状态的保存与恢复。

---

## 10. 模型专用寄存器 MSR

MSR 不是传统意义上的“通用寄存器”，但在 x86 系统软件里非常重要。

常见例子：

- `EFER`
- `STAR/LSTAR/SFMASK`
- `SYSENTER_CS`
- `SYSENTER_EIP`
- `SYSENTER_ESP`
- 各类 APIC、性能计数器、功耗管理寄存器

其中比较典型的是：

### 10.1 `EFER`

常用于控制：

- 长模式启用
- `SYSCALL/SYSRET`

### 10.2 `STAR/LSTAR/SFMASK`

在 x86-64 下，`SYSCALL/SYSRET` 机制会依赖这些 MSR 指定：

- syscall 入口地址
- 段选择子
- 返回时需要屏蔽的 RFLAGS 位

---

## 11. x86 如何区分用户态和内核态

这是和你前面问 RISC-V 类似的一个好问题。

在 x86 里，一般说的是 ring：

- ring0：内核态
- ring3：用户态

区分并不是靠某个普通 GPR，而是靠：

- `CS` 当前段选择子的 CPL
- 描述符里的 DPL
- 访问时的权限检查

所以和 RISC-V 一样：

> 不是“换了一套流水线”，而是“同一套 CPU 在不同权限级下执行，并在取指、访存、特权指令执行时做权限检查”。

---

## 12. 当前仓库里的 x86 trap 上下文

在 `abstract-machine/am/include/arch/x86-nemu.h` 里：

```c
struct Context {
  uintptr_t esi, ebx, eax, eip, edx, eflags, ecx, cs, esp, edi, ebp;
  void *cr3;
  int irq;
};
```

这说明当前项目的 x86 上下文至少关心这些内容：

- 若干 GPR
- `eip`
- `eflags`
- `cs`
- `esp`
- `cr3`
- `irq`

### 12.1 `irq` 的作用

它相当于当前 trap 的中断号/异常号。

在 `x86/nemu/trap.S` 里：

```asm
__am_vecsys:  pushl $0x80; jmp __am_asm_trap
__am_vectrap: pushl $0x81; jmp __am_asm_trap
__am_irq0:    pushl $32;   jmp __am_asm_trap
```

也就是说进入汇编统一入口前，会先把“中断号”压栈。

### 12.2 `pushal` 为什么关键

在 `x86/nemu/trap.S` 里：

```asm
pushal
```

它会按既定顺序把一组通用寄存器压栈。

再配合硬件自动压入的：

- `EIP`
- `CS`
- `EFLAGS`

最终就能在栈上形成一份 `Context` 兼容布局。

### 12.3 `iret`

trap 返回使用：

```asm
iret
```

它会从栈上恢复：

- `EIP`
- `CS`
- `EFLAGS`

必要时还会恢复更低特权级返回所需的栈信息。

这和 RISC-V 的 `mret/sret` 是同类角色，只是具体机制不同。

---

## 13. x86 和 RISC-V 寄存器体系的一个直观对比

### 13.1 RISC-V

- 通用寄存器更多地“平铺命名”
- 特权机制更规整
- CSR 设计清晰
- 历史包袱较少

### 13.2 x86

- 有大量历史兼容设计
- 通用寄存器命名跨越 16/32/64 位时代
- 段、页表、描述符表、MSR、控制寄存器等机制很多
- 系统编程细节更丰富，也更容易让人觉得“杂”

---

## 14. 一页纸总结

最值得先记住的点如下：

1. `EAX/RAX`、`ESP/RSP`、`EBP/RBP`、`EIP/RIP` 是最核心的一组通用/控制流寄存器。
2. `RFLAGS/EFLAGS` 保存条件码和中断开关，其中 `IF` 很重要。
3. `CS/SS/DS/ES/FS/GS` 是段寄存器，现代系统里 `CS`、`FS`、`GS` 仍尤其重要。
4. `CR0` 控制保护模式和分页，`CR2` 记录 page fault 地址，`CR3` 指向当前页表根，`CR4` 控制扩展特性。
5. `GDTR/IDTR/TR` 是系统表和任务状态的重要入口。
6. `XMM/YMM/ZMM` 是现代向量计算的主力寄存器。
7. x86 用 ring 和描述符权限区分用户态/内核态，不是用某个普通寄存器单独区分。
8. 当前仓库的 x86 `Context` 里显式保留了 `eip/eflags/cs/esp/cr3/irq`，正好对应 trap 返回和地址空间恢复最关键的状态。

