---
status: evergreen
type: project-map
created: 2026-08-07
updated: 2026-08-07
tags:
  - kb
  - project
  - sycl
  - gemm
---

# sycl-tla 项目文档

## 一句话定位

这里记录 sycl-tla 中 SYCL、CuTe/CUTLASS 和 Intel BMG GEMM kernel 的构建、依赖与执行链路。

## 阅读入口

- [BMG GEMM Kernel 逐层拆解](<00_BMG_GEMM_KERNEL_WALKTHROUGH_CN.md>)：项目实际 Intel BMG kernel 的实例化、mainloop、DPAS、copy 和 epilogue。
- [SGEMM 1 CuTe 代码讲解](<../../01-技术/GPU与CUDA/SGEMM_1_CODE_WALKTHROUGH_CN.md>)：作为 BMG 文档的 CUDA/CuTe 对照教程。
- [构建与源码依赖图](<BUILD_AND_SOURCE_DEPENDENCY_MAP.md>)：项目构建和源码依赖。
- [DPCPP SYCL CMake target 流程](<DPCPP_SYCL_CMAKE_TARGET_FLOW.md>)：CMake target 与 SYCL 编译流程。

## 主题关系

```mermaid
flowchart LR
  Build[构建与依赖] --> Target[DPCPP / SYCL CMake target]
  Target --> BMG[BMG GEMM 实例]
  BMG --> Mainloop[xe_mma mainloop]
  Mainloop --> DPAS[DPAS 指令]
  BMG -. 对照 .-> SGEMM[CuTe SGEMM 1]
  SGEMM --> CUDA[CUDA Core GEMM]
```

## 相关页面

- [[技术导航]]
- [GPU/CUDA 技术目录](<../../01-技术/GPU与CUDA/>)
- [知识库知识网络](<../../Excalidraw/知识库知识网络.canvas>)
