# 现代 CMake 实战进阶教程

更新时间：2026-06-01

核心原则：

- CMake 不是“写编译命令”的脚本，而是“声明目标和目标关系”的项目建模语言。
- 现代 CMake 的中心是 `target`。源文件、头文件路径、链接依赖、编译选项，都应该挂在具体目标上。
- 属性传播是现代 CMake 的灵魂：一个库把自己的使用要求传给依赖它的目标。

本文不按命令手册排序，而按真实工程会遇到的问题排序：

```text
1. 先理解 CMake 脚本语法的坑：
   变量、List、if、function、macro。

2. 再建立 target 思维：
   executable、static library、shared library。

3. 然后掌握 target 的使用要求传播：
   include、link、compile options、compile features。

4. 接着进入工程结构：
   add_subdirectory、目录作用域、target 全局注册表。

5. 然后补齐生产构建的基础配置：
   build type、compile_commands、输出文件名。

6. 再处理外部世界：
   find_package、FetchContent、imported target、find_program。

7. 最后进入可交付工程：
   高级 target、install/export、CMakePresets、CTest、Sanitizer、LTO、toolchain。
```

读的时候可以顺序读；查的时候直接按问题跳：

```text
“为什么我的 include 路径没传过去？”
  看第三章 PUBLIC / PRIVATE / INTERFACE。

“为什么子目录变量没改到父目录？”
  看第四章变量作用域。

“怎么链接系统库或第三方库？”
  看第六章 find_package。

“怎么让别人 find_package 我的库？”
  看第八章安装导出。

“团队怎么固定构建命令？”
  看第九章 CMakePresets。
```

推荐构建命令：

```bash
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Debug -DCMAKE_EXPORT_COMPILE_COMMANDS=ON
cmake --build build
```

底层流程：

```text
CMakeLists.txt
  -> cmake 配置阶段：执行脚本、创建 target、计算属性
  -> cmake 生成阶段：把 target 图翻译成 build.ninja
  -> ninja 构建阶段：按 build.ninja 调用编译器和链接器
```

最小项目：

```cmake
cmake_minimum_required(VERSION 3.24)

project(modern_cmake_demo
  VERSION 1.0.0
  LANGUAGES CXX
)

add_executable(hello
  src/main.cpp
)
```

```cpp
// src/main.cpp
#include <iostream>

int main() {
  std::cout << "hello modern cmake\n";
  return 0;
}
```

## 第一章：CMake 极其古怪的脚本语法基础

### 1.1 变量机制：普通变量、引用与穿透

普通变量用 `set()` 定义，用 `${name}` 展开。

```cmake
cmake_minimum_required(VERSION 3.24)

project(variable_demo LANGUAGES CXX)

set(PROJECT_ROOT "${CMAKE_CURRENT_SOURCE_DIR}")
set(APP_VERSION_MAJOR 1)
set(APP_VERSION_MINOR 4)
set(APP_VERSION_PATCH 2)
set(APP_VERSION "${APP_VERSION_MAJOR}.${APP_VERSION_MINOR}.${APP_VERSION_PATCH}")

message(STATUS "project root = ${PROJECT_ROOT}")
message(STATUS "version      = ${APP_VERSION}")
```

`${}` 的“穿透机制”本质是先展开变量名，再继续作为文本参与解析。它可以构造动态变量名。

```cmake
cmake_minimum_required(VERSION 3.24)

project(variable_indirection LANGUAGES CXX)

set(CONFIG_NAME Debug)
set(Debug_FLAGS "-O0;-g")
set(Release_FLAGS "-O3")

set(SELECTED_FLAGS "${${CONFIG_NAME}_FLAGS}")

message(STATUS "config = ${CONFIG_NAME}")
message(STATUS "flags  = ${SELECTED_FLAGS}")
```

上面这句：

```cmake
set(SELECTED_FLAGS "${${CONFIG_NAME}_FLAGS}")
```

展开过程是：

```text
${CONFIG_NAME}        -> Debug
${${CONFIG_NAME}_FLAGS} -> ${Debug_FLAGS} -> -O0;-g
```

陷阱：未定义变量展开为空字符串。

```cmake
cmake_minimum_required(VERSION 3.24)

project(undefined_variable_trap LANGUAGES CXX)

message(STATUS "undefined = '${NOT_DEFINED_YET}'")

if(DEFINED NOT_DEFINED_YET)
  message(STATUS "defined")
else()
  message(STATUS "not defined")
endif()
```

推荐写法：先用 `DEFINED` 判断，再读取。

```cmake
cmake_minimum_required(VERSION 3.24)

project(undefined_variable_safe LANGUAGES CXX)

if(DEFINED USER_SDK_ROOT)
  message(STATUS "sdk root = ${USER_SDK_ROOT}")
else()
  message(STATUS "USER_SDK_ROOT is not configured")
endif()
```

### 1.2 List 的本质：分号分隔的字符串

CMake 的 List 不是独立容器类型，本质是一个包含分号的字符串。

```cmake
cmake_minimum_required(VERSION 3.24)

project(list_is_string LANGUAGES CXX)

set(SOURCES "main.cpp;math.cpp;io.cpp")

message(STATUS "raw string = ${SOURCES}")

foreach(src IN LISTS SOURCES)
  message(STATUS "source = ${src}")
endforeach()
```

等价写法：

```cmake
cmake_minimum_required(VERSION 3.24)

project(list_literal LANGUAGES CXX)

set(SOURCES
  main.cpp
  math.cpp
  io.cpp
)

message(STATUS "sources = ${SOURCES}")
```

完整 `list()` 操作：增、删、改、查、长度。

```cmake
cmake_minimum_required(VERSION 3.24)

project(list_operations LANGUAGES CXX)

set(SOURCES
  main.cpp
  math.cpp
)

# 增：尾部追加。
list(APPEND SOURCES io.cpp)

# 增：头部插入。
list(PREPEND SOURCES config.cpp)

# 增：指定位置插入。
list(INSERT SOURCES 1 platform.cpp)

# 查：获取长度。
list(LENGTH SOURCES SOURCES_LEN)
message(STATUS "length = ${SOURCES_LEN}")

# 查：按下标获取元素。
list(GET SOURCES 0 FIRST_SOURCE)
message(STATUS "first = ${FIRST_SOURCE}")

# 查：查找元素下标，找不到返回 -1。
list(FIND SOURCES math.cpp MATH_INDEX)
message(STATUS "math.cpp index = ${MATH_INDEX}")

# 改：CMake 没有必要把 list 当可变数组使用；常见做法是删掉旧值再插入新值。
list(FIND SOURCES math.cpp OLD_INDEX)
if(OLD_INDEX GREATER -1)
  list(REMOVE_AT SOURCES "${OLD_INDEX}")
  list(INSERT SOURCES "${OLD_INDEX}" arithmetic.cpp)
endif()

# 删：按值删除。
list(REMOVE_ITEM SOURCES io.cpp)

# 删：按下标删除。
list(REMOVE_AT SOURCES 0)

foreach(src IN LISTS SOURCES)
  message(STATUS "final source = ${src}")
endforeach()
```

陷阱：路径或参数里带分号，会被拆成多个元素。

错误写法：

```cmake
cmake_minimum_required(VERSION 3.24)

project(list_semicolon_wrong LANGUAGES CXX)

set(PATH_WITH_SEMICOLON "C:/sdk/a;C:/sdk/b")
set(SEARCH_PATHS "${PATH_WITH_SEMICOLON}")

foreach(path IN LISTS SEARCH_PATHS)
  message(STATUS "path = ${path}")
endforeach()
```

输出会被拆成：

```text
C:/sdk/a
C:/sdk/b
```

正确姿势：List 就按 List 建模，别把“一个值里塞分号”当普通字符串。

```cmake
cmake_minimum_required(VERSION 3.24)

project(list_semicolon_right LANGUAGES CXX)

set(SEARCH_PATHS
  "C:/sdk/a"
  "C:/sdk/b"
)

foreach(path IN LISTS SEARCH_PATHS)
  message(STATUS "path = ${path}")
endforeach()
```

### 1.3 条件分支：if、比较符与变量展开

字符串比较用 `STREQUAL`。

```cmake
cmake_minimum_required(VERSION 3.24)

project(if_string LANGUAGES CXX)

set(BUILD_PROFILE "debug")

if("${BUILD_PROFILE}" STREQUAL "debug")
  message(STATUS "debug profile enabled")
else()
  message(STATUS "non-debug profile")
endif()
```

数字比较用 `LESS`、`GREATER`、`EQUAL`。

```cmake
cmake_minimum_required(VERSION 3.24)

project(if_number LANGUAGES CXX)

set(CXX_STANDARD_LEVEL 20)

if(CXX_STANDARD_LEVEL GREATER 17)
  message(STATUS "C++20 or newer style is available")
endif()

if(CXX_STANDARD_LEVEL LESS 23)
  message(STATUS "not C++23 yet")
endif()
```

变量是否存在用 `DEFINED`。

```cmake
cmake_minimum_required(VERSION 3.24)

project(if_defined LANGUAGES CXX)

if(DEFINED ENV{HOME})
  message(STATUS "HOME = $ENV{HOME}")
endif()

if(DEFINED CMAKE_CXX_COMPILER)
  message(STATUS "compiler = ${CMAKE_CXX_COMPILER}")
endif()
```

布尔选项通常用 `option()`，再用 `if(OPTION_NAME)` 判断。

```cmake
cmake_minimum_required(VERSION 3.24)

project(if_option LANGUAGES CXX)

option(ENABLE_TRACE "Enable trace logging" OFF)

if(ENABLE_TRACE)
  message(STATUS "trace enabled")
else()
  message(STATUS "trace disabled")
endif()
```

陷阱：`if()` 里变量名加 `${}` 和不加 `${}` 的区别。

```cmake
cmake_minimum_required(VERSION 3.24)

project(if_variable_trap LANGUAGES CXX)

set(MODE "Release")

# 推荐：比较字符串值时，显式展开并加引号。
if("${MODE}" STREQUAL "Release")
  message(STATUS "correct: release mode")
endif()

# 可运行，但语义容易受未定义变量影响。
if(MODE STREQUAL "Release")
  message(STATUS "works here, but less explicit")
endif()

# 陷阱：这不是“MODE 是否非空”的可靠写法。
# 展开后变成 if("Release")，普通字符串常量不等价于布尔真。
if("${MODE}")
  message(STATUS "this line is not a good mental model")
else()
  message(STATUS "quoted plain string is not a boolean test")
endif()

# 布尔开关：直接用变量名。
set(ENABLE_FAST_MATH ON)

if(ENABLE_FAST_MATH)
  message(STATUS "boolean option is true")
endif()

# 非空字符串：用 STREQUAL 和空字符串比较。
if(NOT "${MODE}" STREQUAL "")
  message(STATUS "MODE is non-empty")
endif()
```

底层规则：

```text
if(MODE)
  MODE 被当作变量名查询，然后按布尔规则判断它的值。

if("${MODE}")
  ${MODE} 先展开成 Release，再判断字符串常量 "Release"。
  普通字符串常量不是 C/C++ 里的 true。

if("${MODE}" STREQUAL "Release")
  两侧都作为明确字符串值参与比较。
```

现代写法总结：

```cmake
cmake_minimum_required(VERSION 3.24)

project(if_style LANGUAGES CXX)

set(MODE "Release")
option(ENABLE_LTO "Enable link time optimization" OFF)

if(ENABLE_LTO)
  message(STATUS "LTO requested")
endif()

if(DEFINED MODE AND NOT "${MODE}" STREQUAL "")
  message(STATUS "mode = ${MODE}")
endif()

if("${MODE}" STREQUAL "Release")
  message(STATUS "release configuration selected")
endif()
```

### 1.4 Function 与 Macro：作用域和文本替换

`function()` 创建局部作用域。函数内部 `set()` 默认不污染外层。

```cmake
cmake_minimum_required(VERSION 3.24)

project(function_scope LANGUAGES CXX)

set(NAME "outer")

function(change_name)
  set(NAME "inner")
  message(STATUS "inside function: ${NAME}")
endfunction()

change_name()

message(STATUS "outside function: ${NAME}")
```

输出逻辑：

```text
inside function: inner
outside function: outer
```

函数要把结果传回调用方，用 `PARENT_SCOPE`。

```cmake
cmake_minimum_required(VERSION 3.24)

project(function_parent_scope LANGUAGES CXX)

function(make_version out_var major minor patch)
  set(result "${major}.${minor}.${patch}")
  set("${out_var}" "${result}" PARENT_SCOPE)
endfunction()

make_version(APP_VERSION 2 1 0)

message(STATUS "version = ${APP_VERSION}")
```

`macro()` 更接近文本替换，在调用方作用域里执行，容易污染变量。

```cmake
cmake_minimum_required(VERSION 3.24)

project(macro_scope LANGUAGES CXX)

set(NAME "outer")

macro(change_name_macro)
  set(NAME "inner")
  message(STATUS "inside macro: ${NAME}")
endmacro()

change_name_macro()

message(STATUS "outside macro: ${NAME}")
```

