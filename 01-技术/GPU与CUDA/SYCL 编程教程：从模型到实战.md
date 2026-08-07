# SYCL 编程教程：从模型到实战

> 目标：用最少但完整的篇幅建立 SYCL 的正确心智模型。  
> 读完后应能看懂 SYCL 程序结构，写出基本 kernel，理解 buffer/accessor 与 USM 两套内存模型，并知道性能优化时该盯住哪些点。

---

## 1. SYCL 是什么

SYCL 是 Khronos 制定的、基于现代 C++ 的异构并行编程标准。它的目标是让你在同一个 C++ 源文件里同时写：

- Host code：运行在 CPU 上，负责调度、分配内存、提交任务。
- Device code：运行在 GPU/FPGA/其他加速器上，负责大规模并行计算。

一句话：

> SYCL 是“用 C++ 写跨设备并行程序”的标准接口。

它和 CUDA、OpenCL、DPC++ 的关系可以这样理解：

| 名称 | 定位 |
| --- | --- |
| CUDA | NVIDIA 的 GPU 编程生态和语言扩展，主要面向 NVIDIA GPU |
| OpenCL | 更底层的跨平台异构计算 API，C 风格接口较重 |
| SYCL | 更现代的 C++ 单源异构编程标准 |
| DPC++ | Intel oneAPI 对 SYCL 的实现和扩展，编译器常用 `icpx -fsycl` |

如果把 CUDA 里的 `nvcc` 看作“编译 host + device 代码的驱动”，那么在 oneAPI/DPC++ 里，类似角色通常是：

```bash
icpx -fsycl main.cpp -o main
```

旧资料里也常见：

```bash
dpcpp main.cpp -o main
```

但现在 Intel oneAPI 更常用 `icpx -fsycl`。

---

## 2. SYCL 程序的最小心智模型

一个 SYCL 程序通常长这样：

```text
Host 代码
  |
  | 创建 queue，选择设备
  v
提交 command group
  |
  | 在 command group 中描述 kernel 和数据需求
  v
SYCL runtime 建立依赖图
  |
  | 数据准备好后把 kernel 送到目标设备
  v
Device 并行执行 kernel
  |
  | 等待完成 / 拷贝结果 / host 读取
  v
Host 继续执行
```

关键对象：

| 对象 | 含义 |
| --- | --- |
| `sycl::device` | 一个可执行 kernel 的设备，例如 CPU、GPU |
| `sycl::context` | 一组设备及其相关资源的上下文 |
| `sycl::queue` | 向某个设备提交任务的队列 |
| `handler` | command group 的构建器，常写成 `sycl::handler& h` |
| command group | 一次提交中的 kernel、copy、依赖等描述 |
| kernel | 真正在设备上并行执行的函数对象或 lambda |
| `event` | 一个异步任务的句柄，可用于等待或建立显式依赖 |
| buffer/accessor | SYCL 的高级数据管理模型 |
| USM | Unified Shared Memory，基于指针的内存模型 |

最重要的思想：

> SYCL 不是你手动逐条命令阻塞执行，而是你提交任务和数据需求，runtime 根据依赖调度。

---

## 3. 环境与编译

### 3.1 Intel oneAPI/DPC++

单文件编译：

```bash
icpx -fsycl main.cpp -o main
./main
```

查看可见设备：

```bash
sycl-ls
```

常见目标：

```bash
# 默认 SYCL 目标
icpx -fsycl main.cpp -o main

# 指定优化
icpx -O2 -fsycl main.cpp -o main
```

### 3.2 CMake 最小写法

```cmake
cmake_minimum_required(VERSION 3.20)
project(sycl_demo LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

add_executable(sycl_demo main.cpp)
target_compile_options(sycl_demo PRIVATE -fsycl)
target_link_options(sycl_demo PRIVATE -fsycl)
```

构建：

```bash
cmake -S . -B build -DCMAKE_CXX_COMPILER=icpx
cmake --build build
./build/sycl_demo
```

---

## 4. 第一个 SYCL 程序

