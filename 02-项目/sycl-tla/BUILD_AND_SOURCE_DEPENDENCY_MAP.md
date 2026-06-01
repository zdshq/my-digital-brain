# SYCL TLA 构建依赖与源码职责图谱

本文档按“正金字塔”写法组织：先看全局入口和核心结论，再向下拆到 CMake 目标、编译宏、子目录目标，最后落到每个源码目录的职责。这里的 `makelists.txt` 按项目实际文件名理解为 `CMakeLists.txt`；仓库中唯一的传统 `Makefile` 是 `python/docs_src/Makefile`，只负责 Sphinx 文档构建。

## 0. 总结论

这个项目本质上是一个 header-only 的 SYCL/CUDA 模板库。顶层真正长期存在的核心目标是 `CUTLASS` 这个 `INTERFACE` 头文件库；examples、tests、benchmarks、tools 只是把 `include/`、`applications/`、`tools/util/include/` 里的模板和工具头文件编译成可运行的样例、测试、基准程序或实例库。其中 benchmarks 还会先通过 `cmake/googlebenchmark.cmake` 准备 `benchmark::benchmark`，再把它链接到各个 benchmark runner。

```mermaid
flowchart TD
  A["CMakeLists.txt<br/>全局入口"] --> B{"CUTLASS_ENABLE_SYCL"}
  B -->|ON| C["SYCL/DPCPP 路线<br/>FindDPCPP + SYCL.cmake + oneMKL"]
  B -->|OFF| D["CUDA 路线<br/>CUDA.cmake + CUDAToolkit + cuBLAS/cuDNN 可选"]

  C --> E["CUTLASS<br/>INTERFACE 头文件库"]
  D --> E

  E --> F["tools/util<br/>公共测试/样例工具头"]
  E --> G["tools/library<br/>生成实例库 cutlass_library"]
  E --> H["examples<br/>样例可执行文件"]
  E --> I["test/unit<br/>GTest 单元测试"]
  E --> J["benchmarks<br/>GoogleBenchmark 基准"]
  D --> K["tools/profiler<br/>CUDA profiler"]

  L["python/cutlass_library/generator.py"] --> G
  M["applications/<br/>flash_attention_v2, dual_gemm"] --> H
  M --> I
  M --> J
```

核心规律：

| 层级 | 主要内容 | 是否直接编译 | 谁依赖它 |
| --- | --- | --- | --- |
| `include/cute`, `include/cutlass` | 模板库主体 | 否，作为头文件被包含 | 所有 C++/SYCL/CUDA 目标 |
| `applications` | 面向 Intel Xe 的高层应用 kernel 模板 | 否，作为头文件被包含 | FA、Dual GEMM 的 examples/tests/benchmarks |
| `tools/util` | Host/device reference、Tensor 工具、初始化/校验工具 | 主要是头文件接口库 | examples/tests/benchmarks/library |
| `tools/library` | 实例库 API 与生成出来的 kernel manifest | 是，生成 shared/static library | profiler、外部用户、示例 11 |
| `examples` | 可执行样例 | 是 | `cutlass_examples`, `test_examples` |
| `test` | GTest 与 header self-contained 检查 | 是 | `test_unit`, `test_all` |
| `benchmarks` | benchmark 可执行文件和辅助 shared library | 是 | `benchmarks`, `cutlass_benchmarks` |
| `python` | kernel generator、Python API、文档 | CMake 调 generator；Python 包本身不由 CMake 编译 | `tools/library` 的生成步骤 |

## 1. 顶层构建入口

`CMakeLists.txt` 是唯一的全局入口。它按以下顺序完成配置：

```mermaid
flowchart TD
  A["读取 include/cutlass/version.h<br/>得到 CUTLASS 版本"] --> B["project(CUTLASS LANGUAGES CXX)"]
  B --> C["识别 host compiler<br/>GNU / Clang / MSVC"]
  C --> D{"CUTLASS_ENABLE_SYCL"}
  D -->|OFF| E["include(CUDA.cmake)<br/>enable_language(CUDA)<br/>find CUDAToolkit"]
  D -->|ON| F["校验 DPCPP_SYCL_TARGET<br/>Intel 或 NVIDIA 二选一"]
  F --> G["find_package(DPCPP)<br/>include(SYCL.cmake)"]
  E --> H["公共选项<br/>C++17/CUDA17, install, tests, tools, examples"]
  G --> H
  H --> I["include(onemkl.cmake)<br/>非 headers-only 时启用"]
  H --> J["add_library(CUTLASS INTERFACE)"]
  J --> K["配置 include dirs 和 install/export"]
  K --> L["CTest/GTest/cuBLAS/cuDNN"]
  L --> M{"开关控制子目录"}
  M --> N["tools"]
  M --> O["examples"]
  M --> P["test"]
  M --> Q["benchmarks"]
  M --> R["package config + CPack"]
```

关键开关：

| CMake 变量 | 默认值 | 影响 |
| --- | --- | --- |
| `CUTLASS_ENABLE_SYCL` | `OFF` | 为 `ON` 时走 DPCPP/SYCL 编译路线；为 `OFF` 时走 CUDA 编译路线。 |
| `DPCPP_SYCL_TARGET` | 用户传入 | SYCL 必填。支持 `intel_gpu_pvc`, `spir64`, `intel_gpu_bmg_g21`, `intel_gpu_bmg_g31`, `bmg`, `pvc`, `nvptx64-nvidia-cuda`。Intel 与 NVIDIA SYCL target 不能混用。 |
| `CUTLASS_ENABLE_HEADERS_ONLY` | `OFF` | 为 `ON` 时关闭 examples/tools/library/tests，只安装头文件。 |
| `CUTLASS_ENABLE_EXAMPLES` | headers-only 时 `OFF`，否则 `ON` | 控制 `examples/`。此仓库当前 `examples/CMakeLists.txt` 只在 SYCL 开启时真正加入样例子目录。 |
| `CUTLASS_ENABLE_TOOLS` | headers-only 时 `OFF`，否则 `ON` | 控制 `tools/`。 |
| `CUTLASS_ENABLE_LIBRARY` | headers-only 时 `OFF`，否则 `ON` | 控制 `tools/library` 生成 `cutlass_library`。 |
| `CUTLASS_ENABLE_PROFILER` | 等于 `CUTLASS_ENABLE_LIBRARY` | 控制 profiler，但 profiler 只在非 SYCL 路线加入。 |
| `CUTLASS_ENABLE_TESTS` | 顶层项目默认 `ON` | 控制 `test/`。 |
| `CUTLASS_ENABLE_GTEST_UNIT_TESTS` | 等于 `CUTLASS_ENABLE_TESTS` | 控制 GTest 单元测试和 `googletest` 获取。 |
| `CUTLASS_ENABLE_SELF_CONTAINED_INCLUDES_CHECK` | `ON` | 非 SYCL 时构建 header 自包含检查。 |
| `CUTLASS_ENABLE_BENCHMARKS` | `ON` | 控制 `benchmarks/`。为 `ON` 时顶层先 include `cmake/googlebenchmark.cmake` 准备 `benchmark::benchmark`，再 `add_subdirectory(benchmarks)`。 |
| `GOOGLEBENCHMARK_DIR` | 空 | `cmake/googlebenchmark.cmake` 使用。非空时把 FetchContent 的 Google Benchmark source 覆盖到本地目录。 |
| `GBENCH_REPOSITORY` | `https://github.com/google/benchmark.git` | `cmake/googlebenchmark.cmake` 使用。控制 FetchContent 拉取 Google Benchmark 的仓库地址。 |
| `CUTLASS_ENABLE_CUBLAS`, `CUTLASS_ENABLE_CUDNN` | `OFF` 后由 find 结果刷新 | 控制是否向 `CUTLASS` 暴露 `CUTLASS_ENABLE_CUBLAS/CUDNN` 宏并链接 imported targets。 |

## 2. CMake helper 文件职责

```mermaid
flowchart LR
  Top["CMakeLists.txt"] --> CUDA["CUDA.cmake"]
  Top --> SYCL["SYCL.cmake"]
  Top --> DPCPP["cmake/FindDPCPP.cmake"]
  Top --> OneMKL["cmake/onemkl.cmake"]
  Top --> GTest["cmake/googletest.cmake"]
  Top --> GBench["cmake/googlebenchmark.cmake"]
  Top --> CUBLAS["cuBLAS.cmake"]
  Top --> CUDNN["cuDNN.cmake"]
  Top --> Tests["cmake/CTestTestfile*.cmake"]
  Top --> Package["cmake/NvidiaCutlass*.cmake"]
  Top --> Custom["customConfigs.cmake"]
  Top --> Bin2Hex["bin2hex.cmake"]
```

