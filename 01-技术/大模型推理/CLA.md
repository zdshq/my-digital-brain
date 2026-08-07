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

# CLA

一句话定位：CLA（Cross-Layer Attention）让相邻或分组的 Transformer 层共享 KV，从层维度减少 KV Cache。

## 核心结论

- 标准 Transformer 每层各自缓存 K/V；CLA 让部分层复用同组主导层的 K/V。
- 每层仍可保留独立 Q、输出投影和 FFN，因此不是整层共享。
- CLA 利用相邻层表示和注意力模式的冗余，换取 KV Cache 的层维度压缩。

## 相关页面

- [[KV Cache 压缩与显存布局]]
- [[KV Cache]]

## 来源或上下文

- [[Clippings/千问-阿里 AI 助手]]
- Reducing Transformer Key-Value Cache Size with Cross-Layer Attention, arXiv:2405.12981。
