---
type: research-source
item_id: 3495
title: "Mallorn: Scale-Invariant Causal Performance Modeling of Cloud Microservices"
source: "arxiv"
published: "2026-12-10T19:31:53Z"
first_seen: "2026-12-15"
review_status: "pending"
canonical_key: "arxiv:2612.17586"
url: "https://arxiv.org/abs/2612.17586v1"
generated_by: codex-research-db
aliases:
  - "Mallorn: Scale-Invariant Causal Performance Modeling of Cloud Microservices"
topics:
  - "kubernetes"
---

# Mallorn: Scale-Invariant Causal Performance Modeling of Cloud Microservices

[원문 열기](https://arxiv.org/abs/2612.17586v1)

## 연결

- 주제: [[vault/Topics/Kubernetes]]
- 최초 수집: [[vault/Daily/2026-12-15|2026-12-15]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`88IKIVP4`)
- 발행일: 2026-12-10T19:31:53Z
- 저자: Han-Ting Liang, Yinjie Zhao, Ang Li, Anya Gill, Chieh-Jan Mike Liang, Indranil Gupta, Francis Y. Yan
- 식별자: `arxiv:2612.17586`

## 요약·초록

Operating cloud microservices requires predicting how system interventions (e.g., scaling replicas or rerouting traffic) would affect end-to-end latency before actually deploying them. Existing learning-based predictors rely on observational correlations that break down under such interventions, while prior causal methods struggle to generalize across deployment scales. We present Mallorn, a scale-invariant causal performance prediction framework for microservices that combines causal inference with learning. Mallorn extracts and composes: it (1) extracts local causal mechanisms among each service instance's workload, configuration, resource state, and latency, and (2) composes them to estimate causal effects on service-level and end-to-end metrics. This design makes the learned mechanisms reusable across deployments, enabling Mallorn to train on data collected in small-scale staging environments-where interventional experiments are practical-and transfer directly to large-scale production clusters. To evaluate Mallorn, we construct a benchmark for interventional performance prediction. It features a 3.76 TB dataset collected from 30,038 controlled experiments across staging (200 vCPUs) and production-scale (2,200 vCPUs) Kubernetes deployments. When trained in staging and tested in the production-scale cluster, Mallorn reduces P95 latency prediction error by 28.1%-53.2% compared with baselines.

## 내 메모
