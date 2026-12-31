---
type: research-source
item_id: 4396
title: "Does the Decision Change When the Agent Does? A Shared Decision Ontology for LLM Agents"
source: "arxiv"
published: "2026-12-30T09:12:54Z"
first_seen: "2027-01-01"
review_status: "pending"
canonical_key: "arxiv:2612.48057"
url: "https://arxiv.org/abs/2612.48057v1"
generated_by: codex-research-db
aliases:
  - "Does the Decision Change When the Agent Does? A Shared Decision Ontology for LLM Agents"
topics:
  - "self-evolving-harness"
---

# Does the Decision Change When the Agent Does? A Shared Decision Ontology for LLM Agents

[원문 열기](https://arxiv.org/abs/2612.48057v1)

## 연결

- 주제: [[vault/Topics/Self-evolving harness]]
- 최초 수집: [[vault/Daily/2027-01-01|2027-01-01]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`FQKMWT56`)
- 발행일: 2026-12-30T09:12:54Z
- 저자: Viet-Cuong Huynh, Han Vu, Phat Nguyen, Tai Huynh
- 식별자: `arxiv:2612.48057`

## 요약·초록

Organisations run several language models and agent harnesses against the same business systems and replace them often. Each agent receives the knowledge that governs decisions in its own form, so the same case may be decided differently depending on the agent. We propose a shared decision ontology that is written once. It describes a decision by a requirements diagram of the Decision Model and Notation (DMN) and states for every node whether an agent, a rule or a person decides it. Any agent reads the ontology and submits typed proposals through the Model Context Protocol; a deterministic core applies the rules, decides and records. Replacing the agent can then change a decision only through the nodes left to agents. We measure how interchangeable agents become in four studies: published runs of 17 models on SOPBench and of four models on tau^2-bench, replayed against rules that an agent drafted; four agents on 200 Apache Jira bugs; and three agents on 207 enterprise approvals. Where a rule covers the case, agents converge: policy violations fall from 3.4-38.7% to 0.6-1.7% across the 17 models, and agreement on Jira priorities rises from kappa = 0.27 to 0.82. Where no rule applies, agents are no safer, and they do not become more accurate. A core cannot repair what an agent misreports: on the approvals one agent still differs from the reference in 28.5% of the cases. Reading the ontology brings much of the gain, and an external gate with the same rules matches the core on error rates; the core adds a guarantee, a record and a replay that do not depend on the agent. The weak point is the shared knowledge: 31 of 296 agent-drafted packages that pass every automatic check are wrong.

## 내 메모