```cpp
#include <sycl/sycl.hpp>
#include <iostream>

int main() {
    sycl::queue q;

    std::cout << "Device: "
              << q.get_device().get_info<sycl::info::device::name>()
              << "\n";

    q.submit([&](sycl::handler& h) {
        h.single_task([=]() {
            // 这里运行在 device 上
        });
    }).wait();

    return 0;
}
```

这段代码做了几件事：

1. `sycl::queue q;`：选择一个默认设备并创建队列。
2. `q.submit(...)`：向队列提交一个 command group。
3. `h.single_task(...)`：提交一个只执行一次的 device kernel。
4. `.wait()`：host 等待这个任务完成。

真正做并行计算时，更常用 `parallel_for`。

---

## 5. 并行执行模型

### 5.1 `range` 与 `item`

最简单的并行方式是给出一个全局范围：

```cpp
h.parallel_for(sycl::range<1>(N), [=](sycl::item<1> it) {
    size_t i = it.get_id(0);
    // 第 i 个 work-item 负责第 i 个元素
});
```

这里：

- `range<1>(N)` 表示启动 `N` 个 work-item。
- 每个 work-item 执行同一份 lambda。
- `it.get_id(0)` 是当前 work-item 的全局编号。

二维、三维也类似：

```cpp
h.parallel_for(sycl::range<2>(M, N), [=](sycl::item<2> it) {
    size_t row = it.get_id(0);
    size_t col = it.get_id(1);
});
```

注意：`range<2>(M, N)` 的两个维度是 SYCL 的逻辑维度，不自动等价于 CUDA 的 `blockIdx.x/y`。你要自己定义它们和数据布局的对应关系。

### 5.2 `nd_range` 与 `nd_item`

如果需要显式控制 work-group 大小，使用 `nd_range`：

```cpp
constexpr size_t local_size = 256;
size_t global_size = ((N + local_size - 1) / local_size) * local_size;

h.parallel_for(
    sycl::nd_range<1>(
        sycl::range<1>(global_size),
        sycl::range<1>(local_size)
    ),
    [=](sycl::nd_item<1> it) {
        size_t i = it.get_global_id(0);
        size_t lid = it.get_local_id(0);
        size_t group = it.get_group(0);

        if (i < N) {
            // 真实计算
        }
    }
);
```

对应关系：

| SYCL | CUDA 类比 |
| --- | --- |
| work-item | thread |
| work-group | block |
| global id | blockIdx * blockDim + threadIdx |
| local id | threadIdx |
| local range | blockDim |
| group id | blockIdx |
| sub-group | warp/wavefront 的抽象近似 |

不要把 sub-group 简单等同于 NVIDIA warp。不同硬件上 sub-group 宽度可能不同，应通过查询或算法接口处理。

---

## 6. 内存模型一：buffer/accessor

buffer/accessor 是 SYCL 最“标准味”的数据管理方式。你创建 buffer，kernel 通过 accessor 访问它。runtime 会根据 accessor 的读写模式自动建立依赖和搬运数据。

### 6.1 向量加法：buffer 写法

```cpp
#include <sycl/sycl.hpp>
#include <iostream>
#include <vector>

int main() {
    constexpr size_t N = 1024;

    std::vector<float> a(N, 1.0f);
    std::vector<float> b(N, 2.0f);
    std::vector<float> c(N, 0.0f);

    sycl::queue q;

    {
        sycl::buffer<float, 1> A(a.data(), sycl::range<1>(N));
        sycl::buffer<float, 1> B(b.data(), sycl::range<1>(N));
        sycl::buffer<float, 1> C(c.data(), sycl::range<1>(N));

        q.submit([&](sycl::handler& h) {
            sycl::accessor accA(A, h, sycl::read_only);
            sycl::accessor accB(B, h, sycl::read_only);
            sycl::accessor accC(C, h, sycl::write_only, sycl::no_init);

            h.parallel_for(sycl::range<1>(N), [=](sycl::item<1> it) {
                size_t i = it.get_id(0);
                accC[i] = accA[i] + accB[i];
            });
        });
    } // buffer 析构时会等待相关任务完成，并把 C 拷回 c

    std::cout << c[0] << "\n"; // 3
}
```

这个写法的关键：

