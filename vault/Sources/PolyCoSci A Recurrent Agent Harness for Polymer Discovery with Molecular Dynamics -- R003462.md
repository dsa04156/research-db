---
type: research-source
item_id: 3462
title: "PolyCoSci: A Recurrent Agent Harness for Polymer Discovery with Molecular Dynamics"
source: "arxiv"
published: "2026-12-11T18:57:36Z"
first_seen: "2026-12-15"
review_status: "pending"
canonical_key: "arxiv:2612.19022"
url: "https://arxiv.org/abs/2612.19022v1"
generated_by: codex-research-db
aliases:
  - "PolyCoSci: A Recurrent Agent Harness for Polymer Discovery with Molecular Dynamics"
topics:
  - "self-evolving-harness"
---

# PolyCoSci: A Recurrent Agent Harness for Polymer Discovery with Molecular Dynamics

[원문 열기](https://arxiv.org/abs/2612.19022v1)

## 연결

- 주제: [[vault/Topics/Self-evolving harness]]
- 최초 수집: [[vault/Daily/2026-12-15|2026-12-15]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`RZ3NRFPD`)
- 발행일: 2026-12-11T18:57:36Z
- 저자: Guoyue Xu, Renzheng Zhang, Yuhan Liu, Sobin Alosious, Mengzhao Jia, Zehong Wang, Qian Ouyang, Yanfang Ye, Meng Jiang, Tengfei Luo
- 식별자: `arxiv:2612.19022`

## 요약·초록

Polymers are widely used in thermal applications, but most amorphous polymers have low thermal conductivities in the range of 0.1 to 0.5 W/(m K). The chemical space of candidate polymers is enormous, and physical simulation predictions, e.g., molecular dynamics (MD), cost significant time and computational resources. To choose where to sample, experts use their knowledge and intuition of structure-property relationships to select a polymer family. Here, we present PolyCoSci, a recurrent agent harness in which a large language model (LLM) agent starts each search round from the results of earlier rounds, mimicking what a domain expert would do. In each round, the agent defines a candidate polymer family with a substructure query and selects a batch of polymers ranked by a graph neural network (GNN) trained on MD data. It then revises its search from categorical MD outcomes, which indicate whether each result is above, near, or below a set target. We ran two independent campaigns, each with four thermal-conductivity targets from 0.45 to 0.60 W/(m K) and a budget of 80 MD evaluations. The agent cleared all four targets with 27 and 30 evaluations, respectively. In the first campaign, it explored aramids in all three rounds, and 12 of its 27 candidates were at or above 0.45 W/(m K), whereas none of 30 randomly selected polymers was. In the second, it explored para-aramids for three rounds without clearing 0.50 W/(m K), then switched to rigid-rod polyimides and cleared the remaining targets in one round. As a control for this switch, we continued down the GNN ranking of the para-aramid family without the agent. None of the 26 further candidates cleared the 0.55 W/(m K) target. Because the harness recorded each query, batch, and rationale before MD, the record shows how the agent made these search decisions.

## 내 메모