输出逻辑：

```text
inside macro: inner
outside macro: inner
```

陷阱：macro 参数不是普通局部变量，它们更像替换占位符。

错误写法：

```cmake
cmake_minimum_required(VERSION 3.24)

project(macro_argument_wrong LANGUAGES CXX)

macro(print_arg value)
  set(value "changed")
  message(STATUS "value = ${value}")
endmacro()

set(MY_VALUE "original")
print_arg(MY_VALUE)

message(STATUS "MY_VALUE = ${MY_VALUE}")
```

正确姿势：需要封装逻辑时优先用 `function()`，输出值显式走 `PARENT_SCOPE`。

```cmake
cmake_minimum_required(VERSION 3.24)

project(function_argument_right LANGUAGES CXX)

function(normalize_name input out_var)
  string(TOLOWER "${input}" result)
  set("${out_var}" "${result}" PARENT_SCOPE)
endfunction()

normalize_name("MyLibrary" NORMALIZED)

message(STATUS "normalized = ${NORMALIZED}")
```

### 1.5 自定义函数参数：ARGC、ARGV、ARGN 与 cmake_parse_arguments

写 CMake 函数时，最容易写烂的地方就是“参数解析”。CMake 没有结构体参数，函数参数本质上仍然是一个 List。

最底层的三个内置变量：

```cmake
cmake_minimum_required(VERSION 3.24)

project(function_raw_arguments LANGUAGES CXX)

function(print_raw_args first second)
  message(STATUS "ARGC = ${ARGC}")
  message(STATUS "ARGV = ${ARGV}")
  message(STATUS "ARGN = ${ARGN}")
  message(STATUS "first = ${first}")
  message(STATUS "second = ${second}")

  foreach(arg IN LISTS ARGN)
    message(STATUS "extra arg = ${arg}")
  endforeach()
endfunction()

print_raw_args(alpha beta gamma delta)
```

输出逻辑：

```text
ARGC:
  实参总数，这里是 4。

ARGV:
  所有实参组成的 List：alpha;beta;gamma;delta。

ARGN:
  没有被具名形参 first / second 接住的剩余实参：gamma;delta。
```

复杂函数不要手搓 `ARGN`，用 `cmake_parse_arguments()`。

```cmake
cmake_minimum_required(VERSION 3.24)

project(parse_arguments_demo LANGUAGES CXX)

function(add_project_library)
  set(options
    STATIC
    SHARED
  )

  set(one_value_args
    NAME
  )

  set(multi_value_args
    SOURCES
    INCLUDE_DIRS
    PUBLIC_DEPS
    PRIVATE_DEPS
  )

  cmake_parse_arguments(PARSE_ARGV 0 __
    "${options}"
    "${one_value_args}"
    "${multi_value_args}"
  )

  if(__UNPARSED_ARGUMENTS)
    message(FATAL_ERROR
      "unknown arguments for add_project_library: ${__UNPARSED_ARGUMENTS}"
    )
  endif()

  if(__KEYWORDS_MISSING_VALUES)
    message(FATAL_ERROR
      "missing values for keywords: ${__KEYWORDS_MISSING_VALUES}"
    )
  endif()

  if(NOT DEFINED __NAME)
    message(FATAL_ERROR "add_project_library requires NAME")
  endif()

  if(NOT __SOURCES)
    message(FATAL_ERROR "add_project_library requires SOURCES")
  endif()

  if(__STATIC AND __SHARED)
    message(FATAL_ERROR "choose either STATIC or SHARED, not both")
  endif()

  set(library_type STATIC)
  if(__SHARED)
    set(library_type SHARED)
  endif()

  add_library("${__NAME}" "${library_type}"
    ${__SOURCES}
  )

  if(__INCLUDE_DIRS)
    target_include_directories("${__NAME}"
      PUBLIC
        ${__INCLUDE_DIRS}
    )
  endif()

  if(__PUBLIC_DEPS)
    target_link_libraries("${__NAME}"
      PUBLIC
        ${__PUBLIC_DEPS}
    )
  endif()

  if(__PRIVATE_DEPS)
    target_link_libraries("${__NAME}"
      PRIVATE
        ${__PRIVATE_DEPS}
    )
  endif()
endfunction()

add_project_library(
  NAME image
  STATIC
  SOURCES
    src/image.cpp
    src/filter.cpp
  INCLUDE_DIRS
    "${CMAKE_CURRENT_SOURCE_DIR}/include"
  PUBLIC_DEPS
    project_options
  PRIVATE_DEPS
    codec_backend
)
```

`cmake_parse_arguments(PARSE_ARGV 0 __ ...)` 的变量展开结果：

```text
__STATIC:
  调用里出现 STATIC 时为 true。

__SHARED:
  调用里出现 SHARED 时为 true。

__NAME:
  NAME 后面的单个值，这里是 image。

__SOURCES:
  SOURCES 后面的多值 List。

__INCLUDE_DIRS:
  INCLUDE_DIRS 后面的多值 List。

__PUBLIC_DEPS:
  PUBLIC_DEPS 后面的多值 List。

__PRIVATE_DEPS:
  PRIVATE_DEPS 后面的多值 List。

__UNPARSED_ARGUMENTS:
  没有被 options / one_value_args / multi_value_args 识别的剩余参数。

__KEYWORDS_MISSING_VALUES:
  写了关键字但没有给值的参数名。
```

`__UNPARSED_ARGUMENTS` 的典型价值：抓拼写错误。

错误调用：

```cmake
add_project_library(
  NAME image
  STATIC
  SOURCE
    src/image.cpp
)
```

这里写成了 `SOURCE`，但函数声明的是 `SOURCES`。如果不检查 `__UNPARSED_ARGUMENTS`，这个错误可能悄悄溜过去，最后变成更难懂的“没有源文件”或“链接失败”。

正确调用：

```cmake
add_project_library(
  NAME image
  STATIC
  SOURCES
    src/image.cpp
)
```

陷阱：不要在可复用函数里忽略未知参数。

错误写法：

```cmake
function(add_project_tool)
  set(options)
  set(one_value_args NAME)
  set(multi_value_args SOURCES)

  cmake_parse_arguments(PARSE_ARGV 0 __
    "${options}"
    "${one_value_args}"
    "${multi_value_args}"
  )

  add_executable("${__NAME}"
    ${__SOURCES}
  )
endfunction()
```

正确写法：

```cmake
function(add_project_tool)
  set(options)
  set(one_value_args NAME)
  set(multi_value_args SOURCES)

  cmake_parse_arguments(PARSE_ARGV 0 __
    "${options}"
    "${one_value_args}"
    "${multi_value_args}"
  )

  if(__UNPARSED_ARGUMENTS)
    message(FATAL_ERROR
      "unknown arguments for add_project_tool: ${__UNPARSED_ARGUMENTS}"
    )
  endif()

  if(__KEYWORDS_MISSING_VALUES)
    message(FATAL_ERROR
      "missing values for keywords: ${__KEYWORDS_MISSING_VALUES}"
    )
  endif()

  add_executable("${__NAME}"
    ${__SOURCES}
  )
endfunction()
```

推荐规则：

```text
简单函数：
  可以直接用具名形参。

剩余参数：
  用 ARGN，但只适合很简单的透传。

带关键字的工程函数：
  用 cmake_parse_arguments(PARSE_ARGV ...)。

所有可复用函数：
  必查 __UNPARSED_ARGUMENTS 和 __KEYWORDS_MISSING_VALUES。
```

### 1.6 版本与 Policy：cmake_minimum_required 不是装饰

`cmake_minimum_required()` 不只是声明最低版本，它还会设置 CMake Policy 的默认行为。现代项目应该在根目录第一行明确基线。

```cmake
cmake_minimum_required(VERSION 3.24)

project(policy_baseline_demo
  VERSION 1.0.0
  LANGUAGES CXX
)

add_executable(app
  src/main.cpp
)
```

底层含义：

```text
cmake_minimum_required(VERSION 3.24):
  要求 CMake 版本至少是 3.24。
  同时把 3.24 及以前的 Policy 默认设为 NEW 行为。
```

如果必须包住一段遗留 CMake 逻辑，用 `cmake_policy(PUSH)` / `cmake_policy(POP)` 隔离。

```cmake
cmake_minimum_required(VERSION 3.24)

project(policy_scope_demo LANGUAGES CXX)

cmake_policy(PUSH)

if(POLICY CMP0077)
  cmake_policy(SET CMP0077 NEW)
endif()

add_subdirectory(third_party/legacy_lib)

cmake_policy(POP)

add_executable(app
  src/main.cpp
)
```

底层含义：

```text
cmake_policy(PUSH):
  保存当前 Policy 状态。

cmake_policy(SET CMP0077 NEW):
  只在当前 Policy 栈层里修改指定行为。

cmake_policy(POP):
  恢复进入遗留子目录之前的 Policy 状态。
```

陷阱：不要在项目各处随手设置 Policy。

错误心智：

```text
遇到 warning 就随手 cmake_policy(SET ... OLD/NEW)。
```

正确心智：

```text
根项目用 cmake_minimum_required 建立现代基线。
只有隔离遗留第三方代码时，才局部 PUSH/POP。
```

## 第二章：面向对象构建：创造 Target

### 2.1 可执行文件：add_executable

单源文件目标：

```cmake
cmake_minimum_required(VERSION 3.24)

project(single_executable LANGUAGES CXX)

add_executable(hello
  src/main.cpp
)
```

```cpp
// src/main.cpp
#include <iostream>

int main() {
  std::cout << "hello\n";
  return 0;
}
```

多源文件目标：显式罗列每个源文件。

```cmake
cmake_minimum_required(VERSION 3.24)

project(multi_source_executable LANGUAGES CXX)

add_executable(image_tool
  src/main.cpp
  src/image.cpp
  src/filter.cpp
  src/codec/png_reader.cpp
)
```

```cpp
// src/main.cpp
#include "image.hpp"

int main() {
  Image img{640, 480};
  return img.width == 640 ? 0 : 1;
}
```

```cpp
// src/image.hpp
#pragma once

struct Image {
  int width;
  int height;
};
```

```cpp
// src/image.cpp
#include "image.hpp"
```

```cpp
// src/filter.cpp
int apply_filter() {
  return 0;
}
```

```cpp
// src/codec/png_reader.cpp
int read_png() {
  return 0;
}
```

底层含义：

```text
add_executable(image_tool ...)
  -> 在 CMake 的 target 全局注册表里创建一个名为 image_tool 的目标
  -> 目标类型是 executable
  -> 源文件列表成为这个目标的构建输入
  -> 生成阶段被翻译成 Ninja 里的 object 编译边和最终链接边
```

### 2.2 静态库与动态库：add_library

静态库：

```cmake
cmake_minimum_required(VERSION 3.24)

project(static_library_demo LANGUAGES CXX)

add_library(math_core STATIC
  src/add.cpp
  src/mul.cpp
)

add_executable(calc
  src/main.cpp
)

target_link_libraries(calc
  PRIVATE
    math_core
)
```

动态库：

```cmake
cmake_minimum_required(VERSION 3.24)

project(shared_library_demo LANGUAGES CXX)

add_library(math_runtime SHARED
  src/add.cpp
  src/mul.cpp
)

add_executable(calc
  src/main.cpp
)

target_link_libraries(calc
  PRIVATE
    math_runtime
)
```

示例源码：

```cpp
// src/math.hpp
#pragma once

int add(int lhs, int rhs);
int mul(int lhs, int rhs);
```

```cpp
// src/add.cpp
#include "math.hpp"

int add(int lhs, int rhs) {
  return lhs + rhs;
}
```

```cpp
// src/mul.cpp
#include "math.hpp"

int mul(int lhs, int rhs) {
  return lhs * rhs;
}
```

```cpp
// src/main.cpp
#include "math.hpp"

int main() {
  return add(1, 2) == 3 ? 0 : 1;
}
```

物理产物区别：

| 目标类型 | Linux 常见产物 | Windows 常见产物 | 链接/运行含义 |
|---|---|---|---|
| `STATIC` | `libmath_core.a` | `math_core.lib` | 链接时把需要的目标文件内容合入最终程序 |
| `SHARED` | `libmath_runtime.so` | `math_runtime.dll` + import `.lib` | 可执行文件记录动态库依赖，运行时加载 |

显式配置两个库并链接到不同程序：

```cmake
cmake_minimum_required(VERSION 3.24)

project(static_and_shared LANGUAGES CXX)

add_library(compress_static STATIC
  src/compress.cpp
)

add_library(compress_shared SHARED
  src/compress.cpp
)

add_executable(pack_static
  tools/pack.cpp
)

add_executable(pack_shared
  tools/pack.cpp
)

target_link_libraries(pack_static
  PRIVATE
    compress_static
)

target_link_libraries(pack_shared
  PRIVATE
    compress_shared
)
```

## 第三章：现代 CMake 的精髓：属性配置与传播

### 3.1 头文件路径：target_include_directories

头文件路径必须挂到具体目标上。