- `buffer` 表示一段受 SYCL runtime 管理的数据。
- `accessor` 声明 kernel 对数据的访问模式。
- `read_only`、`write_only`、`read_write` 会影响依赖分析。
- `no_init` 表示写之前不需要保留旧值，可避免无意义拷贝。
- buffer 作用域结束时，如果需要，会同步并把数据写回 host。

### 6.2 host 读取结果：`host_accessor`

如果不想靠 buffer 析构同步，也可以显式创建 host accessor：

```cpp
sycl::host_accessor hostC(C, sycl::read_only);
std::cout << hostC[0] << "\n";
```

创建 host accessor 会等待相关 device 写入完成，保证 host 读到正确数据。

### 6.3 buffer/accessor 的优点和缺点

优点：

- 数据依赖更安全，runtime 可自动排序。
- 不容易把 host 指针误传到 device。
- 适合教学、规范代码和复杂依赖图。

缺点：

- 和已有 C/C++ 指针代码集成时不够自然。
- buffer 生命周期和析构同步需要特别小心。
- 性能分析时，有时不如显式 USM 直观。

---

## 7. 内存模型二：USM

USM 是 Unified Shared Memory，提供类似普通指针的写法。它更接近 CUDA 程序员熟悉的风格。

SYCL 里常见三类 USM：

| 分配函数 | 位置与访问 |
| --- | --- |
| `malloc_device` | 设备内存，host 不能直接解引用 |
| `malloc_shared` | host 和 device 都能访问，最方便 |
| `malloc_host` | host 内存，但 device 可访问，具体性能依赖平台 |

### 7.1 向量加法：USM shared 写法

```cpp
#include <sycl/sycl.hpp>
#include <iostream>

int main() {
    constexpr size_t N = 1024;
    sycl::queue q;

    float* a = sycl::malloc_shared<float>(N, q);
    float* b = sycl::malloc_shared<float>(N, q);
    float* c = sycl::malloc_shared<float>(N, q);

    for (size_t i = 0; i < N; ++i) {
        a[i] = 1.0f;
        b[i] = 2.0f;
        c[i] = 0.0f;
    }

    q.parallel_for(sycl::range<1>(N), [=](sycl::item<1> it) {
        size_t i = it.get_id(0);
        c[i] = a[i] + b[i];
    }).wait();

    std::cout << c[0] << "\n";

    sycl::free(a, q);
    sycl::free(b, q);
    sycl::free(c, q);
}
```

优点是简单。缺点是 shared USM 的真实数据迁移和页迁移成本可能被隐藏起来，性能不一定最好。

### 7.2 USM device 写法

下面这个短例用 `in_order` 队列简化依赖表达：

```cpp
sycl::queue q{sycl::property::queue::in_order{}};

float* a = sycl::malloc_device<float>(N, q);
float* b = sycl::malloc_device<float>(N, q);
float* c = sycl::malloc_device<float>(N, q);

std::vector<float> ha(N, 1.0f), hb(N, 2.0f), hc(N);

q.memcpy(a, ha.data(), N * sizeof(float));
q.memcpy(b, hb.data(), N * sizeof(float));

q.parallel_for(sycl::range<1>(N), [=](sycl::item<1> it) {
    size_t i = it.get_id(0);
    c[i] = a[i] + b[i];
});

q.memcpy(hc.data(), c, N * sizeof(float)).wait_and_throw();

sycl::free(a, q);
sycl::free(b, q);
sycl::free(c, q);
```

如果使用普通 out-of-order 队列，应使用事件表达依赖：

```cpp
auto e1 = q.memcpy(a, ha.data(), N * sizeof(float));
auto e2 = q.memcpy(b, hb.data(), N * sizeof(float));

auto e3 = q.submit([&](sycl::handler& h) {
    h.depends_on(e1);
    h.depends_on(e2);

    h.parallel_for(sycl::range<1>(N), [=](sycl::item<1> it) {
        size_t i = it.get_id(0);
        c[i] = a[i] + b[i];
    });
});

auto e4 = q.submit([&](sycl::handler& h) {
    h.depends_on(e3);
    h.memcpy(hc.data(), c, N * sizeof(float));
});

e4.wait_and_throw();
```

### 7.3 buffer 与 USM 怎么选

