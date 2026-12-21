---
type: research-source
item_id: 3937
title: "CloudCover: Enforcement of Multi-Hop Network Connections in Microservice Deployments"
source: "arxiv"
published: "2026-12-17T13:50:34Z"
first_seen: "2026-12-22"
review_status: "pending"
canonical_key: "doi:10.1109/acsac63791.2024.00095"
url: "https://arxiv.org/abs/2612.29902v1"
generated_by: codex-research-db
aliases:
  - "CloudCover: Enforcement of Multi-Hop Network Connections in Microservice Deployments"
topics:
  - "cloud-infrastructure"
---

# CloudCover: Enforcement of Multi-Hop Network Connections in Microservice Deployments

[원문 열기](https://arxiv.org/abs/2612.29902v1)

## 연결

- 주제: [[vault/Topics/Cloud infrastructure]]
- 최초 수집: [[vault/Daily/2026-12-22|2026-12-22]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`8ZSFS9R9`)
- 발행일: 2026-12-17T13:50:34Z
- 저자: Dalton A. Brucker-Hahn, Wang Feng, Shanchao Li, Matthew Petillo, Alexandru G. Bardas, Drew Davidson, Yuede Ji
- 식별자: `doi:10.1109/acsac63791.2024.00095`

## 요약·초록

Microservices have emerged as a strong architecture for large-scale, distributed systems in the context of cloud computing and containerization. However, the size and complexity of microservice systems have strained current access control mechanisms. Intricate dependency structures, such as multi-hop dependency chains, go uncaptured by existing access control mechanisms and leave microservice deployments open to adversarial actions and influence. This work introduces CloudCover, an access control mechanism and enforcement framework for microservices. CloudCover provides holistic, deployment-wide analysis of microservice operations and behaviors. It implements a verification-in-the-loop access control approach, mitigating multi-hop microservice threats through control-flow integrity checks. We evaluate these domain-relevant multi-hop threats and CloudCover under existing, real-world scenarios such as Istio's open-source microservice example and under theoretic and synthetic network loads of 10,000 requests per second. Our results show that CloudCover is appropriate for use in real deployments, requiring no microservice code changes by administrators.

## 내 메모
