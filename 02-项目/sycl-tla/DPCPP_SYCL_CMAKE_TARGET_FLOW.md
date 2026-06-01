# DPC++/SYCL CMake 配置与 target 创建流程

本文档说明本项目中 `cmake/FindDPCPP.cmake`、`SYCL.cmake` 和各级
`CMakeLists.txt` 的分工：谁负责配置 DPC++/SYCL 编译环境，谁负责创建
executable target，以及 SYCL 参数是如何加到 target 上的。

## 总结

`cmake/FindDPCPP.cmake` 不负责创建 `add_executable()` 这类 target。

它的职责是：

- 找到 DPC++/SYCL 相关 include 和 runtime library。
- 生成 DPC++/SYCL 编译参数和链接参数。
- 创建 `DPCPP::DPCPP` 这个 interface target。
- 提供 `add_sycl_to_target()` 和 `add_sycl_include_directories_to_target()`，
  用于给已有 target 添加 SYCL 编译/链接配置。

真正创建 executable target 的地方在 `SYCL.cmake` 的
`cutlass_add_executable()` 中：

```cmake
add_executable(${NAME} ${TARGET_SOURCE_ARGS})
```

examples、tests、benchmarks、tools 等目录会通过自己的封装函数调用
`cutlass_add_executable()`，然后再调用 `add_sycl_to_target()` 给这个 target
补上 SYCL 参数。

## 顶层启用流程

当配置时打开：

```bash
-DCUTLASS_ENABLE_SYCL=ON
```

顶层 `CMakeLists.txt` 会进入 SYCL 配置路径：

```cmake
if (CUTLASS_ENABLE_SYCL)
  set(CMAKE_MODULE_PATH ${CMAKE_CURRENT_SOURCE_DIR}/cmake)

  ...

  add_compile_definitions(CUTLASS_ENABLE_SYCL)
  find_package(DPCPP)
  include(${CMAKE_CURRENT_SOURCE_DIR}/SYCL.cmake)
endif()
```

这里有两个关键动作：

- `find_package(DPCPP)` 加载 `cmake/FindDPCPP.cmake`。
- `include(SYCL.cmake)` 定义 SYCL 路线下的 `cutlass_add_executable()` 和
  `cutlass_add_library()`。

随后顶层 `CMakeLists.txt` 会继续进入子目录：

```cmake
add_subdirectory(tools)
add_subdirectory(examples)
add_subdirectory(test)
add_subdirectory(benchmarks)
```

这些子目录里的 `CMakeLists.txt` 才会真正声明具体要构建的 executable target。

## `FindDPCPP.cmake` 配置了什么

### 1. DPC++ 路径和 SYCL runtime library

`FindDPCPP.cmake` 根据当前 C++ 编译器路径推导 DPC++ 安装位置：

```cmake
get_filename_component(DPCPP_BIN_DIR ${CMAKE_CXX_COMPILER} DIRECTORY)
find_library(DPCPP_LIB_DIR NAMES sycl sycl6 PATHS "${DPCPP_BIN_DIR}/../lib")
```

这样可以找到：

- DPC++ include 目录。
- SYCL include 目录。
- `libsycl` 或 `libsycl6` runtime library。

原因是 SYCL 程序不只是普通 C++ 程序，最终链接时还需要 SYCL runtime。

### 2. `DPCPP::DPCPP` interface target

它创建了一个 imported interface target：

```cmake
add_library(DPCPP::DPCPP INTERFACE IMPORTED)
```

然后给这个 target 设置：

```cmake
INTERFACE_COMPILE_OPTIONS
INTERFACE_LINK_OPTIONS
INTERFACE_LINK_LIBRARIES
INTERFACE_INCLUDE_DIRECTORIES
```

这些属性用于表达“使用 DPC++/SYCL 编译时需要继承的配置”。

### 3. 通用 SYCL 编译参数

最基础的参数是：

```cmake
-fsycl
```

原因是 DPC++ 需要通过 `-fsycl` 进入 SYCL 编译模式，否则 `.cpp` 或 `.cu`
文件只会被当成普通 C++ 编译，device kernel 不会按 SYCL 路径处理。

### 4. host compiler 配置

如果用户指定了：

```cmake
DPCPP_HOST_COMPILER
```

则会追加：

```cmake
-fsycl-host-compiler=...
-fsycl-host-compiler-options=...
```

