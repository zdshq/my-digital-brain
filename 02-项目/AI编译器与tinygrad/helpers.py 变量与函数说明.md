# tinygrad/helpers.py 变量与函数说明

  

本文详细解释 `tinygrad/helpers.py` 中的变量、函数与类，按功能分组，便于查阅与理解。

  

## 1) 基础类型与通用工具

  

- `T`, `U`:

- `TypeVar` 类型参数，用于类型注解与泛型函数。

- `prod(x)`:

- 对可迭代对象做乘积归约。注意：空序列返回 `1`（与 numpy 习惯一致）。

- `dedup(x)`:

- 列表去重，保留原顺序（借助 `dict.fromkeys`）。

- `argfix(*x)`:

- 兼容参数可能以单个 list/tuple 包裹的情况，解包后返回 tuple。

- `argsort(x)`:

- 返回按 `x` 中元素排序后的索引序列。

- `all_same(items)`:

- 判断序列内所有元素是否相等。

- `all_int(t)`:

- 类型守卫，判断序列内所有元素为 `int`。

- `flatten(l)`:

- 二层列表扁平化。

- `fully_flatten(l)`:

- 递归扁平化；如果是 0 维张量/数组，返回标量；避免处理字符串为迭代序列。

- `fromimport(mod, frm)`:

- 运行时从模块中导入指定符号。

- `partition(itr, fxn)`:

- 按谓词将迭代器分为两组（满足/不满足）。

- `unwrap(x)`:

- 断言 `x` 非 None 并返回本体。

- `get_single_element(x)`:

- 断言长度为 1 并返回唯一元素。

- `get_child(obj, key)`:

- 按点号路径访问嵌套字段，支持 dict、对象属性和数字索引。

  

## 2) 字符串与终端输出

  

- `colored(st, color, background=False)`:

- 轻量替代 `termcolor`，返回 ANSI 颜色字符串。

- `colorize_float(x)`:

- 根据范围为倍率值上色（绿/黄/红）。

- `time_to_str(t, w=8)`:

- 以 `s/ms/us` 自动选择单位并格式化时间。

- `ansistrip(s)` / `ansilen(s)`:

- 去除 ANSI 转义序列并计算可视长度。

- `word_wrap(x, wrap=80)`:

- 按可视长度对字符串换行，兼容包含 ANSI 颜色的文本。

- `to_function_name(s)`:

- 将任意字符串转成安全函数名（非字母数字转为十六进制编码）。

  

## 3) 数学与位操作

  

- `make_tuple(x, cnt)`:

- 将标量扩展为长度 `cnt` 的元组，或直接转成 tuple。

- `ceildiv(num, amt)`:

- 向上取整除法；对自定义 UOp 负数场景做安全处理。

- `round_up(num, amt)` / `round_down(num, amt)`:

- 按 `amt` 向上/向下取整。

- `next_power2(x)`:

- 返回 `x` 的下一个 2 次幂（含自身）。

- `cdiv(x, y)` / `cmod(x, y)`:

- C 风格除法与取模（向 0 取整）。

- `lo32(x)` / `hi32(x)` / `data64(data)` / `data64_le(data)`:

- 32/64 位拆分与组合辅助。

- `getbits(value, start, end)`:

- 按位截取 `[start, end]`（含端点）。

- `i2u(bits, value)`:

- 有符号到无符号转换（固定 bit 宽）。

- `polyN(x, p)`:

- 计算多项式 `p[0]*x**(N-1) + ... + p[-1]`。

  

## 4) 张量形状与步长相关

  

- `canonicalize_strides(shape, strides)`:

- 归一化步长：shape 为 1 的轴设为步长 0。

- `strides_for_shape(shape)`:

- 根据 shape 生成标准紧密布局的 strides。

- `get_contraction(old_shape, new_shape)`:

- 判断 `new_shape` 是否可由 `old_shape` 合并轴得到；返回需要合并的轴列表。

  

## 5) 环境与上下文管理

  

- `OSX`, `WIN`, `CI`, `ARCH_X86`:

- 运行时环境特征：是否 macOS、Windows、CI、x86 架构。

- Windows 颜色兼容：

- `if WIN: os.system("")` 触发控制台启用 ANSI 支持。

- `getenv(key, default=0)`:

- 读取环境变量并转换为与 default 相同的类型，带缓存。

- `temp(x, append_user=False)`:

- 生成临时目录下的路径字符串，支持加用户名后缀。

- `stderr_log(msg)`:

- 向 stderr 打印，不换行，立刻 flush。

- `Context`:

- 上下文管理器，用于临时修改 `ContextVar` 的值。

- `ContextVar`:

- 轻量的全局配置变量封装，支持比较与布尔运算。

  

### 常用 ContextVar 全局开关

  

这些变量都从环境变量读取，作为 tinygrad 的行为开关：

  

- 调试/优化：`DEBUG`, `NOOPT`, `TRANSCENDENTAL`, `NOLOCALS`, `FUSE_OPTIM`

- 运行方式：`JIT`, `JIT_BATCH_SIZE`, `BEAM`, `WINO`

- 设备/精度：`IMAGE`, `USE_TC`, `TC_SELECT`, `TC_OPT`, `AMX`, `ALLOW_TF32`

- 内存与缓存：`SPLIT_REDUCEOP`, `NO_MEMORY_PLANNER`, `LRU`, `CACHELEVEL`, `IGNORE_BEAM_CACHE`, `MAX_BUFFER_SIZE`, `CCACHE`

