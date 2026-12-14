---
type: research-source
item_id: 3528
title: "Constrained Online Feature Refreshing for Distributed Inference with Stale Inputs"
source: "kurate"
published: "2026-12-11T11:09:44Z"
first_seen: "2026-12-15"
review_status: "pending"
canonical_key: "arxiv:2612.18345"
url: "http://arxiv.org/abs/2612.18345v1"
generated_by: codex-research-db
aliases:
  - "Constrained Online Feature Refreshing for Distributed Inference with Stale Inputs"
topics:
  - "edge-computing"
---

# Constrained Online Feature Refreshing for Distributed Inference with Stale Inputs

[원문 열기](http://arxiv.org/abs/2612.18345v1)

## 연결

- 주제: [[vault/Topics/Edge computing]]
- 최초 수집: [[vault/Daily/2026-12-15|2026-12-15]]
- 수집 채널: `kurate`
- 검토 상태: `pending`
- Zotero: created (`I32R5UGU`)
- 발행일: 2026-12-11T11:09:44Z
- 저자: Min-Su Kim, Seong-Ho Park, Hyun-Suk Lee
- 식별자: `arxiv:2612.18345`

## 요약·초록

Refreshing every feature before each prediction is costly when features are distributed across sensors, edge devices, agents, or remote feature stores. We study which stale features an inference node should refresh online under a communication budget when predicting from a cached vector. Freshness-based scheduling focuses on information age, while active feature acquisition typically treats features as one-shot missing variables. Local sensitivity and stale-gap growth bounds define an ideal stale-risk reduction reward. Since this reward is generally unknown before scheduling, our Lagrangian primal-dual algorithm uses bounded plug-in estimates of the corresponding scores. A priced trajectory-conditioned average-budget benchmark evaluates alternative actions on the scheduler-induced staleness trajectory. We bound the ideal reward gap by an online primal-dual optimization term plus a plug-in reward-error term uniform over feasible actions, without assuming any particular hand-crafted freshness or feature-importance surrogate is correct. In the linear random-walk case, the oracle score reduces to an AoI-like prediction-aware freshness score. Synthetic experiments validate the separation and budget regulation. On the CHL water-quality dataset, the proposed scheduler achieves 33.1\% lower normalized stale-input prediction discrepancy than LinUCB under the same communication budget.

## 내 메모
