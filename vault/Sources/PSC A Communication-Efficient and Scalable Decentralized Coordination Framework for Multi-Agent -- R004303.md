---
type: research-source
item_id: 4303
title: "PSC: A Communication-Efficient and Scalable Decentralized Coordination Framework for Multi-Agent Systems"
source: "arxiv"
published: "2026-12-28T11:36:16Z"
first_seen: "2026-12-30"
review_status: "pending"
canonical_key: "arxiv:2612.44690"
url: "https://arxiv.org/abs/2612.44690v1"
generated_by: codex-research-db
aliases:
  - "PSC: A Communication-Efficient and Scalable Decentralized Coordination Framework for Multi-Agent Systems"
topics:
  - "ai-agents"
---

# PSC: A Communication-Efficient and Scalable Decentralized Coordination Framework for Multi-Agent Systems

[원문 열기](https://arxiv.org/abs/2612.44690v1)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-30|2026-12-30]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`MJ7NWGRK`)
- 발행일: 2026-12-28T11:36:16Z
- 저자: Amit Joshi, Bastien Maubert, Aniello Murano
- 식별자: `arxiv:2612.44690`

## 요약·초록

We consider the problem of multi-agent coordination in infrastructures where agents share a common pool of finite resources. Existing coordination approaches often rely on centralized methods, iterative consensus methods, or opaque learned policies, raising challenges related to scalability, communication overhead, and interpretability. To address these challenges, we propose a coordination framework, called \emph{Priority--Stress Coordination} (PSC). In PSC, each agent communicates a scalar \emph{priority signal} reflecting the urgency of its resource needs, without requiring it to disclose its internal state variables. Based on the agents' priority signals, a coordinator computes a scalar \emph{stress signal}, which the agents use together with their own priority signals to determine their resource utilization decisions. This design enables decentralized policy execution with only one round of communication. We show how PSC policies can be represented as ordered decision trees, providing an interpretable representation of the coordination mechanism. Furthermore, we show that monotone leaf assignments always exist and can be synthesized by a linear program, that guarantees by design, that the expected resource utilization never exceeds the capacity. We evaluate the approach through a case study of electric-vehicle charging. The results highlight PSC as a communication-efficient, scalable, and interpretable approach to coordination in capacity-constrained multi-agent systems.

## 내 메모