| 文件 | 作用 |
| --- | --- |
| `CUDA.cmake` | 开启 CUDA language，查找 `CUDAToolkit`，创建 imported targets `cudart`, `cuda_driver`, `nvrtc`，定义 CUDA 路线的 `cutlass_add_library`, `cutlass_add_executable`, `cutlass_target_sources`，并给 CUDA target 设置 `CUDA_ARCHITECTURES`。 |
| `SYCL.cmake` | 定义 SYCL 路线的 `cutlass_add_library` 和 `cutlass_add_executable`。重点是把 `.cu` 源文件标记为 `LANGUAGE CXX`，让 DPC++ 按 SYCL/C++ 编译。 |
| `cmake/FindDPCPP.cmake` | 创建 imported interface target `DPCPP::DPCPP`，生成 `-fsycl`、`-fsycl-targets`、Intel GPU `-device`、SPIR-V extension 等编译/链接参数，并提供 `add_sycl_to_target()` 和 `add_sycl_include_directories_to_target()`。 |
| `cmake/onemkl.cmake` | 先 `find_package(MKL CONFIG)`，找不到就用 `ExternalProject_Add` 拉取 oneMKL v0.6；提供 `add_onemkl_to_target()`。SYCL 测试、样例、benchmark、library 都会用它。 |
| `cuBLAS.cmake` | 查找 `cublas` 和 `cublasLt`，创建 `nvidia::cublas`。 |
| `cuDNN.cmake` | 查找 `cudnn`，创建 `nvidia::cudnn`。 |
| `cmake/googletest.cmake` | 用 `FetchContent` 拉取 GoogleTest v1.14.0，提供 `GTest::gtest`。 |
| `cmake/googlebenchmark.cmake` | 用 `FetchContent` 拉取 Google Benchmark v1.9.5，或通过 `GOOGLEBENCHMARK_DIR` 使用本地源码；设置 `BENCHMARK_ENABLE_ASSEMBLY_TESTS=OFF` 并强制 `BENCHMARK_ENABLE_TESTING=OFF`；IntelLLVM 下压低 benchmark 源码 warning；最终提供 `benchmark::benchmark` 和 `benchmark_main`，本项目 wrapper 主要链接 `benchmark::benchmark`。 |
| `customConfigs.cmake` | profiler-based regression 的配置，必要时调用 `python/cutlass_library/generator.py` 生成 kernel filter 和 test list。 |
| `cmake/CTestTestfile.configure.cmake` | `cutlass_add_executable_tests()` 用它生成每个 target 的 CTest 包装文件，并按 `CUTLASS_TEST_SETS` 过滤。 |
| `cmake/CTestTestfile.test.configure.cmake` | 每个测试用例最终展开为 `add_test()`。 |
| `bin2hex.cmake` | 把输入文件转为 C header 中的 `char[]`，供 NVRTC/嵌入资源类场景使用。 |
| `cmake/NvidiaCutlassConfig.cmake.in` | 安装后的 `find_package(NvidiaCutlass)` 入口，加载 `NvidiaCutlassTargets.cmake`。 |
| `cmake/NvidiaCutlassPackageConfig.cmake` | CPack metadata。 |
| `cmake/version_extended.h.in` | 生成 build/revision 版本头。 |
| `python/docs_src/Makefile` | Sphinx 文档 Makefile；`make html` 等目标都会转发到 `sphinx-build -M`。 |

## 3. 编译路线：SYCL 与 CUDA

```mermaid
flowchart TD
  A["源文件<br/>.cpp/.cu/.hpp"] --> B{"构建路线"}

  B -->|SYCL| S1["SYCL.cmake<br/>.cu -> CXX"]
  S1 --> S2["FindDPCPP.cmake<br/>-fsycl + target backend flags"]
  S2 --> S3["add_sycl_to_target()"]
  S3 --> S4["add_onemkl_to_target()"]
  S4 --> S5["DPC++/icpx 编译和链接"]

  B -->|CUDA| C1["CUDA.cmake<br/>enable_language(CUDA)"]
  C1 --> C2["cutlass_apply_cuda_gencode_flags()"]
  C2 --> C3["CUDA_ARCHITECTURES<br/>real/virtual cubin/ptx"]
  C3 --> C4["nvcc 或 clang CUDA 编译"]
  C4 --> C5["链接 cudart/cuda_driver/cuBLAS/cuDNN 可选"]
```

SYCL 编译关系：

| 步骤 | 关系 |
| --- | --- |
| target 判定 | 顶层把 `DPCPP_SYCL_TARGET` 拆成列表。`nvptx64-nvidia-cuda` 触发 `SYCL_NVIDIA_TARGET`；Intel target 触发 `SYCL_INTEL_TARGET`。两个不能同时为真。 |
| 编译宏 | 全局加入 `CUTLASS_ENABLE_SYCL`，Intel 路线加入 `SYCL_INTEL_TARGET`，NVIDIA SYCL 路线加入 `SYCL_NVIDIA_TARGET`。 |
| 编译选项 | Intel 路线附加 warning suppression；DPCPP 路线附加 `-fsycl`、`-fsycl-targets`、SPIR-V extension。 |
| `.cu` 文件 | `SYCL.cmake` 中的 `cutlass_add_executable()` 会把 `.cu` 设为 `LANGUAGE CXX`，避免走 CUDA language。 |
| oneMKL | 非 headers-only 时会配置 oneMKL；样例、测试、benchmark 和 SYCL library 用 `add_onemkl_to_target()` 绑定。 |

CUDA 编译关系：

| 步骤 | 关系 |
| --- | --- |
| toolchain | `CUDA.cmake` 开启 CUDA language 并查 `CUDAToolkit`。 |
| runtime targets | 创建 `nvidia::cudart`, `nvidia::cuda_driver`, `nvidia::nvrtc` alias。 |
| arch flags | 顶层根据 CUDA 版本生成 `CUTLASS_NVCC_ARCHS_SUPPORTED`，`cutlass_apply_cuda_gencode_flags()` 写入 target 的 `CUDA_ARCHITECTURES`。 |
| unity build | CUDA 路线支持 `cutlass_unify_source_files()`，可把多个 `.cu` 合并为 unity `.cu` 以降低编译调度成本。 |
| profiler | `tools/profiler` 只在非 SYCL 且 `CUTLASS_ENABLE_PROFILER=ON` 时构建。 |

## 4. 核心 target 依赖图

```mermaid
flowchart TD
  CUT["CUTLASS<br/>INTERFACE"] --> UTIL["cutlass_tools_util_includes<br/>INTERFACE"]
  CUT --> LIBINC["cutlass_library_includes<br/>INTERFACE"]
  UTIL --> LIBINC
  LIBINC --> LIBOBJ["cutlass_library_objs<br/>OBJECT"]
  LIBOBJ --> LIBSO["cutlass_library<br/>SHARED"]
  LIBOBJ --> LIBA["cutlass_library_static<br/>STATIC"]

  CUT --> EXEBASE["cutlass_add_executable<br/>通用 executable 封装"]
  UTIL --> EXAMPLES["examples targets"]
  EXEBASE --> EXAMPLES
  EXEBASE --> TESTS["unit test targets"]
  EXEBASE --> BENCH["benchmark targets"]

  GTEST["GTest::gtest"] --> TESTS
  GBFILE["cmake/googlebenchmark.cmake<br/>FetchContent"] --> GBENCH["benchmark::benchmark"]
  GBENCH --> BENCH
  ONEMKL["oneMKL / MKL::MKL"] --> EXAMPLES
  ONEMKL --> TESTS
  ONEMKL --> BENCH
  ONEMKL --> LIBSO

  LIBSO --> PROF["cutlass_profiler<br/>CUDA only"]
  UTIL --> PROF
  CUBLAS["nvidia::cublas 可选"] --> PROF
  CUDNN["nvidia::cudnn 可选"] --> PROF
```

### 4.1 全局 wrapper 函数

| 函数 | 定义位置 | 创建内容 | 自动附加关系 |
| --- | --- | --- | --- |
| `cutlass_add_library()` | `CUDA.cmake` 或 `SYCL.cmake` | library/object/shared/static | 都会调用 `cutlass_apply_standard_compile_options()`；CUDA 路线还会加 gencode flags。 |
| `cutlass_add_executable()` | `CUDA.cmake` 或 `SYCL.cmake` | executable | 都会链接 `CUTLASS`；CUDA 路线设置 CUDA runtime；SYCL 路线把 `.cu` 当 CXX。 |
| `cutlass_add_executable_tests()` | 顶层 `CMakeLists.txt` | custom run target + CTest entries + 可选 install | 不创建 executable；它把已有 executable 包装成 `make <name>`/`ctest -R c<name>` 可运行目标，并按 `TEST_COMMAND_OPTIONS` 展开多组命令行。 |
| `cutlass_example_add_executable()` | `examples/CMakeLists.txt` | example executable + test wrapper | 链接 `CUTLASS`, `cutlass_tools_util_includes`, 可选 cuBLAS/CUDA；SYCL 时加 oneMKL/DPCPP。 |
| `cutlass_test_unit_add_executable()` | `test/unit/CMakeLists.txt` | GTest executable + CTest wrapper | 链接 `cutlass_test_unit_infra`、`cutlass_test_unit_infra_lib`；SYCL 时加 oneMKL/DPCPP。 |
| `cutlass_benchmark_add_suite()` | `benchmarks/CMakeLists.txt` | benchmark custom target 分组 | 不编译源码；创建完整名和短名两个 suite target，并把 suite 挂到总聚合 target 或父 suite。 |
| `cutlass_benchmark_add_executable()` | `benchmarks/CMakeLists.txt` | benchmark executable + CTest wrapper | 链接 `CUTLASS`, `cutlass_tools_util_includes`, `benchmark::benchmark` 和额外 libs；SYCL 时加 oneMKL/DPCPP。 |
| `cutlass_add_cutlass_library()` | `tools/library/CMakeLists.txt` | object library + shared/static library | 把源文件先编译到 object target，再喂给 `cutlass_library` 和 `cutlass_library_static`。 |

## 5. 顶层子目录编译关系

