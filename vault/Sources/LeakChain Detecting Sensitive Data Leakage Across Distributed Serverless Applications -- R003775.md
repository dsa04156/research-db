---
type: research-source
item_id: 3775
title: "LeakChain: Detecting Sensitive Data Leakage Across Distributed Serverless Applications"
source: "openalex"
published: "2026-12-16"
first_seen: "2026-12-18"
review_status: "pending"
canonical_key: "doi:10.48550/arxiv.2612.26063"
url: "https://arxiv.org/abs/2612.26063"
generated_by: codex-research-db
aliases:
  - "LeakChain: Detecting Sensitive Data Leakage Across Distributed Serverless Applications"
topics:
  - "cloud-infrastructure"
---

# LeakChain: Detecting Sensitive Data Leakage Across Distributed Serverless Applications

[원문 열기](https://arxiv.org/abs/2612.26063)

## 연결

- 주제: [[vault/Topics/Cloud infrastructure]]
- 최초 수집: [[vault/Daily/2026-12-18|2026-12-18]]
- 수집 채널: `openalex`
- 검토 상태: `pending`
- Zotero: created (`Q7A6NJ4J`)
- 발행일: 2026-12-16
- 저자: Maryam Rostamipoor, Aliakbar Sadeghi, Michalis Polychronakis
- 식별자: `doi:10.48550/arxiv.2612.26063`

## 요약·초록

Serverless applications routinely handle sensitive data such as API keys, access tokens, and database credentials, which flow across functions via queues, storage buckets, databases, and other services. Existing static analysis tools are not designed to track sensitive data across these service boundaries, nor do they account for potential misconfigurations of the cloud resources through which data flows. We present LeakChain, a static analysis framework that detects sensitive data leakage in serverless applications by combining taint tracking with Infrastructure-as-Code (IaC)-derived execution semantics and resource security configurations. LeakChain extracts function trigger relationships and misconfiguration annotations from IaC templates, and uses them to augment a unified taint analysis that tracks sensitive data across intra-function, inter-function, and service-mediated paths. We implemented LeakChain on top of CodeQL for Python-based AWS Lambda applications deployed with the Serverless Framework and AWS SAM, and evaluate it on LeakBench, a purpose-built benchmark comprising 36 serverless applications, as well as 1,698 real-world multi-function, multi-service applications from GitHub. LeakChain achieves 100% precision and 92.4% recall on LeakBench, and detects 1,170 sensitive data exposure flows in the real-world study, 880 of which are manually confirmed (75.2% precision). Nearly half of the detected flows (44.2%) cross function or service boundaries, exposures that are invisible to conventional code-only analysis, while 83% of the applications that deliver sensitive data to a cloud service send it to at least one resource their own IaC leaves insecurely configured.

## 내 메모