```cmake
cmake_minimum_required(VERSION 3.24)

project(include_directory_demo LANGUAGES CXX)

add_library(math_core STATIC
  src/math/add.cpp
)

target_include_directories(math_core
  PUBLIC
    "${CMAKE_CURRENT_SOURCE_DIR}/include"
)

add_executable(calc
  tools/calc.cpp
)

target_link_libraries(calc
  PRIVATE
    math_core
)
```

目录结构：

```text
.
├── CMakeLists.txt
├── include
│   └── math
│       └── add.hpp
├── src
│   └── math
│       └── add.cpp
└── tools
    └── calc.cpp
```

```cpp
// include/math/add.hpp
#pragma once

int add(int lhs, int rhs);
```

```cpp
// src/math/add.cpp
#include "math/add.hpp"

int add(int lhs, int rhs) {
  return lhs + rhs;
}
```

```cpp
// tools/calc.cpp
#include "math/add.hpp"

int main() {
  return add(1, 2) == 3 ? 0 : 1;
}
```

底层属性：

```text
target_include_directories(math_core PUBLIC include)
  -> math_core 自己编译时需要 include
  -> 链接 math_core 的目标也需要 include
  -> CMake 写入 math_core 的 INCLUDE_DIRECTORIES 和 INTERFACE_INCLUDE_DIRECTORIES 属性
```

### 3.2 库链接：target_link_libraries

目标之间的依赖关系用 `target_link_libraries()` 声明。

```cmake
cmake_minimum_required(VERSION 3.24)

project(link_library_demo LANGUAGES CXX)

add_library(codec STATIC
  src/codec.cpp
)

add_library(image STATIC
  src/image.cpp
)

target_link_libraries(image
  PUBLIC
    codec
)

add_executable(viewer
  tools/viewer.cpp
)

target_link_libraries(viewer
  PRIVATE
    image
)
```

底层含义：

```text
viewer -> image -> codec

image PUBLIC codec:
  image 自己链接 codec
  viewer 链接 image 时，也会获得 codec 这个传递依赖
```

如果 `codec` 只是 `image.cpp` 的内部实现细节：

```cmake
cmake_minimum_required(VERSION 3.24)

project(private_link_demo LANGUAGES CXX)

add_library(codec STATIC
  src/codec.cpp
)

add_library(image STATIC
  src/image.cpp
)

target_link_libraries(image
  PRIVATE
    codec
)

add_executable(viewer
  tools/viewer.cpp
)

target_link_libraries(viewer
  PRIVATE
    image
)
```

底层含义：

```text
image PRIVATE codec:
  image 自己链接 codec
  image 的使用者不会把 codec 当作自己的直接使用要求
```

### 3.3 编译选项：target_compile_options

编译参数也应该挂到具体目标上。

```cmake
cmake_minimum_required(VERSION 3.24)

project(compile_options_demo LANGUAGES CXX)

add_library(core STATIC
  src/core.cpp
)

target_compile_options(core
  PRIVATE
    -Wall
    -Wextra
    -Wpedantic
)

add_executable(app
  tools/app.cpp
)

target_link_libraries(app
  PRIVATE
    core
)
```

按编译器区分选项：

```cmake
cmake_minimum_required(VERSION 3.24)

project(compiler_specific_options LANGUAGES CXX)

add_library(core STATIC
  src/core.cpp
)

target_compile_options(core
  PRIVATE
    "$<$<CXX_COMPILER_ID:GNU,Clang>:-Wall;-Wextra;-Wpedantic>"
    "$<$<CXX_COMPILER_ID:MSVC>:/W4>"
)
```

上面的 `$<...>` 是生成器表达式：配置阶段不立即求值，生成阶段根据目标、配置、编译器等上下文求值。

生成器表达式最小例子：

```cmake
cmake_minimum_required(VERSION 3.24)

project(generator_expression_demo LANGUAGES CXX)

add_executable(app
  src/main.cpp
)

target_compile_options(app
  PRIVATE
    "$<$<CONFIG:Debug>:-DAPP_DEBUG_BUILD>"
)
```

底层含义：

```text
Debug 配置下：
  编译命令包含 -DAPP_DEBUG_BUILD

Release 配置下：
  这个参数为空
```

### 3.4 编译宏：target_compile_definitions

宏定义也必须挂到目标上。

```cmake
cmake_minimum_required(VERSION 3.24)

project(compile_definitions_demo LANGUAGES CXX)

add_library(core STATIC
  src/core.cpp
)

target_compile_definitions(core
  PUBLIC
    CORE_ENABLE_LOGGING=1
  PRIVATE
    CORE_BUILDING_LIBRARY=1
)

add_executable(app
  src/main.cpp
)

target_link_libraries(app
  PRIVATE
    core
)
```

底层含义：

```text
CORE_ENABLE_LOGGING=1:
  core 自己编译时可见。
  app 链接 core 后也继承这个宏。

CORE_BUILDING_LIBRARY=1:
  只有 core 自己编译时可见。
  app 不继承。
```

按配置启用宏：

```cmake
cmake_minimum_required(VERSION 3.24)

project(config_definition_demo LANGUAGES CXX)

add_executable(app
  src/main.cpp
)

target_compile_definitions(app
  PRIVATE
    "$<$<CONFIG:Debug>:APP_DEBUG=1>"
    "$<$<CONFIG:Release>:APP_RELEASE=1>"
)
```

源码：

```cpp
// src/main.cpp
#include <iostream>

int main() {
#if APP_DEBUG
  std::cout << "debug\n";
#endif

#if APP_RELEASE
  std::cout << "release\n";
#endif

  return 0;
}
```

### 3.5 链接选项：target_link_options

编译选项影响 `.cpp -> .o`，链接选项影响 `.o -> 可执行文件/动态库`。

```cmake
cmake_minimum_required(VERSION 3.24)

project(link_options_demo LANGUAGES CXX)

add_executable(app
  src/main.cpp
)

target_compile_options(app
  PRIVATE
    "$<$<CXX_COMPILER_ID:GNU,Clang>:-fsanitize=address;-fno-omit-frame-pointer>"
)

target_link_options(app
  PRIVATE
    "$<$<CXX_COMPILER_ID:GNU,Clang>:-fsanitize=address>"
)
```

底层含义：

```text
target_compile_options:
  给编译器处理单个源文件时使用。

target_link_options:
  给最终链接阶段使用。

Sanitizer:
  通常编译和链接阶段都需要参数，所以两个命令都要配置。
```

陷阱：只加编译选项不加链接选项，可能编译通过但链接失败。

错误写法：

```cmake
cmake_minimum_required(VERSION 3.24)

project(link_option_missing_wrong LANGUAGES CXX)

add_executable(app
  src/main.cpp
)

target_compile_options(app
  PRIVATE
    "$<$<CXX_COMPILER_ID:GNU,Clang>:-fsanitize=address>"
)
```

正确写法：

```cmake
cmake_minimum_required(VERSION 3.24)

project(link_option_missing_right LANGUAGES CXX)

add_executable(app
  src/main.cpp
)

target_compile_options(app
  PRIVATE
    "$<$<CXX_COMPILER_ID:GNU,Clang>:-fsanitize=address>"
)

target_link_options(app
  PRIVATE
    "$<$<CXX_COMPILER_ID:GNU,Clang>:-fsanitize=address>"
)
```

### 3.6 语言标准：target_compile_features

语言标准也应该挂在目标上。`target_compile_features()` 声明的是“这个目标需要哪些 C++ 语言能力”，CMake 再翻译成对应编译器参数。

```cmake
cmake_minimum_required(VERSION 3.24)

project(compile_features_demo LANGUAGES CXX)

add_library(core STATIC
  src/core.cpp
)

target_compile_features(core
  PUBLIC
    cxx_std_20
)

set_target_properties(core
  PROPERTIES
    CXX_EXTENSIONS OFF
)

add_executable(app
  src/main.cpp
)

target_link_libraries(app
  PRIVATE
    core
)
```

底层含义：

```text
core PUBLIC cxx_std_20:
  core 自己用 C++20 编译。
  app 链接 core 后，也会继承 C++20 使用要求。

CXX_EXTENSIONS OFF:
  尽量使用标准模式，例如 -std=c++20，而不是扩展模式，例如 -std=gnu++20。
```

### 3.7 PUBLIC、PRIVATE、INTERFACE：属性传播核心

三个关键字控制两类属性：

| 关键字 | 当前目标自己使用 | 依赖当前目标的使用者继承 | 典型场景 |
|---|---:|---:|---|
| `PRIVATE` | 是 | 否 | `.cpp` 内部实现细节 |
| `PUBLIC` | 是 | 是 | 公共头文件暴露的依赖 |
| `INTERFACE` | 否 | 是 | 纯头文件库、只传递使用要求 |

联合示例目录：

```text
.
├── CMakeLists.txt
├── include
│   └── geometry
│       ├── area.hpp
│       └── point.hpp
├── src
│   └── area.cpp
└── tools
    └── geo.cpp
```

完整 CMake：

```cmake
cmake_minimum_required(VERSION 3.24)

project(usage_requirements_demo LANGUAGES CXX)

add_library(project_warnings INTERFACE)

target_compile_options(project_warnings
  INTERFACE
    "$<$<CXX_COMPILER_ID:GNU,Clang>:-Wall;-Wextra;-Wpedantic>"
    "$<$<CXX_COMPILER_ID:MSVC>:/W4>"
)

add_library(geometry STATIC
  src/area.cpp
)

target_include_directories(geometry
  PUBLIC
    "${CMAKE_CURRENT_SOURCE_DIR}/include"
)

target_compile_options(geometry
  PRIVATE
    "$<$<CXX_COMPILER_ID:GNU,Clang>:-fno-exceptions>"
)

target_link_libraries(geometry
  PUBLIC
    project_warnings
)

add_executable(geo
  tools/geo.cpp
)

target_link_libraries(geo
  PRIVATE
    geometry
)
```

公共头文件：

```cpp
// include/geometry/point.hpp
#pragma once

struct Point {
  double x;
  double y;
};
```

```cpp
// include/geometry/area.hpp
#pragma once

#include "geometry/point.hpp"

double rectangle_area(Point lower_left, Point upper_right);
```

库实现：

```cpp
// src/area.cpp
#include "geometry/area.hpp"

double rectangle_area(Point lower_left, Point upper_right) {
  return (upper_right.x - lower_left.x) * (upper_right.y - lower_left.y);
}
```

使用者：

```cpp
// tools/geo.cpp
#include "geometry/area.hpp"

int main() {
  Point a{0.0, 0.0};
  Point b{3.0, 4.0};
  return rectangle_area(a, b) == 12.0 ? 0 : 1;
}
```

传播解释：

```text
target_include_directories(geometry PUBLIC include)
  geometry 编译 area.cpp 时能找到 geometry/area.hpp
  geo 编译 geo.cpp 时也能找到 geometry/area.hpp

target_compile_options(geometry PRIVATE -fno-exceptions)
  只有 geometry 的源文件用这个参数
  geo 不继承这个实现细节

target_link_libraries(geometry PUBLIC project_warnings)
  geometry 使用 project_warnings 的 INTERFACE 编译选项
  geo 链接 geometry 后，也继承 project_warnings 的使用要求
```

更底层地看，CMake 维护的是 target 属性：

```text
PRIVATE 写入当前目标的构建属性：
  INCLUDE_DIRECTORIES
  COMPILE_OPTIONS
  LINK_LIBRARIES

INTERFACE 写入当前目标的使用要求属性：
  INTERFACE_INCLUDE_DIRECTORIES
  INTERFACE_COMPILE_OPTIONS
  INTERFACE_LINK_LIBRARIES

PUBLIC 同时写入两边。
```

纯头文件库用 `INTERFACE` target 建模。

```cmake
cmake_minimum_required(VERSION 3.24)

project(header_only_demo LANGUAGES CXX)

add_library(span_view INTERFACE)

target_include_directories(span_view
  INTERFACE
    "${CMAKE_CURRENT_SOURCE_DIR}/include"
)

target_compile_options(span_view
  INTERFACE
    "$<$<CXX_COMPILER_ID:GNU,Clang>:-Wconversion>"
)

add_executable(app
  src/main.cpp
)

target_link_libraries(app
  PRIVATE
    span_view
)
```

底层含义：

```text
span_view 没有自己的编译步骤。
span_view 只携带“谁使用我，谁需要这些 include 路径和编译参数”。
```

陷阱：把实现细节标成 `PUBLIC` 会制造依赖传染。

错误写法：

```cmake
cmake_minimum_required(VERSION 3.24)

project(public_leak_wrong LANGUAGES CXX)

add_library(json_backend STATIC
  third_party/json_backend.cpp
)

add_library(config STATIC
  src/config.cpp
)

target_link_libraries(config
  PUBLIC
    json_backend
)
```

问题：

```text
如果 config 的公共头文件没有暴露 json_backend 类型，
那么 json_backend 只是 config.cpp 的实现细节。
PUBLIC 会让 config 的使用者也被迫看见这个依赖。
```

正确写法：

