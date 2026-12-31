---
type: research-source
item_id: 4363
title: "Cast: Locality-Aware Co-location for Efficient Multi-Agent LLM Serving"
source: "arxiv"
published: "2026-12-29T09:00:04Z"
first_seen: "2026-12-31"
review_status: "pending"
canonical_key: "arxiv:2612.46239"
url: "https://arxiv.org/abs/2612.46239v1"
generated_by: codex-research-db
aliases:
  - "Cast: Locality-Aware Co-location for Efficient Multi-Agent LLM Serving"
topics:
  - "ai-agents"
---

# Cast: Locality-Aware Co-location for Efficient Multi-Agent LLM Serving

[원문 열기](https://arxiv.org/abs/2612.46239v1)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-31|2026-12-31]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`EJ3EWZSH`)
- 발행일: 2026-12-29T09:00:04Z
- 저자: Seungjae Lim, Sukmin Cho, Sumin Lee, Youngjin Kwon
- 식별자: `arxiv:2612.46239`

## 요약·초록

Multi-agent systems repeatedly invoke identifiable agents over growing contexts, creating substantial opportunities for prefix KV reuse. Whether these opportunities become cache hits depends on which agents share a serving instance: their KV traffic determines prefix survival, and missed prefixes introduce prefill that delays co-located decoding. On Mixture-of-Experts models, the same grouping also determines expert-weight sharing. Therefore, agent placement changes both the work that the serving system must perform and its execution cost. We present Cast, which determines which agents to co-locate into serving-level agent groups using a cost model that jointly predicts prefix retention, missed-prefill demand, and shared step time from reusable agent profiles. Its runtime adapts placement as workloads change while preserving reusable KV. Across four multi-agent workflows, Cast reduces mean call latency by up to 44% and mean job completion time by up to 42% relative to Agentix.

## 내 메모
