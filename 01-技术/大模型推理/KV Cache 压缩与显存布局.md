---
status: compiled
type: concept
created: 2026-06-23
updated: 2026-06-23
source_count: 5
confidence: medium
tags:
  - kb
  - llm-inference
  - kv-cache
  - attention
---

# KV Cache 压缩与显存布局

一句话定位：KV Cache 优化不是单纯“把缓存变小”，而是在模型架构、数值表示、token 选择、显存布局、metadata 和 attention kernel 之间做联合设计。

## 核心结论

- [[KV Cache]] 的主要压力来自自回归解码：每生成一个 token，都要读取历史 token 在每层的 Key/Value；长上下文和高并发会把推理变成显存带宽与容量问题。
- [[PagedAttention]] 解决的是“怎么存放 KV Cache”：用分页/块表把逻辑 token 块映射到非连续物理显存，减少碎片和重复缓存。
- [[GQA]]、[[MLA]]、[[CLA]] 解决的是“从源头少生成或少保存 KV”：分别压缩 head 维度、特征维度和层维度。
- 量化和 token eviction 属于事后压缩：前者降低数值位宽，后者丢弃或不再关注低价值 token。
- 真正落地时，压缩格式必须和 layout、metadata、attention kernel 一起设计，否则可能“显存省了，但 GPU 读数更慢”。

## 基本概念

### KV Cache

在 Decoder-only Transformer 的自回归推理中，历史 token 的 Key 和 Value 会被缓存起来，避免每一步重新计算。粗略看，传统 MHA 的 KV Cache 规模与以下因素成正比：

```text
layers × seq_len × 2(K,V) × kv_heads × head_dim × dtype_bytes
```

所以优化方向可以分别压缩：层数、序列长度、K/V 数量、head 数、head 维度、数值位宽，或者提高显存利用率。

### Paged layout 与 metadata

Paged layout 是把 KV Cache 切成固定大小 block/page，而不是要求每条序列在显存里连续存放。

常见 metadata 包括：

| metadata | 作用 |
| --- | --- |
| block table | 记录逻辑块到物理块的映射，类似页表 |
| sequence length / context length | 判断当前请求用了多少 token、是否需要新块 |
| free list / bitmap | 记录哪些物理 block 空闲 |
| reference count | prefix caching 或共享前缀时记录 block 被多少请求引用 |
| scale / zero-point | 量化 KV Cache 时用于反量化 |

## KV Cache 压缩方法全景

### 1. 架构级：从源头少生成 KV

| 方法 | 压缩维度 | 机制 | 代价 |
| --- | --- | --- | --- |
| MQA | head | 所有 Query heads 共享 1 组 KV heads | KV 最小，但质量更容易下降 |
| GQA | head | 多个 Query heads 分组共享较少 KV heads | 当前主流折中，速度接近 MQA，质量接近 MHA |
| MLA | feature | 把 K/V 联合压缩成低维 latent vector，推理时重构 | 需要模型架构配合；RoPE 需要解耦处理 |
| CLA | layer | 相邻层共享 KV heads / KV Cache | 压缩层维度，依赖层间冗余 |
| SSM / RNN-like | attention state | 用状态空间或循环状态替代完整 KV Cache | 架构路线不同，不是传统 attention cache |

### 2. 数值级：降低每个 KV 元素的位宽

量化把 BF16/FP16 KV Cache 变成 INT8、INT4、INT2 等低比特表示。典型实现会保存：

```text
quantized_value + scale + zero_point
```

其中：

- `scale`：一个整数步长对应多少真实浮点值。
- `zero_point`：真实浮点 0 映射到整数域中的哪个整数；非对称量化中常用。
- 反量化公式：`x ≈ (q - zero_point) × scale`。

KV Cache 量化的难点是 K 和 V 的分布不同，长上下文中误差会累积；因此 KIVI、KVQuant 这类方法会采用 per-channel / per-token 等更细粒度策略。

### 3. Token 级：只保留重要历史

Token eviction / token selection 不改变模型权重，而是在推理时少存或少读一部分历史 token 的 KV。

| 方法族 | 核心想法 |
| --- | --- |
| Sliding window | 只保留最近窗口内 token |
| StreamingLLM | 保留 attention sink + 最近窗口 |
| H2O | 保留 attention score 累积较高的 heavy hitters |
| SnapKV / PyramidKV | 在 prefill 或分层预算中选择更重要的 KV |

适用场景：长文本持续生成、流式对话、显存紧张但可接受少量精度风险。

### 4. 系统级：不改变语义数据，提升显存利用率

