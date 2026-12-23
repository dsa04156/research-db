---
type: research-source
item_id: 4036
title: "From Design Automation to Research Automation: A Thermal Modeling Case Study in Advanced Packaging"
source: "arxiv"
published: "2026-12-21T06:19:29Z"
first_seen: "2026-12-23"
review_status: "pending"
canonical_key: "arxiv:2612.34105"
url: "https://arxiv.org/abs/2612.34105v1"
generated_by: codex-research-db
aliases:
  - "From Design Automation to Research Automation: A Thermal Modeling Case Study in Advanced Packaging"
topics:
  - "ai-agents"
---

# From Design Automation to Research Automation: A Thermal Modeling Case Study in Advanced Packaging

[원문 열기](https://arxiv.org/abs/2612.34105v1)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-23|2026-12-23]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`HBHEEH7C`)
- 발행일: 2026-12-21T06:19:29Z
- 저자: Zhen Hang, Kuiye Ding, Hongshang Liao, Jack Wei, Wei Xing
- 식별자: `arxiv:2612.34105`

## 요약·초록

Thermal surrogates accelerate chiplet design, but developing them requires researchers to decide which models to build, which experiments to run, and which ideas to abandon. We introduce ThermArena, a framework that delegates these research decisions to AI agents. Given a prediction objective, training data, and a four- to eight-hour active-work budget, agents independently formulate hypotheses, design controlled experiments, and refine their models based on experimental evidence. Across 21 autonomous research runs under seven settings, every submitted model outperforms nine human-designed baselines and a four-model ensemble of the strongest baseline on 3,000 held-out temperature fields. Median RMSE and peak-temperature error decrease by 27.0% and 53.0%, respectively, relative to the strongest single-model baseline. Beyond accuracy improvements, the agents converge on effective modeling strategies, such as separating global temperature from spatial variations, and reject seemingly promising designs through controlled comparisons. After retraining, 14 of the 21 model recipes outperform the strongest baselines on both layout and material variation tasks. Although zero-shot generalization to unseen packages remains challenging, changing the validation objective leads agents to favor physics-informed designs. These results suggest that AI agents can assume substantial responsibility for developing EDA models, while researchers retain control over research objectives and evaluation criteria. Code, logs, and model weights are available at https://github.com/Day333/ThermArena.

## 내 메모
