---
type: research-source
item_id: 3350
title: "Life in the Fast Lane: Scaling Agent Sandboxes with Cross-Node Fan-Out"
source: "arxiv"
published: "2026-12-09T05:56:19Z"
first_seen: "2026-12-11"
review_status: "pending"
canonical_key: "doi:10.48550/arxiv.2612.14394"
url: "https://arxiv.org/abs/2612.14394v1"
generated_by: codex-research-db
aliases:
  - "Life in the Fast Lane: Scaling Agent Sandboxes with Cross-Node Fan-Out"
topics:
  - "ai-agents"
---

# Life in the Fast Lane: Scaling Agent Sandboxes with Cross-Node Fan-Out

[원문 열기](https://arxiv.org/abs/2612.14394v1)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-11|2026-12-11]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`FXSD7NGK`)
- 발행일: 2026-12-09T05:56:19Z
- 저자: Yanbo Zhou, Jinyoung Moon, Anisa Su, Kyumin Park, Dongjoo Seo, Zaifeng Pan, Yufei Ding, Steven Swanson
- 식별자: `doi:10.48550/arxiv.2612.14394`

## 요약·초록

AI agents increasingly use tree-structured or parallel search to explore multiple trajectories. To support these search strategies, modern agent-cloud platforms provide sandbox fork as a service, allowing agents to reuse execution states without replaying the entire action history. However, scaling beyond one node requires sharing captured sandbox states via distributed file systems (DFSs) and thus introduces substantial overhead when workloads outgrow a single node's capacity. In this paper, we present Yucca, a memory management system for microVM sandboxes that enables direct sandbox fan-out across nodes over CXL fabrics. Yucca allows AI agents to efficiently branch their runtime states at any intermediate decision point and scale across the compute resources available throughout the entire rack. Evaluated on a real CXL 2.0 memory pool, Yucca achieves remote forks in 40--90 ms, outperforming E2B with DFS by 12.1--243.9$\times$ and the Firecracker baselines with CXL by 2.5--257.2$\times$. Across eight agent workloads, Yucca achieves geometric-mean speedups of 4.69$\times$ over E2B with DFS and 1.74--2.11$\times$ over Firecracker baselines with CXL.

## 내 메모