- 分布/通信：`RING`, `ALL2ALL`

- 诊断：`VIZ`, `PROFILE`, `SPEC`, `IGNORE_OOB`, `PCONTIG`, `DEBUG_RANGEIFY`, `DEVECTORIZE`, `VALIDATE_WITH_CPU`

- 编译器相关：`CPU_LLVM`, `CPU_LVP`, `AMD_LLVM`, `NV_PTX`, `CUDA_PTX`, `NV_NAK`, `QCOM_IR3`, `NULL_IR3`, `NULL_NAK`

- 编译器路径：`AMD_CC`, `CPU_CC`, `NV_CC`, `CUDA_CC`, `QCOM_CC`

- 设备限制：`ALLOW_DEVICE_USAGE`

- 其它：`EMULATE`, `CPU_COUNT`, `TUPLE_ORDER`, `DISABLE_FAST_IDIV`, `CORRECT_DIVMOD_FOLDING`

  

## 6) 元数据与全局计数器

  

- `Metadata`:

- 标识算子调用信息：`name`, `caller`, `backward`。

- `GlobalCounters`:

- 全局性能计数器：`global_ops`, `global_mem`, `time_sum_s`, `kernel_count`, `mem_used`。

- `reset()` 重置部分计数器。

  

## 7) 计时与 Profiling

  

- `Timing`:

- 上下文计时器，退出时打印耗时。

- `Profiling`:

- 基于 `cProfile` 的上下文 profiler；可以排序、采样与打印调用热点。

- `perf_counter_us()`:

- 返回微秒级高精度时间（`decimal.Decimal`）。

  

## 8) 调试与堆栈信息

  

- `lines(fn)`:

- 读取文件行缓存。

- `printable(loc)`:

- 给定 `(filename, lineno)` 返回源码行文本。

- `get_stacktrace(frm, max_frames=30)`:

- 从帧对象回溯调用栈，收集文件、行号、函数名与源码行。

- `TracingKey`:

- 可用于 trace 的键，包含 `display_name`, `keys`, `ret`, `tb`（可选堆栈）。

  

## 9) Profile 事件记录

  

- `ProfileEvent`:

- 事件基类。

- `ProfileRangeEvent`:

- 范围事件（开始/结束时间）。

- `ProfilePointEvent`:

- 点事件（时间戳）。

- `cpu_events`:

- CPU 侧 profile 事件列表。

- `cpu_profile(name, device="TINY", is_copy=False, display=True)`:

- 记录 CPU 的范围事件，若启用 `PROFILE` 则写入 `cpu_events`。

- `profile_marker(name, color="gray")`:

- 记录带颜色的标记事件。

- GC profiling:

- 通过 `DEBUG_GC` 与 `PROFILE` 选项记录 GC 时间段。

  

## 10) 磁盘缓存（SQLite）

  

- `cache_dir`:

- 缓存目录（`XDG_CACHE_HOME` 优先）。

- `CACHEDB`:

- 缓存数据库路径。

- `VERSION`:

- 缓存表版本号（用于 schema 变更）。

- `_db_connection` / `db_connection()`:

- 单例数据库连接，启用 WAL。

- `diskcache_clear()`:

- 清空缓存数据库。

- `diskcache_get(table, key)`:

- 读取缓存，key 支持 dict/str/int。

- `diskcache_put(table, key, val, prepickled=False)`:

- 写入缓存，支持自建表。

- `diskcache(func)`:

- 基于参数 hash 的缓存装饰器。

  

## 11) 下载与 HTTP 支持

  

- `_ensure_downloads_dir()`:

- tinybox 环境使用 `/raid/downloads`，否则使用 cache 目录。

- `fetch(url, name=None, subdir=None, gunzip=False, allow_caching=..., headers={})`:

- 下载文件并缓存，支持 gzip 解压流式读写。

- `TCPServerWithReuse`:

- 允许地址重用的 TCPServer。

- `HTTPRequestHandler`:

- 简化 JSON 返回与 SSE 流式输出。

  

## 12) 子进程与反汇编辅助

  

- `system(cmd, **kwargs)`:

- 执行命令并返回 stdout 内容，可选调试输出。

- `cpu_objdump(lib, objdump_tool='objdump')`:

- 将二进制写入临时文件并反汇编。

- `capstone_flatdump(lib)`:

- 使用 capstone 进行反汇编输出（按架构分支）。

- `wait_cond(cb, *args, value=True, timeout_ms=10000, msg="")`:

- 轮询等待条件成立，超时抛错。

  

## 13) ctypes 与内存视图

  

- `from_mv(mv, to_type=ctypes.c_char)`:

- 从 memoryview 转 ctypes array。

- `to_mv(ptr, sz)`:

- 指针转 memoryview。

- `mv_address(mv)`:

- 取 memoryview 的地址。

- `to_char_p_p(options, to_type=ctypes.c_char)`:

- 生成 `char**` 风格参数。

- `flat_mv(mv)`:

- 保证 memoryview 为字节扁平视图。

  

## 14) 轻量 tqdm

  

- `tqdm`:

- tinygrad 内部用的进度条实现，支持速率限制与 ANSI 绘制。

- `trange(n, **kwargs)`:

- 返回 `tqdm(range(n))`。

  

## 15) 其它杂项

  

- `disable_gc`:

- 上下文管理器，临时关闭 GC。

- `_serialize_code`, `_serialize_module`:

- 支持 `CodeType` 与 `ModuleType` 的 pickle。

- `count`:

- 轻量计数器，`__next__` 返回当前值并递增。