---
type: research-source
item_id: 3872
title: "State Elasticity for Distributed HPC Workload"
source: "openalex"
published: "2026-12-15"
first_seen: "2026-12-20"
review_status: "pending"
canonical_key: "url:4e245e452f16fcb399102dd6b7a87b10a1b83942afd179c6bd8e8e94eddb18c6"
url: "https://hdl.handle.net/10919/144085"
generated_by: codex-research-db
aliases:
  - "State Elasticity for Distributed HPC Workload"
topics:
  - "cloud-infrastructure"
---

# State Elasticity for Distributed HPC Workload

[원문 열기](https://hdl.handle.net/10919/144085)

## 연결

- 주제: [[vault/Topics/Cloud infrastructure]]
- 최초 수집: [[vault/Daily/2026-12-20|2026-12-20]]
- 수집 채널: `openalex`
- 검토 상태: `pending`
- Zotero: created (`2GKJIA8R`)
- 발행일: 2026-12-15
- 저자: Shunyu Yao
- 식별자: `url:4e245e452f16fcb399102dd6b7a87b10a1b83942afd179c6bd8e8e94eddb18c6`

## 요약·초록

This dissertation investigates how scientific computing workloads, traditionally designed for static and dedicated HPC clusters, can run efficiently on elastic and shared cloud infrastructure. The central idea is that the runtime and workflow layers beneath scientific applications should absorb cloud properties such as preemption, elasticity, and fine grained resource billing, rather than requiring scientists to restructure their codes. We study this idea at three levels of the scientific software stack, from individual programs to complete simulation workflows. This dissertation develops: (i) AutoFaaS, an automated approach for decomposing monolithic scientific applications into serverless functions, so that bursty or loosely coupled stages can benefit from on demand cloud execution; (ii) XMPIaaS, a system that makes MPI ranks checkpointable and migratable by extending the MPICH process management layer (PMI, KVS, and Hydra), allowing tightly coupled parallel jobs to survive preemption and relocate across cloud nodes, with the application marking its safe points through a single quiesce call; (iii) DART, a digital twin framework for turbulence simulation that formalizes CFD pipelines as directed acyclic graphs of typed stages, so that a machine-learned surrogate can replace an expensive stage under the same interface, together with a validity trigger that compares the loop's predictions with incoming measurements and reports when the surrogate can no longer be trusted. These contributions demonstrate how execution model transformation, process management, and workflow formalism together enable robust, efficient, and cost effective scientific computing in the cloud.

## 내 메모
