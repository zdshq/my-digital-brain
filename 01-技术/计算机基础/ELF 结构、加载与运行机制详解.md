# ELF 结构、加载与运行机制详解

## 1. ELF 是什么

ELF，`Executable and Linkable Format`，是 Unix/Linux 世界中最核心的二进制文件格式之一。它并不只服务于“可执行文件”，还同时服务于：

- 可重定位目标文件：编译器输出的 `.o`
- 可执行文件：最终可运行程序
- 共享目标文件：动态库 `.so`
- Core Dump：进程崩溃后的转储文件

从职责上看，ELF 一次性承担了三类工作：

| 视角 | 关注点 | 主要消费者 |
| --- | --- | --- |
| 编译/汇编后 | 代码和数据如何组织 | 汇编器、链接器 |
| 链接时 | 符号如何解析、重定位如何完成 | 静态链接器 `ld` |
| 装载和运行时 | 哪些内容映射进内存、入口点在哪里、依赖哪些动态库 | 内核、动态链接器 `ld.so` |

因此，理解 ELF 的关键不是把它看成“一个文件头加一堆段/节”，而是要把它看成：

- 一种**链接视图**：围绕 `section`（节）组织，服务于链接
- 一种**装载视图**：围绕 `segment`（段）组织，服务于内存映射和执行

## 2. ELF 的两种核心视图

```mermaid
flowchart TD
    A[ELF 文件] --> B[链接视图 Section View]
    A --> C[装载视图 Segment View]

    B --> B1[.text 代码节]
    B --> B2[.rodata 只读数据节]
    B --> B3[.data 已初始化数据节]
    B --> B4[.bss 未初始化数据节]
    B --> B5[.symtab/.strtab 符号与字符串]
    B --> B6[.rela.* 重定位信息]

    C --> C1[PT_LOAD RX 代码段]
    C --> C2[PT_LOAD RW 数据段]
    C --> C3[PT_INTERP 动态链接器路径]
    C --> C4[PT_DYNAMIC 动态链接信息]
    C --> C5[PT_GNU_STACK/PT_GNU_RELRO 安全属性]
```

最容易混淆的一点是：**节和段不是一回事**。

| 对比项 | Section 节 | Segment 段 |
| --- | --- | --- |
| 面向阶段 | 链接阶段 | 装载/运行阶段 |
| 描述表 | `Section Header Table` | `Program Header Table` |
| 典型内容 | `.text`、`.data`、`.symtab` | `PT_LOAD`、`PT_INTERP`、`PT_DYNAMIC` |
| 是否必须给内核看 | 不是 | 是 |
| 是否会直接映射为进程虚拟内存区域 | 不一定 | 会 |
| 粒度 | 更细 | 更粗 |

一个常见关系是：**多个 section 会被链接器归并进同一个 segment**。例如：

- `.text`、`.rodata` 往往进入一个只读可执行的 `PT_LOAD`
- `.data`、`.bss` 往往进入一个可读可写的 `PT_LOAD`

## 3. ELF 文件总体布局

一个典型 ELF 文件从文件布局上可以概括成下面这样：

```mermaid
flowchart TB
    H[ELF Header]
    P[Program Header Table]
    S1[各类 Section/Segment 内容]
    S2[Section Header Table]

    H --> P --> S1 --> S2
```

需要强调两点：

1. `Program Header Table` 对于装载非常重要，内核主要依赖它。
2. `Section Header Table` 对运行本身并不是必需的，很多精简或特殊构造的 ELF 可以没有它；即使存在，内核在执行时通常也不需要读取它。

## 4. ELF Header：总控头

ELF 文件开头是一个固定格式的总控头，用来告诉系统“这到底是什么文件、该怎么看后面的结构”。

### 4.1 ELF Header 的核心字段

