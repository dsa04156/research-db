---
type: research-source
item_id: 3362
title: "Forecast-Aware DRL-GNN Scheduling in the Cloud-Edge Continuum"
source: "openalex"
published: "2026-12-08"
first_seen: "2026-12-11"
review_status: "pending"
canonical_key: "doi:10.21203/rs.3.rs-11898554/v1"
url: "https://doi.org/10.21203/rs.3.rs-11898554/v1"
generated_by: codex-research-db
aliases:
  - "Forecast-Aware DRL-GNN Scheduling in the Cloud-Edge Continuum"
topics:
  - "edge-computing"
  - "kubernetes"
---

# Forecast-Aware DRL-GNN Scheduling in the Cloud-Edge Continuum

[원문 열기](https://doi.org/10.21203/rs.3.rs-11898554/v1)

## 연결

- 주제: [[vault/Topics/Edge computing]], [[vault/Topics/Kubernetes]]
- 최초 수집: [[vault/Daily/2026-12-11|2026-12-11]]
- 수집 채널: `openalex`
- 검토 상태: `pending`
- Zotero: created (`C7283J67`)
- 발행일: 2026-12-08
- 저자: Thanasis Kotsiopoulos, Jaime Flor, Giorgos Thanasoulis, Ioanna Angeliki Kapetanidou, Matilde Julián, Ignacio Lacalle, Mafalda Santos, Alexandre Ulisses, Aleksandra Swoboda, Marek Buchta, Konstantinos Votis, Alexandros Nizamis
- 식별자: `doi:10.21203/rs.3.rs-11898554/v1`

## 요약·초록

Forecast-aware orchestration across the cloud-edge continuum must account for heterogeneous infrastructure, runtime telemetry, predicted power demand, and the cumulative resource requirements of data-driven applications. Building on our earlier Deep Reinforcement Learning and Graph Neural Network scheduler, this work extends task allocation from synthetic workflows to workload inventories and Kubernetes telemetry from two real life use cases of the ENACT project. A predictor supplies additional CPU, memory, and power demand for each workload and candidate node. The single-cluster scheduler introduces oracle-guided pretraining, input feature normalization, an explicit graph-to-action representation, and cumulative resource accounting. A multicluster extension represents clusters, nodes, tools, and pods in a common graph and enforces placement of each tool within one cluster. We consider both a normalized resource-and-power reward and a power-headroom reward that balances predicted power against additional CPU and memory pressure. The evaluation uses two pilot cases from the ENACT EU project, namely the EVS multimedia workloads and the Fujitsu Digital Twin workloads. On the recorded pilot snapshots, DRL reduces normalized cost relative to a resource-aware heuristic by 9.30\% for EVS and 2.74\% for FUJ under the resource reward, and by 7.65\% and 21.07\%, respectively, under the power-headroom reward. The power-headroom policy also increases minimum CPU headroom in EVS by 15.82 percentage points relative to the heuristic. All evaluated allocations schedule the complete workload batch while satisfying the modeled resource constraints and, for FUJ, tool-level cluster affinity.

## 내 메모
