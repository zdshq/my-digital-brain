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
  - kv-cache
---

# PagedAttention

一句话定位：PagedAttention 用类似操作系统分页的方式管理 KV Cache，让序列的逻辑 block 映射到非连续物理显存 block。

## 核心结论

- 它主要减少 KV Cache 的内外部碎片，而不是改变 K/V 的数学内容。
- 关键 metadata 是 block table、空闲块表、序列长度和引用计数。
- 它需要 attention kernel 能根据 block table 读取非连续 KV block。

## 相关页面

- [[KV Cache 压缩与显存布局]]
- [[KV Cache]]

## 来源或上下文

- [[Clippings/千问-阿里 AI 助手]]
- Efficient Memory Management for Large Language Model Serving with PagedAttention, arXiv:2309.06180。
