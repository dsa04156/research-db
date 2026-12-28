---
type: research-source
item_id: 4145
title: "Shrinking the Exposure Envelope: Headless Data Mediation for Agentic Access in the Post-Quantum Era"
source: "arxiv"
published: "2026-12-24T17:14:37Z"
first_seen: "2026-12-28"
review_status: "pending"
canonical_key: "arxiv:2612.41280"
url: "https://arxiv.org/abs/2612.41280v1"
generated_by: codex-research-db
aliases:
  - "Shrinking the Exposure Envelope: Headless Data Mediation for Agentic Access in the Post-Quantum Era"
topics:
  - "ai-agents"
---

# Shrinking the Exposure Envelope: Headless Data Mediation for Agentic Access in the Post-Quantum Era

[원문 열기](https://arxiv.org/abs/2612.41280v1)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-28|2026-12-28]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`PFH7D3GA`)
- 발행일: 2026-12-24T17:14:37Z
- 저자: Ravi Venugopal
- 식별자: `arxiv:2612.41280`

## 요약·초록

AI agents are being given direct access to enterprise data, and one compromised identity can then take everything its role can reach, as the 2024 Snowflake and 2025 Salesloft Drift campaigns showed. Identity management and Zero Trust decide who may ask; neither bounds how much a permitted identity can extract. This paper describes headless, ontology-driven data mediation. A thin control plane binds each request to an identity and an assigned purpose, releases only the entities and fields that a workspace for one business question allows, and enforces a per-principal budget of answers and records before any record moves. We define three terms for reasoning about the design: the Data Exposure Envelope, the Semantic Exposure Radius and the Architectural Security Dividend. We relate the design to prior work on access control, purpose-based access, controlled query evaluation and privacy budgets, and to the post-quantum migration timeline, where bounding what can be captured complements cryptographic protection. This is a systems paper with a prototype evaluation. A synthetic pilot of a reference prototype, not the production Aryx system, measures exposure under a replayed credential-theft attack, mediation latency, authorization errors and task utility, and the paper states its limits, including inference from released records. The author's company builds a reference implementation.

## 내 메모
