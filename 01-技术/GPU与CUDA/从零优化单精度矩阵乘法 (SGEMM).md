


这里为你提取并整理了 Simon Boehm 教程中**从零优化单精度矩阵乘法 (SGEMM)** 的核心演进代码。

> **背景说明**：为了符合大多数人的直觉，下面的代码采用**行主序（Row-Major）**的内存布局（即 `A[row * K + col]`）。
> 在标准的 CUDA 编程模型中，线程束（Warp）由 32 个连续的线程（`threadIdx.x` 连续）组成。优化的核心就是**如何围绕 Warp 的行为特点来设计内存访问和计算**。

以下是文章中前 6 个最核心的 Kernel 及其详细的中文注释分析：

---

### Kernel 1: 朴素实现 (Naive Implementation)
这是最符合人类直觉的写法：每个 GPU 线程负责计算结果矩阵 `C` 中的一个元素。

```cpp
// Kernel 1: 朴素的矩阵乘法
// M, N, K 分别为矩阵维度: A(M x K), B(K x N), C(M x N)
__global__ void sgemm_naive(int M, int N, int K, float alpha, const float *A, const float *B, float beta, float *C) {
    // 习惯性地将 x 映射为行，y 映射为列（这在行主序下会导致严重的性能问题）
    const uint x = blockIdx.x * blockDim.x + threadIdx.x; // 代表行号 row
    const uint y = blockIdx.y * blockDim.y + threadIdx.y; // 代表列号 col

    // 边界检查
    if (x < M && y < N) {
        float tmp = 0.0;
        // 遍历 A 的第 x 行和 B 的第 y 列进行点积
        for (int i = 0; i < K; ++i) {
            // A[x * K + i]: 同一个 Warp 内（threadIdx.x 变化），x 会变化，导致跳跃式访问全局内存
            // B[i * N + y]: 同样会导致非连续访问
            tmp += A[x * K + i] * B[i * N + y];
        }
        // 写回结果矩阵
        C[x * N + y] = alpha * tmp + beta * C[x * N + y];
    }
}
```
**问题**：同一个 Warp 中的 32 个线程的 `threadIdx.x` 是连续的。如果把 `threadIdx.x` 映射为矩阵的**行**（在行主序下，同一列的不同行在内存中是不连续的），会导致极其严重的**非合并内存访问（Uncoalesced Memory Access）**，拖慢几倍的速度。

---

### Kernel 2: 全局内存合并 (Global Memory Coalescing)
这是优化的第一步，仅仅是对调了 `x` 和 `y` 对行/列的映射关系。

```cpp
__global__ void sgemm_global_mem_coalesce(int M, int N, int K, float alpha, const float *A, const float *B, float beta, float *C) {
    // 【核心改动】：让 x (threadIdx.x) 映射为列 col，y (threadIdx.y) 映射为行 row
    const uint col = blockIdx.x * blockDim.x + threadIdx.x; 
    const uint row = blockIdx.y * blockDim.y + threadIdx.y;

    if (row < M && col < N) {
        float tmp = 0.0;
        for (int i = 0; i < K; ++i) {
            // 此时对于 B 矩阵：B[i * N + col]
            // 同一个 Warp 内，i 固定，col 是连续的 -> 完美的 128 bytes 合并访存！
            // 此时对于 A 矩阵：A[row * K + i]
            // 同一个 Warp 内，row 是一样的，i 是一样的 -> GPU 触发广播机制 (Broadcast)！
            tmp += A[row * K + i] * B[i * N + col];
        }
        // 对于 C 的写回同样是合并的
        C[row * N + col] = alpha * tmp + beta * C[row * N + col];
    }
}
```
**提升**：仅仅对调了一行代码，内存读取吞吐量大幅上升，性能通常能获得 **10倍左右** 的提升。

---

### Kernel 3: 共享内存分块 (Shared Memory Cache-Blocking / Tiling)
全局内存太慢了。既然同一个 Block 内的线程会重复用到 A 的局部数据和 B 的局部数据，不如提前把它们搬到高速的**共享内存 (Shared Memory)** 里。

