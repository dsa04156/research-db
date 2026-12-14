---
type: research-source
item_id: 3502
title: "CardioCare-AIOps: An Event-Driven, Serverless AIOps Architecture for Real-Time Cardiac Monitoring with Hybrid Anomaly Detection, Fail-Closed Security, and Full-Stack Observability"
source: "openalex"
published: "2026-12-11"
first_seen: "2026-12-15"
review_status: "pending"
canonical_key: "doi:10.5281/zenodo.25089126"
url: "https://doi.org/10.5281/zenodo.25089126"
generated_by: codex-research-db
aliases:
  - "CardioCare-AIOps: An Event-Driven, Serverless AIOps Architecture for Real-Time Cardiac Monitoring with Hybrid Anomaly Detection, Fail-Closed Security, and Full-Stack Observability"
topics:
  - "cloud-infrastructure"
---

# CardioCare-AIOps: An Event-Driven, Serverless AIOps Architecture for Real-Time Cardiac Monitoring with Hybrid Anomaly Detection, Fail-Closed Security, and Full-Stack Observability

[원문 열기](https://doi.org/10.5281/zenodo.25089126)

## 연결

- 주제: [[vault/Topics/Cloud infrastructure]]
- 최초 수집: [[vault/Daily/2026-12-15|2026-12-15]]
- 수집 채널: `openalex`
- 검토 상태: `pending`
- Zotero: created (`NF8AT4CF`)
- 발행일: 2026-12-11
- 저자: Muhammad Raees
- 식별자: `doi:10.5281/zenodo.25089126`

## 요약·초록

Cardiovascular disease remains the leading cause of death worldwide, and intensive-care monitoring generates continuous high-velocity vital-sign and electrocardiogram (ECG) streams that must be analysed in near-real time. This paper presents CardioCare-AIOps, an event-driven, serverless architecture for real-time cardiac monitoring that integrates machine-learning anomaly detection, clinical safety rules, fail-closed security, and full-stack observability into a single, reproducible deployment. The platform replays real MIT-BIH ECG beats as live vital-sign streams across nine simulated intensive-care-unit (ICU) beds, encrypts every event payload with AES-256-GCM at the producer, and transports events over Apache Kafka to a hybrid detection engine. The engine combines a supervised XGBoost ECG-beat classifier, an unsupervised Isolation Forest over a seven-feature vitals vector, and a deterministic clinical-rules override; critical events invoke a scale-to-zero OpenFaaS serverless alert function. Authentication and authorization are enforced through Keycloak (OIDC/JWT) and Open Policy Agent role-based access control in a fail-closed chain, and the entire stack is instrumented with Prometheus, Grafana, Loki, and Jaeger. On a held-out MIT-BIH test set of 21,892 beats, the XGBoost classifier achieves 97.27% accuracy and a weighted one-vs-rest AUC-ROC of 0.9927, with single-beat CPU inference latency of 1.37 ms at the 99th percentile. An automated OWASP ZAP baseline scan reports zero high-, medium-, or low-risk findings. The system is deployed as seventeen containers on a single cloud instance via Docker Compose with a one-command bootstrap, and all configuration, models, and evaluation evidence are openly released. We present the architecture, the hybrid detection methodology, the security and observability design, and an empirical evaluation, and we discuss the explicit limitations of a single-node prototype as a path toward production-grade clinical decision support.

## 내 메모
