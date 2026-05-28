# LLVM 中如何把 `.ll` 变成 `.o`：最小示例逐段讲解

## 1. 先看完整代码

下面这段代码的目标非常单纯：

- 输入一个 LLVM IR 文件，比如 `test.ll`
- 让 LLVM 后端把它编译成目标文件，比如 `test.o`

代码如下：

```cpp
#include <llvm/IR/LegacyPassManager.h>
#include <llvm/IR/Module.h>
#include <llvm/IRReader/IRReader.h>
#include <llvm/MC/TargetRegistry.h>
#include <llvm/Support/CodeGen.h>
#include <llvm/Support/FileSystem.h>
#include <llvm/Support/Host.h>
#include <llvm/Support/SourceMgr.h>
#include <llvm/Support/TargetSelect.h>
#include <llvm/Support/raw_ostream.h>
#include <llvm/Target/TargetMachine.h>
#include <llvm/Target/TargetOptions.h>

#include <iostream>
#include <memory>
#include <optional>
#include <string>

int main(int argc, char** argv) {
    if (argc != 3) {
        std::cerr << "usage: " << argv[0] << " input.ll output.o\n";
        return 1;
    }

    std::string inputFile = argv[1];
    std::string outputFile = argv[2];

    llvm::InitializeNativeTarget();
    llvm::InitializeNativeTargetAsmPrinter();
    llvm::InitializeNativeTargetAsmParser();

    llvm::LLVMContext context;
    llvm::SMDiagnostic err;

    std::unique_ptr<llvm::Module> module = llvm::parseIRFile(inputFile, err, context);
    if (!module) {
        err.print(argv[0], llvm::errs());
        return 1;
    }

    std::string targetTriple = module->getTargetTriple();
    if (targetTriple.empty()) {
        targetTriple = llvm::sys::getDefaultTargetTriple();
        module->setTargetTriple(targetTriple);
    }

    std::string lookupError;
    const llvm::Target* target =
        llvm::TargetRegistry::lookupTarget(targetTriple, lookupError);
    if (!target) {
        std::cerr << "lookupTarget failed: " << lookupError << "\n";
        return 1;
    }

    std::string cpu = llvm::sys::getHostCPUName().str();
    if (cpu.empty()) {
        cpu = "generic";
    }

    llvm::TargetOptions options;
    std::optional<llvm::Reloc::Model> relocModel = llvm::Reloc::PIC_;
    std::unique_ptr<llvm::TargetMachine> targetMachine(
        target->createTargetMachine(targetTriple, cpu, "", options, relocModel)
    );
    if (!targetMachine) {
        std::cerr << "createTargetMachine failed\n";
        return 1;
    }

    module->setDataLayout(targetMachine->createDataLayout());

    std::error_code ec;
    llvm::raw_fd_ostream dest(outputFile, ec, llvm::sys::fs::OF_None);
    if (ec) {
        std::cerr << "open output file failed: " << ec.message() << "\n";
        return 1;
    }

    llvm::legacy::PassManager pass;
    if (targetMachine->addPassesToEmitFile(
            pass, dest, nullptr, llvm::CodeGenFileType::ObjectFile)) {
        std::cerr << "target does not support emitting object file\n";
        return 1;
    }

    pass.run(*module);
    dest.flush();

    std::cout << "generated: " << outputFile << "\n";
    return 0;
}
```

---

## 2. 这段代码整体在做什么

如果只看主线，这段代码其实只做了 6 件事：

1. 初始化 LLVM 后端
2. 读取 `.ll` 文件，解析成 `Module`
3. 确定目标平台，也就是要为哪个架构生成机器码
4. 创建 `TargetMachine`
5. 告诉 LLVM“把这个 `Module` 编译成 object file”
6. 运行后端 pass，把结果写到 `.o`

也就是说，它本质上是在做这条链路：

`LLVM IR(.ll) -> Module -> TargetMachine -> 后端 CodeGen Pass -> .o`

---

## 3. 为什么输入是 `.ll`，输出却能变成 `.o`

因为 `.ll` 只是 LLVM IR 的文本形式。

LLVM 读入 `.ll` 之后，会先把它解析成内存中的 IR 模型，也就是 `Module`。  
然后后端会继续做这些事情：

- 指令选择：把 LLVM IR 变成目标机器更接近的表示
- 合法化：把目标机器不支持的操作拆成支持的形式
- 寄存器分配：把虚拟寄存器映射到物理寄存器
- 汇编/目标文件发射：把机器码和重定位信息写进 `.o`

所以这段程序虽然看起来不长，但其实是把 LLVM 整个后端调起来了。

---

## 4. 按代码顺序讲解

## 4.1 处理命令行参数

```cpp
if (argc != 3) {
    std::cerr << "usage: " << argv[0] << " input.ll output.o\n";
    return 1;
}

std::string inputFile = argv[1];
std::string outputFile = argv[2];
```

这里要求程序必须有两个参数：

- 第一个参数是输入 IR 文件
- 第二个参数是输出目标文件

比如：

```bash
./ll_to_obj test.ll test.o
```

