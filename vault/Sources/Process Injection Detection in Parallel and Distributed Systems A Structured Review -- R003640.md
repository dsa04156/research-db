---
type: research-source
item_id: 3640
title: "Process Injection Detection in Parallel and Distributed Systems: A Structured Review"
source: "openalex"
published: "2026-12-13"
first_seen: "2026-12-16"
review_status: "pending"
canonical_key: "doi:10.5281/zenodo.25151129"
url: "https://doi.org/10.5281/zenodo.25151129"
generated_by: codex-research-db
aliases:
  - "Process Injection Detection in Parallel and Distributed Systems: A Structured Review"
topics:
  - "cloud-infrastructure"
---

# Process Injection Detection in Parallel and Distributed Systems: A Structured Review

[원문 열기](https://doi.org/10.5281/zenodo.25151129)

## 연결

- 주제: [[vault/Topics/Cloud infrastructure]]
- 최초 수집: [[vault/Daily/2026-12-16|2026-12-16]]
- 수집 채널: `openalex`
- 검토 상태: `pending`
- Zotero: created (`EQMKPN7N`)
- 발행일: 2026-12-13
- 저자: Alyan Gulzar, Muhammad Faisal Farooq, Muhammad Sameer Malik, Muhammad Jalal Shah
- 식별자: `doi:10.5281/zenodo.25151129`

## 요약·초록

Process injection is a class of operating-system techniques through which code or execution state is introduced into, or redirected within, another process. It has legitimate uses in debugging, instrumentation, accessibility, compatibility, and runtime monitoring, but it is also used by malware to obscure code provenance and make activity appear under a trusted process identity. Detection becomes more demanding in parallel and distributed environments, where process and thread populations are large, workload identities change, and telemetry must be correlated across hosts, containers, and virtual machines. This review connects process-injection mechanisms and defensive observability with the execution, identity, synchronization, and communication concerns of parallel and distributed computing. It identifies where current evidence is endpoint-focused and where multi-node validation remains absent. The paper presents a structured narrative review and comparative synthesis of selected peer-reviewed studies, official threat taxonomies, standards, and technical documentation. Windows, Linux, and macOS detection contexts are discussed, while Android runtime instrumentation is treated as related dual-use evidence. No new malware experiment or detector implementation is claimed. The review compares signature-based, behavioral, memory-forensic, operating-system telemetry, network-aware, endpoint-response, and machine-learning approaches. Study-specific numerical results are retained with their original context and are not pooled. A conceptual cross-layer architecture and benchmark design are proposed, with research needs in representative datasets, distributed event ordering, benign instrumentation baselines, telemetry overhead, cross-platform abstraction, and reproducibility. The proposed architecture remains unimplemented and unevaluated.

## 내 메모
