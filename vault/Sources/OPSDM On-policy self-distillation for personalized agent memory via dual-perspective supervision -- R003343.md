---
type: research-source
item_id: 3343
title: "OPSDM: On-policy self-distillation for personalized agent memory via dual-perspective supervision"
source: "arxiv"
published: "2026-12-09T13:45:50Z"
first_seen: "2026-12-11"
review_status: "pending"
canonical_key: "arxiv:2612.14993"
url: "https://arxiv.org/abs/2612.14993v1"
generated_by: codex-research-db
aliases:
  - "OPSDM: On-policy self-distillation for personalized agent memory via dual-perspective supervision"
topics:
  - "ai-agents"
---

# OPSDM: On-policy self-distillation for personalized agent memory via dual-perspective supervision

[원문 열기](https://arxiv.org/abs/2612.14993v1)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-11|2026-12-11]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`IBQTWE3Z`)
- 발행일: 2026-12-09T13:45:50Z
- 저자: Shuochen Liu, Na Luo, Yuhao Chen, Junda Lin, Derong Xu, Haotian Zhang, Xiangyu Zhao, Li Zeng, Tong Xu
- 식별자: `arxiv:2612.14993`

## 요약·초록

Personalized agents are designed to support users over extended horizons by maintaining coherent memories of user preferences and behaviors that align with users' evolving goals. Existing learning-based approaches predominantly cast memory management as a long-horizon reinforcement learning (RL) problem driven by sparse terminal rewards. However, trajectory-level feedback suffers from severe temporal credit assignment across dozens of dialogue chunks, provides insufficient fine-grained operational guidance on whether to create or update entries, and incurs prohibitive query-time latency or off-policy state drift. We propose OPSDM, a framework that reformulates long-horizon personalized memory construction into chunk-wise on-policy self-distillation with dense, token-level supervision. Since intermediate memory operations lack ground-truth labels, we design a dual-perspective privileged information constructor: forward consistency analysis audits semantic overlaps against retrieved historical memories to arbitrate between targeted updates and new creations, while backward utility forecasting anticipates future user queries to retain downstream-critical details. Synthesized via closed-loop draft verification, this guidance conditions a frozen privileged teacher to supervise the student's on-policy rollouts at the token level. Furthermore, to eliminate prefix covariate shift induced by evolving memory states, we introduce online student replay, which dynamically reconstructs causal prefix memory banks under the current student policy. Experiments on the personalized memory benchmarks show that OPSDM outperforms retrieval-based methods and existing memory systems, thereby validating the effectiveness of on-policy self-distillation for agent memory.

## 내 메모