| 场景 | 推荐 |
| --- | --- |
| 初学、希望 runtime 自动管理依赖 | buffer/accessor |
| 迁移 CUDA/C++ 指针代码 | USM |
| 复杂任务图，想用访问模式表达依赖 | buffer/accessor |
| 显式控制拷贝、调性能 | USM device |
| 快速验证算法 | USM shared |

工程里常见做法：核心性能路径用 USM device，外围或教学代码用 buffer/accessor。

---

## 8. 同步、依赖与异常

### 8.1 queue 默认不等于顺序执行

SYCL queue 可以根据数据依赖重排或并发执行任务。不要假设提交顺序必然等于执行完成顺序，除非：

- 使用 `property::queue::in_order` 创建顺序队列。
- 通过 accessor 形成数据依赖。
- 通过 `event` / `depends_on` 显式建立依赖。
- 调用了 `wait()` 或 `wait_and_throw()`。

顺序队列：

```cpp
sycl::queue q{sycl::property::queue::in_order{}};
```

### 8.2 event 显式依赖

```cpp
auto e1 = q.parallel_for(sycl::range<1>(N), [=](sycl::item<1> it) {
    // kernel 1
});

auto e2 = q.submit([&](sycl::handler& h) {
    h.depends_on(e1);

    h.parallel_for(sycl::range<1>(N), [=](sycl::item<1> it) {
        // kernel 2 等 kernel 1 完成
    });
});

e2.wait();
```

或者在 `submit` 里：

```cpp
q.submit([&](sycl::handler& h) {
    h.depends_on(e1);
    h.parallel_for(sycl::range<1>(N), [=](sycl::item<1> it) {
        // ...
    });
});
```

### 8.3 `wait()` 与 `wait_and_throw()`

```cpp
q.wait();
```

只等待完成。更推荐：

```cpp
q.wait_and_throw();
```

它会把异步异常重新抛到 host 端，调试时更可靠。

### 8.4 异步异常处理器

```cpp
auto async_handler = [](sycl::exception_list exceptions) {
    for (std::exception_ptr const& e : exceptions) {
        try {
            std::rethrow_exception(e);
        } catch (sycl::exception const& ex) {
            std::cerr << "SYCL async exception: " << ex.what() << "\n";
        }
    }
};

sycl::queue q{async_handler};
```

---

## 9. 局部内存与 work-group 协作

局部内存类似 CUDA shared memory：同一个 work-group 内共享，速度通常比全局内存快，但容量有限。

SYCL 2020 推荐用 `local_accessor`。

下面是一个简化版 block 内 reduction：

```cpp
constexpr size_t local_size = 256;
size_t global_size = ((N + local_size - 1) / local_size) * local_size;

sycl::buffer<float> input_buf(input.data(), sycl::range<1>(N));
sycl::buffer<float> partial_buf(partial.data(), sycl::range<1>(global_size / local_size));

q.submit([&](sycl::handler& h) {
    sycl::accessor in(input_buf, h, sycl::read_only);
    sycl::accessor out(partial_buf, h, sycl::write_only, sycl::no_init);
    sycl::local_accessor<float, 1> scratch(sycl::range<1>(local_size), h);

    h.parallel_for(
        sycl::nd_range<1>(
            sycl::range<1>(global_size),
            sycl::range<1>(local_size)
        ),
        [=](sycl::nd_item<1> it) {
            size_t gid = it.get_global_id(0);
            size_t lid = it.get_local_id(0);

            scratch[lid] = (gid < N) ? in[gid] : 0.0f;
            sycl::group_barrier(it.get_group());

            for (size_t stride = local_size / 2; stride > 0; stride /= 2) {
                if (lid < stride) {
                    scratch[lid] += scratch[lid + stride];
                }
                sycl::group_barrier(it.get_group());
            }

            if (lid == 0) {
                out[it.get_group(0)] = scratch[0];
            }
        }
    );
});
```

注意：

- 使用局部内存通常必须用 `nd_range`。
- work-group 内同步用 `sycl::group_barrier(it.get_group())`。
- barrier 必须被同一个 group 中所有相关 work-item 到达，否则可能死锁或未定义行为。
- 不同 work-group 之间不能用普通 barrier 同步，只能拆成多个 kernel 或使用全局原子等机制。

---

## 10. 原子操作