```mermaid
flowchart TD
  Root["顶层 CMakeLists.txt"] --> Tools{"CUTLASS_ENABLE_TOOLS"}
  Root --> Examples{"CUTLASS_ENABLE_EXAMPLES"}
  Root --> Tests{"CUTLASS_ENABLE_TESTS"}
  Root --> Bench{"CUTLASS_ENABLE_BENCHMARKS"}

  Tools -->|ON| T["add_subdirectory(tools)"]
  Examples -->|ON| E["add_subdirectory(examples)<br/>test_all -> test_examples"]
  Tests -->|ON| U["add_subdirectory(test)<br/>test_all -> test_unit"]
  Bench -->|ON| B["include(cmake/googlebenchmark.cmake)<br/>FetchContent -> benchmark::benchmark<br/>add_subdirectory(benchmarks)"]

  T --> T1["tools/util 总是加入"]
  T --> T2["tools/copy_debug<br/>SYCL + Intel"]
  T --> T3["tools/library<br/>CUTLASS_ENABLE_LIBRARY"]
  T --> T4["tools/profiler<br/>非 SYCL + profiler"]
```

### 5.1 `tools/`

| 文件夹 | CMake target | 条件 | 依赖与用途 |
| --- | --- | --- | --- |
| `tools/util` | `cutlass_tools_util_includes` | 总是加入 `tools` 时构建 | `INTERFACE` 头文件 target。暴露 `tools/util/include`，可选链接 `cublas`；SYCL 时附加 oneMKL include/link。 |
| `tools/copy_debug` | `copy_debug` | `CUTLASS_ENABLE_SYCL AND SYCL_INTEL_TARGET` | 小型 SYCL copy 调试工具，链接 `CUTLASS` 和 `cutlass_tools_util_includes`，再调用 `add_sycl_to_target()`。 |
| `tools/library` | `cutlass_library`, `cutlass_library_static`, `cutlass_library_objs` | `CUTLASS_ENABLE_LIBRARY` | 实例库。CUDA 路线编译 handle/manifest/operation_table/reference/reduction/conv 等源；SYCL 路线编译核心 src 并包含 generator 生成的 `generated/manifest.cmake`。 |
| `tools/profiler` | `cutlass_profiler` | `CUTLASS_ENABLE_PROFILER AND NOT CUTLASS_ENABLE_SYCL` | CUDA profiler，链接 `cutlass_lib`, `cutlass_tools_util_includes`, `cudart`, `cuda_driver`, 可选 cuBLAS/cuDNN；同时生成 `test_profiler`。 |

`tools/library` 的生成链：

```mermaid
flowchart TD
  A["tools/library/CMakeLists.txt"] --> B["python/cutlass_library/generator.py"]
  B --> C["build/tools/library/generated/manifest.cmake"]
  C --> D["cutlass_target_sources(...)"]
  D --> E["cutlass_library_objs OBJECT"]
  E --> F["cutlass_library SHARED"]
  E --> G["cutlass_library_static STATIC"]
  H["tools/library/include"] --> I["cutlass_library_includes"]
  I --> E
```

### 5.2 `examples/`

`examples/CMakeLists.txt` 创建两个聚合 target：`cutlass_examples` 和 `test_examples`。每个 `cutlass_example_add_executable()` 都会：

1. 创建 executable。
2. 加到 `cutlass_examples`。
3. 链接 `CUTLASS`, `cutlass_tools_util_includes`，可选 `nvidia::cublas`/`cuda`。
4. include `examples/common`, `${CUTLASS_APPLICATIONS_DIR}` 等。
5. SYCL 时加 oneMKL 与 DPCPP flags。
6. 通过 `cutlass_add_executable_tests()` 生成 `test_examples_<target>`。

```mermaid
flowchart TD
  E["examples/CMakeLists.txt"] --> Intel{"CUTLASS_ENABLE_SYCL<br/>and SYCL_INTEL_TARGET"}
  Intel -->|yes| BMG["00-13 BMG/XE examples"]
  E --> Generic["generics"]
  E --> NvSycl["nv_sycl"]
  E --> Cute["cute/tutorial"]
  BMG --> ExTarget["每个 example executable"]
  Generic --> ExTarget
  NvSycl --> ExTarget
  Cute --> ExTarget
  ExTarget --> TestExamples["test_examples 聚合 target"]
```

| CMakeLists | 生成目标 |
| --- | --- |
| `examples/00_bmg_gemm` | `00_bmg_gemm`, `00_bmg_gemm_padded`, `00_bmg_gemm_with_sycl_queue` |
| `examples/00_bmg_gemm/legacy` | 上面三个目标的 `_legacy` 版本 |
| `examples/01_bmg_gemm_with_collective_builder` | `01_bmg_gemm_with_collective_builder` |
| `examples/02_bmg_gemm_mixed_dtype` | `02_bmg_gemm_f16_s8_f16_tensorwise`, `02_bmg_gemm_bf16_s8_bf16`, `02_bmg_gemm_f16_u4_f16`, `02_bmg_gemm_f16_u4_s8` |
| `examples/02_bmg_gemm_mixed_dtype/legacy` | BF16/S8、F16/U4 legacy 目标 |
| `examples/03_bmg_gemm_streamk` | `03_bmg_gemm_streamk`，非 `spir64` 时加 IGC `VectorAliasBBThreshold` link option |
| `examples/03_bmg_gemm_streamk/legacy` | `03_bmg_gemm_streamk_legacy` |
| `examples/04_bmg_grouped_gemm` | `04_bmg_grouped_gemm`，非 `spir64` 时加 IGC link option |
| `examples/04_bmg_grouped_gemm/legacy` | `04_bmg_grouped_gemm_legacy` |
| `examples/05_bmg_gemm_with_epilogues` | GELU/ReLU/SiLU/Softmax/SplitK/per-row bias/per-col bias/topk+softmax/lincomb auxiliary 等 11 个 epilogue 样例 |
| `examples/05_bmg_gemm_with_epilogues/legacy` | GELU/ReLU/SiLU/lincomb-per-row-bias legacy 目标 |
| `examples/06_bmg_flash_attention` | 对 `HEAD_DIM=64/96/128/192` 和 `INPUT_TYPE=bf16/fp8e5m2/fp8e4m3` 展开 prefill/decode/decode-persistent 目标，并注入 `HEAD_DIM`, `PREFILL/DECODE`, `INPUT_TYPE` 宏 |
| `examples/06_bmg_flash_attention/legacy` | 对 `HEAD_DIM=64/96/128/192` 展开 prefill、prefill cachedKV、decode、fp8 prefill、fp8 decode 目标 |
| `examples/07_bmg_dual_gemm` | `07_bmg_dual_gemm`，依赖 `applications/dual_gemm` 头文件 |
| `examples/08_bmg_gemm_f8` | `08_bmg_gemm_f8`, `08_bmg_gemm_f8_scaling` |
| `examples/09_bmg_grouped_gemm_f8` | `09_bmg_grouped_gemm_f8` |
| `examples/09_bmg_grouped_gemm_f8/legacy` | `09_bmg_grouped_gemm_f8_legacy` |
| `examples/10_bmg_grouped_gemm_mixed_dtype` | 循环生成 BF16/F16 + S8 grouped GEMM 目标，并生成 `10_bmg_grouped_gemm_f16_u4` |
| `examples/11_xe20_cutlass_library` | `xe20_cutlass_library_bf16` shared library，不是普通 executable；用于 Python `ctypes` 集成，可链接生成的 `cutlass_gemm_xe20_gemm` |
| `examples/12_xe20_moe_gemm_cute_interface` | `12_xe20_moe_gemm_cute_interface`；当 `DPCPP_HOST_COMPILER` 匹配 `g++` 时跳过 |
| `examples/13_bmg_gemm_bias` | `13_bmg_gemm_bias` |
| `examples/generics/device_agnostic` | 目标目前被注释，不参与构建 |
| `examples/cute/tutorial` | CuTe SGEMM、tiled copy、BMG/Xe GEMM、SLM、two GEMM fusion；NVIDIA SYCL 时还建 SM70/SM80 样例 |
| `examples/cute/tutorial/quickstart` | CuTe print/layout/tensor/latex quickstart 目标 |
| `examples/cute/tutorial/layout` | layout rank/depth、hierarchical access、construction、print、compatibility、coordinate/index mapping、manipulation 等 10 个目标 |
| `examples/nv_sycl` | 进入 `14_ampere_tf32_tensorop_gemm` 和 `35_gemm_softmax`；具体目标受 `CUTLASS_ENABLE_SYCL` 和 `SYCL_INTEL_TARGET/SYCL_NVIDIA_TARGET` 控制 |

### 5.3 `test/`

```mermaid
flowchart TD
  T["test/CMakeLists.txt"] --> U{"CUTLASS_ENABLE_GTEST_UNIT_TESTS"}
  U -->|ON| Unit["test/unit"]
  U -->|OFF| Dummy["dummy test_unit"]
  T --> SCI{"self-contained includes<br/>ON and NOT SYCL"}
  SCI -->|yes| HeaderCheck["test/self_contained_includes"]

  Unit --> Infra["cutlass_test_unit_infra OBJECT"]
  Unit --> InfraLib["cutlass_test_unit_infra_lib OBJECT"]
  Unit --> Cute["cute"]
  Unit --> Gemm["gemm"]
  Unit --> FA["flash_attention<br/>Intel SYCL only"]
```

`test/unit/CMakeLists.txt` 先构建两层测试基础设施：

