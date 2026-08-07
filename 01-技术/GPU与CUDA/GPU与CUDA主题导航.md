---
status: evergreen
type: topic-map
created: 2026-08-07
updated: 2026-08-07
tags:
  - kb
  - gpu
  - cuda
  - gemm
---

# GPU 与 CUDA 主题导航

这里把 GPU 架构、CUDA/CuTe/SYCL 编程和 GEMM 优化串成一条学习路线。

## 推荐阅读路径

1. [PMPP 第 2 章：异构数据并行计算](<Programming Massively Parallel Processors 第2章：异构数据并行计算.md>)：先理解线程、block、grid 和 kernel。
2. [PMPP 第 3–6 章](<Programming Massively Parallel Processors 第3章：多维网格和数据.md>)：继续理解线程组织、架构、内存和性能。
3. [GPU 与 CPU 交互总览](<GPU 与 CPU 交互总览：Host Interface、MMIO、Doorbell、命令缓冲与 GMMU.md>)：补齐 host、driver、MMIO 和 GMMU 视角。
4. [SYCL 编程教程](<SYCL 编程教程：从模型到实战.md>)：理解 CUDA 之外的异构编程接口。
5. [从零优化 SGEMM](<从零优化单精度矩阵乘法 (SGEMM).md>)：从朴素实现走向 tiled GEMM 和性能优化。
6. [SGEMM 1：CuTe 代码逐行讲解](<SGEMM_1_CODE_WALKTHROUGH_CN.md>)：阅读 CuTe 的 layout、copy、mainloop 和 epilogue。
7. [sycl-tla / BMG GEMM](<../../02-项目/sycl-tla/README.md>)：对比 Intel BMG/Xe DPAS kernel 与 CUDA/CuTe GEMM。

## 按主题查看

### GPU 执行与硬件交互

- [[GPU 与 CPU 交互总览：Host Interface、MMIO、Doorbell、命令缓冲与 GMMU]]
- [[Programming Massively Parallel Processors 第2章：异构数据并行计算]]
- [[Programming Massively Parallel Processors 第4章：计算架构与调度]]

### 内存与性能

- [[Programming Massively Parallel Processors 第5章：内存架构与数据局部性]]
- [[Programming Massively Parallel Processors 第6章：性能考虑因素]]
- [[从零优化单精度矩阵乘法 (SGEMM)]]

### CUDA / CuTe / SYCL

- [[SYCL 编程教程：从模型到实战]]
- [[SGEMM_1_CODE_WALKTHROUGH_CN]]
- [BMG GEMM Kernel 逐层拆解](<../../02-项目/sycl-tla/00_BMG_GEMM_KERNEL_WALKTHROUGH_CN.md>)

## 相关项目和概念

- [sycl-tla 项目文档](<../../02-项目/sycl-tla/README.md>)
- [[KV Cache 压缩与显存布局]]：另一个 GPU 内存和 kernel 协同优化主题。
- [知识库知识网络](<../../Excalidraw/知识库知识网络.canvas>)：从图谱视角查看主题之间的连接。

## 当前缺口

- CUDA shared memory、register tiling、occupancy 和异步流水线还可以继续补成独立概念页。
- CuTe layout 与 Intel Xe DPAS layout 的对比可以继续沉淀成一张对照表。