多个 work-item 同时写同一个地址时会发生数据竞争。需要使用原子操作。

```cpp
h.parallel_for(sycl::range<1>(N), [=](sycl::item<1> it) {
    size_t i = it.get_id(0);

    sycl::atomic_ref<
        int,
        sycl::memory_order::relaxed,
        sycl::memory_scope::device,
        sycl::access::address_space::global_space
    > ref(counter[0]);

    if (data[i] > 0) {
        ref.fetch_add(1);
    }
});
```

经验：

- 能用 reduction 就不要滥用全局 atomic。
- 大量 work-item 争抢同一个地址会很慢。
- 常见优化是先在 work-group 内归约，再让每个 group 做一次 atomic。

---

## 11. 常见并行模式

### 11.1 Map：一输入一输出

```cpp
out[i] = f(in[i]);
```

适合：

- 向量加法
- 图像逐像素处理
- 激活函数

SYCL 写法：

```cpp
q.parallel_for(sycl::range<1>(N), [=](sycl::item<1> it) {
    size_t i = it.get_id(0);
    out[i] = in[i] * 2.0f + 1.0f;
});
```

### 11.2 Stencil：邻域访问

```cpp
out[i] = in[i - 1] + in[i] + in[i + 1];
```

注意边界：

```cpp
q.parallel_for(sycl::range<1>(N), [=](sycl::item<1> it) {
    size_t i = it.get_id(0);
    if (i > 0 && i + 1 < N) {
        out[i] = in[i - 1] + in[i] + in[i + 1];
    }
});
```

### 11.3 Reduction：多输入一输出

入门可以自己写 work-group reduction。正式代码优先考虑 SYCL reduction 接口或库函数。

简化写法：

```cpp
q.submit([&](sycl::handler& h) {
    sycl::accessor in(input_buf, h, sycl::read_only);

    auto sum = sycl::reduction(result_buf, h, sycl::plus<>());

    h.parallel_for(sycl::range<1>(N), sum, [=](sycl::id<1> i, auto& acc) {
        acc += in[i];
    });
});
```

### 11.4 Tiling：分块复用数据

矩阵乘法、卷积、复杂 stencil 常用分块：

1. 一个 work-group 负责输出的一块区域。
2. 协作把输入 tile 载入 local memory。
3. barrier 等待全部载入。
4. 多次复用 tile 中的数据。
5. 写回全局内存。

这和 CUDA 里的 shared memory tiling 是同一类思想。

---

## 12. Kernel 代码限制与捕获规则

SYCL kernel 是 C++ lambda 或函数对象，但不是所有 host C++ 都能放进 kernel。

实践中要遵守：

- kernel 捕获通常使用 `[=]`，把需要的数据按值传入设备端。
- 不要在 kernel 里捕获普通 host 指针，除非它指向 USM 分配。
- 不要在 kernel 里使用 host-only API，例如文件 I/O、普通 `std::cout`、系统调用。
- 避免在 kernel 里使用复杂虚函数、异常、RTTI、动态分配等依赖实现支持的特性。
- 被传入 kernel 的对象应可被设备端复制和使用。
- lambda 内调用的函数也必须是 device 可编译的。

错误示例：

```cpp
std::vector<float> v(N);

q.parallel_for(sycl::range<1>(N), [=](sycl::item<1> it) {
    // 错：v.data() 是普通 host 内存，不是 USM，也不是 accessor。
    v[it.get_id(0)] = 1.0f;
});
```

正确做法：

- 用 `buffer/accessor` 包装 `std::vector`。
- 或者用 `malloc_shared` / `malloc_device` 分配 USM。

---

## 13. 设备选择

默认队列：

```cpp
sycl::queue q;
```

显式选择 GPU：

```cpp
sycl::queue q{sycl::gpu_selector_v};
```

显式选择 CPU：

```cpp
sycl::queue q{sycl::cpu_selector_v};
```

打印设备信息：

```cpp
auto dev = q.get_device();

std::cout << dev.get_info<sycl::info::device::name>() << "\n";
std::cout << dev.get_info<sycl::info::device::vendor>() << "\n";
std::cout << dev.get_info<sycl::info::device::max_compute_units>() << "\n";
std::cout << dev.get_info<sycl::info::device::local_mem_size>() << "\n";
```