| 字段            | 含义                      | 说明                                    |
| ------------- | ----------------------- | ------------------------------------- |
| `e_ident`     | 身份标识                    | 包含魔数、位宽、大小端、ABI 等                     |
| `e_type`      | 文件类型                    | `ET_REL`、`ET_EXEC`、`ET_DYN`、`ET_CORE` |
| `e_machine`   | 目标架构                    | 如 `x86_64`、`AArch64`、`RISC-V`         |
| `e_version`   | ELF 版本                  | 通常为当前版本                               |
| `e_entry`     | 入口虚拟地址                  | 程序起始执行地址                              |
| `e_phoff`     | Program Header Table 偏移 | 段表在文件中的位置                             |
| `e_shoff`     | Section Header Table 偏移 | 节表在文件中的位置                             |
| `e_flags`     | 架构相关标志                  | 不同 ISA 含义不同                           |
| `e_ehsize`    | ELF Header 大小           | 头本身大小                                 |
| `e_phentsize` | 单个 Program Header 大小    | 配合 `e_phnum` 使用                       |
| `e_phnum`     | Program Header 数量       | 段表项个数                                 |
| `e_shentsize` | 单个 Section Header 大小    | 配合 `e_shnum` 使用                       |
| `e_shnum`     | Section Header 数量       | 节表项个数                                 |
| `e_shstrndx`  | 节名字符串表索引                | 指向 `.shstrtab`                        |

### 4.2 `e_ident` 的内容

`e_ident` 里最重要的是：

| 子字段 | 作用 |
| --- | --- |
| `0x7f 'E' 'L' 'F'` | ELF 魔数，快速判断文件类型 |
| `EI_CLASS` | `ELF32` 或 `ELF64` |
| `EI_DATA` | 小端或大端 |
| `EI_OSABI` | ABI 约定 |

如果连魔数、架构、位宽都不匹配，内核会直接拒绝执行。

### 4.3 常见 ELF 类型

| `e_type` | 名称 | 典型文件 |
| --- | --- | --- |
| `ET_REL` | 可重定位文件 | `.o` |
| `ET_EXEC` | 可执行文件 | 传统非 PIE 程序 |
| `ET_DYN` | 共享对象 | `.so`，以及现代 PIE 主程序 |
| `ET_CORE` | Core 文件 | 崩溃转储 |

这里有一个非常重要的现代实践：**PIE 可执行文件常常也是 `ET_DYN`**。  
原因是 PIE 需要像共享库一样在运行时被放到随机基址上，以配合 ASLR。

## 5. Program Header Table：内核真正关心的装载描述

Program Header Table 中的每一项描述一个 segment。对装载器而言，这些项比 section 更重要。

### 5.1 Program Header 的核心字段

| 字段 | 含义 |
| --- | --- |
| `p_type` | 段类型 |
| `p_offset` | 段在文件中的偏移 |
| `p_vaddr` | 段映射后的虚拟地址 |
| `p_paddr` | 物理地址，现代通用 OS 通常忽略 |
| `p_filesz` | 文件中占用的字节数 |
| `p_memsz` | 映射到内存后占用的字节数 |
| `p_flags` | 权限位，`R/W/X` |
| `p_align` | 对齐要求 |

### 5.2 为什么 `p_filesz` 和 `p_memsz` 可以不同

这是理解 `.bss` 的关键：

- `.data` 需要文件里真实存储初值
- `.bss` 表示“未初始化但运行时需要占内存的数据”
- 因此装载时常见 `p_memsz > p_filesz`

多出来的那一部分不会从磁盘读，而是由内核补零。这就是“未初始化全局变量默认值为 0”的底层来源之一。

### 5.3 常见 Segment 类型

| `p_type` | 作用 | 是否常见 |
| --- | --- | --- |
| `PT_LOAD` | 需要映射到内存中的可装载段 | 非常常见 |
| `PT_INTERP` | 指定动态链接器路径 | 动态程序常见 |
| `PT_DYNAMIC` | 动态链接信息 | 动态程序常见 |
| `PT_PHDR` | Program Header Table 自身位置 | 常见 |
| `PT_NOTE` | 附加说明信息 | 常见 |
| `PT_TLS` | 线程局部存储模板 | 视程序而定 |
| `PT_GNU_STACK` | 栈执行权限说明 | Linux 常见 |
| `PT_GNU_RELRO` | 标记可在重定位后变只读的区域 | Linux 常见 |

### 5.4 一个典型可执行文件的装载视图

```mermaid
flowchart TB
    A[PT_LOAD: RX]
    B[PT_LOAD: RW]
    C[PT_INTERP]
    D[PT_DYNAMIC]
    E[PT_GNU_STACK]
    F[PT_GNU_RELRO]

    A --> A1[.text]
    A --> A2[.rodata]
    B --> B1[.data]
    B --> B2[.bss]
    D --> D1[.dynamic]
```