```cmake
cmake_minimum_required(VERSION 3.24)

project(public_leak_right LANGUAGES CXX)

add_library(json_backend STATIC
  third_party/json_backend.cpp
)

add_library(config STATIC
  src/config.cpp
)

target_link_libraries(config
  PRIVATE
    json_backend
)
```

判断标准：

```text
公共头文件里出现了某依赖的类型、宏、模板、头文件：
  用 PUBLIC。

只在 .cpp 里使用：
  用 PRIVATE。

当前目标不编译源码，只想把要求传给使用者：
  用 INTERFACE。
```

## 第四章：大型项目的物理隔离与模块化架构

### 4.1 子目录调度：add_subdirectory

`add_subdirectory()` 会进入子目录执行那里的 `CMakeLists.txt`。

```cmake
cmake_minimum_required(VERSION 3.24)

project(subdirectory_demo LANGUAGES CXX)

add_subdirectory(src)
add_subdirectory(tools)
```

目录结构：

```text
.
├── CMakeLists.txt
├── src
│   ├── CMakeLists.txt
│   └── core.cpp
└── tools
    ├── CMakeLists.txt
    └── app.cpp
```

`src/CMakeLists.txt`：

```cmake
add_library(core STATIC
  core.cpp
)

target_include_directories(core
  PUBLIC
    "${CMAKE_CURRENT_SOURCE_DIR}/include"
)
```

`tools/CMakeLists.txt`：

```cmake
add_executable(app
  app.cpp
)

target_link_libraries(app
  PRIVATE
    core
)
```

### 4.2 变量局部隔离与 Target 全局注册表

子目录有自己的变量作用域。父目录变量会被复制到子目录；子目录普通 `set()` 不会反向修改父目录。

```cmake
cmake_minimum_required(VERSION 3.24)

project(directory_scope_demo LANGUAGES CXX)

set(MODULE_NAME "root")

add_subdirectory(src)

message(STATUS "root MODULE_NAME = ${MODULE_NAME}")
```

`src/CMakeLists.txt`：

```cmake
message(STATUS "src sees MODULE_NAME = ${MODULE_NAME}")

set(MODULE_NAME "src")

message(STATUS "src MODULE_NAME = ${MODULE_NAME}")
```

输出逻辑：

```text
src sees MODULE_NAME = root
src MODULE_NAME = src
root MODULE_NAME = root
```

如果确实要把值传回父目录，用 `PARENT_SCOPE`。

```cmake
cmake_minimum_required(VERSION 3.24)

project(parent_scope_demo LANGUAGES CXX)

add_subdirectory(src)

message(STATUS "generated header = ${GENERATED_HEADER}")
```

`src/CMakeLists.txt`：

```cmake
set(local_generated_header "${CMAKE_CURRENT_BINARY_DIR}/generated/config.hpp")
set(GENERATED_HEADER "${local_generated_header}" PARENT_SCOPE)
```

但 target 不一样。target 名字进入全局注册表，创建后可以被后续目录引用。

```cmake
cmake_minimum_required(VERSION 3.24)

project(target_registry_demo LANGUAGES CXX)

add_subdirectory(src)
add_subdirectory(tools)
```

`src/CMakeLists.txt`：

```cmake
add_library(engine STATIC
  engine.cpp
)

target_include_directories(engine
  PUBLIC
    "${CMAKE_CURRENT_SOURCE_DIR}/include"
)
```

`tools/CMakeLists.txt`：

```cmake
add_executable(run_engine
  main.cpp
)

target_link_libraries(run_engine
  PRIVATE
    engine
)
```

底层协同：

```text
变量：
  目录作用域隔离，适合保存局部配置和临时计算结果。

target：
  全局注册，适合表达项目真实构建节点和依赖图。

add_subdirectory(src) 先创建 engine。
add_subdirectory(tools) 再创建 run_engine，并链接 engine。
```

陷阱：target 必须先创建再使用。

错误写法：

```cmake
cmake_minimum_required(VERSION 3.24)

project(target_order_wrong LANGUAGES CXX)

add_subdirectory(tools)
add_subdirectory(src)
```

`tools/CMakeLists.txt`：

```cmake
add_executable(app
  app.cpp
)

target_link_libraries(app
  PRIVATE
    core
)
```

问题：

```text
执行 tools/CMakeLists.txt 时，core 还没有被 add_library(core ...) 创建。
```

正确写法：

```cmake
cmake_minimum_required(VERSION 3.24)

project(target_order_right LANGUAGES CXX)

add_subdirectory(src)
add_subdirectory(tools)
```

### 4.3 标准多模块模板：root + src + tools

目标结构：

```text
modern_project
├── CMakeLists.txt
├── include
│   └── calc
│       └── calculator.hpp
├── src
│   ├── CMakeLists.txt
│   └── calculator.cpp
└── tools
    ├── CMakeLists.txt
    └── calc_cli.cpp
```

根目录 `CMakeLists.txt`：

```cmake
cmake_minimum_required(VERSION 3.24)

project(modern_project
  VERSION 1.0.0
  LANGUAGES CXX
)

set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

add_library(project_options INTERFACE)

target_compile_features(project_options
  INTERFACE
    cxx_std_20
)

target_compile_options(project_options
  INTERFACE
    "$<$<CXX_COMPILER_ID:GNU,Clang>:-Wall;-Wextra;-Wpedantic>"
    "$<$<CXX_COMPILER_ID:MSVC>:/W4>"
)

add_subdirectory(src)
add_subdirectory(tools)
```

`src/CMakeLists.txt`：

```cmake
add_library(calc_core STATIC
  calculator.cpp
)

target_include_directories(calc_core
  PUBLIC
    "${PROJECT_SOURCE_DIR}/include"
)

set_target_properties(calc_core
  PROPERTIES
    CXX_EXTENSIONS OFF
)

target_link_libraries(calc_core
  PUBLIC
    project_options
)
```

`tools/CMakeLists.txt`：

```cmake
add_executable(calc_cli
  calc_cli.cpp
)

set_target_properties(calc_cli
  PROPERTIES
    CXX_EXTENSIONS OFF
)

target_link_libraries(calc_cli
  PRIVATE
    calc_core
)
```

公共头文件：

```cpp
// include/calc/calculator.hpp
#pragma once

namespace calc {

int add(int lhs, int rhs);
int sub(int lhs, int rhs);

}  // namespace calc
```

库实现：

```cpp
// src/calculator.cpp
#include "calc/calculator.hpp"

namespace calc {

int add(int lhs, int rhs) {
  return lhs + rhs;
}

int sub(int lhs, int rhs) {
  return lhs - rhs;
}

}  // namespace calc
```

工具程序：

```cpp
// tools/calc_cli.cpp
#include "calc/calculator.hpp"

#include <iostream>

int main() {
  std::cout << calc::add(20, 22) << '\n';
  return 0;
}
```

构建：

```bash
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Debug
cmake --build build
./build/tools/calc_cli
```

这个模板的关键点：

```text
project_options:
  INTERFACE target，不产生二进制，只传播统一编译策略。

calc_core:
  真实库 target，暴露 include/calc/calculator.hpp。

calc_cli:
  程序 target，只关心链接 calc_core，不手动拼头文件路径。
```

## 第五章：生产环境高级定制

### 5.1 编译模式切换：CMAKE_BUILD_TYPE

`CMAKE_BUILD_TYPE` 用于单配置生成器，例如 Ninja 和 Unix Makefiles。

配置 Debug：

```bash
cmake -S . -B build-debug -G Ninja -DCMAKE_BUILD_TYPE=Debug
cmake --build build-debug
```

配置 Release：

```bash
cmake -S . -B build-release -G Ninja -DCMAKE_BUILD_TYPE=Release
cmake --build build-release
```

在 CMake 中读取构建类型：

```cmake
cmake_minimum_required(VERSION 3.24)

project(build_type_demo LANGUAGES CXX)

if(NOT CMAKE_BUILD_TYPE)
  set(CMAKE_BUILD_TYPE Debug CACHE STRING "Build type" FORCE)
endif()

message(STATUS "build type = ${CMAKE_BUILD_TYPE}")

add_executable(app
  src/main.cpp
)

target_compile_options(app
  PRIVATE
    "$<$<CONFIG:Debug>:-DAPP_DEBUG_BUILD>"
    "$<$<CONFIG:Release>:-DAPP_RELEASE_BUILD>"
)
```

对多配置生成器，构建时选择配置：

```bash
cmake -S . -B build -G "Ninja Multi-Config"
cmake --build build --config Debug
cmake --build build --config Release
```

适合目标级控制的写法：用生成器表达式判断配置。

```cmake
cmake_minimum_required(VERSION 3.24)

project(config_specific_target_options LANGUAGES CXX)

add_library(core STATIC
  src/core.cpp
)

target_compile_options(core
  PRIVATE
    "$<$<CONFIG:Debug>:-DCORE_ENABLE_ASSERTS>"
    "$<$<CONFIG:Release>:-DNDEBUG>"
)
```

### 5.2 编译命令导出：CMAKE_EXPORT_COMPILE_COMMANDS

`CMAKE_EXPORT_COMPILE_COMMANDS` 会生成 `compile_commands.json`，clangd 用它理解真实编译参数、头文件路径、宏定义和标准版本。

命令行开启：

```bash
cmake -S . -B build -G Ninja -DCMAKE_EXPORT_COMPILE_COMMANDS=ON
```

项目内开启：

```cmake
cmake_minimum_required(VERSION 3.24)

project(compile_commands_demo LANGUAGES CXX)

set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

add_executable(app
  src/main.cpp
)

target_include_directories(app
  PRIVATE
    "${CMAKE_CURRENT_SOURCE_DIR}/include"
)

target_compile_options(app
  PRIVATE
    "$<$<CXX_COMPILER_ID:GNU,Clang>:-Wall;-Wextra>"
)
```

生成后的文件位置：

```text
build/compile_commands.json
```

clangd 常见用法：

```bash
ln -s build/compile_commands.json compile_commands.json
```

或者让编辑器直接指向 `build/compile_commands.json`。

### 5.3 强行改名：set_target_properties

`set_target_properties()` 用来设置 target 属性。改最终二进制文件名用 `OUTPUT_NAME`。

```cmake
cmake_minimum_required(VERSION 3.24)

project(output_name_demo LANGUAGES CXX)

add_executable(calc_cli
  tools/main.cpp
)

set_target_properties(calc_cli
  PROPERTIES
    OUTPUT_NAME "calc"
)
```

效果：

```text
target 名字：
  calc_cli

最终文件名：
  calc
```

target 名字仍然用于 CMake 内部依赖：

```cmake
cmake_minimum_required(VERSION 3.24)

project(output_name_dependency LANGUAGES CXX)

add_library(calc_core STATIC
  src/core.cpp
)

add_executable(calc_cli
  tools/main.cpp
)

target_link_libraries(calc_cli
  PRIVATE
    calc_core
)

set_target_properties(calc_cli
  PROPERTIES
    OUTPUT_NAME "calc"
)
```

输出目录也可以用 target 属性控制。

```cmake
cmake_minimum_required(VERSION 3.24)

project(output_directory_demo LANGUAGES CXX)

add_executable(tool
  tools/main.cpp
)

set_target_properties(tool
  PROPERTIES
    RUNTIME_OUTPUT_DIRECTORY "${CMAKE_BINARY_DIR}/bin"
)
```

库文件输出目录：

```cmake
cmake_minimum_required(VERSION 3.24)

project(library_output_directory_demo LANGUAGES CXX)

add_library(core_static STATIC
  src/core.cpp
)

add_library(core_shared SHARED
  src/core.cpp
)

set_target_properties(core_static core_shared
  PROPERTIES
    ARCHIVE_OUTPUT_DIRECTORY "${CMAKE_BINARY_DIR}/lib"
    LIBRARY_OUTPUT_DIRECTORY "${CMAKE_BINARY_DIR}/lib"
    RUNTIME_OUTPUT_DIRECTORY "${CMAKE_BINARY_DIR}/bin"
)
```

属性含义：

```text
ARCHIVE_OUTPUT_DIRECTORY:
  静态库 .a / .lib 的输出目录。

LIBRARY_OUTPUT_DIRECTORY:
  动态库主体 .so / .dylib 的输出目录。

RUNTIME_OUTPUT_DIRECTORY:
  可执行文件，以及 Windows .dll 的输出目录。
```

### 5.4 动态库版本、ABI 名称与 RPATH

动态库进入生产环境后，文件名和运行时查找路径也要成为 target 属性。

```cmake
cmake_minimum_required(VERSION 3.24)

project(shared_abi_demo
  VERSION 2.4.1
  LANGUAGES CXX
)

add_library(image_codec SHARED
  src/codec.cpp
)

target_include_directories(image_codec
  PUBLIC
    "${CMAKE_CURRENT_SOURCE_DIR}/include"
)

set_target_properties(image_codec
  PROPERTIES
    VERSION "${PROJECT_VERSION}"
    SOVERSION "${PROJECT_VERSION_MAJOR}"
    CXX_VISIBILITY_PRESET hidden
    VISIBILITY_INLINES_HIDDEN ON
)
```