---

## 4.2 初始化 LLVM 本机后端

```cpp
llvm::InitializeNativeTarget();
llvm::InitializeNativeTargetAsmPrinter();
llvm::InitializeNativeTargetAsmParser();
```

这 3 行非常关键。

它们的作用是把“当前机器对应的 LLVM 后端组件”注册起来。

可以这样理解：

- `InitializeNativeTarget()`
  让 LLVM 知道当前机器的 target 是什么，比如 `x86_64` 或 `aarch64`
- `InitializeNativeTargetAsmPrinter()`
  注册汇编/目标文件输出相关组件
- `InitializeNativeTargetAsmParser()`
  注册汇编解析器

如果不做这一步，后面 `lookupTarget()` 往往找不到当前平台对应的 target。

---

## 4.3 创建 `LLVMContext`，并读取 IR 文件

```cpp
llvm::LLVMContext context;
llvm::SMDiagnostic err;

std::unique_ptr<llvm::Module> module = llvm::parseIRFile(inputFile, err, context);
if (!module) {
    err.print(argv[0], llvm::errs());
    return 1;
}
```

这里做了两件事。

### `LLVMContext`

`LLVMContext` 可以理解成 LLVM IR 世界的全局上下文容器。  
类型、常量、模块里的很多底层对象都依赖它。

通常一个简单程序里，先建一个 `LLVMContext`，然后在它上面创建或解析 `Module`。

### `parseIRFile`

`parseIRFile()` 会：

- 打开输入文件
- 解析里面的 LLVM IR 文本
- 构造出一个 `Module`

如果解析失败，比如 `.ll` 文件语法不合法，就会返回空指针，同时 `err` 里保存报错信息。

所以这里的意思就是：

`test.ll` 先变成内存里的 `Module`

---

## 4.4 确定目标平台 `target triple`

```cpp
std::string targetTriple = module->getTargetTriple();
if (targetTriple.empty()) {
    targetTriple = llvm::sys::getDefaultTargetTriple();
    module->setTargetTriple(targetTriple);
}
```

`target triple` 是 LLVM 里非常核心的概念。

它描述“要给什么平台生成代码”，常见形式像这样：

```text
x86_64-pc-linux-gnu
aarch64-unknown-linux-gnu
arm64-apple-darwin
```

它通常包含：

- 架构
- 厂商
- 操作系统
- ABI/环境

这里的逻辑是：

- 如果输入 `.ll` 里本来就带了 target triple，那就直接用它
- 如果没有，就用当前机器默认的 triple

也就是说，这份代码默认是“给当前机器本机生成 `.o`”

---

## 4.5 根据 target triple 查找后端目标

```cpp
std::string lookupError;
const llvm::Target* target =
    llvm::TargetRegistry::lookupTarget(targetTriple, lookupError);
if (!target) {
    std::cerr << "lookupTarget failed: " << lookupError << "\n";
    return 1;
}
```

这一步是在问 LLVM：

“我要给 `targetTriple` 这个平台生成代码，请把对应的后端目标对象给我。”

`Target` 可以理解成“某个平台的后端描述入口”。  
比如 x86 后端、AArch64 后端，都会在这里对应一个 `Target`。

如果找不到，说明：

- 这个 triple 写错了
- 你没有初始化对应 target
- 你这套 LLVM 构建里没包含对应后端

---

## 4.6 选择 CPU，并创建 `TargetMachine`

```cpp
std::string cpu = llvm::sys::getHostCPUName().str();
if (cpu.empty()) {
    cpu = "generic";
}

llvm::TargetOptions options;
std::optional<llvm::Reloc::Model> relocModel = llvm::Reloc::PIC_;
std::unique_ptr<llvm::TargetMachine> targetMachine(
    target->createTargetMachine(targetTriple, cpu, "", options, relocModel)
);
if (!targetMachine) {
    std::cerr << "createTargetMachine failed\n";
    return 1;
}
```

这一段是整个程序最核心的地方之一。

### `cpu`

这里通过：

```cpp
llvm::sys::getHostCPUName()
```

获取当前机器的 CPU 名称。  
如果拿不到，就退回到 `generic`。

这意味着生成的代码默认会尽量贴近你当前机器的 CPU 特性。

### `TargetOptions`

这里是目标机器的一些配置项。  
这个最小示例没有加很多选项，所以保持默认。

### `Reloc::PIC_`

这里指定重定位模型为 PIC，也就是 position independent code。  
这在现代系统里比较常见，特别是涉及共享库、PIE 可执行文件时。

### `createTargetMachine`

这个 API 的意义可以直接记成一句话：

`Target` 是“平台后端的种类”，`TargetMachine` 是“某次具体代码生成任务对应的机器配置实例”。

后面真正发射代码，靠的就是 `TargetMachine`。

---

## 4.7 给 `Module` 设置 `DataLayout`

```cpp
module->setDataLayout(targetMachine->createDataLayout());
```

这行代码很容易被忽略，但非常重要。

`DataLayout` 描述的是目标机器上的数据布局规则，比如：