## 6. Section Header Table：链接器和分析工具更关心的结构

Section Header Table 主要服务于链接、调试、反汇编、静态分析等工作。

### 6.1 Section Header 的核心字段

| 字段 | 含义 |
| --- | --- |
| `sh_name` | 节名在 `.shstrtab` 中的偏移 |
| `sh_type` | 节类型 |
| `sh_flags` | 属性，如可写、可分配、可执行 |
| `sh_addr` | 装载后地址 |
| `sh_offset` | 文件偏移 |
| `sh_size` | 节大小 |
| `sh_link` | 关联节索引 |
| `sh_info` | 附加语义信息 |
| `sh_addralign` | 对齐要求 |
| `sh_entsize` | 固定大小表项的元素尺寸 |

### 6.2 常见 Section

| Section | 作用 | 是否参与运行时 |
| --- | --- | --- |
| `.text` | 机器指令代码 | 是 |
| `.rodata` | 只读常量数据 | 是 |
| `.data` | 已初始化全局/静态变量 | 是 |
| `.bss` | 未初始化全局/静态变量 | 是 |
| `.symtab` | 完整符号表 | 一般否 |
| `.strtab` | 普通字符串表 | 一般否 |
| `.dynsym` | 动态符号表 | 是 |
| `.dynstr` | 动态字符串表 | 是 |
| `.rela.dyn` / `.rel.dyn` | 一般动态重定位表 | 是 |
| `.rela.plt` / `.rel.plt` | PLT 相关重定位表 | 是 |
| `.got` | 全局偏移表 | 是 |
| `.got.plt` | PLT 使用的 GOT 项 | 是 |
| `.plt` | 过程链接表桩代码 | 是 |
| `.dynamic` | 动态装载所需元信息 | 是 |
| `.interp` | 动态链接器路径 | 是 |
| `.init_array` | 构造函数数组 | 是 |
| `.fini_array` | 析构函数数组 | 是 |
| `.eh_frame` | 异常回溯/栈展开信息 | 常见 |
| `.debug_*` | 调试信息 | 否 |

### 6.3 `.symtab` 和 `.dynsym` 的区别

| 项目 | `.symtab` | `.dynsym` |
| --- | --- | --- |
| 用途 | 更完整的静态符号信息 | 运行时动态链接需要的符号 |
| 是否可被 `strip` 去掉 | 常常会 | 一般不能随便去掉 |
| 典型消费者 | 链接器、调试器、反汇编器 | 动态链接器 |

### 6.4 `.strtab`、`.dynstr`、`.shstrtab`

字符串通常不会直接嵌在别的表项里，而是通过偏移引用字符串表：

| 节名 | 作用 |
| --- | --- |
| `.strtab` | 普通符号字符串表 |
| `.dynstr` | 动态符号和动态依赖字符串表 |
| `.shstrtab` | 节名字符串表 |

## 7. 符号与重定位：ELF 真正“能链接起来”的原因

如果没有符号表和重定位信息，编译器生成的各个 `.o` 无法被拼装成一个完整程序。

### 7.1 符号是什么

“符号”可以理解为带名字的地址或待解析实体，例如：

- 函数名：`main`、`printf`
- 全局变量名
- 节名对应的基址

一个符号表项通常包含：

| 字段 | 含义 |
| --- | --- |
| 名字 | 在字符串表中的偏移 |
| 值 | 常常是地址或偏移 |
| 大小 | 符号大小 |
| 类型 | 函数、对象、节、文件等 |
| 绑定属性 | 局部、全局、弱符号 |
| 所属节 | 符号定义在哪个 section |

### 7.2 为什么需要重定位

编译单个 `.c` 文件时，编译器通常不知道：

- 外部函数最终会被链接到什么地址
- 当前函数、全局变量在最终可执行文件中的绝对地址
- 动态库里的函数运行时会被装载到哪里

因此编译器先在指令或数据中留下“待修补位置”，再由链接器或动态链接器根据重定位表完成修补。

### 7.3 重定位条目的抽象语义

重定位通常可抽象成下面几个量：

| 记号 | 含义 |
| --- | --- |
| `S` | 符号地址 |
| `A` | 附加数 Addend |
| `P` | 被修补位置的地址 |
| `B` | 装载基址 |
| `GOT` | 对应 GOT 表项地址 |
| `L` | 对应 PLT 表项地址 |