Linux 上常见产物形态：

```text
libimage_codec.so      -> 链接器使用的 soname 链接
libimage_codec.so.2    -> ABI 主版本
libimage_codec.so.2.4.1 -> 真实文件
```

属性含义：

```text
VERSION:
  动态库完整版本。

SOVERSION:
  ABI 主版本。破坏 ABI 时才应该变化。

CXX_VISIBILITY_PRESET hidden:
  默认隐藏 C++ 符号，减少动态库导出面。

VISIBILITY_INLINES_HIDDEN:
  隐藏 inline 相关符号。
```

RPATH 控制可执行文件运行时去哪里找动态库。

```cmake
cmake_minimum_required(VERSION 3.24)

project(rpath_demo LANGUAGES CXX)

add_library(core SHARED
  src/core.cpp
)

add_executable(app
  src/main.cpp
)

target_link_libraries(app
  PRIVATE
    core
)

set_target_properties(app
  PROPERTIES
    BUILD_RPATH "$ORIGIN"
    INSTALL_RPATH "$ORIGIN/../lib"
)
```

底层含义：

```text
BUILD_RPATH:
  在 build 目录运行程序时使用。

INSTALL_RPATH:
  安装后运行程序时使用。

$ORIGIN:
  ELF 动态链接器语义，表示当前可执行文件所在目录。
```

陷阱：动态库能链接成功，不代表运行时一定找得到。

```bash
cmake --build build
./build/bin/app
```

如果运行时报找不到 `.so`，优先检查：

```text
1. 可执行文件的 RPATH / RUNPATH。
2. 动态库是否在预期目录。
3. 安装布局里 bin 与 lib 的相对位置。
```

生产环境组合示例：

```cmake
cmake_minimum_required(VERSION 3.24)

project(production_layout
  VERSION 3.2.1
  LANGUAGES CXX
)

if(NOT CMAKE_BUILD_TYPE)
  set(CMAKE_BUILD_TYPE Release CACHE STRING "Build type" FORCE)
endif()

set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

add_library(project_options INTERFACE)

target_compile_features(project_options
  INTERFACE
    cxx_std_20
)

target_compile_options(project_options
  INTERFACE
    "$<$<CXX_COMPILER_ID:GNU,Clang>:-Wall;-Wextra;-Wpedantic>"
    "$<$<CXX_COMPILER_ID:MSVC>:/W4>"
)

add_library(core STATIC
  src/core.cpp
)

target_include_directories(core
  PUBLIC
    "${CMAKE_CURRENT_SOURCE_DIR}/include"
)

target_link_libraries(core
  PUBLIC
    project_options
)

add_executable(my_tool
  tools/main.cpp
)

target_link_libraries(my_tool
  PRIVATE
    core
)

target_compile_options(my_tool
  PRIVATE
    "$<$<CONFIG:Debug>:-DMY_TOOL_DEBUG>"
    "$<$<CONFIG:Release>:-DMY_TOOL_RELEASE>"
)

set_target_properties(my_tool
  PROPERTIES
    OUTPUT_NAME "mytool"
    CXX_EXTENSIONS OFF
    RUNTIME_OUTPUT_DIRECTORY "${CMAKE_BINARY_DIR}/bin"
)

set_target_properties(core
  PROPERTIES
    CXX_EXTENSIONS OFF
    ARCHIVE_OUTPUT_DIRECTORY "${CMAKE_BINARY_DIR}/lib"
)
```

对应构建：

```bash
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release -DCMAKE_EXPORT_COMPILE_COMMANDS=ON
cmake --build build
./build/bin/mytool
```

## 第六章：第三方依赖发现与导入

现代 CMake 里，第三方依赖的正确形态不是“一堆变量”，而是 Imported Target。

核心心法：

```text
find_package(...) 负责发现依赖。
target_link_libraries(...) 负责把依赖挂到你的 target 上。

如果包提供了 Xxx::Yyy 这种 target：
  直接链接它。

如果包只给出路径变量：
  自己包装成 imported target，再链接这个 target。
```

### 6.1 find_package：发现包，但不自动链接

`find_package()` 会查找系统、工具链、安装前缀或包配置文件里的依赖。

```cmake
cmake_minimum_required(VERSION 3.24)

project(find_package_threads_demo LANGUAGES CXX)

find_package(Threads REQUIRED)

add_executable(worker
  src/worker.cpp
)

target_link_libraries(worker
  PRIVATE
    Threads::Threads
)
```

源码：

```cpp
// src/worker.cpp
#include <thread>

int main() {
  std::thread t([] {});
  t.join();
  return 0;
}
```

底层含义：

```text
find_package(Threads REQUIRED)
  -> 找到当前平台的线程库使用方式
  -> 创建或提供 Threads::Threads 这个 imported target

target_link_libraries(worker PRIVATE Threads::Threads)
  -> worker 继承 Threads::Threads 的链接参数和必要编译参数
```

陷阱：`find_package()` 只发现包，不会把包自动塞进你的目标。

错误写法：

```cmake
cmake_minimum_required(VERSION 3.24)

project(find_package_not_linked_wrong LANGUAGES CXX)

find_package(ZLIB REQUIRED)

add_executable(zip_tool
  src/main.cpp
)
```

问题：

```text
ZLIB 被找到了，但 zip_tool 没有链接 ZLIB::ZLIB。
编译或链接阶段仍然可能找不到头文件、库文件或符号。
```

正确写法：

```cmake
cmake_minimum_required(VERSION 3.24)

project(find_package_linked_right LANGUAGES CXX)

find_package(ZLIB REQUIRED)

add_executable(zip_tool
  src/main.cpp
)

target_link_libraries(zip_tool
  PRIVATE
    ZLIB::ZLIB
)
```

### 6.2 Module 模式与 Config 模式

`find_package()` 有两条常见路径：

```text
Module 模式：
  CMake 自带或项目提供 FindXxx.cmake。

Config 模式：
  第三方库安装时提供 XxxConfig.cmake 或 xxx-config.cmake。
```

显式使用 Config 模式：

```cmake
cmake_minimum_required(VERSION 3.24)

project(find_config_package_demo LANGUAGES CXX)

find_package(fmt 10 CONFIG REQUIRED)

add_executable(log_tool
  src/log_tool.cpp
)

target_link_libraries(log_tool
  PRIVATE
    fmt::fmt
)
```

源码：

```cpp
// src/log_tool.cpp
#include <fmt/core.h>

int main() {
  fmt::print("answer = {}\n", 42);
  return 0;
}
```

告诉 CMake 去额外前缀找包：

```bash
cmake -S . -B build -G Ninja -DCMAKE_PREFIX_PATH="/opt/fmt;/opt/zlib"
```

CMake 会在这些前缀下寻找类似路径：

```text
/opt/fmt/lib/cmake/fmt/fmtConfig.cmake
/opt/fmt/share/fmt/fmtConfig.cmake
/opt/zlib/lib/cmake/ZLIB/ZLIBConfig.cmake
```

也可以在项目里给出提示路径：

```cmake
cmake_minimum_required(VERSION 3.24)

project(prefix_path_demo LANGUAGES CXX)

list(APPEND CMAKE_PREFIX_PATH
  "${CMAKE_CURRENT_SOURCE_DIR}/third_party/install"
)

find_package(fmt CONFIG REQUIRED)

add_executable(app
  src/main.cpp
)

target_link_libraries(app
  PRIVATE
    fmt::fmt
)
```

### 6.3 REQUIRED、QUIET、COMPONENTS

`REQUIRED` 表示找不到就立刻配置失败。

```cmake
cmake_minimum_required(VERSION 3.24)

project(required_package_demo LANGUAGES CXX)

find_package(OpenSSL REQUIRED)

add_executable(tls_client
  src/tls_client.cpp
)

target_link_libraries(tls_client
  PRIVATE
    OpenSSL::SSL
    OpenSSL::Crypto
)
```

`COMPONENTS` 表示只请求某些子模块。

```cmake
cmake_minimum_required(VERSION 3.24)

project(package_components_demo LANGUAGES CXX)

find_package(Boost 1.83 REQUIRED COMPONENTS filesystem)

add_executable(scan_dir
  src/scan_dir.cpp
)

target_link_libraries(scan_dir
  PRIVATE
    Boost::filesystem
)
```

`QUIET` 表示找不到时先别报错，交给项目自己决定是否启用功能。

```cmake
cmake_minimum_required(VERSION 3.24)

project(optional_package_demo LANGUAGES CXX)

find_package(fmt CONFIG QUIET)

add_executable(app
  src/main.cpp
)

if(fmt_FOUND)
  target_link_libraries(app
    PRIVATE
      fmt::fmt
  )

  target_compile_definitions(app
    PRIVATE
      APP_HAS_FMT=1
  )
else()
  target_compile_definitions(app
    PRIVATE
      APP_HAS_FMT=0
  )
endif()
```

源码：

```cpp
// src/main.cpp
#if APP_HAS_FMT
#include <fmt/core.h>
#else
#include <iostream>
#endif

int main() {
#if APP_HAS_FMT
  fmt::print("fmt enabled\n");
#else
  std::cout << "fmt disabled\n";
#endif
  return 0;
}
```

`target_compile_definitions()` 的底层含义：

```text
target_compile_definitions(app PRIVATE APP_HAS_FMT=1)
  -> 只给 app 的编译命令增加 -DAPP_HAS_FMT=1
  -> 不污染其它 target
```

### 6.4 FetchContent：源码级拉取依赖

`FetchContent` 适合“配置时下载或引入源码依赖”，常用于小型第三方库、测试框架或没有系统包的依赖。

```cmake
cmake_minimum_required(VERSION 3.24)

project(fetch_content_demo LANGUAGES CXX)

include(FetchContent)

FetchContent_Declare(fmt
  GIT_REPOSITORY https://github.com/fmtlib/fmt.git
  GIT_TAG 10.2.1
)

FetchContent_MakeAvailable(fmt)

add_executable(app
  src/main.cpp
)

target_link_libraries(app
  PRIVATE
    fmt::fmt
)
```

底层流程：

```text
include(FetchContent)
  -> 加载 CMake 自带的 FetchContent 模块。

FetchContent_Declare(fmt ...)
  -> 声明依赖来源，但此时还不一定下载。

FetchContent_MakeAvailable(fmt)
  -> 获取源码、执行依赖自己的 CMakeLists.txt、创建 fmt::fmt target。

target_link_libraries(app PRIVATE fmt::fmt)
  -> 你的目标只和 imported 或正常 target 建立关系。
```

陷阱：不要把 FetchContent 当成“复制源码到项目里”的替代品，它会参与你的配置阶段。

```cmake
cmake_minimum_required(VERSION 3.24)

project(fetch_content_option_demo LANGUAGES CXX)

include(FetchContent)

set(FMT_DOC OFF CACHE BOOL "Build fmt docs" FORCE)
set(FMT_TEST OFF CACHE BOOL "Build fmt tests" FORCE)

FetchContent_Declare(fmt
  GIT_REPOSITORY https://github.com/fmtlib/fmt.git
  GIT_TAG 10.2.1
)

FetchContent_MakeAvailable(fmt)

add_executable(app
  src/main.cpp
)

target_link_libraries(app
  PRIVATE
    fmt::fmt
)
```

这类配置变量必须在 `FetchContent_MakeAvailable()` 之前设置，因为依赖的 `CMakeLists.txt` 会在那一步被加入构建。

### 6.5 find_path / find_library：最后兜底，并包装成 Imported Target

有些老库没有 `XxxConfig.cmake`，也没有可用的 `FindXxx.cmake`。这时可以手动找头文件和库文件，但最终仍然应该包装成 target。

```cmake
cmake_minimum_required(VERSION 3.24)

project(manual_imported_target_demo LANGUAGES CXX)

find_path(MYLIB_INCLUDE_DIR
  NAMES mylib/api.hpp
  REQUIRED
)

find_library(MYLIB_LIBRARY
  NAMES mylib
  REQUIRED
)

add_library(mylib::mylib UNKNOWN IMPORTED)

set_target_properties(mylib::mylib
  PROPERTIES
    IMPORTED_LOCATION "${MYLIB_LIBRARY}"
    INTERFACE_INCLUDE_DIRECTORIES "${MYLIB_INCLUDE_DIR}"
)

add_executable(app
  src/main.cpp
)

target_link_libraries(app
  PRIVATE
    mylib::mylib
)
```

底层含义：

```text
find_path(...)
  -> 找到头文件根目录。

find_library(...)
  -> 找到库文件路径。

add_library(mylib::mylib UNKNOWN IMPORTED)
  -> 创建一个外部二进制库 target，它本身不参与编译。

IMPORTED_LOCATION
  -> 这个 imported target 对应的真实库文件。

INTERFACE_INCLUDE_DIRECTORIES
  -> 谁链接 mylib::mylib，谁继承这个头文件路径。
```

可用但不推荐的散装写法：

