---
type: research-source
item_id: 3824
title: "FAIR-ALLOC: A Trajectory-Level Audit of Fairness in Feedback-Driven LLM Multi-Agent Allocation Systems"
source: "arxiv"
published: "2026-12-17T10:45:54Z"
first_seen: "2026-12-19"
review_status: "pending"
canonical_key: "arxiv:2612.28372"
url: "https://arxiv.org/abs/2612.28372v1"
generated_by: codex-research-db
aliases:
  - "FAIR-ALLOC: A Trajectory-Level Audit of Fairness in Feedback-Driven LLM Multi-Agent Allocation Systems"
topics:
  - "ai-agents"
---

# FAIR-ALLOC: A Trajectory-Level Audit of Fairness in Feedback-Driven LLM Multi-Agent Allocation Systems

[원문 열기](https://arxiv.org/abs/2612.28372v1)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-19|2026-12-19]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`62TBZIA8`)
- 발행일: 2026-12-17T10:45:54Z
- 저자: Mingjie Bi, Haiyan Feng, Yuqiao Du, Huacong Tang, Junjie Liao, Yipeng Kang, Fangwei Zhong, Zhou Ziheng
- 식별자: `arxiv:2612.28372`

## 요약·초록

Large language model (LLM)-based multi-agent systems increasingly allocate resources, receive stakeholder feedback, and revise decisions over time. However, endpoint metrics such as final allocations or approval scores cannot reveal whether adaptation changes overall transfer, recipient composition, or the distributive norm being enacted. We introduce FAIR-ALLOC, a trajectory-level audit spanning 5 LLM backbones across 4 agent architectures with different moral profiles in two resource allocation games: Stakeholder-Feedback Negotiation examines allocation revision within episodes, while Fairness Learning traces adaptation over game cycles under feedback, sanctions, reflection, and history. It separately measures allocation plans comparing traditional equality and contribution alignment, as well as acceptance, redistribution, and moral-profile fidelity. We find that feedback does not produce a uniform fairness improvement: acceptance is consistently associated with contribution alignment across backbones, but not with equality. Aggregate outcomes are also insufficient, as recipient composition can change by 4-16 points while total transfer remains nearly constant. Finally, neither agent architecture nor moral profiles provide LLM backbone-invariant fairness guarantees; prompted priorities are not always enacted or retained. These results show that fairness in adaptive LLM-based multi-agent systems is a closed-loop behavioral property that must be audited over full decision trajectory.

## 내 메모
