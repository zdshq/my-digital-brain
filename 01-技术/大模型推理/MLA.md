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

# MLA

一句话定位：MLA（Multi-head Latent Attention）通过低秩键值联合压缩，只缓存低维 latent，再在计算时重构 Key/Value。

## 核心结论

- MLA 从特征维度压缩 KV Cache，不只是减少 head 数。
- 推理时主要缓存 latent vector `c_t`，而不是完整 K/V。
- RoPE 位置信息通常需要解耦，否则会与低秩压缩产生冲突。

## 相关页面

- [[KV Cache 压缩与显存布局]]
- [[KV Cache]]

## 来源或上下文

- [[Clippings/千问-阿里 AI 助手]]
- DeepSeek-V2: A Strong, Economical, and Efficient Mixture-of-Experts Language Model, arXiv:2405.04434。
