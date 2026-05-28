# LLVM-Style C++ Compiler 文档

这是一个基于LLVM风格的C++编译器实现文档集，详细介绍了编译器的完整架构、设计原理和实现细节。

## 文档架构

### 📁 核心架构文档
- **[编译器概览](01-overview.md)** - 整体架构设计和编译流程
- **[AST设计规范](02-ast-design.md)** - 抽象语法树的现代化设计
- **[词法分析器](03-lexer.md)** - 词法分析器的详细实现
- **[语法分析器](04-parser.md)** - 递归下降解析器设计
- **[符号表管理](05-symbol-table.md)** - 作用域和符号管理系统

### 📁 算法与实现
- **[核心算法详解](06-core-algorithms.md)** - 关键解析算法的实现
- **[错误处理机制](07-error-handling.md)** - 编译器的错误处理策略
- **[内存管理](08-memory-management.md)** - 现代C++内存管理技术

### 📁 语言特性
- **[支持的语言特性](09-language-features.md)** - 当前支持的C++语言特性
- **[C++继承和多态](07-inheritance-polymorphism.md)** - 面向对象编程特性实现
- **[AST 结构详解](10-ast-node-walkthrough.md)** - 按当前项目实现讲解 AST 结构
- **[虚函数与抽象类实现详解](11-virtual-dispatch-implementation.md)** - vtable、vptr、thunk、动态派发、抽象类运行机制
- **[虚类到派生类 IR 生成详解](20-virtual-to-derived-ir-generation.md)** - 结合实际样例讲对象布局、虚表、vptr、thunk 和虚调用如何落成 LLVM IR
- **[中端与后端原理整理](12-midend-backend-principles.md)** - 从编译器分层、中端优化、后端代码生成到当前项目定位的系统总结
- **[自写 mem2reg 实现详解](13-custom-mem2reg-implementation.md)** - 逐步解释 `runCustomMem2RegOnFunction` 的 SSA 提升流程、数据结构与边界条件
- **[LLVM 官方 mem2reg 内部流程图](14-llvm-mem2reg-internals.md)** - 用两张 Mermaid 图概括 LLVM 原生 `mem2reg` 的主流程和 `RenamePass` 改写过程
- **[自写 instcombine 实现说明](15-custom-instcombine-implementation.md)** - 讲清当前项目里手写 `runCustomInstCombineOnFunction` 的规则族、迭代方式和样例快照
- **[自写 CSE / GVN 实现说明](16-custom-cse-gvn-implementation.md)** - 讲清当前项目里手写 `CSE` / `GVN` 的值编号策略、`phi` 处理、比较折叠和测试样例
- **[编译器前端数据结构详解](17-frontend-data-structures.md)** - 系统梳理 Lexer、Parser、AST、SymbolTable、类型字符串和前端数据流
- **[编译器前端总览](19-frontend-overview.md)** - 把前端的数据结构、枚举和执行流程一次讲清

## 快速开始

1. **理解整体架构**: 从 [编译器概览](01-overview.md) 开始
2. **深入核心组件**: 按顺序阅读 02-05 的文档了解各个组件
3. **学习 AST 和类型特性**: 阅读 [AST 结构详解](10-ast-node-walkthrough.md)
4. **理解虚函数运行机制**: 阅读 [虚函数与抽象类实现详解](11-virtual-dispatch-implementation.md)
5. **建立中端/后端整体心智模型**: 阅读 [中端与后端原理整理](12-midend-backend-principles.md)
6. **深入理解项目里的 SSA 提升实现**: 阅读 [自写 mem2reg 实现详解](13-custom-mem2reg-implementation.md)
7. **对照 LLVM 官方实现的流程骨架**: 阅读 [LLVM 官方 mem2reg 内部流程图](14-llvm-mem2reg-internals.md)
8. **继续阅读局部 IR 整理规则**: 阅读 [自写 instcombine 实现说明](15-custom-instcombine-implementation.md)
9. **继续阅读冗余消除和值编号**: 阅读 [自写 CSE / GVN 实现说明](16-custom-cse-gvn-implementation.md)
10. **系统理解前端数据结构**: 阅读 [编译器前端数据结构详解](17-frontend-data-structures.md)

## 编译器特色

- 🏗️ **模块化设计**: 词法分析、语法分析、符号表管理完全分离
- 🧠 **现代C++**: 全面使用智能指针、RAII、移动语义
- 🔄 **递归下降解析**: 直观的语法规则到代码映射
- 🎯 **错误恢复**: 智能的错误处理和恢复机制
- 📊 **完整AST**: 支持表达式、语句、控制流的完整抽象语法树
- 🔍 **作用域管理**: 嵌套作用域的正确处理
- 🏛️ **面向对象支持**: 支持继承、多态、虚函数、抽象类
- 🧭 **运行机制可追踪**: 可以通过 AST / Symbol / IR dump 顺着虚派发路径一路看到 LLVM IR

## 技术栈

- **语言**: C++17
- **构建系统**: Make
- **内存管理**: std::unique_ptr + RAII
- **解析策略**: 递归下降 + 运算符优先级解析
- **作用域管理**: 基于栈的符号表

---

*本文档集面向“边看源码边理解实现”的学习场景，尽量把抽象概念和当前仓库里的真实实现对齐。*
