---
type: research-source
item_id: 4282
title: "Ruler-SI: Noise-Calibrated Adaptive Validation for Agent Self-Improvement"
source: "arxiv"
published: "2026-12-27T16:53:04Z"
first_seen: "2026-12-30"
review_status: "pending"
canonical_key: "arxiv:2612.43788"
url: "https://arxiv.org/abs/2612.43788v1"
generated_by: codex-research-db
aliases:
  - "Ruler-SI: Noise-Calibrated Adaptive Validation for Agent Self-Improvement"
topics:
  - "self-evolving-harness"
---

# Ruler-SI: Noise-Calibrated Adaptive Validation for Agent Self-Improvement

[원문 열기](https://arxiv.org/abs/2612.43788v1)

## 연결

- 주제: [[vault/Topics/Self-evolving harness]]
- 최초 수집: [[vault/Daily/2026-12-30|2026-12-30]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`P2E9HJRR`)
- 발행일: 2026-12-27T16:53:04Z
- 저자: Ziming Li, Jiatan Huang, Xiaoguang Guo, Xiao-ming Wu, Zehong Wang, Yanfang Ye, Chuxu Zhang
- 식별자: `arxiv:2612.43788`

## 요약·초록

Reliable evaluation is central to self-improving agents. However, evaluation noise makes it difficult to distinguish genuine improvements from random fluctuations. Existing validation strategies often rely on predefined acceptance criteria or fixed evaluation budgets. Yet evaluation noise varies widely across models and benchmarks. Even within the same setting, some candidates require far more evaluation tasks than others to reach a reliable decision. Motivated by these observations, we propose Ruler-SI, a plug-in validation framework that adaptively allocates evaluation budgets based on observed score differences and evaluation noise. Ruler-SI rejects unpromising candidates early and uses a learned gate to stop comparisons when further evaluation is unlikely to change the decision, reserving more budget for closer comparisons. Across four optimizers, four benchmarks, and two backbone models, Ruler-SI reduces evaluation tokens by 35% while achieving test-set gains comparable to those of native validation. At matched budgets, it retains more of the potential performance gains, outperforming fixed-budget evaluation by 21 percentage points and prior statistical tests by at least 31 percentage points. The project page is available at https://zmli6.github.io/project/ruler-si/.

## 내 메모