典型计算形式例如：

| 形式 | 含义 |
| --- | --- |
| `S + A` | 绝对地址修补 |
| `S + A - P` | PC 相对修补 |
| `B + A` | 基址相关修补 |

### 7.4 `REL` 与 `RELA`

| 类型 | Addend 放哪 |
| --- | --- |
| `REL` | 隐含在被修补位置原内容里 |
| `RELA` | 显式保存在重定位表项里 |

在 `x86_64` 上，常见的是 `RELA`。

## 8. 从源代码到 ELF，再到进程运行

```mermaid
flowchart LR
    A[源代码 .c/.cpp] --> B[编译器]
    B --> C[可重定位文件 .o]
    C --> D[静态链接器 ld]
    D --> E[可执行 ELF 或 .so]
    E --> F[execve]
    F --> G[内核装载 ELF]
    G --> H[动态链接器 ld.so]
    H --> I[_start]
    I --> J[libc 初始化]
    J --> K[main]
```

这张图里的每一步都对应不同的软件组件：

| 阶段 | 主要组件 | 主要任务 |
| --- | --- | --- |
| 编译 | 编译器、汇编器 | 生成 `.o` |
| 静态链接 | `ld` | 合并节、解析符号、生成段、写入口地址 |
| 系统装载 | 内核 | 校验 ELF、映射段、准备栈和辅助向量 |
| 动态链接 | `ld.so` | 加载共享库、做运行时重定位 |
| 启动运行 | `crt`、`libc` | 调构造函数，最终进入 `main` |

## 9. 内核如何装载 ELF

这里开始进入“程序是如何真正跑起来”的核心。

### 9.1 `execve()` 触发装载

当 shell 或父进程调用：

```c
execve(path, argv, envp);
```

内核会：

1. 打开目标文件
2. 读取 ELF Header
3. 校验魔数、架构、权限、文件类型
4. 读取 Program Header Table
5. 为新程序建立地址空间
6. 按 `PT_LOAD` 描述把段映射进虚拟内存
7. 准备用户栈、参数、环境变量、辅助向量
8. 如果存在 `PT_INTERP`，先装载动态链接器
9. 把控制权转交给入口地址

### 9.2 内核装载过程时序图

```mermaid
sequenceDiagram
    participant P as 旧进程上下文
    participant K as 内核
    participant L as 动态链接器 ld.so
    participant E as ELF 程序入口
    participant M as main

    P->>K: execve(path, argv, envp)
    K->>K: 读取 ELF Header
    K->>K: 解析 Program Header Table
    K->>K: 映射 PT_LOAD 段到新地址空间
    K->>K: 建立用户栈，写入 argv/envp/auxv
    alt 存在 PT_INTERP
        K->>K: 装载解释器 ld.so
        K->>L: 从解释器入口开始执行
        L->>L: 加载 DT_NEEDED 共享库
        L->>L: 执行重定位与初始化
        L->>E: 跳转到程序 e_entry
    else 静态可执行文件
        K->>E: 直接跳转到 e_entry
    end
    E->>M: 经运行时启动代码最终进入 main
```

### 9.3 内核映射 `PT_LOAD` 段时做了什么

以 Linux 为例，内核会依据每个 `PT_LOAD` 的：

- `p_offset`
- `p_vaddr`
- `p_filesz`
- `p_memsz`
- `p_flags`
- `p_align`

来建立类似 `mmap` 的文件映射。其效果是：

| 段属性 | 典型权限 | 典型内容 |
| --- | --- | --- |
| 代码段 | `R-X` | `.text`、部分 `.rodata` |
| 数据段 | `RW-` | `.data`、`.bss` |
| 只读数据 | `R--` 或并入代码段 | 常量、字符串字面量 |

如果 `p_memsz > p_filesz`，多出来的内存会被清零，这一部分通常对应 `.bss`。

### 9.4 为什么内核主要看 Program Header，而不是 Section Header

因为内核的目标是“把程序跑起来”，它关心的是：

- 哪些字节要映射进内存
- 映射到哪个虚拟地址
- 该给什么权限
- 入口点在哪
- 是否需要动态链接器

这些信息都在 `Program Header Table` 中。  
而 section 更多是链接与分析语义，例如符号、重定位、调试信息。

