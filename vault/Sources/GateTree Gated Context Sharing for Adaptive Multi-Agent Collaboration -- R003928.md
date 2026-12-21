---
type: research-source
item_id: 3928
title: "GateTree: Gated Context Sharing for Adaptive Multi-Agent Collaboration"
source: "arxiv"
published: "2026-12-18T06:50:30Z"
first_seen: "2026-12-22"
review_status: "pending"
canonical_key: "arxiv:2612.30161"
url: "https://arxiv.org/abs/2612.30161v1"
generated_by: codex-research-db
aliases:
  - "GateTree: Gated Context Sharing for Adaptive Multi-Agent Collaboration"
topics:
  - "ai-agents"
---

# GateTree: Gated Context Sharing for Adaptive Multi-Agent Collaboration

[원문 열기](https://arxiv.org/abs/2612.30161v1)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-22|2026-12-22]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`AWB6NKFV`)
- 발행일: 2026-12-18T06:50:30Z
- 저자: Chen Han, Xijin Tang, Wenxiang Jiao, Yuan Lu, Guo Yi
- 식별자: `arxiv:2612.30161`

## 요약·초록

Parallel multi-agent systems share intermediate findings to coordinate different solution paths. As these paths evolve, however, shared information can become outdated or inapplicable, propagating unsupported assumptions and causing redundant work. Effective collaboration requires selecting information that remains relevant to each branch and adapting its plan accordingly. We introduce GateTree, a multi-agent framework that couples shared-context management with adaptive planning. GateTree maintains two concurrent branches with complementary conservative and exploratory strategies. A GateAgent checks the provenance and scope of shared records and selects context for each branch. An adaptive planner then uses this context and execution feedback to revise branch objectives and verification targets, preserving useful progress while addressing unresolved requirements. Across SWE-bench Pro, text-only HLE, and GAIA2, GateTree achieves the highest average Pass@2 under both backbone models while reducing cost by an average of 30.17% relative to each setting's strongest Pass@2 baseline. Replacing active context management with passive sharing reduces Pass@2 by 11.67 points across three ablation runs. Further analysis shows that selective delivery is most beneficial for long contexts with sparse relevant evidence, whereas full-context delivery can be more effective when relevant evidence is dense.

## 내 메모
