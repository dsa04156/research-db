---
type: research-source
item_id: 4350
title: "MnemBound: Fragment-Faithful, Event-False Recall in Multi-Tenant Agent Memory"
source: "arxiv"
published: "2026-12-29T16:43:44Z"
first_seen: "2026-12-31"
review_status: "pending"
canonical_key: "arxiv:2612.46914"
url: "https://arxiv.org/abs/2612.46914v1"
generated_by: codex-research-db
aliases:
  - "MnemBound: Fragment-Faithful, Event-False Recall in Multi-Tenant Agent Memory"
topics:
  - "ai-agents"
---

# MnemBound: Fragment-Faithful, Event-False Recall in Multi-Tenant Agent Memory

[원문 열기](https://arxiv.org/abs/2612.46914v1)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-31|2026-12-31]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`DUE9S2FA`)
- 발행일: 2026-12-29T16:43:44Z
- 저자: Aditya Jain, Anmol Pandey, Liang Chen
- 식별자: `arxiv:2612.46914`

## 요약·초록

Multi-tenant agent memory systems face a security property distinct from cross-tenant leakage: even when access control is enforced and every retrieved fragment carries valid provenance to a real record in a real tenant, the agent's downstream recall of the event described by those fragments may fabricate facts across confidentiality boundaries. We call this fragment-faithful, event-false recall: every output component may be supported by a real retrieved fragment, yet the composed event does not correspond to any single event within one tenant boundary. The problem is compositional: fragment-level authorization and provenance do not imply event-level correctness. We present MnemBound, a controlled boundary-integrity benchmark for multi-tenant agent memory. Across 14,400 responses from two open-weights instruction-tuned models, boundary-preserving retrieval produces 0 of 2,400 boundary-invalid recalls, while cross-boundary retrieval produces 2,378 of 2,400 boundary-invalid recalls (99.1%). This is a failure rate conditional on exposure: it measures what the agent does once evidence from several tenants reaches its context, not how often deployed systems put it there. Neither cautious prompting nor per-tenant block rendering materially reduces the failure. We further show that opaque fragment provenance is insufficient for post-hoc verification: reliable verification requires a trusted signal of whether the supplying fragments share a boundary, which a store can provide without revealing tenant identity.

## 내 메모