## 10. 进程初始用户栈是怎么准备的

在用户态第一条指令执行前，内核已经把初始栈布置好了。

一个简化后的布局可以表示为：

```mermaid
flowchart TB
    A[高地址]
    B[环境变量字符串]
    C[参数字符串]
    D[auxv 辅助向量]
    E[NULL]
    F[envp 指针数组]
    G[NULL]
    H[argv 指针数组]
    I[argc]
    J[低地址]

    A --> B --> C --> D --> E --> F --> G --> H --> I --> J
```

### 10.1 初始栈中通常包含什么

| 项目 | 说明 |
| --- | --- |
| `argc` | 参数个数 |
| `argv[]` | 参数字符串指针数组 |
| `envp[]` | 环境变量字符串指针数组 |
| `auxv` | 辅助向量，给用户态运行时和动态链接器传递系统信息 |

### 10.2 `auxv` 常见条目

| 条目 | 作用 |
| --- | --- |
| `AT_PHDR` | Program Header Table 在内存中的地址 |
| `AT_PHNUM` | Program Header 数量 |
| `AT_ENTRY` | 程序入口地址 |
| `AT_BASE` | 动态链接器基址 |
| `AT_PAGESZ` | 页面大小 |
| `AT_RANDOM` | 随机字节地址，常用于栈保护等 |
| `AT_EXECFN` | 可执行文件路径 |

动态链接器和 libc 都会依赖这些信息。

## 11. 动态链接器是如何介入的

如果 ELF 中有 `PT_INTERP`，说明它不是一个完全静态自足的程序，而是需要解释器，通常是：

```text
/lib64/ld-linux-x86-64.so.2
```

这个“解释器”其实就是**动态链接器**。

### 11.1 `PT_INTERP` 的意义

`PT_INTERP` 指向一个字符串路径，告诉内核：

- 这个程序不能只靠内核把段映射进去就结束
- 还需要先运行一个用户态装载器 `ld.so`
- 由 `ld.so` 继续加载依赖库并完成动态重定位

### 11.2 `.dynamic` 节与 `PT_DYNAMIC`

动态链接相关元信息通常位于 `.dynamic` 节，同时被包含在 `PT_DYNAMIC` 段中。  
其中是若干 `Elf*_Dyn` 表项，常见标签包括：

| 标签 | 作用 |
| --- | --- |
| `DT_NEEDED` | 依赖的共享库 |
| `DT_STRTAB` | 动态字符串表地址 |
| `DT_SYMTAB` | 动态符号表地址 |
| `DT_RELA` / `DT_REL` | 动态重定位表地址 |
| `DT_RELASZ` / `DT_RELSZ` | 重定位表大小 |
| `DT_JMPREL` | PLT 相关重定位表地址 |
| `DT_INIT_ARRAY` | 构造函数数组 |
| `DT_FINI_ARRAY` | 析构函数数组 |

### 11.3 动态链接器的主要工作

动态链接器启动后，大致会做这些事情：

1. 解析主程序的 `.dynamic`
2. 根据 `DT_NEEDED` 找到依赖共享库
3. 把这些 `.so` 再映射进当前进程地址空间
4. 处理主程序和各共享库的重定位
5. 建立 GOT/PLT 等运行时跳转结构
6. 执行各模块的初始化代码和 `.init_array`
7. 把控制权交给主程序入口

## 12. GOT/PLT 与延迟绑定

这是动态链接里最经典、也最容易被背成术语但没真正理解的部分。

### 12.1 为什么需要 GOT 和 PLT

主程序调用共享库函数时，函数地址在链接时往往还不知道。  
为了解耦“代码位置”和“最终地址”，ELF 常使用：

| 结构 | 作用 |
| --- | --- |
| `GOT` | 存放运行时可修正的地址 |
| `PLT` | 给外部函数调用准备的跳板代码 |

### 12.2 第一次调用与后续调用

```mermaid
sequenceDiagram
    participant C as 调用点
    participant P as printf@plt
    participant G as GOT 表项
    participant D as 动态链接器
    participant F as printf 真正实现

    C->>P: call printf@plt
    P->>G: 读取 printf 对应 GOT 项
    alt 第一次调用
        G->>D: 跳到解析器入口
        D->>D: 查找 printf 符号
        D->>G: 回填 GOT 为真实地址
        D->>F: 跳转到 printf
    else 后续调用
        G->>F: 直接跳转
    end
```

