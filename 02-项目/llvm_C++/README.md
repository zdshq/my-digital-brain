# llvm_C++ 项目文档

这是 `llvm_C++` 项目的阅读入口，用来把当前已经迁移进知识库的文档按阅读目标重新组织起来。

## 一句话定位

这个主题围绕一个 LLVM 风格 C++ 编译器项目，重点整理前端、AST、类型系统、IR 生成、中端优化、虚表/多态和链接执行链路。

## 推荐阅读路径

1. [运行流程与结构](<运行流程与结构.md>)
2. [编译器前端由哪些东西组成：从 Lexer、Parser、AST 到语义分析](<编译器前端由哪些东西组成：从 Lexer、Parser、AST 到语义分析.md>)
3. [编译器中端由哪些东西组成：从 IR、Analysis、Pass 到优化流水线](<编译器中端由哪些东西组成：从 IR、Analysis、Pass 到优化流水线.md>)
4. [编译器后端由哪些东西组成：从 TargetMachine、指令选择到对象文件发射](<编译器后端由哪些东西组成：从 TargetMachine、指令选择到对象文件发射.md>)
5. [17-frontend-data-structures](<17-frontend-data-structures.md>)
6. [19-frontend-overview](<19-frontend-overview.md>)
7. [LLVM IR 如何管理变量作用域：从全局到局部](<LLVM IR 如何管理变量作用域：从全局到局部.md>)
8. [runCustomMem2RegOnFunction 到底做了什么：从可提升 alloca、phi 插入到 rename 重写](<runCustomMem2RegOnFunction 到底做了什么：从可提升 alloca、phi 插入到 rename 重写.md>)

## 前端与语义分析

- [17-frontend-data-structures](<17-frontend-data-structures.md>)
- [19-frontend-overview](<19-frontend-overview.md>)
- [InferExprType、ValidateTypeCompatibility 与 isTypeCompatible：轻量语义检查详解](<InferExprType、ValidateTypeCompatibility 与 isTypeCompatible：轻量语义检查详解.md>)
- [前端匹配模板](<前端匹配模板.md>)
- [LLVM IR 如何管理变量作用域：从全局到局部](<LLVM IR 如何管理变量作用域：从全局到局部.md>)

## 虚表、多态与对象布局

- [vptr、vtable、RTTI 到底是什么，内存布局长什么样](<vptr、vtable、RTTI 到底是什么，内存布局长什么样.md>)
- [dynamic_cast、shared_ptr、unique_ptr 分别是什么意思，内部结构是什么样子的](<dynamic_cast、shared_ptr、unique_ptr 分别是什么意思，内部结构是什么样子的.md>)
- [多继承下次级 vtable 是怎么生成和使用的：从 viewClass、secondary vtable 到 this 调整](<多继承下次级 vtable 是怎么生成和使用的：从 viewClass、secondary vtable 到 this 调整.md>)
- [这个项目从 AST 到 IR 是怎么生成虚类并且使用的：从 ClassDeclAST、vtable 到虚调用](<这个项目从 AST 到 IR 是怎么生成虚类并且使用的：从 ClassDeclAST、vtable 到虚调用.md>)
- [20-virtual-to-derived-ir-generation](<20-virtual-to-derived-ir-generation.md>)

## 中端优化与分析

- [13-custom-mem2reg-implementation](<13-custom-mem2reg-implementation.md>)
- [14-llvm-mem2reg-internals](<14-llvm-mem2reg-internals.md>)
- [runCustomMem2RegOnFunction 到底做了什么：从可提升 alloca、phi 插入到 rename 重写](<runCustomMem2RegOnFunction 到底做了什么：从可提升 alloca、phi 插入到 rename 重写.md>)
- [dominance_frontier 到底是什么：从支配边界到 mem2reg 的 phi 插入](<dominance_frontier 到底是什么：从支配边界到 mem2reg 的 phi 插入.md>)
- [InstCombine 到底做了什么：从传统 worklist 规范化到项目自写 runCustomInstCombineOnFunction](<InstCombine 到底做了什么：从传统 worklist 规范化到项目自写 runCustomInstCombineOnFunction.md>)
- [LLVM 官方 InstCombine 主要做什么：分点说明与 IR 例子](<LLVM 官方 InstCombine 主要做什么：分点说明与 IR 例子.md>)
- [gvn 运行流程与关键数据结构说明](<gvn 运行流程与关键数据结构说明.md>)
- [SimplifyCFG 到底做了什么：从常量分支折叠、空钻石到块合并](<SimplifyCFG 到底做了什么：从常量分支折叠、空钻石到块合并.md>)
- [runCustomSCCPOnFunction 到底做了什么：从三值格、可执行边到把常量折进 CFG](<runCustomSCCPOnFunction 到底做了什么：从三值格、可执行边到把常量折进 CFG.md>)
- [runCustomSROAOnFunction 到底做了什么：从 aggregate alloca 拆分、GEP 解码到为 mem2reg 铺路](<runCustomSROAOnFunction 到底做了什么：从 aggregate alloca 拆分、GEP 解码到为 mem2reg 铺路.md>)

## LLVM、MLIR 与链接执行

- [LLVM使用手册](<LLVM使用手册.md>)
- [MLIR 核心数据结构关系与实现详解](<MLIR 核心数据结构关系与实现详解.md>)
- [LLVM 中如何把 .ll 变成 .o：最小示例逐段讲解](<LLVM 中如何把 .ll 变成 .o：最小示例逐段讲解.md>)
- [LLVM 中如何把 .o 变成可执行文件：从链接、重定位到程序入口](<LLVM 中如何把 .o 变成可执行文件：从链接、重定位到程序入口.md>)
- [LLVM 中如何用 C++ 把 .o 链接成可执行文件：最小示例逐段讲解](<LLVM 中如何用 C++ 把 .o 链接成可执行文件：最小示例逐段讲解.md>)

## 复盘与面试

- [我自己理解的pass](<我自己理解的pass.md>)
- [面试必备](<面试必备.md>)

## 维护说明

旧版 README 指向了一批尚未迁移进当前知识库的编号文档，例如 `01-overview.md`、`02-ast-design.md`、`11-virtual-dispatch-implementation.md`。本页已经改为只链接当前实际存在的 Markdown 页面；如果以后补回旧编号文档，再把它们接回对应分类。