检查 USM 能力：

```cpp
bool has_shared_usm =
    dev.get_info<sycl::info::device::usm_shared_allocations>();

bool has_device_usm =
    dev.get_info<sycl::info::device::usm_device_allocations>();
```

---

## 14. 性能优化要点

SYCL 的性能优化，本质仍然是 GPU/加速器性能优化。

### 14.1 减少 host-device 数据传输

慢的常常不是计算，而是数据搬运。

建议：

- 多个 kernel 尽量复用 device 上的数据。
- 避免每一步都拷回 host。
- USM shared 简单但可能隐藏迁移开销，性能关键路径优先测 USM device。

### 14.2 合并访存

让相邻 work-item 访问相邻内存：

```cpp
out[i] = in[i];
```

通常比下面这种跨步访问更友好：

```cpp
out[i] = in[i * stride];
```

二维矩阵中，一定要结合行主序/列主序设计 `row`、`col` 和 work-item id 的映射。

### 14.3 使用 local memory 提高数据复用

适合：

- 矩阵乘法
- stencil
- 卷积
- block 内 reduction

不适合：

- 每个元素只读一次、没有复用的数据。

local memory 不是越多越好。用太多会降低同时驻留的 work-group 数量。

### 14.4 合理选择 work-group 大小

常见起点：

```cpp
128
256
512
```

但最优值取决于：

- 硬件 wave/warp 大小
- 寄存器使用量
- local memory 使用量
- kernel 算术强度
- 访存模式

不要凭直觉定最终值，要 benchmark。

### 14.5 避免分支发散

同一个 sub-group 内 work-item 走不同分支，可能导致执行效率下降。

典型问题：

```cpp
if (data[i] > threshold) {
    heavy_path();
} else {
    light_path();
}
```

能否优化取决于算法。有时可以重排数据，有时只能接受。

### 14.6 减少全局 atomic

全局 atomic 正确但可能很慢。优先考虑：

1. work-item 私有累加。
2. work-group 内 local memory reduction。
3. 每个 work-group 写一个 partial result。
4. 第二个 kernel 做最终归约。

---

## 15. SYCL 与 CUDA 的概念映射

| CUDA | SYCL |
| --- | --- |
| `nvcc` | `icpx -fsycl` / 其他 SYCL 编译器 |
| `__global__` kernel | `parallel_for` lambda / function object |
| `cudaMalloc` | `sycl::malloc_device` |
| `cudaMallocManaged` | `sycl::malloc_shared` |
| `cudaMemcpy` | `queue.memcpy` |
| stream | queue |
| event | event |
| thread | work-item |
| block | work-group |
| grid | global range / nd_range |
| `threadIdx` | `get_local_id()` |
| `blockIdx` | `get_group()` |
| `blockDim` | `get_local_range()` |
| `__shared__` | `local_accessor` |
| `__syncthreads()` | `group_barrier()` |
| warp | sub-group |

注意：这是帮助迁移的类比，不是语义完全等价。SYCL 的 queue、依赖图、buffer/accessor 模型比 CUDA stream 的抽象更高。

---

## 16. 常见错误清单

### 16.1 忘记等待异步任务

错误：

```cpp
q.parallel_for(...);
std::cout << result[0] << "\n";
```

正确：

```cpp
q.parallel_for(...).wait();
std::cout << result[0] << "\n";
```

更推荐调试时：

```cpp
q.wait_and_throw();
```

### 16.2 把普通 host 指针传进 kernel

普通 `new`、`malloc`、`std::vector::data()` 得到的是 host 内存。device 不能随便解引用。

用：

- buffer/accessor
- `malloc_shared`
- `malloc_device` + `memcpy`

### 16.3 误以为 queue 总是顺序执行

需要顺序就使用：

```cpp
sycl::queue q{sycl::property::queue::in_order{}};
```

或显式使用 event 依赖。

### 16.4 buffer 生命周期过长或过短

buffer 析构可能触发同步和 copy back。如果把 buffer 放在很大的作用域里，host 可能迟迟看不到结果；如果反复创建销毁 buffer，也可能引入大量隐式同步。

### 16.5 barrier 放在条件分支里

