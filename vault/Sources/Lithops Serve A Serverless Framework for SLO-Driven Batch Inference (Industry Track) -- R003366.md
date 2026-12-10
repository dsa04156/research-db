---
type: research-source
item_id: 3366
title: "Lithops Serve: A Serverless Framework for SLO-Driven Batch Inference (Industry Track)"
source: "openalex"
published: "2026-12-08"
first_seen: "2026-12-11"
review_status: "pending"
canonical_key: "doi:10.1145/3801920.3861033"
url: "https://doi.org/10.1145/3801920.3861033"
generated_by: codex-research-db
aliases:
  - "Lithops Serve: A Serverless Framework for SLO-Driven Batch Inference (Industry Track)"
topics:
  - "cloud-infrastructure"
---

# Lithops Serve: A Serverless Framework for SLO-Driven Batch Inference (Industry Track)

[원문 열기](https://doi.org/10.1145/3801920.3861033)

## 연결

- 주제: [[vault/Topics/Cloud infrastructure]]
- 최초 수집: [[vault/Daily/2026-12-11|2026-12-11]]
- 수집 채널: `openalex`
- 검토 상태: `pending`
- Zotero: created (`7GFPIV8S`)
- 발행일: 2026-12-08
- 저자: Josep Calero, Marc Sánchez‐Artigas, S. R. Mamedov, André Martin, Theodore Alexandrov
- 식별자: `doi:10.1145/3801920.3861033`

## 요약·초록

Batch inference is increasingly used for latency-tolerant workloads, but production-grade platforms provide little control over resource provisioning, typically separating batch, serverless, and confidential execution. We present Lithops Serve, a serverless batch-inference framework that provisions heterogeneous resources according to application-level service-level objectives (SLOs), such as target job completion time. Lithops Serve supports serverless CPUs, GPUs, serverless-assisted GPU execution, and TEE-backed confidential inference via a unified interface. We evaluated it using a one-week Metaspace production trace of 321 jobs and 1.15M images, along with diverse and modern ML models. On a 35K-image batch job, Lithops Serve completed inference in 150 s at $0.08, delivering a better cost-performance tradeoff than Ray, SageMaker, ECS, and Batch. Across the one-week trace, it yielded full SLO compliance. For larger models, SLO-driven heterogeneous provisioning reduced cost by up to 6.3× over AWS Lambda-only execution while keeping full SLO guarantees.

## 내 메모
