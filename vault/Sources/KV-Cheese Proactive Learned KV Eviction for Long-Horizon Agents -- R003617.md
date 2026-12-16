---
type: research-source
item_id: 3617
title: "KV-Cheese: Proactive Learned KV Eviction for Long-Horizon Agents"
source: "arxiv"
published: "2026-12-14T17:55:25Z"
first_seen: "2026-12-16"
review_status: "pending"
canonical_key: "arxiv:2612.22802"
url: "https://arxiv.org/abs/2612.22802v1"
generated_by: codex-research-db
aliases:
  - "KV-Cheese: Proactive Learned KV Eviction for Long-Horizon Agents"
topics:
  - "ai-agents"
---

# KV-Cheese: Proactive Learned KV Eviction for Long-Horizon Agents

[원문 열기](https://arxiv.org/abs/2612.22802v1)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-16|2026-12-16]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`56CW3UZW`)
- 발행일: 2026-12-14T17:55:25Z
- 저자: Wenhui Sun, Ming Zhao, Jianhua Lu
- 식별자: `arxiv:2612.22802`

## 요약·초록

In long-horizon tool-using agents, exploratory reasoning and tool observations typically occupy over two-thirds of resident context, exhausting GPU memory and triggering prefix-cache thrashing in local multi-session serving. While architectural compression and quantization reduce per-token KV footprint, attention caches still grow with trajectory length, and training-free eviction heuristics often inflate model turns and tool calls even when final pass rate appears unchanged. We introduce KV-CHEESE, co-designing proactive learned KV eviction with a low-intrusion sparse serving runtime. A lightweight Dual-Delta controller tracks episode history and committed removals in constant-size recurrent memory, while the runtime preserves logical prefix reuse, continues decoding without re-prefill, and asynchronously reclaims freed physical slots. Across SWE-Bench Pro V2 while evicting roughly 60% of the KV cache, KV-CHEESE matches FULL-KV pass rate with modest trajectory overhead, avoiding most of the extra turns, tool calls, and context growth incurred by training-free eviction heuristics. In multi-turn serving, converting evicted KV directly into reusable capacity without re-prefill raises peak throughput by around 40% over an elastically pooled no-eviction baseline, nearly doubling FULL-KV peak throughput, and delivers nearly $3\times$ higher full-batch solved-task throughput than FULL-KV on Hard-51.

## 내 메모