危险：

```cpp
if (lid < 128) {
    sycl::group_barrier(it.get_group());
}
```

同一 group 内不是所有 work-item 都到达 barrier，可能出问题。

正确思路：

```cpp
if (lid < 128) {
    // 做部分工作
}
sycl::group_barrier(it.get_group());
```

---

## 17. 一个完整模板

这个模板适合做新实验：

```cpp
#include <sycl/sycl.hpp>
#include <iostream>
#include <vector>

int main() {
    constexpr size_t N = 1 << 20;

    auto async_handler = [](sycl::exception_list exceptions) {
        for (auto const& e : exceptions) {
            try {
                std::rethrow_exception(e);
            } catch (sycl::exception const& ex) {
                std::cerr << "SYCL async exception: " << ex.what() << "\n";
            }
        }
    };

    sycl::queue q{sycl::gpu_selector_v, async_handler};

    std::cout << "Device: "
              << q.get_device().get_info<sycl::info::device::name>()
              << "\n";

    float* x = sycl::malloc_device<float>(N, q);
    float* y = sycl::malloc_device<float>(N, q);
    float* z = sycl::malloc_device<float>(N, q);

    std::vector<float> hx(N, 1.0f), hy(N, 2.0f), hz(N);

    auto ex = q.memcpy(x, hx.data(), N * sizeof(float));
    auto ey = q.memcpy(y, hy.data(), N * sizeof(float));

    auto ek = q.submit([&](sycl::handler& h) {
        h.depends_on(ex);
        h.depends_on(ey);

        h.parallel_for(sycl::range<1>(N), [=](sycl::item<1> it) {
            size_t i = it.get_id(0);
            z[i] = x[i] + y[i];
        });
    });

    auto ez = q.submit([&](sycl::handler& h) {
        h.depends_on(ek);
        h.memcpy(hz.data(), z, N * sizeof(float));
    });

    ez.wait_and_throw();

    std::cout << hz[0] << "\n";

    sycl::free(x, q);
    sycl::free(y, q);
    sycl::free(z, q);

    return 0;
}
```

编译：

```bash
icpx -O2 -fsycl main.cpp -o main
```

---

## 18. 学习路线

建议按这个顺序学：

1. 写熟 `queue + parallel_for + range`。
2. 分别用 buffer/accessor 和 USM 写向量加法。
3. 搞清楚 queue、event、wait、in_order 的区别。
4. 学 `nd_range`，理解 global id、local id、group id。
5. 用 `local_accessor + group_barrier` 写 reduction。
6. 写二维矩阵访问，练习内存连续性和边界判断。
7. 学 SYCL reduction、sub-group、atomic。
8. 开始 profiling 和调 work-group size。
9. 再考虑跨后端、CUDA/HIP 迁移、性能可移植性。

---

## 19. 核心结论

SYCL 的核心可以压缩成四句话：

1. Host 通过 `queue` 向 device 提交工作。
2. Device 通过 `parallel_for` 启动大量 work-item。
3. 数据要么走 buffer/accessor，让 runtime 管依赖；要么走 USM，用指针显式管理。
4. 性能优化仍然围绕访存、并行粒度、局部复用、同步和原子开销展开。

如果你已经懂 CUDA，那么 SYCL 最需要重新适应的是：

- queue 不只是 CUDA stream 的一比一复制。
- buffer/accessor 会隐式建立依赖和同步。
- USM 更像 CUDA 指针风格，但仍受 SYCL queue/context 管理。
- sub-group 是可移植抽象，不应死写成某个固定 warp 宽度。

---

## 20. 参考资料

- Khronos SYCL 官方页面：<https://www.khronos.org/sycl/>
- SYCL 2020 Specification：<https://registry.khronos.org/SYCL/specs/sycl-2020/html/sycl-2020.html>
- Intel oneAPI 编译器调用说明：<https://www.intel.com/content/www/us/en/docs/dpcpp-cpp-compiler/developer-guide-reference/2025-0/invoke-the-compiler.html>
- Intel oneAPI DPC++ Compiler 文档：<https://intel.github.io/llvm/>
- AdaptiveCpp 文档：<https://adaptivecpp.github.io/AdaptiveCpp/>
