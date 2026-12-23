---
type: research-source
item_id: 4019
title: "Cell-RSI: Recursive Self-Improvement Agents for Cell State Evolution in Embryo Development"
source: "arxiv"
published: "2026-12-19T14:33:36Z"
first_seen: "2026-12-23"
review_status: "pending"
canonical_key: "arxiv:2612.32220"
url: "https://arxiv.org/abs/2612.32220v1"
generated_by: codex-research-db
aliases:
  - "Cell-RSI: Recursive Self-Improvement Agents for Cell State Evolution in Embryo Development"
topics:
  - "self-evolving-harness"
---

# Cell-RSI: Recursive Self-Improvement Agents for Cell State Evolution in Embryo Development

[원문 열기](https://arxiv.org/abs/2612.32220v1)

## 연결

- 주제: [[vault/Topics/Self-evolving harness]]
- 최초 수집: [[vault/Daily/2026-12-23|2026-12-23]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`IG56X7H3`)
- 발행일: 2026-12-19T14:33:36Z
- 저자: Yang Liu, He Wang, Qianqian Xu, Peisong Wen, Siran Dai, Qingming Huang
- 식별자: `arxiv:2612.32220`

## 요약·초록

Virtual embryo modeling aims to predict how embryonic cells modulate gene expression, organize into 3D tissues, and respond to genetic perturbations. Because single-cell and spatial transcriptomic profiles capture only static snapshots of embryos, uncovering the biological principles that govern cellular evolution across unobserved stages and knockouts remains difficult. Recent autonomous agents can iteratively discover and test such developmental rules from data, yet optimizing a scalar validation score alone can erode cellular heterogeneity or deplete major lineages. To this end, we present Cell-RSI, a recursive self-improvement framework that models each developmental task as constrained cell-state evolution with explicit verification and decision control. Under a fixed policy, toolset, and evaluator, one agent alternates among three roles. The Executor proposes model edits, the Verifier runs matched-seed validation and post-refit biological checks, and the Monitor accepts or rejects updates and logs failures for the next round. Across T1, T2 Embryo, T2 Heart, and T3, Cell-RSI improved local accuracy over baselines while rejecting biologically invalid updates and recovering developmental patterns. On the Phase 3 Agent Track test-set leaderboard of the NeurIPS 2026 Virtual Embryo Challenge, our team, MR-CAS, ranked first with a weighted composite score of 238.34.

## 내 메모
