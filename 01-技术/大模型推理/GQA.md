---
status: compiled
type: concept
created: 2026-06-23
updated: 2026-06-23
source_count: 2
confidence: medium
tags:
  - kb
  - llm-inference
  - attention
---

# GQA

一句话定位：GQA（Grouped-Query Attention）让多个 Query heads 分组共享较少的 Key/Value heads，是 MHA 与 MQA 之间的折中。

## 核心结论

- `W_q` 仍输出很多 Q heads，`W_k/W_v` 只输出较少 KV heads。
- 计算时多个 Q heads 逻辑上读取同一组 KV；高效 kernel 通常通过索引复用而非真实复制。
- 相比 MQA，GQA 保留了更多 KV 容量；相比 MHA，GQA 大幅减少 KV Cache。

## 相关页面

- [[KV Cache 压缩与显存布局]]
- [[KV Cache]]

## 来源或上下文

- [[Clippings/千问-阿里 AI 助手]]
- Training Generalized Multi-Query Transformer Models from Multi-Head Checkpoints, arXiv:2305.13245。
