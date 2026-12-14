---
type: research-source
item_id: 3417
title: "RoMem: Role-Owned Memory with Collaboration Traces for Multi-Agent Systems"
source: "arxiv"
published: "2026-12-10T17:09:35Z"
first_seen: "2026-12-14"
review_status: "pending"
canonical_key: "arxiv:2612.17124"
url: "https://arxiv.org/abs/2612.17124v1"
generated_by: codex-research-db
aliases:
  - "RoMem: Role-Owned Memory with Collaboration Traces for Multi-Agent Systems"
topics:
  - "ai-agents"
---

# RoMem: Role-Owned Memory with Collaboration Traces for Multi-Agent Systems

[원문 열기](https://arxiv.org/abs/2612.17124v1)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-14|2026-12-14]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`NUV4M8KH`)
- 발행일: 2026-12-10T17:09:35Z
- 저자: Yuanyuan Liu, Zhenbo Fu, Chaoyi Chen, Qiange Wang, Yanfeng Zhang
- 식별자: `arxiv:2612.17124`

## 요약·초록

LLM-based multi-agent systems (MAS) solve complex tasks through role specialization and collaboration, but continual improvement requires reusing past collaborative experience. Existing MAS memory designs are commonly shared, role-aware, or decentralized, yet many still organize memory around task- or episode-level histories. This creates a structural mismatch with how MAS collaborative experience is generated: it emerges from agent-owned structured records connected by communication, handoffs, feedback, and dependencies. We propose RoMem, a role-owned memory framework that aligns memory organization with this collaborative generation process. RoMem stores agent-produced records in owner-specific raw memory pools, represents collaboration traces with a SegmentGraph, and evolves recurring patterns into private, pairwise, and subteam insights. During retrieval, complete raw records remain directly accessible only to their owners, while graph-hop retrieval exposes controlled graph views and scoped insights for role-aware memory augmentation. Experiments on MARBLE/MultiAgentBench and G-Memory show that RoMem achieves the highest overall average score of 67.94, outperforming the strongest baseline by 5.69 points. Across nine framework-task settings under AutoGen, DyLAN, and MacNet, RoMem obtains the best result in eight cases while maintaining favorable runtime-token trade-offs. These results suggest that MAS memory should preserve record ownership, collaboration structure, and evidence-grounded reusable experience.

## 내 메모
