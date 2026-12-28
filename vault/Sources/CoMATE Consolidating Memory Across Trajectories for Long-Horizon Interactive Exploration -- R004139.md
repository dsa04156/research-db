---
type: research-source
item_id: 4139
title: "CoMATE: Consolidating Memory Across Trajectories for Long-Horizon Interactive Exploration"
source: "arxiv"
published: "2026-12-23T09:36:57Z"
first_seen: "2026-12-28"
review_status: "pending"
canonical_key: "arxiv:2612.38711"
url: "https://arxiv.org/abs/2612.38711v1"
generated_by: codex-research-db
aliases:
  - "CoMATE: Consolidating Memory Across Trajectories for Long-Horizon Interactive Exploration"
topics:
  - "self-evolving-harness"
---

# CoMATE: Consolidating Memory Across Trajectories for Long-Horizon Interactive Exploration

[원문 열기](https://arxiv.org/abs/2612.38711v1)

## 연결

- 주제: [[vault/Topics/Self-evolving harness]]
- 최초 수집: [[vault/Daily/2026-12-28|2026-12-28]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`6KIBS9IA`)
- 발행일: 2026-12-23T09:36:57Z
- 저자: Jinsong Li, Xiaoyi Dong, Dongdong Chen, Dahua Lin
- 식별자: `arxiv:2612.38711`

## 요약·초록

As agents take on increasingly complex and demanding tasks, reliable long-horizon performance is becoming essential but remains difficult to achieve. This difficulty is evident in long-horizon interactive exploration, where ARC-AGI-3 remains very hard for frontier models in official direct-play evaluations. Parallel exploration at test time can improve performance by generating complementary experience, but shared notes alone do not establish which claims are supported, when they apply, or how conflicting accounts should be reconciled. We introduce CoMATE, an evidence-grounded memory consolidation framework. A fresh-context model examines agents' written memories and observer-view trajectories, producing collective entries with supporting evidence, epistemic status, and applicability conditions. Agents query this knowledge during subsequent exploration. Because results on ARC-AGI-3 depend heavily on the agent harness, we compare memory treatments under a shared parallel search protocol. Level-wise branching, checkpoint handoff, and retries are common to all conditions, so the no-consolidation baseline also retains a full parallel group at each new level. Under this protocol, CoMATE raises RHAE from 55.1 to 80.1 with six GPT-5.5 agents on the 25 public games, completing 22 games and 171 of 183 levels; nine agents reach 80.9 RHAE and 173 levels. With GPT-5.6 Sol, it raises RHAE from 87.6 to 97.0 and completes all 25 games and 183 levels. Action- and token-budget curves account for both gameplay and memory-related inference, while automated and human audits separately assess memory correctness and citation support. These results support cross-trajectory consolidation on ARC-AGI-3 and its potential for broader long-horizon interactive exploration.

## 내 메모