```cpp
// 假设 BLOCKSIZE 为 32
template <const int BLOCKSIZE>
__global__ void sgemm_shared_mem_block(int M, int N, int K, float alpha, const float *A, const float *B, float beta, float *C) {
    const uint row = blockIdx.y * BLOCKSIZE + threadIdx.y;
    const uint col = blockIdx.x * BLOCKSIZE + threadIdx.x;

    // 声明共享内存（分配在每个 SM 上的 L1 级别极速缓存）
    __shared__ float As[BLOCKSIZE][BLOCKSIZE];
    __shared__ float Bs[BLOCKSIZE][BLOCKSIZE];

    float tmp = 0.0;

    // 按照分块（Tile）在 K 维度上滑动
    for (int bkIdx = 0; bkIdx < K; bkIdx += BLOCKSIZE) {
        // 1. 协作加载 (Collaborative Loading)：整个 Block 的线程一起把 A 和 B 的一小块搬进共享内存
        As[threadIdx.y][threadIdx.x] = A[row * K + bkIdx + threadIdx.x];
        Bs[threadIdx.y][threadIdx.x] = B[(bkIdx + threadIdx.y) * N + col];
        
        // 【关键】：必须同步！等待所有线程都搬运完毕，防止有人先算有人没搬完
        __syncthreads(); 

        // 2. 从极速的共享内存中读取数据进行矩阵乘积计算
        for (int dotIdx = 0; dotIdx < BLOCKSIZE; ++dotIdx) {
            tmp += As[threadIdx.y][dotIdx] * Bs[dotIdx][threadIdx.x];
        }
        
        // 【关键】：必须同步！确保下一轮滑动覆盖 As 和 Bs 前，所有线程都算完了当前的块
        __syncthreads();
    }

    if (row < M && col < N) {
        C[row * N + col] = alpha * tmp + beta * C[row * N + col];
    }
}
```

---

### Kernel 4: 一维寄存器分块 (1D Blocktiling / Thread Coarsening)
共享内存虽然快，但仍然有延迟。比共享内存更快的是**寄存器 (Registers)**。在这个版本中，我们让**每个线程计算多个元素**（比如 8 个），把局部结果存在寄存器里，进一步压榨算术强度（Arithmetic Intensity）。

```cpp
// 假设每个 Block 处理 BMxBN 的数据块，每个线程处理 TM 个元素
template <const int BM, const int BN, const int BK, const int TM>
__global__ void sgemm_1D_blocktiling(int M, int N, int K, float alpha, const float *A, const float *B, float beta, float *C) {
    // 注意：这里的 col 的计算方式改变了，因为每个线程现在要负责计算 TM 个列元素
    const uint row = blockIdx.y * BM + threadIdx.y;
    const uint col = blockIdx.x * BN + threadIdx.x * TM; 

    __shared__ float As[BM][BK];
    __shared__ float Bs[BK][BN];

    // 分配在寄存器中的数组，用于保存当前线程负责计算的 TM 个 C 矩阵元素的结果
    // 寄存器是 GPU 上访问延迟最低（接近 0 周期）的存储器！
    float threadResults[TM] = {0.0};

    for (int bkIdx = 0; bkIdx < K; bkIdx += BK) {
        // 将全局内存数据载入共享内存 (省略部分协作加载和边界判断逻辑以突出核心...)
        As[threadIdx.y][threadIdx.x] = A[row * K + bkIdx + threadIdx.x];
        // ... (对 B 也做同样操作)
        __syncthreads();

        for (int dotIdx = 0; dotIdx < BK; ++dotIdx) {
            // A 的元素在寄存器中复用 TM 次！
            float tmpA = As[threadIdx.y][dotIdx]; 
            for (int resIdx = 0; resIdx < TM; ++resIdx) {
                // 每个线程累加它负责的 TM 个结果
                threadResults[resIdx] += tmpA * Bs[dotIdx][threadIdx.x * TM + resIdx];
            }
        }
        __syncthreads();
    }

    // 将寄存器中累加好的结果写回 C 矩阵
    for (int resIdx = 0; resIdx < TM; ++resIdx) {
        C[row * N + col + resIdx] = alpha * threadResults[resIdx] + beta * C[row * N + col + resIdx];
    }
}
```

---

### Kernel 5: 二维寄存器分块 (2D Blocktiling)
如果 1D 寄存器复用能带来提升，2D 当然更好！让每个线程计算一个 `TM x TN`（比如 8x8 = 64个元素）的小方块。这也是 cuBLAS 最底层的核心逻辑：寄存器中缓存了 A 的一列（存于 `regM`）和 B 的一行（存于 `regN`），然后做外积。

