---
type: research-source
item_id: 3629
title: "QuantModelBench: Can AI Agents Build Financial Models That Generalize?"
source: "arxiv"
published: "2026-12-14T11:58:26Z"
first_seen: "2026-12-16"
review_status: "pending"
canonical_key: "arxiv:2612.22068"
url: "https://arxiv.org/abs/2612.22068v1"
generated_by: codex-research-db
aliases:
  - "QuantModelBench: Can AI Agents Build Financial Models That Generalize?"
topics:
  - "ai-agents"
---

# QuantModelBench: Can AI Agents Build Financial Models That Generalize?

[원문 열기](https://arxiv.org/abs/2612.22068v1)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-16|2026-12-16]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`VSRC9SRC`)
- 발행일: 2026-12-14T11:58:26Z
- 저자: Jincen Luo, Rui Gao, Hao Liang, Wentao Zhang
- 식별자: `arxiv:2612.22068`

## 요약·초록

Existing financial LLM benchmarks mainly test reasoning over financial reports and tables or translating specified strategies into executable code. These tasks assess financial understanding and reliable execution, leaving open whether agents can independently construct financial research and produce a pipeline that generalizes beyond development data. We introduce QuantModelBench to test whether agents can develop procedures that generalize to future market periods across two established alpha-modeling tasks: factor timing and multifactor stock selection. For each case, an agent explores alternatives and submits code via a common prediction interface. We then freeze the code and evaluate it over 12 monthly out-of-sample forecasts. We evaluate five agent-model systems over 5,325 trials spanning 213 cases, assessing predictive accuracy, portfolio performance, and research-process quality. All five trail the 12-month return t-statistic rule in factor timing and the rank-based multilayer perceptron in stock selection. Audits in research process further reveal frequent omissions from LLM in reproducibility and execution-constraint checks. These findings show that current LLM agents can produce executable financial programs yet have substantial room to improve in quantitative modeling and research discipline.

## 내 메모
