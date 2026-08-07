---
status: compiled
type: concept
created: 2026-06-23
updated: 2026-06-23
source_count: 1
confidence: medium
tags:
  - kb
  - llm-inference
  - kv-cache
---

# KV Cache

一句话定位：KV Cache 是自回归 Transformer 推理中缓存历史 token 的 Key/Value，以避免重复计算的机制。

## 核心结论

- KV Cache 用空间换时间，是 LLM decode 阶段高效生成的基础。
- 长上下文和高并发下，KV Cache 往往成为显存容量和显存带宽瓶颈。
- 主要优化路线见 [[KV Cache 压缩与显存布局]]。

## 相关页面

- [[KV Cache 压缩与显存布局]]
- [[PagedAttention]]
- [[GQA]]
- [[MLA]]
- [[CLA]]

## 来源或上下文

- [[Clippings/千问-阿里 AI 助手]]
