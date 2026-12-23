---
type: research-source
item_id: 4024
title: "When Agent Records Cannot Identify an Origin: Observational Equivalence, Evidence Dependency and Evaluative Reporting in Multi-Agent Incident Forensics"
source: "arxiv"
published: "2026-12-21T16:29:59Z"
first_seen: "2026-12-23"
review_status: "pending"
canonical_key: "arxiv:2612.35142"
url: "https://arxiv.org/abs/2612.35142v1"
generated_by: codex-research-db
aliases:
  - "When Agent Records Cannot Identify an Origin: Observational Equivalence, Evidence Dependency and Evaluative Reporting in Multi-Agent Incident Forensics"
topics:
  - "ai-agents"
---

# When Agent Records Cannot Identify an Origin: Observational Equivalence, Evidence Dependency and Evaluative Reporting in Multi-Agent Incident Forensics

[원문 열기](https://arxiv.org/abs/2612.35142v1)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-23|2026-12-23]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`CV6MUCDQ`)
- 발행일: 2026-12-21T16:29:59Z
- 저자: Zeno Geradts
- 식별자: `arxiv:2612.35142`

## 요약·초록

Autonomous multi-agent systems built on large language models delegate tasks, spawn subordinate agents, exchange intermediate claims and propagate compromised states. After an incident, the surviving records may be incomplete, mutually dependent, false, or cryptographically intact without preserving the causal origin of the event. We ask a question that precedes any attribution algorithm: when can the surviving evidence distinguish competing causal histories, and how should a forensic scientist report the result when it cannot? We separate the latent causal history from the processes that generate and derive evidence, treat integrity, provenance, semantic validity and causal identifiability as distinct properties, and distinguish the agent that executed an action, the agent that initiated the causal chain and the party responsible for the system. We define observational equivalence and the resulting candidate set of origins, and show that records derived from a common source add no evidential weight, so likelihood ratios must not be multiplied across copies. Closed-form results for a two-origin model with fallible provenance, an imperfect witness and possibly dependent evidence loss yield two practical consequences: when both channels survive, Bayes-optimal accuracy equals that of the more reliable channel while the likelihood ratio still depends on both, and shared failure of channels lowers attainable accuracy below the value implied by independence. We translate these results into a reporting structure based on propositions, likelihood ratios and an explicit identifiability statement, and into requirements for logging, incident response and procurement. All quantitative results are analytical consequences of stated assumptions, not estimates of operational performance.

## 내 메모
