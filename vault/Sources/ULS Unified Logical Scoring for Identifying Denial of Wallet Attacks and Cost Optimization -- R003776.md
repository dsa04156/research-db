---
type: research-source
item_id: 3776
title: "ULS: Unified Logical Scoring for Identifying Denial of Wallet Attacks and Cost Optimization"
source: "openalex"
published: "2026-12-15"
first_seen: "2026-12-18"
review_status: "pending"
canonical_key: "doi:10.1145/3871835"
url: "https://doi.org/10.1145/3871835"
generated_by: codex-research-db
aliases:
  - "ULS: Unified Logical Scoring for Identifying Denial of Wallet Attacks and Cost Optimization"
topics:
  - "cloud-infrastructure"
---

# ULS: Unified Logical Scoring for Identifying Denial of Wallet Attacks and Cost Optimization

[원문 열기](https://doi.org/10.1145/3871835)

## 연결

- 주제: [[vault/Topics/Cloud infrastructure]]
- 최초 수집: [[vault/Daily/2026-12-18|2026-12-18]]
- 수집 채널: `openalex`
- 검토 상태: `pending`
- Zotero: created (`TMHGCEG9`)
- 발행일: 2026-12-15
- 저자: Sunit Mistry, Zinuo Cai, Frimpong Atta Junior Osei, Ruhui Ma, Haibing Guan, Rajkumar Buyya
- 식별자: `doi:10.1145/3871835`

## 요약·초록

Serverless platforms provide flexible Pay-as-you-go (PAYGO) pricing, allowing tenants to scale resources as needed. However, this elasticity expands the cost attack surface, including Denial-of-Service (DoS) and, more specifically, Denial-of-Wallet (DoW) attacks, which can significantly amplify costs through unnecessary workloads. A key challenge is that existing learning-based detectors typically rely on labeled data and require frequent retraining. This reliance becomes fragile when traffic patterns change rapidly, and labels fail to keep pace with actual behavior. To address these limitations, we propose a dynamic scoring method that self-measures traffic patterns and detects anomaly signals in real-time. Our proposed method, Unified Logical Scoring (ULS), employs deterministic guardrails and a statistically derived score based on standard signals. (1) We design an operational architecture to track inter-arrival times, normalized CPU and memory usage, and invocation diversity. Next, we score each event and establish decision boundaries using a rolling mean and standard deviation. (2) The system triggers an alert when guardrails are repeatedly breached. (3) We implement ULS as a sideCAR (Cost Avoidance Ratio) for each function and evaluate it across several cost-amplifying scenarios. Our model achieved average detection accuracies of \(96.16\% \) and \(97.89\% \) on AWS under the 1 and 10-attack-node configurations, respectively. The corresponding accuracies were \(95.82\% \) and \(97.56\% \) on Alibaba Cloud, \(96.25\% \) and \(97.89\% \) on GCP, and \(95.28\% \) and \(97.07\% \) on Azure, with minimal detection delays, where the system maintains low compute overhead and cost efficiency.

## 내 메모
