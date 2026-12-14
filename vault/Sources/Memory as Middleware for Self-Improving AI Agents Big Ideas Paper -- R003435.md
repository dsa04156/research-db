---
type: research-source
item_id: 3435
title: "Memory as Middleware for Self-Improving AI Agents: Big Ideas Paper"
source: "openalex"
published: "2026-12-13"
first_seen: "2026-12-14"
review_status: "pending"
canonical_key: "doi:10.1145/3801927.3858413"
url: "https://doi.org/10.1145/3801927.3858413"
generated_by: codex-research-db
aliases:
  - "Memory as Middleware for Self-Improving AI Agents: Big Ideas Paper"
topics:
  - "ai-agents"
  - "self-evolving-harness"
---

# Memory as Middleware for Self-Improving AI Agents: Big Ideas Paper

[원문 열기](https://doi.org/10.1145/3801927.3858413)

## 연결

- 주제: [[vault/Topics/AI agents]], [[vault/Topics/Self-evolving harness]]
- 최초 수집: [[vault/Daily/2026-12-14|2026-12-14]]
- 수집 채널: `openalex`
- 검토 상태: `pending`
- Zotero: created (`PWC2VUKT`)
- 발행일: 2026-12-13
- 저자: K. R. Jayaram, Vatche Isahagian, Vinod Muthusamy, Gegi Thomas, Punleuk Oum, Gaodan Fang
- 식별자: `doi:10.1145/3801927.3858413`

## 요약·초록

AI agents are stateless across sessions by default and therefore operationally amnesic: each session begins with little durable knowledge of prior failures, repairs, preferences, or successful strategies. As a result, agents repeat the same mistakes and discard hard-won experience. The dominant fix is \emph{bespoke memory}---retrieval, persistence, and learning logic hand-wired into one agent and bound to one storage engine. This creates a fragmented landscape where memory cannot be swapped, shared, isolated, or reasoned about independently of the agent that owns it. We argue that this is a middleware problem: agent memory deserves a first-class, pluggable layer, just as data access, messaging, and persistence each became middleware concerns. We develop this vision through six systems challenges: two-sided pluggability, host-native interposition, multi-tenant isolation, write-path consistency, federated sharing with provenance, and lifecycle governance. We present ALTK-Evolve, a reference implementation of memory middleware for self-improving agents, and use it to motivate a broader research agenda for future memory middleware.

## 내 메모
