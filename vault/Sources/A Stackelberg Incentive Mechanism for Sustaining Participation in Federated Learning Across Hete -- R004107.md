---
type: research-source
item_id: 4107
title: "A Stackelberg Incentive Mechanism for Sustaining Participation in Federated Learning Across Heterogeneous Edge Nodes in Smart Cities"
source: "arxiv"
published: "2026-12-22T15:18:24Z"
first_seen: "2026-12-24"
review_status: "pending"
canonical_key: "arxiv:2612.37269"
url: "https://arxiv.org/abs/2612.37269v1"
generated_by: codex-research-db
aliases:
  - "A Stackelberg Incentive Mechanism for Sustaining Participation in Federated Learning Across Heterogeneous Edge Nodes in Smart Cities"
topics:
  - "edge-computing"
---

# A Stackelberg Incentive Mechanism for Sustaining Participation in Federated Learning Across Heterogeneous Edge Nodes in Smart Cities

[원문 열기](https://arxiv.org/abs/2612.37269v1)

## 연결

- 주제: [[vault/Topics/Edge computing]]
- 최초 수집: [[vault/Daily/2026-12-24|2026-12-24]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`FPT5DG4J`)
- 발행일: 2026-12-22T15:18:24Z
- 저자: Mohammed El Hanjri, Abdellatif Kobbane, Hamidou Tembine
- 식별자: `arxiv:2612.37269`

## 요약·초록

Federated learning (FL) trains a shared model across heterogeneous, resource-constrained edge devices without collecting their data, but rests on voluntary participation: local training consumes the energy and computation budget of each device. We study this in a smart-city water metering deployment with heterogeneous training costs, where a utility provider at a multi-access edge computing (MEC) server trains Long Short-Term Memory demand forecasters on the meters themselves, consumption records never leaving the premises. Because Federated Averaging accuracy depends on how many meters train and on the effort they invest, uncompensated partial participation degrades it. We design a Stackelberg incentive mechanism and embed it into the FL training loop: the provider, as the leader, sets a reward rate governing the total payment; the smart meters, as followers, compete in a non-cooperative game by selecting the local accuracy goals that maximise their utilities. We derive in closed form the Nash equilibrium of the followers and the optimal reward rate of the leader, and establish the conditions under which it guarantees non-negative utilities, retains the cost-efficient meters, and tapers its spending as the model matures. On two years of records from a real deployment, it raises per-round participation from 20% to 67% of the fleet, and brings the global model to 87.5% accuracy against 82.4% for the best uncompensated baseline and 46.4% for FedAvg, lowering the mean absolute error by 21% and 59%. The equilibrium rate attains that accuracy with 33% less budget than an over-rewarding policy.

## 내 메모