### 12.3 延迟绑定与立即绑定

| 策略 | 含义 | 特点 |
| --- | --- | --- |
| Lazy Binding | 第一次调用某个函数时再解析 | 启动快，首次调用慢一点 |
| Now Binding | 程序启动时就解析全部外部符号 | 启动慢一些，运行时更直接 |

在 Linux 上可以通过：

- 链接选项 `-Wl,-z,now`
- 环境变量 `LD_BIND_NOW=1`

来强制立即绑定。

## 13. 从入口点到 `main`：程序真正开始跑

很多人以为 `e_entry` 直接就是 `main`，这是不对的。  
`e_entry` 指向的通常是运行时启动代码 `_start`，而不是 `main`。

### 13.1 启动链路

```mermaid
flowchart LR
    A[e_entry] --> B[_start]
    B --> C[crt 启动代码]
    C --> D[__libc_start_main]
    D --> E[运行全局构造函数]
    E --> F[调用 main]
    F --> G[main 返回]
    G --> H[exit]
    H --> I[运行析构函数]
```

### 13.2 `_start` 做了什么

`_start` 一般由 C 运行时启动对象文件提供，例如 `crt1.o`。它通常负责：

- 从初始栈中取出 `argc`、`argv`、`envp`
- 设置好运行时所需的初始状态
- 调用 `__libc_start_main`
- 把 `main`、初始化函数、析构函数等指针传给 libc

### 13.3 `__libc_start_main` 做了什么

以 glibc 为代表，`__libc_start_main` 通常负责：

- 初始化 libc 自身状态
- 准备线程环境、TLS、栈保护等运行时设施
- 调用 `.init_array` 中的构造函数
- 调用用户的 `main(argc, argv, envp)`
- 在 `main` 返回后调用 `exit`

### 13.4 构造函数和析构函数

如果程序或库中定义了构造/析构函数，它们一般通过：

| 节 | 作用 |
| --- | --- |
| `.init_array` | 进入 `main` 前执行 |
| `.fini_array` | 进程退出时执行 |

这也是 C++ 全局对象构造/析构能自动运行的重要基础之一。

## 14. 进程地址空间里最终会出现什么

当程序真正运行起来后，地址空间通常会长成类似这样：

```mermaid
flowchart TB
    A[高地址]
    B[栈 Stack]
    C[共享库映射区 mmap area<br/>libc.so ld.so 其他 .so]
    D[堆 Heap]
    E[主程序数据段 RW<br/>.data .bss]
    F[主程序代码段 RX<br/>.text .rodata]
    G[低地址]

    A --> B --> C --> D --> E --> F --> G
```

几点需要注意：

- 主程序代码和数据来自主 ELF 的 `PT_LOAD`
- `libc.so`、`ld.so` 等共享库也是 ELF，也会以类似方式映射
- 堆通常由 `brk`/`mmap` 扩展
- 栈由内核初始化
- ASLR 会让这些区域的基址在每次运行时发生随机化

## 15. 静态链接程序与动态链接程序的差异

| 对比项 | 静态链接程序 | 动态链接程序 |
| --- | --- | --- |
| 是否依赖 `.so` | 运行时通常不依赖 | 依赖 |
| 是否需要 `PT_INTERP` | 通常不需要 | 需要 |
| 可执行文件大小 | 更大 | 更小 |
| 启动流程 | 内核映射后可直接跳入口 | 需先经 `ld.so` |
| 更新共享库后的受益 | 不能直接共享更新 | 可以 |
| 部署便利性 | 更自包含 | 更依赖目标系统环境 |

### 15.1 一个常见误区

“动态链接程序里没有代码，运行时全靠库补上”是错误的。

正确理解是：

- 主程序自己的 `.text`、`.data` 依然在 ELF 里
- 只是对外部符号的最终地址解析要在运行时补全
- 共享库代码由动态链接器再映射进同一进程地址空间

## 16. PIE、ASLR 与地址随机化

现代 Linux 系统大量使用 PIE 和 ASLR。

### 16.1 为什么要 PIE

如果主程序是传统 `ET_EXEC` 且使用固定虚拟地址，那么主程序本身不容易随机化基址。  
PIE 把主程序也做成可重定位形式，使其可以像共享库一样被装载到随机位置。