| Target | 源文件 | 用途 |
| --- | --- | --- |
| `cutlass_test_unit_infra` | `common/filter_architecture.cpp` | GTest 与设备/架构过滤基础设施；链接 `CUTLASS`, `cutlass_tools_util_includes`, `GTest::gtest`，CUDA 路线还链接 runtime。 |
| `cutlass_test_unit_infra_lib` | `test_unit.cpp` | 单元测试 main/基础入口，链接 `cutlass_test_unit_infra`。 |

单元测试子目录：

| CMakeLists | 条件 | 生成目标 |
| --- | --- | --- |
| `test/unit/cute/core` | SYCL | `cutlass_test_unit_cute_core`，host-only `WITHOUT_CUDA`，测试 CuTe tuple/layout/math/tensor 算法等核心类型。 |
| `test/unit/cute/layout` | SYCL | `cutlass_test_unit_cute_layout`，编译 `layout_operator.cu`。 |
| `test/unit/cute/msvc_compilation` | SYCL | `cutlass_test_unit_cute_msvc_compilation`，用 `tuple.cpp` 做编译兼容性检查。 |
| `test/unit/cute/intel_xe` | `SYCL_INTEL_TARGET` | `cutlass_test_unit_cute_intel_xe`，测试 Xe copy/mma/tiled_mma/reorder/2D copy/prefetch/transpose。 |
| `test/unit/cute/volta`, `turing`, `ampere` | `SYCL_NVIDIA_TARGET` | NVIDIA SYCL 下的 CuTe arch 测试。 |
| `test/unit/cute/hopper` | 当前被上层注释 | 子目录自身有 Hopper 测试目标，但不会从 `test/unit/cute` 加入。 |
| `test/unit/gemm/device` | `CUTLASS_ENABLE_SYCL AND SYCL_INTEL_TARGET` | Xe GEMM tensorop/cooperative/EVT/mixed input/grouped GEMM/mixed dtype/unified tests。 |
| `test/unit/flash_attention/legacy` | `CUTLASS_ENABLE_SYCL AND SYCL_INTEL_TARGET` | 聚合 prefill、prefill cachedKV、decode 三组 Flash Attention legacy 测试。 |
| `test/self_contained_includes` | `CUTLASS_ENABLE_SELF_CONTAINED_INCLUDES_CHECK AND NOT CUTLASS_ENABLE_SYCL` | 为一批 header 自动生成 `.cu`，编成 `test_self_contained_includes` module library，验证 header 可独立 include。 |

Flash Attention 测试展开：

```mermaid
flowchart TD
  FA["test/unit/flash_attention/legacy"] --> P["prefill<br/>按 input/out/head_dim 循环生成"]
  FA --> C["prefill_cachedkv<br/>64/96/128/192"]
  FA --> D["decode<br/>h64/h96/h128/h192"]
  P --> Agg["cutlass_test_unit_flash_attention"]
  C --> Agg
  D --> Agg
```

### 5.4 `benchmarks/`

benchmark 的入口分成两段。顶层 `CMakeLists.txt` 在 `CUTLASS_ENABLE_BENCHMARKS=ON` 时先 include `cmake/googlebenchmark.cmake`，这个 helper 用 FetchContent 准备 Google Benchmark v1.9.5，并导出 `benchmark::benchmark`；随后才进入 `benchmarks/`。因此 benchmark 目录里可以直接在 `target_link_libraries()` 中链接 `benchmark::benchmark`，不需要自己再查找或下载 Google Benchmark。

`benchmarks/CMakeLists.txt` 创建两个总聚合 target：`cutlass_benchmarks` 和 `benchmarks`。`cutlass_benchmark_add_suite()` 负责建 suite/custom target；`cutlass_benchmark_add_executable()` 负责建 executable、链接 Google Benchmark、挂到 suite，并通过 `cutlass_add_executable_tests()` 生成 CTest 包装命令。

```mermaid
flowchart TD
  Root["顶层 CMakeLists.txt<br/>CUTLASS_ENABLE_BENCHMARKS"] --> GB["cmake/googlebenchmark.cmake<br/>FetchContent Google Benchmark v1.9.5"]
  GB --> BMT["benchmark::benchmark"]
  Root --> B["add_subdirectory(benchmarks)"]

  B --> Agg["cutlass_benchmarks / benchmarks<br/>总聚合 target"]
  B --> G["gemm<br/>总是加入"]
  B --> Intel{"SYCL_INTEL_TARGET"}
  Intel -->|yes| F["flash_attention"]
  Intel -->|yes| GL["gemm/legacy"]

  G --> GS["cutlass_benchmarks_gemm suite"]
  F --> FS["cutlass_benchmarks_flash_attention suite"]
  GL --> GLS["cutlass_benchmarks_gemm_legacy suite<br/>当前 executable 挂到 gemm suite"]

  BMT --> GE["benchmark executable"]
  GS --> GE
  FS --> GE
  GLS --> GE
```

benchmark wrapper 的关键流程：

| 步骤 | 位置 | 作用 |
| --- | --- | --- |
| 1 | 顶层 `CMakeLists.txt` | `CUTLASS_ENABLE_BENCHMARKS=ON` 时 include `cmake/googlebenchmark.cmake`，再 `add_subdirectory(benchmarks)`。 |
| 2 | `cmake/googlebenchmark.cmake` | `FetchContent_Declare(googlebenchmark ... v1.9.5)`，支持 `GOOGLEBENCHMARK_DIR` 本地覆盖，设置 Google Benchmark 自身 testing/assembly testing 选项，导出 `benchmark::benchmark`。 |
| 3 | `benchmarks/CMakeLists.txt` | 建 `cutlass_benchmarks` 和 `benchmarks` 两个总聚合 target。 |
| 4 | `cutlass_benchmark_add_suite()` | 为每个 suite 建两个 custom target：完整名如 `cutlass_benchmarks_gemm`，短名如 `benchmarks_gemm`；如果传 `SUPERSUITE`，会挂到上层 suite。 |
| 5 | `cutlass_benchmark_add_executable()` | 要求传入 `SUITE`；调用 `cutlass_add_executable()` 创建 runner；链接 `CUTLASS`、`cutlass_tools_util_includes`、`benchmark::benchmark`、可选 cuBLAS/CUDA 和额外 libs；include `${CUTLASS_APPLICATIONS_DIR}` 和额外 include。 |
| 6 | SYCL 附加 | `CUTLASS_ENABLE_SYCL=ON` 时给 benchmark runner 调 `add_onemkl_to_target()` 和 `add_sycl_to_target()`，所以 benchmark executable 也走 DPC++/SYCL 参数。 |
| 7 | 测试包装 | `cutlass_benchmark_add_executable()` 最后调用 `cutlass_add_executable_tests()`，把 `TEST_COMMAND_OPTIONS` 中的 input config 展开成 CTest/custom target 命令。 |
| 8 | 安装 | benchmark executable 会安装到 `${CMAKE_INSTALL_BINDIR}`。 |

#### `cmake/googlebenchmark.cmake` 为什么看起来没有用到

`cmake/googlebenchmark.cmake` 不是在 `benchmarks/CMakeLists.txt` 里 include 的，而是在顶层 `CMakeLists.txt` 里：

```cmake
if (CUTLASS_ENABLE_BENCHMARKS)
  include(${CMAKE_CURRENT_SOURCE_DIR}/cmake/googlebenchmark.cmake)
  add_subdirectory(benchmarks)
endif()
```

它的作用发生在 configure 阶段：通过 `FetchContent_MakeAvailable(googlebenchmark)` 把 Google Benchmark 子项目加入当前构建，并创建可被链接的 CMake target，例如 `benchmark::benchmark`。

benchmark 子目录真正“用到”它的地方是这里：

```cmake
target_link_libraries(
  ${NAME}
  PRIVATE
  CUTLASS
  cutlass_tools_util_includes
  benchmark::benchmark
  ${__LIBRARIES}
)
```

所以关系是间接的：

```text
cmake/googlebenchmark.cmake
  -> FetchContent_MakeAvailable(googlebenchmark)
  -> 创建 benchmark::benchmark
benchmarks/CMakeLists.txt
  -> target_link_libraries(... benchmark::benchmark ...)
```

如果顶层不先 include `cmake/googlebenchmark.cmake`，后面 benchmark wrapper 里链接 `benchmark::benchmark` 时就没有这个 target，配置或生成阶段会失败。

#### `cutlass_benchmark_add_suite()` 是什么

`cutlass_benchmark_add_suite(NAME [SUPERSUITE parent])` 只负责创建 benchmark 分组 target，不负责编译源码。

它做三件事：

1. 创建完整名 custom target，例如 `cutlass_benchmarks_gemm`。
2. 去掉 `cutlass_` 前缀，再创建一个短名 custom target，例如 `benchmarks_gemm`。
3. 如果没有 `SUPERSUITE`，就把这两个 suite 挂到总聚合 target：`cutlass_benchmarks` 和 `benchmarks`；如果有 `SUPERSUITE`，就挂到父 suite。

例子：

```cmake
cutlass_benchmark_add_suite(cutlass_benchmarks_gemm)
```

会创建：

```text
cutlass_benchmarks_gemm
benchmarks_gemm
```

并建立：

```text
cutlass_benchmarks -> cutlass_benchmarks_gemm
benchmarks -> benchmarks_gemm
```

带父 suite 的例子：

```cmake
cutlass_benchmark_add_suite(
  cutlass_benchmarks_flash_attention_decode
  SUPERSUITE cutlass_benchmarks_flash_attention
)
```

会把 decode suite 挂到 flash_attention suite 下面。这样用户可以构建大集合，也可以只构建某个子集合。

