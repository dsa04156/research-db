---
type: research-source
item_id: 4280
title: "AFORTS: Reflective Tree Search with Pareto Guidance for Agentic Workflow Optimization"
source: "arxiv"
published: "2026-12-28T10:09:54Z"
first_seen: "2026-12-30"
review_status: "pending"
canonical_key: "arxiv:2612.44590"
url: "https://arxiv.org/abs/2612.44590v1"
generated_by: codex-research-db
aliases:
  - "AFORTS: Reflective Tree Search with Pareto Guidance for Agentic Workflow Optimization"
topics:
  - "self-evolving-harness"
---

# AFORTS: Reflective Tree Search with Pareto Guidance for Agentic Workflow Optimization

[원문 열기](https://arxiv.org/abs/2612.44590v1)

## 연결

- 주제: [[vault/Topics/Self-evolving harness]]
- 최초 수집: [[vault/Daily/2026-12-30|2026-12-30]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`XUG3HWQV`)
- 발행일: 2026-12-28T10:09:54Z
- 저자: Viet Anh Nguyen, Tue Minh Truong, Gia Nam Vu, Thi Ha Nguyen, Vu Tuan Dat Pham
- 식별자: `arxiv:2612.44590`

## 요약·초록

Large language model (LLM) agents increasingly rely on agentic workflows to coordinate reasoning, tool use, and multi-step execution. Automatically improving these workflows remains challenging: aggregate task scores provide limited guidance about what should be changed, quality improvements may incur substantial inference cost, and stochastic execution can make small observed gains unreliable. We introduce Agentic Flow Optimization via Reflective Tree Search (AFORTS), a framework for evidence-guided workflow refinement with Pareto-guided tree search. AFORTS uses failed development examples, block-level execution traces, and search history to determine whether a candidate should be refined structurally or at the instruction level. During search, bounded Pareto summaries preserve diverse quality-cost alternatives, while resampled preferences guide exploration toward different operating points. A confidence-aware final archive further reduces the influence of uncertain improvements. Across six benchmarks spanning mathematical reasoning, code generation, and reading comprehension, AFORTS achieves the best performance on five of the six benchmarks and the highest average score of 85.19. On MBPP, AFORTS reaches 82.70% pass@1, improving over the strongest automated baseline by 2.35 points while using 15.6% fewer inference tokens and 55.7% lower inference cost.

## 내 메모