```cpp
// 假设每个线程处理 TM x TN 个元素 (例如 8x8=64)
template <const int BM, const int BN, const int BK, const int TM, const int TN>
__global__ void sgemm_2D_blocktiling(int M, int N, int K, float alpha, const float *A, const float *B, float beta, float *C) {
    const uint cRow = blockIdx.y * BM + threadIdx.y * TM;
    const uint cCol = blockIdx.x * BN + threadIdx.x * TN;

    __shared__ float As[BM][BK];
    __shared__ float Bs[BK][BN];

    // 在寄存器中分配二维累加器阵列 (通常会被编译器完全展平，映射到 64 个真实的硬件寄存器)
    float threadResults[TM * TN] = {0.0};
    
    // 用于缓存共享内存中读取出的一小片 A 和 B
    float regM[TM] = {0.0};
    float regN[TN] = {0.0};

    for (int bkIdx = 0; bkIdx < K; bkIdx += BK) {
        // ... 协作搬运数据到 As 和 Bs ...
        __syncthreads();

        for (int dotIdx = 0; dotIdx < BK; ++dotIdx) {
            // 1. 将 A 和 B 的数据从共享内存(SMEM)搬到寄存器(Registers)
            for (int i = 0; i < TM; ++i) regM[i] = As[threadIdx.y * TM + i][dotIdx];
            for (int i = 0; i < TN; ++i) regN[i] = Bs[dotIdx][threadIdx.x * TN + i];

            // 2. 在寄存器内部执行外积计算 (极高的算术强度，几乎不访问内存！)
            for (int resIdxM = 0; resIdxM < TM; ++resIdxM) {
                for (int resIdxN = 0; resIdxN < TN; ++resIdxN) {
                    // C 的一个 8x8 局部块被疯狂复用
                    threadResults[resIdxM * TN + resIdxN] += regM[resIdxM] * regN[resIdxN];
                }
            }
        }
        __syncthreads();
    }

    // 写回这 TM * TN 个结果到 C ...
}
```

---

### Kernel 6: 向量化访存 (Vectorized Memory Accesses)
现在我们的“计算”已经很快了，瓶颈回到了**“把数据从全局内存搬到共享内存”**的指令开销上。在这个 Kernel 中，作者使用了 CUDA 的原生内置向量类型 `float4`。

```cpp
__global__ void sgemm_vectorize(...) {
    // ... 前置索引计算逻辑 ...

    // 将指针强制转换为 float4*。一个 float4 包含 4 个 32-bit 的 float（即 128 bit）
    // 现代 GPU 处理一条 128 bit 的读取指令，比处理 4 条 32 bit 的指令效率高得多！
    const float4* A_vec = reinterpret_cast<const float4*>(A);
    const float4* B_vec = reinterpret_cast<const float4*>(B);

    // 对于共享内存同样需要使用 128位 宽度的指令进行写入
    // 这种操作极大地减少了 Load/Store 指令的数量 (Instruction Overhead)

    for (int bkIdx = 0; bkIdx < K; bkIdx += BK) {
        // 核心改变：以前我们需要一个线程循环搬运，现在直接用 float4 搬运
        // 假设原本需要搬运 4 个连续的 float
        float4 tmpA = A_vec[ (row * K + bkIdx + threadIdx.x) / 4 ]; 
        
        // 写进共享内存也需要注意强制类型转换和字节对齐
        As_vec[...] = tmpA;
        
        __syncthreads();
        // ... 后续 2D 寄存器分块计算完全相同 ...
    }
}
```

### 总结
1. **Kernel 1 -> 2** 解决了全局内存读写的合并问题（让总线单次吞吐拉满）。
2. **Kernel 2 -> 3** 引入了 L1 级的软件缓存（共享内存），降低了全局内存被重复访问的压力。
3. **Kernel 3 -> 4 -> 5** 将“局部性”卷到了极致，利用极速的“寄存器阵列”缓存计算中间量，实现了真正意义上的 **Compute-bound（计算受限）** 而非 **Memory-bound（访存受限）**。
4. **Kernel 6** 通过指令级别的压缩（`float4` 向量化读取），将带宽利用率压榨到硬件的极限。

这几步走完后，SGEMM 算子就能从原本仅有几百 GFLOPs 的玩具，变成高达两万 GFLOPs（逼近 cuBLAS 官方库）的工业级代码了。