#### `cutlass_add_executable_tests()` 是什么

`cutlass_add_executable_tests(NAME TARGET ...)` 也不创建 executable。它接收一个已经存在的 executable target，把它包装成：

- 可以通过 `make <name>` 或 Ninja 同名 target 运行的 custom target。
- 可以通过 `ctest -R c<name>` 运行的 CTest 测试。
- 可选的安装后测试文件。

它的核心流程是：

1. 根据 `TARGET` 找到实际 executable 路径。
2. 读取 `TEST_COMMAND_OPTIONS`。这里传的是“变量名列表”，函数内部再解引用变量内容。
3. 为每组命令行参数生成一个 custom target。
4. 生成 `ctest/c<name>/CTestTestfile.c<name>.cmake`。
5. include 这个生成的 CTest 文件，让当前 build tree 里立刻能跑 `ctest`。
6. 根据 `DEPENDS` / `DEPENDEES` 建立依赖。
7. 如果启用安装测试，则额外生成 install 版本的 CTest 文件。

benchmark 里的典型例子是：

```cmake
set(CONFIG_FILE_INTEL_SMALL
  --config_file=${CUTLASS_DIR}/benchmarks/device/bmg/input_files/input_small_gemm.in
)

cutlass_benchmark_add_executable(
  cutlass_benchmarks_gemm_sycl
  main.cpp
  SUITE cutlass_benchmarks_gemm
  TEST_COMMAND_OPTIONS
  CONFIG_FILE_INTEL_SMALL
)
```

内部会变成：

```text
cutlass_add_executable_tests(
  benchmarks_gemm_sycl
  cutlass_benchmarks_gemm_sycl
  TEST_COMMAND_OPTIONS CONFIG_FILE_INTEL_SMALL
)
```

最终得到的效果是：

```text
benchmark executable:
  cutlass_benchmarks_gemm_sycl

custom run target:
  benchmarks_gemm_sycl

CTest test:
  cbenchmarks_gemm_sycl

运行参数:
  --config_file=.../benchmarks/device/bmg/input_files/input_small_gemm.in
```

如果 `TEST_COMMAND_OPTIONS` 里传多组变量名，它会为每组 config 生成一个单独的运行 target，并额外创建一个聚合 target，把这些 case 串起来。

| CMakeLists | 目标 | 说明 |
| --- | --- | --- |
| `benchmarks/gemm` | `cutlass_benchmarks_gemm_sycl` 或 `cutlass_benchmarks_gemm_cuda` | SYCL 编译 `main.cpp`，CUDA 编译 `main.cu`；Intel SYCL 默认使用 BMG small config。 |
| `benchmarks/gemm/legacy` | `cutlass_benchmarks_gemm_sycl_legacy` 或 `cutlass_benchmarks_gemm_cuda_legacy` | 只在 `SYCL_INTEL_TARGET` 时由上层加入；使用 PVC/BMG/sglang/mixed-dtype 等 input file。当前代码虽然创建了 `cutlass_benchmarks_gemm_legacy` suite，但 executable 的 `SUITE` 参数写成 `cutlass_benchmarks_gemm`，所以依赖实际挂到 gemm suite 下。 |
| `benchmarks/flash_attention` | `decode_lib`, `prefill_lib`, `cutlass_benchmarks_flash_attention_decode_xe`, `cutlass_benchmarks_flash_attention_prefill_xe` | 只在 `SYCL_INTEL_TARGET` 时加入。decode/prefill benchmark case 先编成 shared libs，再由 `main.cpp` runner 链接；shared libs 链接 `benchmark::benchmark`、`CUTLASS`、util 和 oneMKL，并只调用 `add_sycl_include_directories_to_target()` 补 SYCL include。 |
| `benchmarks/flash_attention/legacy` | legacy suite 聚合 | 加入 prefill、prefill cachedKV、decode 三个 legacy 子目录。 |
| `benchmarks/flash_attention/legacy/flash_attention_decode` | `decode_h64_legacy`, `decode_h96_legacy`, `decode_h128_legacy`, `decode_h192_legacy`, `cutlass_benchmarks_flash_attention_decode_legacy_xe` | 各 head dim benchmark case 编成 shared libs，再链接到 runner。 |
| `benchmarks/flash_attention/legacy/flash_attention_prefill` | `cutlass_benchmarks_flash_attention_prefill_legacy_xe` | 使用 PVC/BMG input config。 |
| `benchmarks/flash_attention/legacy/flash_attention_prefill_cachedKV` | `cutlass_benchmarks_flash_attention_prefill_cachedkv_legacy_xe` | 使用 BMG cachedKV input config。 |

一个 GEMM benchmark 的典型编译路径是：

```text
cmake/googlebenchmark.cmake
  -> FetchContent_MakeAvailable(googlebenchmark)
  -> benchmark::benchmark
benchmarks/CMakeLists.txt
  -> cutlass_benchmark_add_suite(cutlass_benchmarks_gemm)
benchmarks/gemm/CMakeLists.txt
  -> cutlass_benchmark_add_executable(cutlass_benchmarks_gemm_sycl/cuda ...)
    -> cutlass_add_executable(...)
      -> add_executable(...)
    -> target_link_libraries(... CUTLASS util benchmark::benchmark ...)
    -> SYCL: add_onemkl_to_target() + add_sycl_to_target()
    -> cutlass_add_executable_tests(... TEST_COMMAND_OPTIONS CONFIG_FILE_...)
```

## 6. 源码目录职责

### 6.1 源码依赖层级

```mermaid
flowchart TD
  Cute["include/cute<br/>布局代数、Tensor、MMA/Copy atom"] --> Cutlass["include/cutlass<br/>GEMM/Conv/Epilogue/Kernel/Device 模板"]
  Cutlass --> Apps["applications<br/>Flash Attention / Dual GEMM 高层模板"]
  Cutlass --> Util["tools/util/include<br/>reference、tensor、host/device 工具"]
  Cutlass --> Library["tools/library<br/>实例库 API + src"]
  Util --> Examples["examples"]
  Apps --> Examples
  Util --> Tests["test/unit"]
  Apps --> Tests
  Util --> Bench["benchmarks"]
  Apps --> Bench
  Library --> Profiler["tools/profiler<br/>CUDA only"]
  Python["python/cutlass_library<br/>generator.py"] --> Library
```

### 6.2 顶层源码目录

| 目录 | 作用 | 编译关系 |
| --- | --- | --- |
| `include/cute` | CuTe 核心库：layout、shape、stride、tensor、tuple、numeric、copy/mma atom、Xe/CUDA arch 封装。 | 头文件库，不直接编译；被 `CUTLASS` interface 暴露。 |
| `include/cutlass` | CUTLASS 模板库主体：GEMM/Conv/Epilogue/Transform/Reduction/Pipeline/Layout/Arch/Device/Kernel 层。 | 头文件库，不直接编译；`CUTLASS` target 的核心 include path。 |
| `applications` | 面向实际算子的高层模板，当前主要是 `flash_attention_v2` 和 `dual_gemm`。 | 通过 `${CUTLASS_APPLICATIONS_DIR}` 被 examples/tests/benchmarks include。 |
| `tools` | 构建工具、实例库、profiler、debug 工具。 | `tools/util` 是 interface target；`tools/library` 和 `tools/profiler` 会编译产物。 |
| `examples` | 用户可运行样例，覆盖 BMG/Xe GEMM、mixed dtype、epilogue、FA、Dual GEMM、CuTe tutorial 等。 | 由 `cutlass_example_add_executable()` 编译 executable。 |
| `test` | GTest 单元测试、header self-contained 检查、Python tests。 | C++ 单元测试由 CMake 编译；Python tests 不在顶层 CMake 中编译。 |
| `benchmarks` | Google Benchmark runner、input files、GEMM/FA benchmark。 | 由 `cutlass_benchmark_add_executable()` 编译 executable；部分 FA cases 编译为 shared libs。 |
| `python` | CUTLASS generator、Python API、PyCuTe、Sphinx 文档源码。 | CMake 会运行 `python/cutlass_library/generator.py` 生成实例库 manifest；Python 包本身由 Python packaging 使用。 |
| `cmake` | CMake helper、CTest 模板、package config。 | 被顶层 CMake include/configure，不产生业务可执行文件。 |
| `docs`, `media` | 文档和图片资源。 | 不参与 C++ 编译。 |

### 6.3 `include/cute` 和 `include/cutlass` 的关系

`include/cute` 更像一套“张量布局代数语言”：它负责描述 `Shape`、`Stride`、`Layout`、`Tensor`、tile 分块、copy atom、MMA atom 等底层概念。它本身不关心“这是 GEMM 还是 Conv”，只关心一个逻辑坐标如何映射到内存 offset、一个 tile 如何被线程/子组切分、一个硬件 MMA/copy primitive 如何被组合起来。

`include/cutlass` 是算子层：它用 CuTe 这些底层概念去搭 GEMM、Conv、epilogue、kernel、device adapter、scheduler 等高层模板。所以依赖方向是：

```text
include/cutlass 依赖 include/cute
include/cute 不依赖 include/cutlass
```

真实例子可以看 `examples/01_bmg_gemm_with_collective_builder/01_bmg_gemm_with_collective_builder.cpp`。用户在 example 里写的是 CUTLASS GEMM：

