---
type: research-source
item_id: 4316
title: "A Survey of AWS-Based Distributed Systems for High-Traffic Content Delivery and Service Reliability"
source: "openalex"
published: "2026-12-24"
first_seen: "2026-12-30"
review_status: "pending"
canonical_key: "doi:10.70917/ijcisim-2026-6232"
url: "https://doi.org/10.70917/ijcisim-2026-6232"
generated_by: codex-research-db
aliases:
  - "A Survey of AWS-Based Distributed Systems for High-Traffic Content Delivery and Service Reliability"
topics:
  - "cloud-infrastructure"
---

# A Survey of AWS-Based Distributed Systems for High-Traffic Content Delivery and Service Reliability

[원문 열기](https://doi.org/10.70917/ijcisim-2026-6232)

## 연결

- 주제: [[vault/Topics/Cloud infrastructure]]
- 최초 수집: [[vault/Daily/2026-12-30|2026-12-30]]
- 수집 채널: `openalex`
- 검토 상태: `pending`
- Zotero: created (`QE8Z3GEE`)
- 발행일: 2026-12-24
- 저자: Amit Mishra
- 식별자: `doi:10.70917/ijcisim-2026-6232`

## 요약·초록

Scalable distributed architectures that guarantee effective content distribution and service dependability are now necessary due to the growing demand for online applications, e-commerce platforms, and digital content services. This study presents a survey and experimental evaluation of distributed systems based on AWS, with an emphasis on infrastructure architecture, application performance, network latency, caching techniques, and reliability assessment. Infrastructure validation and application development are examined using a Terraform-based infrastructure setup and a Python-based FastAPI application. Locust is used for experimental assessment across various workload scenarios, and several datasets are examined to analyse internet traffic characteristics, cache replacement policies, inter-region network latency, and microservice fault distribution. During API-intensive testing, the application achieves a maximum throughput of 90.12 requests per second, with no errors observed across the assessed workloads. The greatest median round-trip time between the chosen areas, according to network analysis, is 230.34 ms. According to cache simulation, LFU outperforms LRU in terms of hit rates at lower cache capacities, but as capacity rises, their performance converges. Furthermore, 111 test cases without failures are recorded via automated testing. The results highlight crucial factors to consider when creating dependable and scalable cloud-oriented distributed systems. Future assessment still requires actual AWS deployment and cloud-based performance validation.

## 내 메모