```cmake
cmake_minimum_required(VERSION 3.24)

project(raw_dependency_variables_demo LANGUAGES CXX)

find_path(MYLIB_INCLUDE_DIR
  NAMES mylib/api.hpp
  REQUIRED
)

find_library(MYLIB_LIBRARY
  NAMES mylib
  REQUIRED
)

add_executable(app
  src/main.cpp
)

target_include_directories(app
  PRIVATE
    "${MYLIB_INCLUDE_DIR}"
)

target_link_libraries(app
  PRIVATE
    "${MYLIB_LIBRARY}"
)
```

问题：

```text
头文件路径和库文件路径直接粘在 app 上。
如果以后 libcore、tool_a、tool_b 都要用 mylib，就会复制同一组配置。
也无法把 mylib 的使用要求作为一个独立节点传播。
```

推荐写法是前面的 imported target 包装。

### 6.6 find_program：查找外部工具

构建过程中需要代码生成器、格式化器或协议编译器时，用 `find_program()` 找可执行工具。

```cmake
cmake_minimum_required(VERSION 3.24)

project(find_program_demo LANGUAGES CXX)

find_program(CLANG_FORMAT_EXE
  NAMES clang-format
  REQUIRED
)

add_custom_target(format
  COMMAND "${CLANG_FORMAT_EXE}" -i
          "${CMAKE_CURRENT_SOURCE_DIR}/src/main.cpp"
  VERBATIM
)

add_executable(app
  src/main.cpp
)
```

底层含义：

```text
find_program(...)
  -> 在 PATH、工具链路径、提示路径中找可执行文件。

add_custom_target(format ...)
  -> 创建一个不会默认参与 app 编译的工具 target。

cmake --build build --target format
  -> 显式执行 format target。
```

带生成文件的例子：

```cmake
cmake_minimum_required(VERSION 3.24)

project(codegen_demo LANGUAGES CXX)

find_program(MY_CODEGEN
  NAMES my-codegen
  REQUIRED
)

set(GENERATED_HEADER "${CMAKE_CURRENT_BINARY_DIR}/generated/api.hpp")
set(GENERATED_SOURCE "${CMAKE_CURRENT_BINARY_DIR}/generated/api.cpp")

add_custom_command(
  OUTPUT
    "${GENERATED_HEADER}"
    "${GENERATED_SOURCE}"
  COMMAND
    "${CMAKE_COMMAND}" -E make_directory "${CMAKE_CURRENT_BINARY_DIR}/generated"
  COMMAND
    "${MY_CODEGEN}" --out-dir "${CMAKE_CURRENT_BINARY_DIR}/generated"
  DEPENDS
    "${CMAKE_CURRENT_SOURCE_DIR}/schema/api.idl"
  VERBATIM
)

add_library(api STATIC
  "${GENERATED_SOURCE}"
)

target_include_directories(api
  PUBLIC
    "${CMAKE_CURRENT_BINARY_DIR}/generated"
)
```

这里仍然保持 target-first：

```text
生成文件属于 api target 的源文件。
生成目录作为 api 的 PUBLIC 使用要求传播给使用者。
```

### 6.7 add_dependencies：表达 target 级顺序依赖

如果依赖可以用文件 `OUTPUT` 表达，优先让 `add_custom_command()` 的输出文件被某个 target 消费。只有当依赖是“执行某个目标，但没有明确源文件输出”时，才用 `add_dependencies()`。

```cmake
cmake_minimum_required(VERSION 3.24)

project(add_dependencies_demo LANGUAGES CXX)

find_program(PYTHON_EXE
  NAMES python3 python
  REQUIRED
)

add_custom_target(generate_assets
  COMMAND "${PYTHON_EXE}"
          "${CMAKE_CURRENT_SOURCE_DIR}/tools/generate_assets.py"
          --out "${CMAKE_CURRENT_BINARY_DIR}/assets"
  VERBATIM
)

add_executable(app
  src/main.cpp
)

add_dependencies(app
  generate_assets
)
```

底层含义：

```text
generate_assets:
  一个自定义 target。

app:
  正常可执行 target。

add_dependencies(app generate_assets):
  构建 app 之前，先确保 generate_assets 已经执行。
```

更推荐的文件级依赖写法：

```cmake
cmake_minimum_required(VERSION 3.24)

project(file_level_codegen_demo LANGUAGES CXX)

find_program(PYTHON_EXE
  NAMES python3 python
  REQUIRED
)

set(GENERATED_SOURCE "${CMAKE_CURRENT_BINARY_DIR}/generated/assets.cpp")

add_custom_command(
  OUTPUT "${GENERATED_SOURCE}"
  COMMAND "${CMAKE_COMMAND}" -E make_directory "${CMAKE_CURRENT_BINARY_DIR}/generated"
  COMMAND "${PYTHON_EXE}"
          "${CMAKE_CURRENT_SOURCE_DIR}/tools/generate_assets.py"
          --out "${GENERATED_SOURCE}"
  DEPENDS
    "${CMAKE_CURRENT_SOURCE_DIR}/assets/logo.png"
    "${CMAKE_CURRENT_SOURCE_DIR}/tools/generate_assets.py"
  VERBATIM
)

add_library(assets STATIC
  "${GENERATED_SOURCE}"
)
```

判断标准：

```text
有明确生成文件：
  用 add_custom_command(OUTPUT ...)。

只是要求某个 target 先执行：
  用 add_dependencies(...)。
```

## 第七章：Target 进阶建模

大型项目里，target 不只是“可执行文件”和“库”。它还可以表达别名、对象文件集合、头文件集合、公共工程策略和平台差异。

### 7.1 ALIAS Target：给内部目标一个稳定命名空间

内部 target 名可以服务于本仓库，命名空间 target 可以服务于链接者。

```cmake
cmake_minimum_required(VERSION 3.24)

project(alias_target_demo LANGUAGES CXX)

add_library(calc_core STATIC
  src/calculator.cpp
)

add_library(calc::core ALIAS calc_core)

target_include_directories(calc_core
  PUBLIC
    "${CMAKE_CURRENT_SOURCE_DIR}/include"
)

add_executable(calc_cli
  tools/main.cpp
)

target_link_libraries(calc_cli
  PRIVATE
    calc::core
)
```

底层含义：

```text
calc_core:
  真实 target，会产生库文件。

calc::core:
  calc_core 的别名，不产生新目标，不产生新文件。
  适合让本项目内部和外部使用同一套命名风格。
```

陷阱：ALIAS target 不能被修改。

错误写法：

```cmake
cmake_minimum_required(VERSION 3.24)

project(alias_modify_wrong LANGUAGES CXX)

add_library(core STATIC
  src/core.cpp
)

add_library(project::core ALIAS core)

target_compile_options(project::core
  PRIVATE
    -Wall
)
```

正确写法：

```cmake
cmake_minimum_required(VERSION 3.24)

project(alias_modify_right LANGUAGES CXX)

add_library(core STATIC
  src/core.cpp
)

add_library(project::core ALIAS core)

target_compile_options(core
  PRIVATE
    "$<$<CXX_COMPILER_ID:GNU,Clang>:-Wall>"
)
```

### 7.2 OBJECT Library：复用目标文件，不单独打包成库

`OBJECT` 库会编译源码生成 `.o` / `.obj`，但不会自己归档成 `.a` 或链接成 `.so`。

```cmake
cmake_minimum_required(VERSION 3.24)

project(object_library_demo LANGUAGES CXX)

add_library(codec_objects OBJECT
  src/decoder.cpp
  src/encoder.cpp
)

target_include_directories(codec_objects
  PUBLIC
    "${CMAKE_CURRENT_SOURCE_DIR}/include"
)

target_compile_features(codec_objects
  PUBLIC
    cxx_std_20
)

add_library(codec_static STATIC
  $<TARGET_OBJECTS:codec_objects>
)

target_link_libraries(codec_static
  PUBLIC
    codec_objects
)

add_library(codec_shared SHARED
  $<TARGET_OBJECTS:codec_objects>
)

target_link_libraries(codec_shared
  PUBLIC
    codec_objects
)
```

底层含义：

```text
codec_objects:
  只负责编译 decoder.cpp / encoder.cpp。

$<TARGET_OBJECTS:codec_objects>:
  生成器表达式，代表 codec_objects 产生的所有目标文件。

codec_static / codec_shared:
  复用同一批目标文件，分别产出静态库和动态库。
```

注意：如果对象文件会进入动态库，通常要开启位置无关代码。

```cmake
cmake_minimum_required(VERSION 3.24)

project(object_pic_demo LANGUAGES CXX)

add_library(codec_objects OBJECT
  src/codec.cpp
)

set_target_properties(codec_objects
  PROPERTIES
    POSITION_INDEPENDENT_CODE ON
)

add_library(codec_shared SHARED
  $<TARGET_OBJECTS:codec_objects>
)
```

### 7.3 target_sources：把源文件声明拆回模块附近

对于大项目，根目录一次性列出所有源文件会很长。`target_sources()` 允许先创建 target，再在模块附近追加源文件。

```cmake
cmake_minimum_required(VERSION 3.24)

project(target_sources_demo LANGUAGES CXX)

add_library(engine STATIC)

target_sources(engine
  PRIVATE
    src/engine.cpp
    src/scheduler.cpp
)

target_include_directories(engine
  PUBLIC
    "${CMAKE_CURRENT_SOURCE_DIR}/include"
)

add_executable(run_engine
  tools/main.cpp
)

target_link_libraries(run_engine
  PRIVATE
    engine
)
```

在子目录里追加源文件：

```cmake
cmake_minimum_required(VERSION 3.24)

project(target_sources_subdir_demo LANGUAGES CXX)

add_library(engine STATIC)

add_subdirectory(src/runtime)
add_subdirectory(src/optimizer)

target_include_directories(engine
  PUBLIC
    "${CMAKE_CURRENT_SOURCE_DIR}/include"
)
```

`src/runtime/CMakeLists.txt`：

```cmake
target_sources(engine
  PRIVATE
    runtime.cpp
    task_queue.cpp
)
```

`src/optimizer/CMakeLists.txt`：

```cmake
target_sources(engine
  PRIVATE
    pass_manager.cpp
    constant_fold.cpp
)
```

关键点：

```text
target_sources() 仍然是显式列源文件。
它只是把声明位置拆到更接近代码的目录。
```

### 7.4 FILE_SET：把公共头文件纳入 target 模型

`FILE_SET HEADERS` 可以让公共头文件成为 target 的一部分，尤其适合安装导出。

```cmake
cmake_minimum_required(VERSION 3.24)

project(file_set_demo LANGUAGES CXX)

add_library(calc_core STATIC)

target_sources(calc_core
  PRIVATE
    src/calculator.cpp
  PUBLIC
    FILE_SET public_headers
    TYPE HEADERS
    BASE_DIRS include
    FILES
      include/calc/calculator.hpp
      include/calc/version.hpp
)

target_compile_features(calc_core
  PUBLIC
    cxx_std_20
)

add_executable(calc_cli
  tools/main.cpp
)

target_link_libraries(calc_cli
  PRIVATE
    calc_core
)
```

底层含义：

```text
FILE_SET public_headers:
  给 calc_core 声明一个头文件集合。

TYPE HEADERS:
  这个集合是公共头文件。

BASE_DIRS include:
  使用者看到的头文件根目录是 include。

FILES:
  明确列出属于这个集合的头文件。
```

### 7.5 目标属性排查：get_target_property

当传播关系很复杂时，可以直接读 target 属性。

```cmake
cmake_minimum_required(VERSION 3.24)

project(target_property_debug_demo LANGUAGES CXX)

add_library(core STATIC
  src/core.cpp
)

target_include_directories(core
  PUBLIC
    "${CMAKE_CURRENT_SOURCE_DIR}/include"
)

get_target_property(core_public_includes core INTERFACE_INCLUDE_DIRECTORIES)
get_target_property(core_private_includes core INCLUDE_DIRECTORIES)

message(STATUS "core public includes  = ${core_public_includes}")
message(STATUS "core private includes = ${core_private_includes}")
```

命令行排查：

```bash
cmake -S . -B build -G Ninja --trace-expand
cmake --build build --verbose
ninja -C build -t targets
ninja -C build -t graph app > graph.dot
```

这些命令分别对应：

```text
--trace-expand:
  看 CMake 配置阶段每条命令展开后的参数。

--verbose:
  看真实编译和链接命令。

ninja -t targets:
  看 Ninja 生成了哪些构建目标。

ninja -t graph:
  导出底层构建图。
```

## 第八章：安装、导出与让别人 find_package 你的库

只会在本仓库里 `target_link_libraries(app PRIVATE core)` 还不够。真正可复用的 CMake 库应该能被安装，并被另一个项目用 `find_package()` 找到。

### 8.1 安装一个库和它的公共头文件

目录结构：

```text
calc
├── CMakeLists.txt
├── cmake
│   └── calcConfig.cmake.in
├── include
│   └── calc
│       └── calculator.hpp
└── src
    └── calculator.cpp
```

库项目 `CMakeLists.txt`：