```cpp
using LayoutA = cutlass::layout::RowMajor;
using LayoutB = cutlass::layout::RowMajor;
using LayoutC = cutlass::layout::RowMajor;
using LayoutD = cutlass::layout::RowMajor;

using TileShape = Shape<_256, _256, _32>;
```

这里 `cutlass::layout::RowMajor` 是 CUTLASS 的矩阵布局标签，表达用户希望 A/B/C/D 都按 row-major 存储；而 `Shape<_256, _256, _32>` 是 CuTe 类型，表达 workgroup 级 GEMM tile 的 `M x N x K = 256 x 256 x 32`。

接着 example 用 CUTLASS builder 创建 mainloop 和 epilogue：

```cpp
using CollectiveMainloop = cutlass::gemm::collective::CollectiveBuilder<
  cutlass::arch::IntelXe, cutlass::arch::OpClassTensorOp,
  ElementInputA, LayoutA, AlignmentA,
  ElementInputB, LayoutB, AlignmentB,
  ElementAccumulator,
  TileShape, Shape<_1, _1, _1>,
  cutlass::gemm::collective::StageCountAuto,
  cutlass::gemm::collective::KernelScheduleAuto
>::CollectiveOp;

using GemmKernel = cutlass::gemm::kernel::GemmUniversal<
  Shape<int, int, int, int>,
  CollectiveMainloop,
  CollectiveEpilogue
>;

using Gemm = cutlass::gemm::device::GemmUniversalAdapter<GemmKernel>;
```

这段的层次是：

```text
cute::Shape / cute::Stride / cute::Layout
  -> CUTLASS CollectiveBuilder 选择 mainloop/epilogue
  -> CUTLASS GemmUniversal 组成 kernel
  -> CUTLASS GemmUniversalAdapter 提供 host 侧调用接口
```

再看 stride。example 初始化数据时会调用：

```cpp
stride_A = cutlass::make_cute_packed_stride(StrideA{}, cute::make_shape(M, K, L));
stride_B = cutlass::make_cute_packed_stride(StrideB{}, cute::make_shape(N, K, L));
stride_C = cutlass::make_cute_packed_stride(StrideC{}, cute::make_shape(M, N, L));
stride_D = cutlass::make_cute_packed_stride(StrideD{}, cute::make_shape(M, N, L));
```

`cutlass::layout::RowMajor` 会先在 `include/cutlass/detail/layout.hpp` 中被翻译成 CuTe stride 类型。例如 A 矩阵的 row-major 映射是：

```cpp
TagToStrideA<layout::RowMajor>
  -> cute::Stride<int64_t, cute::Int<1>, int64_t>
```

对 A 的逻辑模式 `[M, K, L]` 来说，packed row-major 的 offset 就是：

```text
A[m, k, l] = base + m * K + k + l * M * K
```

如果 example 默认 `M=5120, N=4096, K=4096, L=1`，则：

```text
A row-major stride = (4096, 1, 0)
A[m, k] = base + m * 4096 + k

B row-major 在 GEMM 内部按 [N, K, L] 看待
B row-major stride = (1, 4096, 0)
B[n, k] = base + n + k * 4096

C/D row-major stride = (4096, 1, 0)
C[m, n] = base + m * 4096 + n
```

所以你看到 `include/cute` 里面大量是布局、shape、stride、swizzle，是因为 CUTLASS 需要用它们精确表达“矩阵元素在哪、tile 怎么切、线程怎么拿数据、MMA primitive 怎么组合”。GEMM 这个高层算子是在 `include/cutlass` 中组织起来的，但它的底层几何和访存语言来自 CuTe。

### 6.4 常见术语

| 术语 | 含义 |
| --- | --- |
| GEMM | General Matrix Multiply，通用矩阵乘。常见形式是 `D = alpha * A * B + beta * C`，也可以带 batch/grouped/split-K 等变体。 |
| CuTe | CUTLASS 使用的底层张量布局和 tiling 抽象库。核心概念包括 `Shape`, `Stride`, `Layout`, `Tensor`, `TiledMMA`, `TiledCopy`。 |
| Shape | 逻辑维度，例如 GEMM problem shape `(M, N, K, L)`，或者 tile shape `(_256, _256, _32)`。 |
| Stride | 每个逻辑维度前进一步时，内存 offset 增加多少。例如 row-major A 的 stride 通常是 `(K, 1, batch_stride)`。 |
| Layout | `Shape + Stride` 组成的坐标映射：给定逻辑坐标，算出线性 offset。 |
| Tile | 把大矩阵切成小块。比如 `TileShape = Shape<_256, _256, _32>` 表示一个 workgroup 处理的 GEMM 子问题大小。 |
| Mainloop | GEMM kernel 的核心循环，沿 K 维不断加载 A/B tile，并反复执行 MMA，把结果累加到 accumulator。 |
| MMA | Matrix Multiply-Accumulate，矩阵乘加 primitive，语义近似 `acc += a * b`。在 GPU 上通常对应硬件矩阵指令或其封装；CuTe/CUTLASS 中常见类型包括 `MMA_Atom`, `TiledMMA`。 |
| MMA atom | 最小粒度的 MMA primitive 封装，描述一次硬件 MMA 操作消费什么形状的数据、产生什么形状的 accumulator。 |
| TiledMMA | 把 MMA atom 按线程/子组/tile 布局组合起来，形成一个 workgroup 或 warp/subgroup 级的 MMA 执行方式。 |
| Copy atom | 最小粒度的 copy/load/store primitive 封装，描述一次底层搬运操作。 |
| TiledCopy | 把 copy atom 组合成 tile 级数据搬运，用于 global memory、shared/local memory、register fragment 之间的数据移动。 |
| Accumulator | MMA mainloop 中保存中间累加结果的寄存器/fragment。epilogue 会读取 accumulator 并写出最终 D。 |
| Epilogue | GEMM mainloop 完成之后的输出阶段。它通常负责 `alpha/beta` 缩放、加 C、bias、activation（ReLU/GELU/SiLU）、类型转换和写回 D。 |
| Collective | CUTLASS 3.x 中的 workgroup/block 级组件抽象，例如 `CollectiveMma` 和 `CollectiveEpilogue`。它表示一组线程协作完成 mainloop 或 epilogue。 |
| DispatchPolicy | CUTLASS 内部选择 pipeline/schedule 的策略类型，例如 Intel Xe 的 staged mainloop、cooperative mainloop 等。 |
| KernelSchedule | kernel 级调度策略。`KernelScheduleAuto` 表示让 builder 根据架构和参数自动选择。 |
| ProblemShape | 运行时问题大小，例如 `Shape<int, int, int, int>{M, N, K, L}`。 |
| ClusterShape | 多 CTA/cluster 协作形状。这个 SYCL Intel Xe 路线里常见 `Shape<_1, _1, _1>`。 |
| Epilogue fusion | 把输出阶段的多个操作融合进一个 kernel，例如 GEMM 后直接做 ReLU/bias/Softmax，避免额外 kernel 和显存读写。 |

### 6.5 `include/cute`

| 子目录 | 职责 |
| --- | --- |
| `include/cute` 根目录 | CuTe 基础概念：`Layout`, `Tensor`, `Shape`, `Stride`, pointer、swizzle、tuple/int tuple 等。 |
| `include/cute/algorithm` | 通用算法：copy、gemm、fill、clear、tensor reduce、tuple algorithms、subgroup algorithms。 |
| `include/cute/arch` | 架构级 primitive：CUDA SM copy/mma/tma/gmma/umma，Intel Xe copy/mma/reorder，compat 和低层封装。 |
| `include/cute/atom` | 把 arch primitive 包成 `Mma_Atom`, `Copy_Atom`, `TiledMMA`, `TiledCopy` 等元信息。 |
| `include/cute/container` | `array`, `tuple`, `bit_field`, subbyte array、alignment 等基础容器。 |
| `include/cute/numeric` | 编译期整数、ratio、complex、real、numeric type traits 和 math。 |
| `include/cute/util` | debug/print/type traits/SYCL vector/split barrier/compat 工具。 |

### 6.6 `include/cutlass`

| 子目录 | 职责 |
| --- | --- |
| 根目录 | 基础类型：half/bfloat16/float8/subbyte、TensorRef/View、MatrixCoord、numeric conversion、kernel launch、workspace、版本等。 |
| `arch` | GPU 架构特性、barrier、memory、mma、wmma、grid dependency control 等低层接口。 |
| `gemm` | GEMM 模板体系：thread/warp/threadblock/collective/kernel/device/builders。Intel Xe GEMM 的核心模板也在这一层。 |
| `epilogue` | GEMM epilogue：collective epilogue、fusion visitor、thread/threadblock/warp 级 epilogue 组件。 |
| `conv` | Conv2D/Conv3D 的 collective/kernel/device/threadblock/warp 实现。 |
| `layout` | matrix/tensor/pitch linear/vector/permute 等内存布局。 |
| `pipeline` | SM90/SM100 等 pipeline 和同步抽象。 |
| `reduction` | reduction kernel/device/thread 组件。 |
| `transform` | layout/type/domain transform 组件。 |
| `experimental/distributed` | 分布式/多设备实验性 device/kernel/schedule 组件。 |
| `platform`, `detail`, `thread` | 平台兼容、内部 helper、线程级工具。 |

### 6.7 `applications`

