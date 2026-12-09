---
type: research-source
item_id: 3210
title: "Federated Learning for Adaptive Object Detection in Multi-Agent UAV Swarms Under Non-IID Data Conditions"
source: "openalex"
published: "2026-12-07"
first_seen: "2026-12-09"
review_status: "pending"
canonical_key: "doi:10.47852/bonviewjcce620210436"
url: "https://doi.org/10.47852/bonviewjcce620210436"
generated_by: codex-research-db
aliases:
  - "Federated Learning for Adaptive Object Detection in Multi-Agent UAV Swarms Under Non-IID Data Conditions"
topics:
  - "ai-agents"
---

# Federated Learning for Adaptive Object Detection in Multi-Agent UAV Swarms Under Non-IID Data Conditions

[원문 열기](https://doi.org/10.47852/bonviewjcce620210436)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-09|2026-12-09]]
- 수집 채널: `openalex`
- 검토 상태: `pending`
- Zotero: created (`7SKI5UDV`)
- 발행일: 2026-12-07
- 저자: Daniyar Kyzyrov, Saya Sapakova, Аскар Сапаков, Sakhybay Tynymbayev, Meruert Beibitzhan
- 식별자: `doi:10.47852/bonviewjcce620210436`

## 요약·초록

Unmanned aerial vehicle (UAV) swarms operating in distributed environments generate heterogeneous visual data reflecting diverse scenes, object scales, and class distributions across individual agents. Centralizing such data introduces significant privacy risks and communication overhead, rendering conventional deep learning pipelines impractical in bandwidth-constrained deployments. This paper proposes FL-UAV-Det, a federated learning (FL) framework for cooperative object detection across UAV swarms, in which each agent trains a local YOLOv8s-based detector on its onboard data and contributes only model parameter updates to a shared aggregation process. To address the non-independent-and-identically-distributed (non-IID) nature of aerial imagery collected by spatially dispersed drones, we introduce a distribution-aware client weighting scheme that adjusts each agent’s contribution proportionally to the Shannon entropy of its local class distribution. Experiments on the VisDrone2019-DET benchmark with scene-based partitioning across N = 10 simulated UAV clients demonstrate that FL-UAV-Det achieves mAP@0.5 = 0.2397 at round 20, outperforming vanilla FedAvg (0.2220 at round 50) by 1.77 percentage points and FedProx (0.2385 at round 20) by 0.12 percentage points, while reducing per-round communication volume by 60.8% through selective backbone freezing. The framework reaches 90% of its final accuracy within 5 communication rounds, compared to 40 rounds for FedAvg. Received: 17 May 2026 | Revised: 27 August 2026 | Accepted: 20 October 2026 Conflicts of Interest The authors declare that they have no conflicts of interest to this work. Data Availability Statement Data are available from the corresponding author upon reasonable request. Author Contribution Statement Daniyar Kyzyrov: Conceptualization, Methodology, Validation, Investigation, Resources, Data curation, Writing – original draft, Writing – review & editing, Visualization, Software. Saya Sapakova: Supervision, Project administration, Investigation, Validation, Formal analysis, Writing – review & editing, Visualization, Resources. Askar Sapakov: Resources, Supervision, Writing – review & editing. Sakhybay Tynymbayev: Supervision, Resources. Meruert Beibitzhan: Writing – review & editing, Supervision, Resources.

## 내 메모