| 方法 | 解决问题 |
| --- | --- |
| PagedAttention | 减少 KV Cache 内外部碎片，支持非连续存储 |
| Prefix caching / RadixAttention | 多请求共享相同前缀的 KV Cache |
| Chunked prefill | 降低长 prompt prefill 的显存峰值和调度阻塞 |
| Offloading | 把冷 KV 放到 CPU/SSD，需要时取回 |

系统级方法通常不直接“压缩”数学内容，但能显著降低有效显存占用、提高 batch size 和吞吐。

## GQA 是怎么共享 KV 的

GQA 的共享不是运行时“魔法复制”，而是在模型结构上让 `W_k`、`W_v` 只输出较少 KV heads。

例子：`num_q_heads = 32`，`num_kv_heads = 8`。

```text
Q: [Q0 Q1 Q2 Q3] [Q4 Q5 Q6 Q7] ...
K: [   K0        ] [   K1        ] ...
V: [   V0        ] [   V1        ] ...
```

计算 attention 时，多个 Q heads 逻辑上读取同一个 KV head。高效 kernel 通常不会真的复制 KV，而是在索引上让多个 Q head 读同一段 KV 显存。

为什么不用所有 Q 共享 1 组 KV？那就是 MQA。MQA 速度和显存更优，但容量瓶颈更明显；GQA 是质量和速度的折中点。

## MLA 是怎么压缩 KV Cache 的

MLA 的核心是低秩键值联合压缩：不直接缓存完整 K/V，而缓存低维 latent。

```text
h_t ──down projection──> c_t
                         │
                         ├─up projection──> K_t
                         └─up projection──> V_t
```

推理时缓存 `c_t`，必要时重构 K/V。由于 RoPE 与低秩压缩存在位置耦合问题，MLA 还会把承载位置信息的 RoPE key 分量解耦出来，以小维度额外缓存。

## CLA 是怎么压缩 KV Cache 的

CLA 把共享从“同层 head 之间”扩展到“相邻层之间”。

```text
标准 Transformer:
Layer 1: Q1 K1 V1  -> 存 KV1
Layer 2: Q2 K2 V2  -> 存 KV2

CLA, sharing factor = 2:
Layer 1: Q1 K_shared V_shared -> 存 KV_shared
Layer 2: Q2 复用 KV_shared     -> 不单独存 KV2
```

直觉：相邻层的 hidden states 和 attention pattern 有冗余；即使共享 K/V，每层仍有独立的 Q、输出投影和 FFN，因此仍能从同一份历史信息中“问出”不同结果。

## 为什么 layout、metadata、attention kernel 要一起设计

压缩后，KV Cache 往往不再是“连续 FP16 矩阵”：

- 分页会引入 block table。
- 量化会引入 scale / zero-point。
- eviction 会引入 token index 或 mask。
- prefix sharing 会引入 refcount 和共享前缀索引。

如果 attention kernel 仍按连续 FP16 K/V 来读，可能出现：

1. **非连续访问**：GPU 读显存不合并，带宽利用率下降。
2. **metadata 开销过大**：读索引、scale、mask 的成本抵消压缩收益。
3. **反量化路径低效**：INT4/INT8 先搬回全精度再算，节省的显存换成了额外延迟。

因此高效实现通常要共同设计：

```text
compressed layout  决定数据如何分块/打包/对齐
metadata           决定如何快速找到和还原数据
attention kernel   决定如何在 SRAM/register 中直接消费压缩格式
```

这句话的真实含义是：KV Cache 压缩不只是算法问题，也是 GPU memory layout 和 CUDA kernel 问题。

## 相关页面

- [[技术导航]]
- [[KV Cache]]
- [[PagedAttention]]
- [[GQA]]
- [[MLA]]
- [[CLA]]
- [[Clippings/千问-阿里 AI 助手]]

## 来源或上下文

- [[Clippings/千问-阿里 AI 助手]]：关于 metadata、paged layout、MLA、GQA、CLA、KV Cache 压缩方法和 zero-point 的问答剪藏。
- PagedAttention / vLLM：Efficient Memory Management for Large Language Model Serving with PagedAttention, arXiv:2309.06180。
- GQA：Training Generalized Multi-Query Transformer Models from Multi-Head Checkpoints, arXiv:2305.13245。
- MLA：DeepSeek-V2: A Strong, Economical, and Efficient Mixture-of-Experts Language Model, arXiv:2405.04434。
- CLA：Reducing Transformer Key-Value Cache Size with Cross-Layer Attention, arXiv:2405.12981。

## 下一步问题

- 把 [[PagedAttention]] 单独整理成系统实现页：block table、prefix sharing、scheduler、attention kernel 如何配合。
- 把 [[MLA]] 单独整理成公式页：latent cache、decoupled RoPE、absorbed projection 的推理计算路径。
- 对比 vLLM、SGLang、TensorRT-LLM 对 KV Cache layout 的实现差异。
