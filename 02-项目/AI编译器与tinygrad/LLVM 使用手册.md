# LLVM 使用手册

  

## 目录

  

1. [LLVM 简介](#llvm-简介)

2. [LLVM 架构概览](#llvm-架构概览)

3. [LLVM IR 核心概念](#llvm-ir-核心概念)

4. [主要类及其关系](#主要类及其关系)

5. [代码生成与优化](#代码生成与优化)

6. [实用工具与API](#实用工具与api)

7. [实际使用示例](#实际使用示例)

8. [最佳实践](#最佳实践)

9. [参考资源](#参考资源)

  

---

  

## LLVM 简介

  

LLVM（Low Level Virtual Machine）是一个开源的编译器基础设施项目，提供了模块化和可重用的编译器和工具链技术。LLVM的核心是一个代码表示和转换的框架，它围绕着一种称为LLVM中间表示（LLVM IR）的语言无关的代码表示。

  

### 主要特性

  

- **语言无关性**: LLVM IR作为中间表示，支持多种前端语言

- **目标无关性**: 可以生成多种架构的机器码

- **模块化设计**: 各个组件可以独立使用和组合

- **强大的优化框架**: 提供丰富的分析和变换Pass

- **JIT编译支持**: 支持运行时代码生成和执行

  

---

  

## LLVM 架构概览

  

LLVM采用三层设计架构：

  

```

前端(Frontend) → 优化器(Optimizer) → 后端(Backend)

↓ ↓ ↓

Clang LLVM IR CodeGen

Flang Passes Target-specific

其他前端 分析和变换 机器码生成

```

  

### 核心组件

  

1. **LLVM Core**: 核心库，提供IR表示和基本功能

2. **LLVM Analysis**: 分析框架，提供各种代码分析功能

3. **LLVM Transforms**: 变换框架，实现各种优化pass

4. **LLVM CodeGen**: 代码生成框架，将IR转换为机器码

5. **LLVM MC**: 机器码层，处理汇编、反汇编和对象文件

  

---

  

## LLVM IR 核心概念

  

LLVM IR是LLVM的核心，是一种静态单赋值（SSA）形式的类型化汇编语言。

  

### IR的三种表示形式

  

1. **内存形式**: C++对象表示，用于程序内操作

2. **汇编形式**: 人类可读的文本格式（.ll文件）

3. **位码形式**: 二进制格式（.bc文件）

  

### IR的层次结构

  

```

Module（模块）

├── GlobalVariable（全局变量）

├── Function（函数）

│ ├── Argument（参数）

│ └── BasicBlock（基本块）

│ └── Instruction（指令）

│ ├── BinaryOperator（二元运算）

│ ├── CallInst（函数调用）

│ ├── LoadInst（加载）

│ ├── StoreInst（存储）

│ └── ... （其他指令类型）

└── GlobalAlias（全局别名）

```

  

---

  

## 主要类及其关系

  

### 1. 核心容器类

  

#### Module 类

- **作用**: 代表一个编译单元，包含函数、全局变量等

- **关键方法**:

- `getFunction(StringRef Name)`: 获取指定名称的函数

- `getGlobalVariable(StringRef Name)`: 获取全局变量

- `getOrInsertFunction()`: 获取或插入函数声明

  

```cpp

// Module 使用示例

llvm::LLVMContext Context;

llvm::Module *TheModule = new llvm::Module("my cool jit", Context);

```

  

#### LLVMContext 类

- **作用**: 管理LLVM的全局状态，包括类型系统、常量等

- **特点**: 线程局部，每个线程应有自己的Context

- **关系**: 所有LLVM对象都需要关联到一个Context

  

### 2. 函数相关类

  

#### Function 类

- **继承关系**: `Function : public GlobalObject : public GlobalValue : public Constant : public User : public Value`

- **作用**: 表示一个函数定义或声明

- **关键成员**:

- `ArgumentListType`: 参数列表

- `BasicBlockListType`: 基本块列表

- `iterator`: 遍历基本块的迭代器

  

```cpp

// Function 创建示例

llvm::FunctionType *FT = llvm::FunctionType::get(

llvm::Type::getInt32Ty(Context), // 返回类型

{llvm::Type::getInt32Ty(Context)}, // 参数类型

false // 不是变长参数

);

llvm::Function *F = llvm::Function::Create(

FT, llvm::Function::ExternalLinkage, "testfunc", TheModule

);

```

  

#### Argument 类

- **继承关系**: `Argument : public Value`

- **作用**: 表示函数参数

- **关系**: 属于特定Function，可以通过Function访问

  

### 3. 基本块和指令类

  

#### BasicBlock 类

- **继承关系**: `BasicBlock : public Value`

- **作用**: 表示基本块，包含一系列指令

- **特点**: 每个基本块以终结指令结尾

- **关系**: 属于Function，包含多个Instruction

  

```cpp

// BasicBlock 创建示例

llvm::BasicBlock *BB = llvm::BasicBlock::Create(Context, "entry", F);

```

  

#### Instruction 类层次

- **基类**: `Instruction : public User : public Value`

- **子类关系**:

```

Instruction

├── BinaryOperator (算术运算)

├── CallInst (函数调用)

├── AllocaInst (栈分配)

├── LoadInst (内存加载)

├── StoreInst (内存存储)

├── BranchInst (分支)

├── ReturnInst (返回)

├── PHINode (PHI节点)

├── CmpInst (比较指令)

│ ├── ICmpInst (整数比较)

│ └── FCmpInst (浮点比较)

└── CastInst (类型转换)

├── TruncInst (截断)

├── ZExtInst (零扩展)

├── SExtInst (符号扩展)

└── BitCastInst (位转换)

```

  

### 4. 值系统类

  

#### Value 类

- **作用**: LLVM中所有可以产生值的实体的基类

- **子类**: Function, BasicBlock, Instruction, Argument, Constant等

- **关键概念**: 每个Value都有类型（Type）和使用者列表（User List）

  

#### User 类

- **继承关系**: `User : public Value`

- **作用**: 表示使用其他Value的实体

- **特点**: 维护操作数列表（Operand List）

  

#### Use 类

- **作用**: 表示User和Value之间的使用关系

- **特点**: 双向链接，支持高效的def-use遍历

  

### 5. 类型系统类

  

#### Type 类层次

```cpp

Type

├── IntegerType (整数类型)

├── FloatingPointType (浮点类型)

├── PointerType (指针类型)

├── ArrayType (数组类型)

├── VectorType (向量类型)

├── StructType (结构体类型)

└── FunctionType (函数类型)

```

  

```cpp

// 类型创建示例

llvm::Type *Int32Ty = llvm::Type::getInt32Ty(Context);

llvm::Type *DoubleTy = llvm::Type::getDoubleTy(Context);

llvm::PointerType *Int32PtrTy = llvm::PointerType::get(Int32Ty, 0);

```

  

### 6. 常量类

  

#### Constant 类层次

- **基类**: `Constant : public User : public Value`

- **子类**:

- `ConstantInt`: 整数常量

- `ConstantFP`: 浮点常量

- `ConstantArray`: 数组常量

- `ConstantStruct`: 结构体常量

- `GlobalVariable`: 全局变量

- `Function`: 函数（也是常量）

  

```cpp

// 常量创建示例

llvm::ConstantInt *Zero = llvm::ConstantInt::get(Context, llvm::APInt(32, 0));

llvm::ConstantFP *DoubleVal = llvm::ConstantFP::get(Context, llvm::APFloat(3.14));

```

  

---

  

## 代码生成与优化

  

### IRBuilder 类

- **作用**: 提供方便的IR构建接口

- **特点**: 维护插入点，自动类型推导

- **常用方法**:

- `CreateAdd()`, `CreateSub()`: 创建算术指令

- `CreateAlloca()`: 创建栈分配指令

- `CreateLoad()`, `CreateStore()`: 创建内存访问指令

- `CreateCall()`: 创建函数调用指令

  

```cpp

// IRBuilder 使用示例

llvm::IRBuilder<> Builder(Context);

Builder.SetInsertPoint(BB); // 设置插入点

  

// 创建加法指令

llvm::Value *Add = Builder.CreateAdd(LHS, RHS, "addtmp");

// 创建函数调用

llvm::Value *CallResult = Builder.CreateCall(CalledFunc, Args, "calltmp");

```

  

### Pass 框架

  

#### Pass 类层次

```cpp

Pass

├── ModulePass (模块级Pass)

├── FunctionPass (函数级Pass)

├── BasicBlockPass (基本块级Pass)

├── LoopPass (循环Pass)

└── RegionPass (区域Pass)

```

  

#### PassManager

- **作用**: 管理和调度Pass的执行

- **类型**:

- `legacy::PassManager`: 旧版PassManager

- `PassManager`: 新版PassManager（LLVM 14+）

  

```cpp

// PassManager 使用示例

llvm::legacy::PassManager PM;

PM.add(llvm::createPromoteMemoryToRegisterPass());

PM.add(llvm::createInstructionCombiningPass());

PM.add(llvm::createReassociatePass());

PM.run(*TheModule);

```

  

---

  

## 实用工具与API

  

### 1. 目标机器（TargetMachine）

```cpp

// 目标机器设置

llvm::InitializeAllTargets();

llvm::InitializeAllTargetMCs();

llvm::InitializeAllAsmPrinters();

  

std::string TargetTriple = llvm::sys::getDefaultTargetTriple();

llvm::Target *TheTarget = llvm::TargetRegistry::lookupTarget(TargetTriple, Error);

llvm::TargetMachine *TM = TheTarget->createTargetMachine(

TargetTriple, "generic", "", Options, llvm::Reloc::PIC_

);

```

  

### 2. JIT执行引擎

```cpp

// JIT 设置

llvm::ExecutionEngine *EE = llvm::EngineBuilder(std::unique_ptr<llvm::Module>(TheModule))

.setErrorStr(&ErrStr)

.create();

  

// 编译和执行

void *FPtr = EE->getPointerToFunction(F);

int (*FP)() = (int (*)())FPtr;

int Result = FP();

```

  

### 3. 内存管理

- **对象所有权**: Module拥有Function，Function拥有BasicBlock等

- **内存回收**: 删除Module会递归删除所有子对象

- **引用管理**: 通过Value的Use-Def链管理引用关系

  

---

  

## 实际使用示例

  

### 完整示例：构建简单函数

  

```cpp

#include "llvm/IR/IRBuilder.h"

#include "llvm/IR/LLVMContext.h"

#include "llvm/IR/Module.h"

#include "llvm/IR/Verifier.h"

  

// 创建 "int add(int a, int b) { return a + b; }" 函数

llvm::Function* createAddFunction(llvm::LLVMContext &Context, llvm::Module *TheModule) {

// 创建函数类型 int(int, int)

llvm::Type *Int32Ty = llvm::Type::getInt32Ty(Context);

llvm::FunctionType *AddFuncType = llvm::FunctionType::get(

Int32Ty, {Int32Ty, Int32Ty}, false);

// 创建函数

llvm::Function *AddFunc = llvm::Function::Create(

AddFuncType, llvm::Function::ExternalLinkage, "add", TheModule);

// 设置参数名

llvm::Function::arg_iterator Args = AddFunc->arg_begin();

llvm::Value *A = Args++;

A->setName("a");

llvm::Value *B = Args++;

B->setName("b");

// 创建基本块

llvm::BasicBlock *EntryBB = llvm::BasicBlock::Create(Context, "entry", AddFunc);

// 创建IRBuilder并设置插入点

llvm::IRBuilder<> Builder(Context);

Builder.SetInsertPoint(EntryBB);

// 创建加法指令

llvm::Value *Sum = Builder.CreateAdd(A, B, "sum");

// 创建返回指令

Builder.CreateRet(Sum);

// 验证函数

llvm::verifyFunction(*AddFunc);

return AddFunc;

}

```

  

### 类关系在实际使用中的体现

  

```cpp

void demonstrateClassRelationships() {

llvm::LLVMContext Context;

llvm::Module TheModule("demo", Context);

// 1. Module 包含 Function

llvm::Function *F = createAddFunction(Context, &TheModule);

// 2. Function 包含 BasicBlock

for (llvm::BasicBlock &BB : *F) {

llvm::errs() << "BasicBlock: " << BB.getName() << "\n";

// 3. BasicBlock 包含 Instruction

for (llvm::Instruction &I : BB) {

llvm::errs() << " Instruction: " << I.getOpcodeName() << "\n";

// 4. Instruction 使用 Value (通过User接口)

for (unsigned i = 0; i < I.getNumOperands(); ++i) {

llvm::Value *Op = I.getOperand(i);

llvm::errs() << " Operand " << i << ": ";

if (llvm::isa<llvm::Argument>(Op)) {

llvm::errs() << "Argument\n";

} else if (llvm::isa<llvm::Instruction>(Op)) {

llvm::errs() << "Instruction\n";

}

}

}

}

// 5. 展示Use-Def关系

llvm::Argument *FirstArg = F->arg_begin();

llvm::errs() << "First argument used by:\n";

for (llvm::User *U : FirstArg->users()) {

if (llvm::Instruction *Inst = llvm::dyn_cast<llvm::Instruction>(U)) {

llvm::errs() << " " << Inst->getOpcodeName() << "\n";

}

}

}

```

  

---

  

## 最佳实践

  

### 1. 内存管理

- 始终使用智能指针管理Module

- 不要手动删除Function、BasicBlock等，它们由容器管理

- 注意Use-Def关系，避免悬挂引用

  

### 2. 类型安全

- 使用`llvm::isa<>`, `llvm::dyn_cast<>`, `llvm::cast<>`进行安全的类型转换

- 验证IR的正确性：使用`verifyFunction()`和`verifyModule()`

  

### 3. 性能考虑

- 批量创建指令时，考虑使用IRBuilder的批处理功能

- 对于大型模块，使用适当的Pass调度策略

- JIT编译时，考虑缓存编译结果

  

### 4. 调试技巧

- 使用`dump()`方法打印IR对象

- 启用LLVM的调试输出：`llvm::DebugFlag = true`

- 使用LLVM工具链验证生成的IR：`opt -verify`

  

### 5. 错误处理

```cpp

// 正确的错误处理模式

if (llvm::Error E = SomeOperation()) {

llvm::errs() << "Error: " << E << "\n";

llvm::consumeError(std::move(E));

return false;

}

```

  

---

  

## 参考资源

  

### 官方文档

- [LLVM Language Reference Manual](https://llvm.org/docs/LangRef.html)

- [LLVM Programmer's Manual](https://llvm.org/docs/ProgrammersManual.html)

- [Writing an LLVM Pass](https://llvm.org/docs/WritingAnLLVMPass.html)

  

### 重要头文件

- `llvm/IR/Module.h`: Module类定义

- `llvm/IR/Function.h`: Function类定义

- `llvm/IR/BasicBlock.h`: BasicBlock类定义

- `llvm/IR/Instruction.h`: Instruction类层次

- `llvm/IR/IRBuilder.h`: IRBuilder便利类

- `llvm/IR/LLVMContext.h`: Context管理

- `llvm/Support/raw_ostream.h`: 输出流支持

  

### 示例项目

- Kaleidoscope教程：LLVM官方提供的完整编译器实现教程

- LLVM源码中的unittests：大量的使用示例

- Clang前端：真实世界中LLVM API的复杂应用

  

---

  

*本手册基于LLVM 15+版本编写，不同版本间API可能存在差异。使用时请参考对应版本的官方文档。*