### 16.2 PIE 与 `ET_DYN`

因此现代主程序常常：

- 文件类型是 `ET_DYN`
- 但语义上它仍是“主程序”
- 只是在装载上更像“可重定位的可执行镜像”

### 16.3 ASLR 的影响

ASLR 会随机化：

- 主程序基址
- 共享库基址
- 栈地址
- 堆地址
- 部分辅助区域地址

这要求运行时通过重定位、GOT、PLT 等机制恢复正确寻址。

## 17. 安全相关段与机制

ELF 不只是“能跑起来”，还承载了不少安全策略。

| 机制 | 相关段/属性 | 作用 |
| --- | --- | --- |
| 不可执行栈 | `PT_GNU_STACK` | 指明栈是否可执行 |
| RELRO | `PT_GNU_RELRO` | 让部分 GOT/动态数据在重定位后变只读 |
| PIE | `ET_DYN` + 位置无关代码 | 支持主程序随机化 |
| NX/W^X | 页权限控制 | 减少数据页执行风险 |

这类机制会影响程序被映射后的内存权限和攻击面。

## 18. 一个完整但简化的运行过程总结

```mermaid
flowchart TD
    A[执行 ./a.out] --> B[shell 调用 execve]
    B --> C[内核读取 ELF Header]
    C --> D[内核解析 Program Header Table]
    D --> E[映射主程序 PT_LOAD 段]
    E --> F{是否存在 PT_INTERP}
    F -->|是| G[装载并启动 ld.so]
    F -->|否| H[直接跳到 e_entry]
    G --> I[加载 DT_NEEDED 共享库]
    I --> J[处理重定位和符号解析]
    J --> H
    H --> K[_start]
    K --> L[__libc_start_main]
    L --> M[运行构造函数]
    M --> N[进入 main]
    N --> O[main 返回或调用 exit]
    O --> P[运行析构函数并结束进程]
```

## 19. 几个最关键的结论

如果只保留最核心的理解，可以记住下面几条：

1. ELF 同时服务于链接和装载，所以同时有 `section` 视图和 `segment` 视图。
2. **Section 面向链接，Segment 面向装载**；内核执行程序时主要依赖 `Program Header Table`。
3. `.bss` 的本质是“文件里不占满、内存里要补零”的数据区域，因此常对应 `p_memsz > p_filesz`。
4. 动态程序并不是内核映射完主程序就直接跑 `main`，而是通常先进入 `ld.so`，再做共享库加载和重定位。
5. 程序入口 `e_entry` 通常不是 `main`，而是 `_start`。
6. `main` 之前还会经过运行时启动代码、libc 初始化，以及可能的全局构造函数执行。
7. GOT/PLT 是动态链接中“把外部调用延后到运行时解析”的关键结构。

## 20. 实践中常用的分析命令

如果你想把本文内容和真实 ELF 对上，可以用下面这些命令：

```bash
readelf -h a.out      # 看 ELF Header
readelf -l a.out      # 看 Program Header Table
readelf -S a.out      # 看 Section Header Table
readelf -s a.out      # 看符号表
readelf -r a.out      # 看重定位表
readelf -d a.out      # 看 .dynamic / 动态段
objdump -d a.out      # 反汇编代码
objdump -p a.out      # 看程序头、动态信息等
nm a.out              # 看符号
ldd a.out             # 看动态库依赖
```

其中：

- 想研究“怎么装载”，优先看 `readelf -l`
- 想研究“怎么链接”，优先看 `readelf -S`、`readelf -s`、`readelf -r`
- 想研究“动态链接怎么发生”，优先看 `readelf -d`、`.got/.plt` 和 `objdump -d`

## 21. 适合继续深挖的方向

如果你后面还想继续深入，最值得继续啃的几个主题是：

- 静态链接器如何合并 section 并进行符号解析
- `x86_64` 常见重定位类型的具体编码
- glibc 启动过程与 `crt1.o`/`crti.o`/`crtn.o`
- TLS 在线程库中的实现
- lazy binding 的安全影响与 `RELRO`
- 内核 `binfmt_elf` 的实现细节

---

这篇文档的主线可以压缩成一句话：

**ELF 用 section 解决“怎么链接”，用 segment 解决“怎么装载”，再借助内核和动态链接器把一个静态的文件结构变成一个真正运行中的进程。**