原因是 DPC++ 可以作为 SYCL driver，同时把 host 端 C++ 编译交给指定的
`g++` 或其他 host compiler。这里还会把 include 路径、宏定义、`-fPIC`
等信息转发给 host compiler，避免 host 编译阶段缺少必要上下文。

### 5. NVIDIA SYCL target 配置

如果启用了 NVIDIA SYCL 路线，并指定了：

```cmake
DPCPP_SYCL_ARCH
```

则会追加类似：

```cmake
-fsycl-targets=nvptx64-nvidia-cuda
-Xsycl-target-backend
--cuda-gpu-arch=${DPCPP_SYCL_ARCH}
```

原因是 DPC++ 需要知道 device 代码要生成到 NVIDIA CUDA/PTX 后端，并且要知道
具体 GPU 架构，例如 `sm_80`。

### 6. Intel GPU SYCL target 配置

如果是 Intel SYCL 路线，它会解析 `DPCPP_SYCL_TARGET`，并把项目中的 target
名字转换成 DPC++ 后端可识别的 device 名：

| `DPCPP_SYCL_TARGET` | 后端 device |
| --- | --- |
| `bmg` | `bmg-g21,bmg-g31` |
| `intel_gpu_bmg_g21` | `bmg-g21` |
| `intel_gpu_bmg_g31` | `bmg-g31` |
| `intel_gpu_pvc` / `pvc` | `pvc` |
| `spir64` | generic SPIR-V |

然后设置：

```cmake
-fsycl-targets=spir64_gen
-Xsycl-target-backend=spir64_gen
-device ...
-Xspirv-translator
-spirv-ext=...
```

原因是 Intel GPU 路线需要生成 SPIR-V/device image，并在设备链接阶段指定
目标 GPU 以及需要启用的 SPIR-V 扩展。

这些 SPIR-V 扩展用于支持 CUTLASS Xe kernel 需要的能力，例如：

- split barrier
- 2D block IO
- subgroup matrix multiply accumulate

### 7. `add_sycl_to_target()`

`FindDPCPP.cmake` 中定义了：

```cmake
function(add_sycl_to_target)
  ...
  target_compile_options(${CUTLASS_ADD_SYCL_TARGET} PUBLIC ...)

  get_target_property(target_type ${CUTLASS_ADD_SYCL_TARGET} TYPE)
  if (NOT target_type STREQUAL "OBJECT_LIBRARY")
    target_link_options(${CUTLASS_ADD_SYCL_TARGET} PUBLIC ...)
  endif()
endfunction()
```

这个函数的作用是给已经存在的 target 添加：

- SYCL 编译参数。
- SYCL 链接参数。

如果 target 是 `OBJECT_LIBRARY`，它只添加编译参数，不添加链接参数。原因是
object library 本身不执行链接。

## executable target 是在哪里创建的

SYCL 路线下，真正调用 `add_executable()` 的地方是 `SYCL.cmake`：

```cmake
function(cutlass_add_executable NAME)
  ...
  foreach(File ${ARGN})
    if(File MATCHES ".*\.cu$")
      set_source_files_properties(${File} PROPERTIES LANGUAGE CXX)
    endif()
  endforeach()

  add_executable(${NAME} ${TARGET_SOURCE_ARGS})

  cutlass_apply_standard_compile_options(${NAME})
  target_compile_features(${NAME} INTERFACE cxx_std_17)
endfunction()
```

这里还有一个重要细节：SYCL 路线会把 `.cu` 文件标记成 `LANGUAGE CXX`。

原因是这个项目很多源文件仍然使用 `.cu` 后缀，但在 SYCL 构建中不希望它们走
CUDA language 编译流程，而是希望 DPC++ 把它们当作 C++/SYCL 源文件处理。

## examples 的 target 创建流程

examples 使用 `examples/CMakeLists.txt` 中的：

```cmake
function(cutlass_example_add_executable NAME)
  cutlass_add_executable(${NAME} ${__UNPARSED_ARGUMENTS} BATCH_SOURCES OFF)

  target_link_libraries(${NAME} PRIVATE CUTLASS cutlass_tools_util_includes ...)
  target_include_directories(${NAME} PRIVATE ...)

  if (CUTLASS_ENABLE_SYCL)
    add_onemkl_to_target(TARGET ${NAME})
    add_sycl_to_target(TARGET ${NAME})
  endif()
endfunction()
```

所以 examples 的流程是：