```cmake
cmake_minimum_required(VERSION 3.24)

project(calc
  VERSION 1.2.0
  LANGUAGES CXX
)

include(GNUInstallDirs)
include(CMakePackageConfigHelpers)

add_library(calc_core STATIC)
add_library(calc::core ALIAS calc_core)

target_sources(calc_core
  PRIVATE
    src/calculator.cpp
  PUBLIC
    FILE_SET public_headers
    TYPE HEADERS
    BASE_DIRS include
    FILES
      include/calc/calculator.hpp
)

target_compile_features(calc_core
  PUBLIC
    cxx_std_20
)

set_target_properties(calc_core
  PROPERTIES
    EXPORT_NAME core
    CXX_EXTENSIONS OFF
)

install(TARGETS calc_core
  EXPORT calcTargets
  FILE_SET public_headers
    DESTINATION "${CMAKE_INSTALL_INCLUDEDIR}"
  ARCHIVE
    DESTINATION "${CMAKE_INSTALL_LIBDIR}"
  LIBRARY
    DESTINATION "${CMAKE_INSTALL_LIBDIR}"
  RUNTIME
    DESTINATION "${CMAKE_INSTALL_BINDIR}"
)
```

底层含义：

```text
install(TARGETS calc_core ...):
  安装 calc_core 这个 target 的产物。

FILE_SET public_headers:
  安装 calc_core 声明的公共头文件集合。

EXPORT calcTargets:
  把 calc_core 写进一个可导出的 target 集合。
```

安装命令：

```bash
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release
cmake --build build
cmake --install build --prefix /tmp/calc-install
```

### 8.2 导出 CMake 包配置文件

继续扩展上面的 `CMakeLists.txt`：

```cmake
set(calc_config_install_dir "${CMAKE_INSTALL_LIBDIR}/cmake/calc")

configure_package_config_file(
  "${CMAKE_CURRENT_SOURCE_DIR}/cmake/calcConfig.cmake.in"
  "${CMAKE_CURRENT_BINARY_DIR}/calcConfig.cmake"
  INSTALL_DESTINATION "${calc_config_install_dir}"
)

write_basic_package_version_file(
  "${CMAKE_CURRENT_BINARY_DIR}/calcConfigVersion.cmake"
  VERSION "${PROJECT_VERSION}"
  COMPATIBILITY SameMajorVersion
)

install(EXPORT calcTargets
  FILE calcTargets.cmake
  NAMESPACE calc::
  DESTINATION "${calc_config_install_dir}"
)

install(FILES
  "${CMAKE_CURRENT_BINARY_DIR}/calcConfig.cmake"
  "${CMAKE_CURRENT_BINARY_DIR}/calcConfigVersion.cmake"
  DESTINATION "${calc_config_install_dir}"
)
```

`cmake/calcConfig.cmake.in`：

```cmake
@PACKAGE_INIT@

include("${CMAKE_CURRENT_LIST_DIR}/calcTargets.cmake")

check_required_components(calc)
```

安装后大致产物：

```text
/tmp/calc-install
├── include
│   └── calc
│       └── calculator.hpp
└── lib
    ├── libcalc_core.a
    └── cmake
        └── calc
            ├── calcConfig.cmake
            ├── calcConfigVersion.cmake
            └── calcTargets.cmake
```

另一个项目消费它：

```cmake
cmake_minimum_required(VERSION 3.24)

project(use_calc LANGUAGES CXX)

find_package(calc 1.2 CONFIG REQUIRED)

add_executable(app
  src/main.cpp
)

target_link_libraries(app
  PRIVATE
    calc::core
)
```

配置消费项目：

```bash
cmake -S . -B build -G Ninja -DCMAKE_PREFIX_PATH=/tmp/calc-install
cmake --build build
```

底层闭环：

```text
calc_core:
  本项目真实 target。

EXPORT_NAME core:
  导出后名字变成 calc::core。

calcTargets.cmake:
  记录 calc::core 的库文件位置、头文件 FILE_SET、使用要求。

find_package(calc CONFIG REQUIRED):
  加载 calcConfig.cmake，再加载 calcTargets.cmake。
```

### 8.3 BUILD_INTERFACE 与 INSTALL_INTERFACE

构建树和安装树的 include 路径不同，应该用生成器表达式分开。

```cmake
cmake_minimum_required(VERSION 3.24)

project(build_install_interface_demo LANGUAGES CXX)

include(GNUInstallDirs)

add_library(core STATIC
  src/core.cpp
)

target_include_directories(core
  PUBLIC
    "$<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/include>"
    "$<INSTALL_INTERFACE:${CMAKE_INSTALL_INCLUDEDIR}>"
)

install(TARGETS core
  EXPORT coreTargets
  ARCHIVE DESTINATION "${CMAKE_INSTALL_LIBDIR}"
)
```

含义：

```text
BUILD_INTERFACE:
  当前源码树里构建时使用。

INSTALL_INTERFACE:
  安装以后，被其它项目 find_package 使用。
```

### 8.4 configure_file：生成配置头文件

版本号、功能开关、平台信息可以生成到头文件里。

`include/project/config.hpp.in`：

```cpp
#pragma once

#define PROJECT_VERSION_MAJOR @PROJECT_VERSION_MAJOR@
#define PROJECT_VERSION_MINOR @PROJECT_VERSION_MINOR@
#define PROJECT_VERSION_PATCH @PROJECT_VERSION_PATCH@

#cmakedefine01 PROJECT_ENABLE_TRACE
```

`CMakeLists.txt`：

```cmake
cmake_minimum_required(VERSION 3.24)

project(config_header_demo
  VERSION 2.3.4
  LANGUAGES CXX
)

option(PROJECT_ENABLE_TRACE "Enable trace logging" OFF)

configure_file(
  "${CMAKE_CURRENT_SOURCE_DIR}/include/project/config.hpp.in"
  "${CMAKE_CURRENT_BINARY_DIR}/generated/project/config.hpp"
  @ONLY
)

add_library(core STATIC
  src/core.cpp
)

target_include_directories(core
  PUBLIC
    "${CMAKE_CURRENT_SOURCE_DIR}/include"
    "${CMAKE_CURRENT_BINARY_DIR}/generated"
)
```

生成结果：

```cpp
#pragma once

#define PROJECT_VERSION_MAJOR 2
#define PROJECT_VERSION_MINOR 3
#define PROJECT_VERSION_PATCH 4

#define PROJECT_ENABLE_TRACE 0
```

陷阱：生成头文件在 build 目录，不在 source 目录。

错误心智：

```text
源码 include/project/config.hpp.in 会被原地改成 config.hpp。
```

正确心智：

```text
configure_file(input output @ONLY)
  input 仍在源码目录。
  output 生成到构建目录。
  目标必须把构建目录加入自己的头文件使用要求。
```

## 第九章：工程化开关、测试与质量门禁

### 9.1 CMakePresets.json：固定团队构建入口

命令行参数太长时，把配置写进 `CMakePresets.json`。

```json
{
  "version": 5,
  "cmakeMinimumRequired": {
    "major": 3,
    "minor": 24,
    "patch": 0
  },
  "configurePresets": [
    {
      "name": "debug",
      "displayName": "Debug",
      "generator": "Ninja",
      "binaryDir": "${sourceDir}/build/debug",
      "cacheVariables": {
        "CMAKE_BUILD_TYPE": "Debug",
        "CMAKE_EXPORT_COMPILE_COMMANDS": "ON",
        "PROJECT_ENABLE_ASAN": "ON"
      }
    },
    {
      "name": "release",
      "displayName": "Release",
      "generator": "Ninja",
      "binaryDir": "${sourceDir}/build/release",
      "cacheVariables": {
        "CMAKE_BUILD_TYPE": "Release",
        "CMAKE_EXPORT_COMPILE_COMMANDS": "ON"
      }
    }
  ],
  "buildPresets": [
    {
      "name": "debug",
      "configurePreset": "debug"
    },
    {
      "name": "release",
      "configurePreset": "release"
    }
  ],
  "testPresets": [
    {
      "name": "debug",
      "configurePreset": "debug",
      "output": {
        "outputOnFailure": true
      }
    }
  ]
}
```

使用：

```bash
cmake --preset debug
cmake --build --preset debug
ctest --preset debug
```

底层含义：

```text
configurePreset:
  固定生成器、构建目录、cache 变量。

buildPreset:
  固定构建入口。

testPreset:
  固定测试入口。
```

### 9.2 option 与 Cache：给用户暴露开关

普通变量是脚本内部状态，Cache 变量是配置接口。

```cmake
cmake_minimum_required(VERSION 3.24)

project(cache_option_demo LANGUAGES CXX)

option(PROJECT_BUILD_TOOLS "Build command line tools" ON)
option(PROJECT_ENABLE_ASAN "Enable AddressSanitizer" OFF)

add_library(core STATIC
  src/core.cpp
)

if(PROJECT_BUILD_TOOLS)
  add_executable(tool
    tools/main.cpp
  )

  target_link_libraries(tool
    PRIVATE
      core
  )
endif()
```

用户覆盖：

```bash
cmake -S . -B build -G Ninja -DPROJECT_BUILD_TOOLS=OFF
```

枚举型 Cache 变量：

```cmake
cmake_minimum_required(VERSION 3.24)

project(cache_string_demo LANGUAGES CXX)

set(PROJECT_BACKEND "native" CACHE STRING "Backend implementation")
set_property(CACHE PROJECT_BACKEND
  PROPERTY
    STRINGS native cuda mock
)

if("${PROJECT_BACKEND}" STREQUAL "native")
  add_library(backend STATIC src/native_backend.cpp)
elseif("${PROJECT_BACKEND}" STREQUAL "cuda")
  add_library(backend STATIC src/cuda_backend.cpp)
elseif("${PROJECT_BACKEND}" STREQUAL "mock")
  add_library(backend STATIC src/mock_backend.cpp)
else()
  message(FATAL_ERROR "unknown PROJECT_BACKEND=${PROJECT_BACKEND}")
endif()
```

### 9.3 CTest：把测试也建模成目标

测试程序本身是 target，测试入口由 CTest 管。

```cmake
cmake_minimum_required(VERSION 3.24)

project(ctest_demo LANGUAGES CXX)

include(CTest)

add_library(calc_core STATIC
  src/calculator.cpp
)

target_include_directories(calc_core
  PUBLIC
    "${CMAKE_CURRENT_SOURCE_DIR}/include"
)

if(BUILD_TESTING)
  add_executable(calc_tests
    tests/calculator_tests.cpp
  )

  target_link_libraries(calc_tests
    PRIVATE
      calc_core
  )

  add_test(
    NAME calc.basic
    COMMAND calc_tests
  )
endif()
```

测试源码：

```cpp
// tests/calculator_tests.cpp
#include "calc/calculator.hpp"

int main() {
  return calc::add(20, 22) == 42 ? 0 : 1;
}
```

运行：

```bash
cmake -S . -B build -G Ninja -DBUILD_TESTING=ON
cmake --build build
ctest --test-dir build --output-on-failure
```

带参数和工作目录的测试：

```cmake
add_test(
  NAME cli.help
  COMMAND calc_cli --help
)

set_tests_properties(cli.help
  PROPERTIES
    WORKING_DIRECTORY "${CMAKE_CURRENT_BINARY_DIR}"
    PASS_REGULAR_EXPRESSION "usage"
)
```

### 9.4 Sanitizer：用 INTERFACE target 传播质量开关

Sanitizer 同时需要编译参数和链接参数，适合封装成 `INTERFACE` target。

```cmake
cmake_minimum_required(VERSION 3.24)

project(sanitizer_demo LANGUAGES CXX)

option(PROJECT_ENABLE_ASAN "Enable AddressSanitizer" OFF)

add_library(project_sanitizers INTERFACE)

if(PROJECT_ENABLE_ASAN)
  target_compile_options(project_sanitizers
    INTERFACE
      "$<$<CXX_COMPILER_ID:GNU,Clang>:-fsanitize=address;-fno-omit-frame-pointer>"
  )

  target_link_options(project_sanitizers
    INTERFACE
      "$<$<CXX_COMPILER_ID:GNU,Clang>:-fsanitize=address>"
  )
endif()

add_executable(app
  src/main.cpp
)

target_link_libraries(app
  PRIVATE
    project_sanitizers
)
```

底层含义：

```text
target_compile_options:
  影响编译 .cpp -> .o。

target_link_options:
  影响链接 .o -> executable/shared library。

project_sanitizers:
  不产生文件，只携带质量门禁参数。
```

### 9.5 LTO / IPO：用目标属性开启链接时优化

链接时优化是 target 属性，不应该粗暴塞进全局编译参数。

```cmake
cmake_minimum_required(VERSION 3.24)

project(ipo_demo LANGUAGES CXX)

include(CheckIPOSupported)

add_library(core STATIC
  src/core.cpp
)

add_executable(app
  src/main.cpp
)

target_link_libraries(app
  PRIVATE
    core
)

check_ipo_supported(RESULT ipo_supported OUTPUT ipo_error)

if(ipo_supported)
  set_property(TARGET core app
    PROPERTY
      INTERPROCEDURAL_OPTIMIZATION_RELEASE ON
  )
else()
  message(STATUS "IPO not supported: ${ipo_error}")
endif()
```

