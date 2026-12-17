---
type: research-source
item_id: 3673
title: "RSI-Index: Large-Scale Evaluation Infrastructure for Recursive Self-Improvement"
source: "openalex"
published: "2026-12-15"
first_seen: "2026-12-17"
review_status: "pending"
canonical_key: "arxiv:2612.23623"
url: "https://arxiv.org/abs/2612.23623"
generated_by: codex-research-db
aliases:
  - "RSI-Index: Large-Scale Evaluation Infrastructure for Recursive Self-Improvement"
topics:
  - "self-evolving-harness"
---

# RSI-Index: Large-Scale Evaluation Infrastructure for Recursive Self-Improvement

[원문 열기](https://arxiv.org/abs/2612.23623)

## 연결

- 주제: [[vault/Topics/Self-evolving harness]]
- 최초 수집: [[vault/Daily/2026-12-17|2026-12-17]]
- 수집 채널: `openalex`
- 검토 상태: `pending`
- Zotero: created (`WM3MTK5N`)
- 발행일: 2026-12-15
- 저자: Kaizhi Xu, Xiaohan Wang, Yuliang Zhang, Yunzhe Liu, Miao Su, Jinyan Su, Guijia Zhang, Chad Shi, Jiabin Tang
- 식별자: `arxiv:2612.23623`

## 요약·초록

Foundation-model agents are increasingly evaluated on long-horizon research and engineering tasks in which they must build, measure, and revise candidate solutions over hours of execution, a core ingredient of recursive self-improvement (RSI). Existing benchmarks each cover only one part of this capability and differ in software environments, hardware, budgets, and metrics, preventing direct comparison across models. We introduce RSI-Index, a living, versioned evaluation index powered by Novix-Infra, the execution infrastructure of our autonomous research platform Novix. Novix-Infra runs heterogeneous CPU and GPU task packages concurrently via composable runtime overlays and grades frozen submissions in isolated containers separate from the research workspace. Its inaugural release, RSI-Index v1.0.0, aggregates 104 long-horizon tasks from 13 benchmarks across five categories onto a difficulty-weighted 0-100 scale. Across 728 runs evaluating seven frontier models, we find that: (1) Opus 5.5 (60.89) and Sonnet 5.5 (60.75) lead a weighting-stable ranking that still masks 30-50 point divergences across individual benchmarks; (2) larger time and reasoning-effort budgets bring limited mean gains yet alter which model leads; and (3) isolated verification eliminates observed reference-answer leakage while research trajectories reveal methodological differences hidden behind tied final scores. Together, RSI-Index and Novix-Infra provide an open, continuously maintained benchmark and execution backbone for measuring frontier RSI capabilities as models and tasks evolve.

## 내 메모
