---
type: research-source
item_id: 3893
title: "Concise by Design: Right-Sizing Agent Communication Networks"
source: "openalex"
published: "2026-12-17"
first_seen: "2026-12-21"
review_status: "pending"
canonical_key: "doi:10.48550/arxiv.2612.28309"
url: "https://arxiv.org/abs/2612.28309"
generated_by: codex-research-db
aliases:
  - "Concise by Design: Right-Sizing Agent Communication Networks"
topics:
  - "kubernetes"
---

# Concise by Design: Right-Sizing Agent Communication Networks

[원문 열기](https://arxiv.org/abs/2612.28309)

## 연결

- 주제: [[vault/Topics/Kubernetes]]
- 최초 수집: [[vault/Daily/2026-12-21|2026-12-21]]
- 수집 채널: `openalex`
- 검토 상태: `pending`
- Zotero: created (`A3BMNPJB`)
- 발행일: 2026-12-17
- 저자: Carolina Fortuna, Ibrahim Azouze, Mihael Mohorčič, Christos Tranoris, Josep Mangues‐Bafalluy, Katerina Koutlia, Blaž Bertalanič
- 식별자: `doi:10.48550/arxiv.2612.28309`

## 요약·초록

Agents based on large language models (LLMs) are increasingly employed in network operations to translate operator intents into actions, diagnose faults, and coordinate across technological domains. When several agents cooperate, they form an agent communication network (ACN) in which, as in human teams, the benefit of collaboration must exceed the cost of coordination, requiring an answer to why, what, and how such agents should communicate. To this end we propose a reference agent runtime architecture comprised of agent services, a model layer, an agent layer and a coordination layer of nested agent groups, complemented by a cross-cutting assurance plane, and we relate it to emerging standards from O-RAN, IETF, and ETSI. Based on experiments with teams of up to 30 agents and drawing on social-psychology findings on group performance, we derive six ACN design guidelines. Agents should communicate to revise rather than to replicate, pass decisions rather than transcripts, and be organized in small nested groups, because processing peers' messages dominates the energy cost while accuracy saturates as teams grow. Measurements on network-configuration tasks confirm the guidelines: five redundant agents double the GPU energy consumption per task without improving conflict detection, whereas partitioning large requirement sets across bounded workers improves specification translation accuracy at half the energy cost.

## 내 메모
