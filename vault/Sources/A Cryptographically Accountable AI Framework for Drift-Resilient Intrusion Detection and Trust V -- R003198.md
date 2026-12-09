---
type: research-source
item_id: 3198
title: "A Cryptographically Accountable AI Framework for Drift-Resilient Intrusion Detection and Trust Validated Mitigation in Cloud Services"
source: "openalex"
published: "2026-12-02"
first_seen: "2026-12-09"
review_status: "pending"
canonical_key: "doi:10.5815/ijitcs.2026.06.10"
url: "https://doi.org/10.5815/ijitcs.2026.06.10"
generated_by: codex-research-db
aliases:
  - "A Cryptographically Accountable AI Framework for Drift-Resilient Intrusion Detection and Trust Validated Mitigation in Cloud Services"
topics:
  - "cloud-infrastructure"
  - "kubernetes"
---

# A Cryptographically Accountable AI Framework for Drift-Resilient Intrusion Detection and Trust Validated Mitigation in Cloud Services

[원문 열기](https://doi.org/10.5815/ijitcs.2026.06.10)

## 연결

- 주제: [[vault/Topics/Cloud infrastructure]], [[vault/Topics/Kubernetes]]
- 최초 수집: [[vault/Daily/2026-12-09|2026-12-09]]
- 수집 채널: `openalex`
- 검토 상태: `pending`
- Zotero: created (`GQVMZGQ8`)
- 발행일: 2026-12-02
- 저자: Shubhangi S. Shambharkar, Latesh Malik
- 식별자: `doi:10.5815/ijitcs.2026.06.10`

## 요약·초록

Elastic, multi-tenant cloud infrastructures are characterized by continuous workload migration, container orchestration, and cross-service API interactions that expand the attack surface in the face of increasing amounts of data samples. In these systems, there exist high dimensional streams of telemetry data, comprising network, system, virtual machine, and container level signals. The statistical characteristics of the data change constantly. Most current intrusion detection architectures are unable to provide a solution to this issue as most use static feature selection and shallow correlation analysis, along with post-hoc remediation techniques. Additionally, many graph based detection algorithms do not effectively model relationships between the various components in a distributed cloud environment; and most reinforcement learning based mitigation architectures require stable parameters which is difficult to achieve when dealing with adversarially induced changes in the security problem space. Further, all previous uses of blockchain technology have been limited to utilizing generic consensus mechanisms that add delay and consume excessive amounts of energy without taking into account the need for adaptive security reliability guarantees, thus creating separate pipelines for detection, mitigation and trust Validation in Process. This paper presents a blockchain-integrated AI-driven threat intelligence architecture consisting of an advanced multi-stage processing pipeline and five analytically coupled security modules. Before being sent through the detection module, the data set undergoes Temporal Aware Stability Feature Screening (TASFS) to reduce the number of redundant telemetry features while preserving the discriminative capabilities of those features that signal attacks; Graph-Hyperedge Dependency Network (GHDN), to model dependencies among features generated from different sources, Energy Preserving Contrastive Subspace Filtering (EPCSF), to preserve the energy properties of the subspace; Meta-Adaptive Drift Resilient Feature Selection (MADRFS), to identify relevant features that continue to be relevant despite changes in the underlying distribution of the data; and Quantum Inspired Adaptive Reinforcement Feature Selection (QIAFRS), to identify relevant features that can adaptively adjust to changing conditions in the security problem space. The number of redundant features is reduced to near 90–95%. After TASFS and QIAFRS, the remaining features are subjected to CE-DFA for causal entropy based compression, after which they are then passed to HGTA IDS which uses spectral hypergraph attention to model the relationships between features at different levels of abstraction in order to perform propagation aware detection of threats. Once the decision has been made to contain a detected threat, ARCO Mitigator will perform SLA compliant containment through constrained reinforcement learning. TB DAGC will then validate the mitigation decision made by ARCO Mitigator, through trust weighted blockchain consensus. Finally, the last module ZK AIS, will enable privacy preserving validation of mitigation decisions, through zero knowledge attestation. Experimental results show dimensionality reduction above 95%, AUC of greater than 0.98, containment latency of less than two seconds, consensus finality of less than one second, and validation of proofs in less than 50ms, thus converting cloud security into a scalable, accountable and privacy preserving defensive ecosystem.

## 내 메모
