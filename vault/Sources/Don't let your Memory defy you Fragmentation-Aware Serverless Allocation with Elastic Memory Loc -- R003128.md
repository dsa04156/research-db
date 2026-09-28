---
type: research-source
item_id: 3128
title: "Don't let your Memory defy you: Fragmentation-Aware Serverless Allocation with Elastic Memory Locality"
source: "kurate"
published: "2026-09-22T14:19:43Z"
first_seen: "2026-09-28"
review_status: "pending"
canonical_key: "arxiv:2609.26476"
url: "http://arxiv.org/abs/2609.26476v1"
generated_by: codex-research-db
aliases:
  - "Don't let your Memory defy you: Fragmentation-Aware Serverless Allocation with Elastic Memory Locality"
topics:
  - "cloud-infrastructure"
---

# Don't let your Memory defy you: Fragmentation-Aware Serverless Allocation with Elastic Memory Locality

[원문 열기](http://arxiv.org/abs/2609.26476v1)

## 연결

- 주제: [[vault/Topics/Cloud infrastructure]]
- 최초 수집: [[vault/Daily/2026-09-28|2026-09-28]]
- 수집 채널: `kurate`
- 검토 상태: `pending`
- Zotero: created (`235KRQNC`)
- 발행일: 2026-09-22T14:19:43Z
- 저자: Achilleas Tzenetopoulos, Dimosthenis Masouros, Sotirios Xydis, Francky Catthoor, Dimitrios Soudris
- 식별자: `arxiv:2609.26476`

## 요약·초록

Serverless platforms commonly rely on bundled, memory-centric configurations, where CPU capacity follows the specified memory size. Resource decoupling reduces this waste, but can create external fragmentation by producing diverse CPU-memory shapes that leave residual capacity stranded across nodes. Memory disaggregation and tiering can turn these resource holes into usable capacity by enabling elastic memory locality, where instances use different mixes of local and remote memory. In this paper, we present Memoryless, a fragmentation-aware resource manager that exposes memory locality as a serverless control-plane primitive. Memoryless jointly selects and places function variants that differ in their compute allocation and memory-locality ratio. This allows the scheduler to match instance shapes to fragmented node capacity while preserving SLOs. We implement Memoryless on top of Knative and evaluate it with trace-driven workloads. Compared to state-of-the-art serverless placement frameworks, Memoryless reduces node usage by up to 40% in steady state and 46% at peak, while keeping SLO violations within 3%. It also reduces CPU stranding by 44%, showing that elastic memory locality can convert fragmented node capacity into usable resources.

## 내 메모


