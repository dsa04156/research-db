---
type: research-source
item_id: 4281
title: "SEAMS: Harness Self-Evolution with Adaptive Modification Scope"
source: "arxiv"
published: "2026-12-28T07:34:03Z"
first_seen: "2026-12-30"
review_status: "pending"
canonical_key: "arxiv:2612.44407"
url: "https://arxiv.org/abs/2612.44407v1"
generated_by: codex-research-db
aliases:
  - "SEAMS: Harness Self-Evolution with Adaptive Modification Scope"
topics:
  - "self-evolving-harness"
---

# SEAMS: Harness Self-Evolution with Adaptive Modification Scope

[원문 열기](https://arxiv.org/abs/2612.44407v1)

## 연결

- 주제: [[vault/Topics/Self-evolving harness]]
- 최초 수집: [[vault/Daily/2026-12-30|2026-12-30]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`G79ISATA`)
- 발행일: 2026-12-28T07:34:03Z
- 저자: Xiaoyang Weng, Baibei Ji, Juntao Li
- 식별자: `arxiv:2612.44407`

## 요약·초록

An agent harness orchestrates prompts, tools, memory, and execution logic, making it a key determinant of task performance-yet also difficult to optimize. Harness self-evolution automates this optimization through execution feedback, but a fixed, predefined modification scope can easily exceed the evolver's capabilities or restrict its ability to explore new opportunities as the harness evolves. To address this limitation, we propose SEAMS (Self-Evolution with Adaptive Modification Scope), which jointly evolves the harness and its modification scope. SEAMS proceeds through three stages: 1) atomic decomposition defines fine-grained editable targets; 2) initial probe selects an initial modification scope through independent probes; and 3) scope-adaptive self-evolution freezes or unfreezes components in response to editing feedback and repair needs. Across three backbone models, SEAMS improves Terminal-Bench 2.1 Pass@1 by 3.37--4.49 percentage points over the strongest evaluated baseline, maintains its advantage under matched optimization token budgets, and yields more stable evolution trajectories. Without further adaptation, the evolved harnesses also outperform all evaluated baselines on out-of-distribution SWE-bench Verified tasks.

## 내 메모