| 子目录 | 职责 |
| --- | --- |
| `applications/flash_attention_v2/collective` | 新版 FMHA forward mainloop、epilogue、fusion、SLM block copy。 |
| `applications/flash_attention_v2/kernel` | 新版 FMHA kernel wrapper 与 tile scheduler。 |
| `applications/flash_attention_v2/collective/legacy` | legacy prefill/decode/cachedKV mainloop、epilogue、softmax epilogue。 |
| `applications/flash_attention_v2/kernel/legacy` | legacy prefill/decode/cachedKV kernel wrapper 和 scheduler。 |
| `applications/dual_gemm/collective` | Dual GEMM MMA mainloop、双 epilogue、elementwise activation epilogue。 |
| `applications/dual_gemm/kernel` | Dual GEMM kernel wrapper。 |
| `applications/dual_gemm/thread` | Dual GEMM thread-level binary elementwise op。 |

### 6.8 `tools`

| 子目录 | 职责 |
| --- | --- |
| `tools/util/include/cutlass/util` | 样例/测试/benchmark 共用工具：host tensor、device memory、distribution、reference check、CLI 等。 |
| `tools/util/include/cutlass/util/reference/host` | Host 参考实现，用于正确性校验。 |
| `tools/util/include/cutlass/util/reference/device` | Device 参考实现和 kernel/thread helper。 |
| `tools/util/scripts` | 测试拆分脚本，如 `split_test_cmake.py`。 |
| `tools/library/include/cutlass/library` | 实例库公共 API：operation description、manifest、handle、types、utility。 |
| `tools/library/src` | 实例库 runtime：handle、manifest、operation table、singleton、util；CUDA 路线还包含 reference/reduction/conv 实例源。 |
| `tools/library/src/reference` | 各类型 GEMM/Conv reference operation 注册与实现。 |
| `tools/library/src/reduction` | reduction operation 注册与实现。 |
| `tools/profiler/include/cutlass/profiler` | profiler option、operation profiler、performance report、device context 等头文件。 |
| `tools/profiler/src` | profiler CLI、GEMM/GroupedGEMM/Conv/RankK/TRMM/SYMM/SparseGEMM profiling 实现。 |
| `tools/copy_debug` | Intel SYCL copy 调试 executable。 |

### 6.9 `examples`

| 子目录 | 职责 |
| --- | --- |
| `examples/common` | 样例共用 helper、SYCL common、CuTe common、gather tensor、distributed GEMM helper。 |
| `00_bmg_gemm` | 基础 BMG GEMM、padding、外部 SYCL queue 调用。 |
| `01_bmg_gemm_with_collective_builder` | 展示 collective builder 创建 GEMM。 |
| `02_bmg_gemm_mixed_dtype` | BF16/F16 与 S8/U4 等 mixed dtype GEMM。 |
| `03_bmg_gemm_streamk` | Stream-K GEMM。 |
| `04_bmg_grouped_gemm` | Grouped GEMM。 |
| `05_bmg_gemm_with_epilogues` | GELU/ReLU/SiLU/Softmax/SplitK/bias/topk/aux store 等 epilogue fusion。 |
| `06_bmg_flash_attention` | 新版 Xe FMHA forward prefill/decode/persistent 示例。 |
| `06_bmg_flash_attention/legacy` | legacy prefill/decode/cachedKV/fp8 FA 示例和 runner。 |
| `07_bmg_dual_gemm` | Dual GEMM 和 SiLU 等融合。 |
| `08_bmg_gemm_f8` | FP8 GEMM 和 scaling。 |
| `09_bmg_grouped_gemm_f8` | FP8 Grouped GEMM。 |
| `10_bmg_grouped_gemm_mixed_dtype` | Grouped mixed dtype GEMM，包含 runner。 |
| `11_xe20_cutlass_library` | 构建可被 Python `ctypes` 调用的 BF16 GEMM shared library。 |
| `12_xe20_moe_gemm_cute_interface` | MoE grouped GEMM 的 CuTe 接口、scheduler 和 helper。 |
| `13_bmg_gemm_bias` | 带 bias 的 GEMM 示例。 |
| `cute/tutorial` | CuTe 教程：SGEMM、tiled copy、Xe GEMM/SLM/fusion。 |
| `cute/tutorial/quickstart` | CuTe print/layout/tensor/latex 入门示例。 |
| `cute/tutorial/layout` | Layout 教程示例。 |
| `generics/device_agnostic` | 设备无关 GEMM 示例源码存在，但 CMake 目标当前注释掉。 |
| `nv_sycl` | NVIDIA SYCL 方向的传统 CUDA 示例迁移入口。 |

### 6.10 `test`

| 子目录 | 职责 |
| --- | --- |
| `test/unit/common` | GTest 基础设施、架构过滤等。 |
| `test/unit/cute/core` | CuTe 核心类型与算法测试。 |
| `test/unit/cute/intel_xe` | Intel Xe copy/mma/reorder/tiled_mma 测试。 |
| `test/unit/cute/layout` | Layout operator 编译/行为测试。 |
| `test/unit/cute/volta/turing/ampere/hopper` | NVIDIA 架构相关 CuTe 测试；上层按 target 条件加入。 |
| `test/unit/gemm/device` | Intel Xe GEMM device-level 测试，覆盖 tensorop、cooperative、EVT、mixed input、grouped、mixed dtype。 |
| `test/unit/flash_attention/legacy` | legacy FA prefill/decode/cachedKV 测试聚合。 |
| `test/self_contained_includes` | 非 SYCL 下自动生成 include-only `.cu`，验证头文件自包含。 |
| `test/python` | Python API、EVT、GEMM、Conv、PyCuTe 等 Python 测试，不由顶层 CMake 编译。 |
| `test/benchmarks` | Python/benchmark 辅助测试资源。 |

### 6.11 `benchmarks`

| 子目录 | 职责 |
| --- | --- |
| `benchmarks/device/*/input_files` | 不同 GPU/模型/场景的 benchmark 输入配置。 |
| `benchmarks/gemm` | 当前 GEMM benchmark runner/configuration，SYCL 用 `main.cpp`，CUDA 用 `main.cu`。 |
| `benchmarks/gemm/legacy` | legacy GEMM benchmark runner/configuration。 |
| `benchmarks/flash_attention` | 当前 Flash Attention benchmark，decode/prefill case 编成 shared libs，再由 runner 加载/链接。 |
| `benchmarks/flash_attention/legacy` | legacy FA benchmark 聚合。 |
| `benchmarks/common.hpp` | benchmark 公共 helper。 |

### 6.12 `python`

| 子目录 | 职责 |
| --- | --- |
| `python/cutlass_library` | CMake 实例库生成器核心。`generator.py` 根据 arch、operation、kernel filter 生成 `tools/library/generated/manifest.cmake` 和 selected kernel list。 |
| `python/cutlass_cppgen` | Python 侧 CUTLASS codegen/API，包括 backend、operation、emit、epilogue EVT 等。 |
| `python/pycute` | PyCuTe layout/int tuple/swizzle 等 Python 抽象。 |
| `python/docs_src` | Sphinx 文档源码和 Makefile。 |
| `python/docs` | 生成后的 Python 文档。 |

## 7. 从源码到目标的典型路径

### 7.1 一个 BMG GEMM example

```mermaid
sequenceDiagram
  participant C as examples/00_bmg_gemm/CMakeLists.txt
  participant F as cutlass_example_add_executable
  participant X as cutlass_add_executable
  participant T as target links/includes
  participant E as 00_bmg_gemm executable
  C->>F: 00_bmg_gemm + 00_bmg_gemm.cpp
  F->>X: 创建 executable
  X->>E: 按 SYCL/CUDA wrapper 编译
  F->>T: 链接 CUTLASS + util + oneMKL/DPCPP
  F->>T: include examples/common + applications
  F->>T: 生成 test_examples_00_bmg_gemm
```

### 7.2 一个 unit test

```mermaid
sequenceDiagram
  participant C as test/unit/gemm/device/CMakeLists.txt
  participant F as cutlass_test_unit_add_executable
  participant X as cutlass_add_executable
  participant I as cutlass_test_unit_infra
  participant E as test executable
  participant CT as CTest files
  C->>F: cutlass_test_unit_gemm_device_tensorop_xe + 多个 .cpp
  F->>X: 创建 executable
  X->>E: 编译测试源
  F->>I: 链接 infra + infra_lib + GTest
  F->>E: SYCL 时附加 oneMKL + DPCPP
  F->>CT: 生成 ctest wrapper 和 custom target
```

### 7.3 一个 benchmark

```mermaid
sequenceDiagram
  participant R as 顶层 CMakeLists.txt
  participant G as cmake/googlebenchmark.cmake
  participant B as benchmarks/CMakeLists.txt
  participant S as cutlass_benchmark_add_suite
  participant F as cutlass_benchmark_add_executable
  participant X as cutlass_add_executable
  participant E as benchmark executable
  participant CT as CTest/custom target
  R->>G: CUTLASS_ENABLE_BENCHMARKS=ON 时 include
  G->>G: FetchContent Google Benchmark v1.9.5
  G-->>B: benchmark::benchmark 可用
  R->>B: add_subdirectory(benchmarks)
  B->>S: 创建 cutlass_benchmarks_* suite
  B->>F: 传入 runner 源文件、SUITE、config file 参数
  F->>X: 创建 executable
  X->>E: SYCL 用 main.cpp，CUDA 用 main.cu
  F->>E: 链接 CUTLASS + util + benchmark::benchmark
  F->>E: SYCL 时附加 oneMKL + DPCPP
  F->>S: add_dependencies 挂到 suite
  F->>CT: cutlass_add_executable_tests 展开 TEST_COMMAND_OPTIONS
```

### 7.4 `cutlass_library`

