---
type: research-source
item_id: 3188
title: "HeatFlow: A Non-Autoregressive Solution to the Cloud Workflow Scheduling Problem"
source: "arxiv"
published: "2026-12-04T02:54:08Z"
first_seen: "2026-12-09"
review_status: "pending"
canonical_key: "doi:10.48550/arxiv.2612.06748"
url: "https://arxiv.org/abs/2612.06748v1"
generated_by: codex-research-db
aliases:
  - "HeatFlow: A Non-Autoregressive Solution to the Cloud Workflow Scheduling Problem"
topics:
  - "kubernetes"
---

# HeatFlow: A Non-Autoregressive Solution to the Cloud Workflow Scheduling Problem

[원문 열기](https://arxiv.org/abs/2612.06748v1)

## 연결

- 주제: [[vault/Topics/Kubernetes]]
- 최초 수집: [[vault/Daily/2026-12-09|2026-12-09]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`8NF4JH2A`)
- 발행일: 2026-12-04T02:54:08Z
- 저자: Vivek Anand Rajopanth, Rakesh Nagi, Asser Tantawi
- 식별자: `doi:10.48550/arxiv.2612.06748`

## 요약·초록

Efficiently orchestrating large batches of data and compute-intensive workflows is a central challenge for modern cloud platforms. Existing production schedulers rely on hand-crafted heuristics that trade solution quality for speed, whereas exact approaches such as Mixed Integer Linear Programming (MILP) can deliver optimal schedules that are prohibitively slow for use in practice. We introduce HeatFlow, an MILP-aided, non-autoregressive Graph Neural Network (GNN) framework with low scheduling latency for the cloud workflow scheduling problem. HeatFlow consists of GNNs that predict an ordering of operations along with an allocation of operations to resources. The resulting "heat maps" are decoded using a lightweight heuristic that guarantees feasibility. Training labels are harvested offline from an MILP that accounts for all relevant constraints in the cloud environment. Experiments on the TPCH and Alibaba traces demonstrate that HeatFlow attains gaps of 5.44% and 2.91% respectively compared to the best known incumbent, and around a 53% improvement over the best heuristic baseline on the synthetic SRASearch dataset. Furthermore, experiments conducted on a simulated Kubernetes KWOK cluster validate HeatFlow's robustness, outperforming heuristic baselines on average by around 8-11% even in the presence of pod lifecycle uncertainties, highlighting the promise of learning-augmented optimization for cloud schedulers and for other similar combinatorial problems.

## 내 메모