底层含义：

```text
INTERPROCEDURAL_OPTIMIZATION_RELEASE:
  只在 Release 配置打开 IPO/LTO。

CheckIPOSupported:
  先检测当前编译器、链接器、生成器组合是否支持。
```

### 9.6 预编译头：target_precompile_headers

预编译头适合放稳定、重型、到处使用的系统头或第三方头。

```cmake
cmake_minimum_required(VERSION 3.24)

project(pch_demo LANGUAGES CXX)

add_library(core STATIC
  src/core.cpp
  src/parser.cpp
)

target_precompile_headers(core
  PRIVATE
    include/project/pch.hpp
)

target_include_directories(core
  PUBLIC
    "${CMAKE_CURRENT_SOURCE_DIR}/include"
)
```

`include/project/pch.hpp`：

```cpp
#pragma once

#include <algorithm>
#include <memory>
#include <string>
#include <vector>
```

多个目标复用同一套 PCH：

```cmake
cmake_minimum_required(VERSION 3.24)

project(pch_reuse_demo LANGUAGES CXX)

add_library(core STATIC
  src/core.cpp
)

target_precompile_headers(core
  PRIVATE
    include/project/pch.hpp
)

add_executable(app
  src/main.cpp
)

target_link_libraries(app
  PRIVATE
    core
)

target_precompile_headers(app
  REUSE_FROM
    core
)
```

陷阱：PCH 不适合放频繁变化的项目内部头。

```text
适合：
  标准库头、稳定第三方库头、平台 SDK 头。

不适合：
  经常改的业务头、会引入大量宏污染的头、顺序敏感的头。
```

### 9.7 Unity Build：用目标属性合并编译单元

Unity Build 会把多个 `.cpp` 合并成更少的编译单元，常用于减少大型 C++ 项目的构建开销。

```cmake
cmake_minimum_required(VERSION 3.24)

project(unity_build_demo LANGUAGES CXX)

add_library(core STATIC
  src/a.cpp
  src/b.cpp
  src/c.cpp
  src/d.cpp
)

set_target_properties(core
  PROPERTIES
    UNITY_BUILD ON
    UNITY_BUILD_BATCH_SIZE 8
)
```

底层含义：

```text
UNITY_BUILD ON:
  CMake 生成额外的 unity 源文件，把多个 .cpp include 到一起编译。

UNITY_BUILD_BATCH_SIZE:
  每个 unity 源文件最多合并多少个源文件。
```

陷阱：Unity Build 会暴露 include 顺序、匿名命名空间、静态全局变量和宏污染问题。

```cmake
cmake_minimum_required(VERSION 3.24)

project(unity_build_selective_demo LANGUAGES CXX)

add_library(core STATIC
  src/stable_a.cpp
  src/stable_b.cpp
  src/problematic.cpp
)

set_target_properties(core
  PROPERTIES
    UNITY_BUILD ON
)

set_source_files_properties(src/problematic.cpp
  PROPERTIES
    SKIP_UNITY_BUILD_INCLUSION ON
)
```

判断标准：

```text
目标源码稳定、头文件卫生：
  可以尝试 UNITY_BUILD。

目标里有复杂宏、平台 include、顺序敏感代码：
  谨慎开启，必要时对单个源文件 SKIP_UNITY_BUILD_INCLUSION。
```

## 第十章：工具链、交叉编译与平台边界

### 10.1 Toolchain File：在 project 之前确定编译世界

交叉编译时，编译器、系统名、sysroot 必须在 `project()` 启用语言之前确定，所以要放进 toolchain file。

`cmake/toolchains/aarch64-linux-gnu.cmake`：

```cmake
set(CMAKE_SYSTEM_NAME Linux)
set(CMAKE_SYSTEM_PROCESSOR aarch64)

set(CMAKE_C_COMPILER aarch64-linux-gnu-gcc)
set(CMAKE_CXX_COMPILER aarch64-linux-gnu-g++)

set(CMAKE_SYSROOT /opt/aarch64-sysroot)

set(CMAKE_FIND_ROOT_PATH /opt/aarch64-sysroot)
set(CMAKE_FIND_ROOT_PATH_MODE_PROGRAM NEVER)
set(CMAKE_FIND_ROOT_PATH_MODE_LIBRARY ONLY)
set(CMAKE_FIND_ROOT_PATH_MODE_INCLUDE ONLY)
set(CMAKE_FIND_ROOT_PATH_MODE_PACKAGE ONLY)
```

项目 `CMakeLists.txt`：

```cmake
cmake_minimum_required(VERSION 3.24)

project(cross_compile_demo LANGUAGES CXX)

find_package(ZLIB REQUIRED)

add_executable(app
  src/main.cpp
)

target_link_libraries(app
  PRIVATE
    ZLIB::ZLIB
)
```

配置：

```bash
cmake -S . -B build-aarch64 -G Ninja \
  -DCMAKE_TOOLCHAIN_FILE=cmake/toolchains/aarch64-linux-gnu.cmake
```

底层含义：

```text
CMAKE_CXX_COMPILER:
  目标平台编译器。

CMAKE_SYSROOT:
  目标系统根目录。

CMAKE_FIND_ROOT_PATH_MODE_PACKAGE ONLY:
  find_package 优先在目标 sysroot 里找包，不误用宿主机库。
```

### 10.2 平台差异：用生成器表达式挂到 target

平台差异可以通过生成器表达式约束在目标属性里。

```cmake
cmake_minimum_required(VERSION 3.24)

project(platform_options_demo LANGUAGES CXX)

add_executable(app
  src/main.cpp
)

target_compile_definitions(app
  PRIVATE
    "$<$<PLATFORM_ID:Windows>:APP_PLATFORM_WINDOWS=1>"
    "$<$<PLATFORM_ID:Linux>:APP_PLATFORM_LINUX=1>"
    "$<$<PLATFORM_ID:Darwin>:APP_PLATFORM_MACOS=1>"
)

target_link_libraries(app
  PRIVATE
    "$<$<PLATFORM_ID:Linux>:dl>"
)
```

含义：

```text
Windows:
  app 编译时得到 APP_PLATFORM_WINDOWS=1。

Linux:
  app 编译时得到 APP_PLATFORM_LINUX=1，并链接 dl。

Darwin:
  app 编译时得到 APP_PLATFORM_MACOS=1。
```

## 速查：现代 CMake 判断表

头文件路径：

```cmake
target_include_directories(my_target
  PUBLIC
    "${CMAKE_CURRENT_SOURCE_DIR}/include"
)
```

链接依赖：

```cmake
target_link_libraries(my_app
  PRIVATE
    my_library
)
```

编译选项：

```cmake
target_compile_options(my_target
  PRIVATE
    "$<$<CXX_COMPILER_ID:GNU,Clang>:-Wall;-Wextra>"
)
```

编译宏：

```cmake
target_compile_definitions(my_target
  PUBLIC
    MYLIB_ENABLE_LOGGING=1
  PRIVATE
    MYLIB_BUILDING=1
)
```

链接选项：

```cmake
target_link_options(my_target
  PRIVATE
    "$<$<CXX_COMPILER_ID:GNU,Clang>:-fsanitize=address>"
)
```

公共使用要求：

```cmake
target_include_directories(my_library
  PUBLIC
    "${CMAKE_CURRENT_SOURCE_DIR}/include"
)
```

实现细节：

```cmake
target_link_libraries(my_library
  PRIVATE
    implementation_detail
)
```

纯传播目标：

```cmake
add_library(project_options INTERFACE)

target_compile_options(project_options
  INTERFACE
    "$<$<CONFIG:Debug>:-DDEBUG_BUILD>"
)
```

子目录模块化：

```cmake
add_subdirectory(src)
add_subdirectory(tools)
```

函数参数解析：

```cmake
cmake_parse_arguments(PARSE_ARGV 0 __
  "STATIC;SHARED"
  "NAME"
  "SOURCES;PUBLIC_DEPS;PRIVATE_DEPS"
)

if(__UNPARSED_ARGUMENTS)
  message(FATAL_ERROR "unknown arguments: ${__UNPARSED_ARGUMENTS}")
endif()
```

改最终产物名：

```cmake
set_target_properties(my_internal_target_name
  PROPERTIES
    OUTPUT_NAME "public_binary_name"
)
```

动态库版本：

```cmake
set_target_properties(my_shared_library
  PROPERTIES
    VERSION "${PROJECT_VERSION}"
    SOVERSION "${PROJECT_VERSION_MAJOR}"
)
```

运行时库路径：

```cmake
set_target_properties(my_app
  PROPERTIES
    BUILD_RPATH "$ORIGIN"
    INSTALL_RPATH "$ORIGIN/../lib"
)
```

查找并链接系统包：

```cmake
find_package(ZLIB REQUIRED)

target_link_libraries(my_app
  PRIVATE
    ZLIB::ZLIB
)
```

强制使用包配置文件：

```cmake
find_package(fmt CONFIG REQUIRED)

target_link_libraries(my_app
  PRIVATE
    fmt::fmt
)
```

可选依赖：

```cmake
find_package(fmt CONFIG QUIET)

if(fmt_FOUND)
  target_link_libraries(my_app
    PRIVATE
      fmt::fmt
  )
endif()
```

源码级依赖：

```cmake
include(FetchContent)

FetchContent_Declare(fmt
  GIT_REPOSITORY https://github.com/fmtlib/fmt.git
  GIT_TAG 10.2.1
)

FetchContent_MakeAvailable(fmt)
```

目标级顺序依赖：

```cmake
add_dependencies(my_app
  generate_assets
)
```

手动包装外部库：

```cmake
add_library(vendor::lib UNKNOWN IMPORTED)

set_target_properties(vendor::lib
  PROPERTIES
    IMPORTED_LOCATION "${VENDOR_LIBRARY}"
    INTERFACE_INCLUDE_DIRECTORIES "${VENDOR_INCLUDE_DIR}"
)
```

别名目标：

```cmake
add_library(project_core STATIC
  src/core.cpp
)

add_library(project::core ALIAS project_core)
```

追加源文件：

```cmake
target_sources(project_core
  PRIVATE
    src/runtime.cpp
    src/scheduler.cpp
)
```

公共头文件集合：

```cmake
target_sources(project_core
  PUBLIC
    FILE_SET public_headers
    TYPE HEADERS
    BASE_DIRS include
    FILES include/project/core.hpp
)
```

安装 target：

```cmake
include(GNUInstallDirs)

install(TARGETS project_core
  EXPORT projectTargets
  FILE_SET public_headers
    DESTINATION "${CMAKE_INSTALL_INCLUDEDIR}"
  ARCHIVE
    DESTINATION "${CMAKE_INSTALL_LIBDIR}"
)
```

导出包：

```cmake
install(EXPORT projectTargets
  FILE projectTargets.cmake
  NAMESPACE project::
  DESTINATION "${CMAKE_INSTALL_LIBDIR}/cmake/project"
)
```

配置头文件：

```cmake
configure_file(
  "${CMAKE_CURRENT_SOURCE_DIR}/include/project/config.hpp.in"
  "${CMAKE_CURRENT_BINARY_DIR}/generated/project/config.hpp"
  @ONLY
)
```

测试：

```cmake
include(CTest)

if(BUILD_TESTING)
  add_executable(core_tests
    tests/core_tests.cpp
  )

  target_link_libraries(core_tests
    PRIVATE
      project_core
  )

  add_test(
    NAME core.basic
    COMMAND core_tests
  )
endif()
```

Sanitizer：

```cmake
add_library(project_sanitizers INTERFACE)

target_compile_options(project_sanitizers
  INTERFACE
    "$<$<CXX_COMPILER_ID:GNU,Clang>:-fsanitize=address;-fno-omit-frame-pointer>"
)

target_link_options(project_sanitizers
  INTERFACE
    "$<$<CXX_COMPILER_ID:GNU,Clang>:-fsanitize=address>"
)
```

LTO / IPO：

```cmake
include(CheckIPOSupported)

check_ipo_supported(RESULT ipo_supported OUTPUT ipo_error)

if(ipo_supported)
  set_property(TARGET project_core
    PROPERTY
      INTERPROCEDURAL_OPTIMIZATION_RELEASE ON
  )
endif()
```

预编译头：

```cmake
target_precompile_headers(project_core
  PRIVATE
    include/project/pch.hpp
)
```

Unity Build：

```cmake
set_target_properties(project_core
  PROPERTIES
    UNITY_BUILD ON
    UNITY_BUILD_BATCH_SIZE 8
)
```

Preset 入口：

```bash
cmake --preset debug
cmake --build --preset debug
ctest --preset debug
```

最终心法：

```text
先问：这个配置属于哪个 target？
再问：它是当前 target 自己用，还是使用者也必须继承？

自己用：
  PRIVATE

自己用，使用者也要继承：
  PUBLIC

自己不用，只传给使用者：
  INTERFACE
```