```mermaid
sequenceDiagram
  participant C as tools/library/CMakeLists.txt
  participant P as python/cutlass_library/generator.py
  participant M as generated/manifest.cmake
  participant O as cutlass_library_objs
  participant S as cutlass_library.so
  participant A as cutlass_library_static.a
  C->>P: execute_process(generator.py)
  P->>M: 写入 generated manifest
  C->>M: include(manifest.cmake)
  M->>O: cutlass_target_sources 添加生成源
  O->>S: object files 进入 shared lib
  O->>A: object files 进入 static lib
```

## 8. 如何读这个项目

推荐顺序：

1. 先看 `CMakeLists.txt` 里的开关和 `CUTLASS` target，因为所有编译关系都从这里分叉。
2. 再看 `cmake/FindDPCPP.cmake` 和 `SYCL.cmake`，理解为什么 `.cu` 在 SYCL 下按 C++ 编译。
3. 看 `cmake/googlebenchmark.cmake`，理解 benchmark 为什么能直接链接 `benchmark::benchmark`。
4. 看 `examples/CMakeLists.txt`, `test/unit/CMakeLists.txt`, `benchmarks/CMakeLists.txt` 三个 wrapper，基本就能看懂所有子目录如何生成目标。
5. 看 `include/cute` 和 `include/cutlass/gemm`，这是模板抽象主体。
6. 看 `applications/flash_attention_v2` 和 `applications/dual_gemm`，这是此 fork 增强的 Intel Xe 应用层。
7. 最后看 `tools/library` 与 `python/cutlass_library/generator.py`，理解实例库如何从 Python generator 进入 CMake target。

## 9. CMakeLists 与 Makefile 覆盖清单

下面是仓库中参与本次分析的所有 `CMakeLists.txt` 和 `Makefile`。如果你要逐个文件对照，可以按这个清单从上到下查。

| 路径 | 在构建图中的位置 |
| --- | --- |
| `CMakeLists.txt` | 全局入口，定义 `CUTLASS` interface target、全局选项、测试包装函数、子目录入口、安装与 package config。 |
| `tools/CMakeLists.txt` | tools 聚合入口，进入 util/copy_debug/library/profiler。 |
| `tools/util/CMakeLists.txt` | `cutlass_tools_util_includes` interface target。 |
| `tools/copy_debug/CMakeLists.txt` | Intel SYCL copy debug executable。 |
| `tools/library/CMakeLists.txt` | `cutlass_library` shared/static 实例库和 Python generator 集成。 |
| `tools/profiler/CMakeLists.txt` | CUDA-only `cutlass_profiler` executable 和 profiler 测试。 |
| `examples/CMakeLists.txt` | examples 聚合入口和 `cutlass_example_add_executable()`。 |
| `examples/00_bmg_gemm/CMakeLists.txt` | 基础 BMG GEMM 新版样例。 |
| `examples/00_bmg_gemm/legacy/CMakeLists.txt` | 基础 BMG GEMM legacy 样例。 |
| `examples/01_bmg_gemm_with_collective_builder/CMakeLists.txt` | collective builder GEMM 样例。 |
| `examples/02_bmg_gemm_mixed_dtype/CMakeLists.txt` | mixed dtype GEMM 新版样例。 |
| `examples/02_bmg_gemm_mixed_dtype/legacy/CMakeLists.txt` | mixed dtype GEMM legacy 样例。 |
| `examples/03_bmg_gemm_streamk/CMakeLists.txt` | Stream-K GEMM 新版样例。 |
| `examples/03_bmg_gemm_streamk/legacy/CMakeLists.txt` | Stream-K GEMM legacy 样例。 |
| `examples/04_bmg_grouped_gemm/CMakeLists.txt` | grouped GEMM 新版样例。 |
| `examples/04_bmg_grouped_gemm/legacy/CMakeLists.txt` | grouped GEMM legacy 样例。 |
| `examples/05_bmg_gemm_with_epilogues/CMakeLists.txt` | epilogue fusion 新版样例集合。 |
| `examples/05_bmg_gemm_with_epilogues/legacy/CMakeLists.txt` | epilogue fusion legacy 样例集合。 |
| `examples/06_bmg_flash_attention/CMakeLists.txt` | 新版 Xe FMHA forward 样例展开。 |
| `examples/06_bmg_flash_attention/legacy/CMakeLists.txt` | legacy Flash Attention 样例展开。 |
| `examples/07_bmg_dual_gemm/CMakeLists.txt` | Dual GEMM 样例。 |
| `examples/08_bmg_gemm_f8/CMakeLists.txt` | FP8 GEMM 样例。 |
| `examples/09_bmg_grouped_gemm_f8/CMakeLists.txt` | FP8 grouped GEMM 新版样例。 |
| `examples/09_bmg_grouped_gemm_f8/legacy/CMakeLists.txt` | FP8 grouped GEMM legacy 样例。 |
| `examples/10_bmg_grouped_gemm_mixed_dtype/CMakeLists.txt` | grouped mixed dtype GEMM 样例。 |
| `examples/11_xe20_cutlass_library/CMakeLists.txt` | Python `ctypes` 用 shared library 样例。 |
| `examples/12_xe20_moe_gemm_cute_interface/CMakeLists.txt` | MoE GEMM CuTe interface 样例。 |
| `examples/13_bmg_gemm_bias/CMakeLists.txt` | bias GEMM 样例。 |
| `examples/generics/CMakeLists.txt` | 设备无关样例入口。 |
| `examples/generics/device_agnostic/CMakeLists.txt` | 设备无关样例目标当前注释。 |
| `examples/cute/CMakeLists.txt` | CuTe examples 入口。 |
| `examples/cute/tutorial/CMakeLists.txt` | CuTe tutorial 主入口。 |
| `examples/cute/tutorial/quickstart/CMakeLists.txt` | CuTe quickstart 样例。 |
| `examples/cute/tutorial/layout/CMakeLists.txt` | CuTe layout tutorial 样例。 |
| `examples/nv_sycl/CMakeLists.txt` | NVIDIA SYCL 样例入口。 |
| `examples/nv_sycl/14_ampere_tf32_tensorop_gemm/CMakeLists.txt` | Ampere TF32 tensorop GEMM 样例。 |
| `examples/nv_sycl/35_gemm_softmax/CMakeLists.txt` | GEMM + softmax 样例。 |
| `test/CMakeLists.txt` | test 聚合入口，进入 unit 和 self-contained include 检查。 |
| `test/unit/CMakeLists.txt` | GTest infra、unit wrapper、unit 子目录聚合。 |
| `test/unit/cute/CMakeLists.txt` | CuTe unit 聚合入口。 |
| `test/unit/cute/core/CMakeLists.txt` | CuTe core host-only 单测。 |
| `test/unit/cute/layout/CMakeLists.txt` | CuTe layout 单测。 |
| `test/unit/cute/msvc_compilation/CMakeLists.txt` | MSVC/tuple 编译兼容测试。 |
| `test/unit/cute/intel_xe/CMakeLists.txt` | Intel Xe CuTe copy/mma/reorder 单测。 |
| `test/unit/cute/volta/CMakeLists.txt` | Volta CuTe 单测。 |
| `test/unit/cute/turing/CMakeLists.txt` | Turing CuTe 单测。 |
| `test/unit/cute/ampere/CMakeLists.txt` | Ampere CuTe 单测。 |
| `test/unit/cute/hopper/CMakeLists.txt` | Hopper CuTe 单测，当前上层未启用。 |
| `test/unit/gemm/CMakeLists.txt` | GEMM unit 聚合入口。 |
| `test/unit/gemm/device/CMakeLists.txt` | Intel Xe GEMM device 单测集合。 |
| `test/unit/flash_attention/CMakeLists.txt` | Flash Attention unit 入口，进入 legacy。 |
| `test/unit/flash_attention/legacy/CMakeLists.txt` | legacy FA unit 聚合。 |
| `test/unit/flash_attention/legacy/flash_attention_prefill/CMakeLists.txt` | prefill FA 单测按类型/head dim 展开。 |
| `test/unit/flash_attention/legacy/flash_attention_prefill_cachedkv/CMakeLists.txt` | cachedKV prefill FA 单测。 |
| `test/unit/flash_attention/legacy/flash_attention_decode/CMakeLists.txt` | decode FA 单测。 |
| `test/self_contained_includes/CMakeLists.txt` | 非 SYCL header 自包含检查。 |
| `benchmarks/CMakeLists.txt` | benchmark 聚合入口和 benchmark wrapper。 |
| `benchmarks/gemm/CMakeLists.txt` | 当前 GEMM benchmark。 |
| `benchmarks/gemm/legacy/CMakeLists.txt` | legacy GEMM benchmark。 |
| `benchmarks/flash_attention/CMakeLists.txt` | 当前 FA benchmark 和 decode/prefill shared libs。 |
| `benchmarks/flash_attention/legacy/CMakeLists.txt` | legacy FA benchmark 聚合。 |
| `benchmarks/flash_attention/legacy/flash_attention_decode/CMakeLists.txt` | legacy decode FA benchmark。 |
| `benchmarks/flash_attention/legacy/flash_attention_prefill/CMakeLists.txt` | legacy prefill FA benchmark。 |
| `benchmarks/flash_attention/legacy/flash_attention_prefill_cachedKV/CMakeLists.txt` | legacy cachedKV prefill FA benchmark。 |
| `python/docs_src/Makefile` | Sphinx 文档构建入口，不参与 C++ target 编译。 |