- `int`、`double` 大小是多少
- 指针大小是多少
- 对齐规则是什么
- 结构体字段如何排布

如果 `Module` 不带正确的 `DataLayout`，后续很多代码生成和内存布局相关处理都会出问题。

所以一般流程都是：

1. 先创建 `TargetMachine`
2. 再从它生成 `DataLayout`
3. 再塞回 `Module`

---

## 4.8 打开输出文件

```cpp
std::error_code ec;
llvm::raw_fd_ostream dest(outputFile, ec, llvm::sys::fs::OF_None);
if (ec) {
    std::cerr << "open output file failed: " << ec.message() << "\n";
    return 1;
}
```

这里是创建一个 LLVM 风格的文件输出流，目标是 `output.o`。

注意它用的是：

```cpp
llvm::raw_fd_ostream
```

这不是标准库 `std::ofstream`，而是 LLVM 自己的输出流封装。  
LLVM 很多 API 都更喜欢用它。

---

## 4.9 创建 PassManager，并把“发射 object file”的 pass 加进去

```cpp
llvm::legacy::PassManager pass;
if (targetMachine->addPassesToEmitFile(
        pass, dest, nullptr, llvm::CodeGenFileType::ObjectFile)) {
    std::cerr << "target does not support emitting object file\n";
    return 1;
}
```

这一步最值得理解。

### `legacy::PassManager`

这里创建了一个传统的 pass manager。  
LLVM 后端很多代码生成接口仍然是通过这个老的 pass manager 暴露的。

### `addPassesToEmitFile`

这行代码的意思不是“加一个 pass”那么简单，而是：

“请 `TargetMachine` 按照生成 object file 所需的完整后端流程，把相关 pass 全都塞到 `pass` 里面。”

也就是说，它会把一整套 codegen 流程挂进去，通常包含：

- IR 到机器相关表示的 lowering
- 指令选择
- 合法化
- 寄存器分配
- 机器级优化
- 对象文件发射

这里指定的是：

```cpp
llvm::CodeGenFileType::ObjectFile
```

所以最终输出的是 `.o`。  
如果换成 `AssemblyFile`，通常就是输出 `.s`。

---

## 4.10 真正运行后端，生成 `.o`

```cpp
pass.run(*module);
dest.flush();
```

到这一步，真正的后端编译才开始执行。

`pass.run(*module)` 会触发整条后端流水线，把 `module` 里的 LLVM IR 变成目标文件内容，并写进 `dest`。

然后：

```cpp
dest.flush();
```

把缓冲区里的内容强制刷到磁盘。

所以这两行基本可以理解成：

`Module -> LLVM 后端流水线 -> output.o`

---

## 5. 这段程序背后的真实编译链路

虽然代码很短，但背后实际发生的是下面这条链路：

```text
.ll
  -> parseIRFile
  -> Module
  -> TargetMachine
  -> Instruction Selection
  -> Legalization
  -> Register Allocation
  -> Machine Code Emission
  -> .o
```

其中：

- `parseIRFile` 负责把文本 IR 读进来
- `TargetMachine` 负责描述“给什么平台生成代码”
- `addPassesToEmitFile` 负责拼好后端 codegen pass 流水线
- `pass.run` 负责真正执行

---

## 6. 一个最小输入例子

比如你有一个 `test.ll`：

```llvm
define i32 @main() {
entry:
  ret i32 42
}
```

这个 IR 的意思非常简单：

- 定义了一个 `main` 函数
- 直接返回 `42`

运行：

```bash
./ll_to_obj test.ll test.o
```

就会得到一个 `test.o`。

这个 `test.o` 里已经不是 LLVM IR 了，而是：

- 机器码
- 符号表
- 重定位信息

接下来就可以继续链接：

```bash
clang test.o -o test
```

---

## 7. 这个示例最核心要记住哪几句

如果你后面只想记住最核心的 API，可以记这几个：

### 读取 IR

```cpp
llvm::parseIRFile(...)
```

把 `.ll` 解析成 `Module`

### 找目标平台

```cpp
llvm::TargetRegistry::lookupTarget(...)
```

根据 triple 找对应后端

### 创建目标机器

```cpp
target->createTargetMachine(...)
```

得到具体 codegen 配置

### 告诉 LLVM 输出 `.o`

```cpp
targetMachine->addPassesToEmitFile(..., llvm::CodeGenFileType::ObjectFile)
```

把发射目标文件所需的后端 pass 挂进去

### 执行后端

```cpp
pass.run(*module)
```

真正把 IR 编译成 `.o`

---

## 8. 一句话总结

这段代码本质上就是：

**先把 `.ll` 解析成 `Module`，再创建 `TargetMachine`，然后让 LLVM 后端跑完整条 codegen 流水线，把结果发射成 `.o` 文件。**

如果继续往下看，下一步通常就是研究：

- `.o` 里到底装了什么
- `addPassesToEmitFile` 背后具体加了哪些 pass
- LLVM IR 是在哪一步变成 Machine IR 的
- `.o` 再怎么被链接成可执行文件