```text
cutlass_example_add_executable(...)
  -> cutlass_add_executable(...)
    -> add_executable(...)
  -> target_link_libraries(...)
  -> target_include_directories(...)
  -> add_onemkl_to_target(...)
  -> add_sycl_to_target(...)
```

具体 example target 会在各 example 子目录里声明，例如：

```cmake
cutlass_example_add_executable(
  some_example_name
  some_example_source.cpp
)
```

## unit test 的 target 创建流程

unit test 使用 `test/unit/CMakeLists.txt` 中的：

```cmake
function(cutlass_test_unit_add_executable NAME)
  cutlass_add_executable(${NAME} ${__UNPARSED_ARGUMENTS} BATCH_SOURCES OFF)

  target_compile_definitions(${NAME} PUBLIC CUTLASS_TARGET_NAME="${NAME}")
  target_include_directories(${NAME} PRIVATE ...)
  target_link_libraries(${NAME} PRIVATE ...)

  if(CUTLASS_ENABLE_SYCL)
    add_onemkl_to_target(TARGET ${NAME})
    add_sycl_to_target(TARGET ${NAME})
  endif()
endfunction()
```

unit test 的流程和 examples 类似，只是会额外配置 GTest、测试 include 路径和
测试 target 名称宏。

## benchmarks 的 target 创建流程

benchmarks 使用 `benchmarks/CMakeLists.txt` 中的：

```cmake
function(cutlass_benchmark_add_executable NAME)
  cutlass_add_executable(${NAME} ${__UNPARSED_ARGUMENTS} BATCH_SOURCES OFF)

  target_link_libraries(${NAME} PRIVATE CUTLASS cutlass_tools_util_includes ...)
  target_include_directories(${NAME} PRIVATE ...)

  if (CUTLASS_ENABLE_SYCL)
    add_onemkl_to_target(TARGET ${NAME})
    add_sycl_to_target(TARGET ${NAME})
  endif()
endfunction()
```

benchmarks 的流程是：

```text
cutlass_benchmark_add_executable(...)
  -> cutlass_add_executable(...)
    -> add_executable(...)
  -> target_link_libraries(...)
  -> target_include_directories(...)
  -> add_onemkl_to_target(...)
  -> add_sycl_to_target(...)
```

## tools 中的直接使用方式

有些工具会直接调用 `cutlass_add_executable()`，例如 `tools/copy_debug`：

```cmake
if (CUTLASS_ENABLE_SYCL AND SYCL_INTEL_TARGET)
  cutlass_add_executable(
    copy_debug
    copy_debug.cpp
  )

  target_link_libraries(
    copy_debug
    PRIVATE
    CUTLASS
    cutlass_tools_util_includes
  )

  add_sycl_to_target(TARGET copy_debug)
endif()
```

这里的流程更直接：

```text
cutlass_add_executable(copy_debug ...)
  -> add_executable(copy_debug ...)
target_link_libraries(copy_debug ...)
add_sycl_to_target(TARGET copy_debug)
```

## 总体调用链

完整链路可以理解为：

```text
CMake configure
  -> CUTLASS_ENABLE_SYCL=ON
  -> 顶层 CMakeLists.txt 解析 DPCPP_SYCL_TARGET
  -> find_package(DPCPP)
    -> cmake/FindDPCPP.cmake
      -> 生成 DPCPP_FLAGS / DPCPP_LINK_ONLY_FLAGS
      -> 创建 DPCPP::DPCPP
      -> 定义 add_sycl_to_target()
  -> include(SYCL.cmake)
    -> 定义 cutlass_add_executable()
  -> add_subdirectory(examples/test/benchmarks/tools)
    -> 子目录声明具体 target
      -> cutlass_*_add_executable(...)
        -> cutlass_add_executable(...)
          -> add_executable(...)
        -> add_sycl_to_target(...)
```

因此：

- `FindDPCPP.cmake` 负责“怎么用 DPC++/SYCL 编译”。
- `SYCL.cmake` 负责“SYCL 路线下怎么创建 library/executable target”。
- `examples`、`test`、`benchmarks`、`tools` 负责“具体创建哪些 target”。

## 如何查找所有 executable target 声明

可以使用：

```bash
rg -n "cutlass_example_add_executable|cutlass_test_unit_add_executable|cutlass_benchmark_add_executable|cutlass_add_executable\(" examples test benchmarks tools
```

如果只想看真正调用 `add_executable()` 的封装定义：

```bash
rg -n "function\(cutlass_add_executable|add_executable\(" SYCL.cmake CUDA.cmake
```

