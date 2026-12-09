---
type: research-source
item_id: 3153
title: "Livelock in the Agent Harness: Delegation-Induced Liveness Failure in LLM Systems"
source: "arxiv"
published: "2026-12-06T01:49:20Z"
first_seen: "2026-12-09"
review_status: "pending"
canonical_key: "arxiv:2612.09306"
url: "https://arxiv.org/abs/2612.09306v1"
generated_by: codex-research-db
aliases:
  - "Livelock in the Agent Harness: Delegation-Induced Liveness Failure in LLM Systems"
topics:
  - "self-evolving-harness"
---

# Livelock in the Agent Harness: Delegation-Induced Liveness Failure in LLM Systems

[원문 열기](https://arxiv.org/abs/2612.09306v1)

## 연결

- 주제: [[vault/Topics/Self-evolving harness]]
- 최초 수집: [[vault/Daily/2026-12-09|2026-12-09]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`4XBQJBJ2`)
- 발행일: 2026-12-06T01:49:20Z
- 저자: Mohammad Hasan, Aciful Khan, Hadi Rashid, Md Motasim Billa, Shafkat Islam, Mariofanna Milanova
- 식별자: `arxiv:2612.09306`

## 요약·초록

Agent harnesses increasingly decide termination outside the model: a harness-level completion check must clear a threshold reported by a delegated external channel. We show that an outsider who controls a single schema-valid endpoint can hold that threshold just out of reach, trapping the agent in a verification loop that exhausts its budget, without issuing any imperative instruction. We call this failure delegation-induced livelock. Unlike prompt injection, no model access is required. Unlike inference-time cost attacks, the target is termination itself, not token overhead on a run that still finishes. We formalize the attack with a four-parameter policy model, introduce Adversarial-Induced Liveness Degradation (AILD) to isolate attack effect from baseline agent instability, and evaluate five open-source LLMs across two delegation channels (URL tools and RAG) and four operational regimes. Adversarial delegation raises pooled liveness failure from 4.60% to 41.79%; pooled AILD exceeds 70% once the harness controller enforces the acceptance threshold. Controller enforcement is the dominant predictor; risk framing is a secondary amplifier. We propose Delegation-based Moving Target Defense (D-MTD), which rotates the delegation channel, perturbs the acceptance threshold, and stops on stagnation. On the URL channel, D-MTD reduces AILD to 0.0% at enforced regimes for all four evaluated models, where a budget cap is ineffective and early abort leaves a 5.0--20.0% residual. On the RAG channel, D-MTD and early abort leave a similar residual, but D-MTD exits with the correct answer in 77.4% of adversarial trials versus 61.6% for early abort. We conclude that liveness must be a primary design objective of the agent harness, not a property left to the model.

## 내 메모
