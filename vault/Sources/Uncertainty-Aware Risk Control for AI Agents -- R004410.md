---
type: research-source
item_id: 4410
title: "Uncertainty-Aware Risk Control for AI Agents"
source: "arxiv"
published: "2026-12-30T10:51:01Z"
first_seen: "2027-01-01"
review_status: "pending"
canonical_key: "arxiv:2612.48205"
url: "https://arxiv.org/abs/2612.48205v1"
generated_by: codex-research-db
aliases:
  - "Uncertainty-Aware Risk Control for AI Agents"
topics:
  - "ai-agents"
---

# Uncertainty-Aware Risk Control for AI Agents

[원문 열기](https://arxiv.org/abs/2612.48205v1)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2027-01-01|2027-01-01]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`XJU9EKZK`)
- 발행일: 2026-12-30T10:51:01Z
- 저자: Michail Spitieris, Massimiliano Ruocco, Per Gunnar Auran
- 식별자: `arxiv:2612.48205`

## 요약·초록

In multi-step AI agents, errors introduced at an early stage can propagate through subse- quent decisions and lead to an incorrect final answer, even when the remaining steps are locally correct. We introduce ucagent, a framework for controlling final-answer error in multi-step language-model agents. At each step, the controller weighs the expected reduction in final- answer error against the cost of resampling, backtracking or requesting review. We evaluate each policy on the trajectories it generates, counting errors that persist after intervention. For a fixed pipeline and independent calibration tasks drawn from the deployment distribution, Learn-then-Test bounds the probability of selecting a policy whose population error exceeds a specified target. Across three short reasoning benchmarks with simulated expert review, a calibrated threshold was competitive with the full controller when one reliable reviewer was available. On MuSiQue, the threshold policy cost 57% less than random review at a nominal 10% target. Observed error rates were 8.5% and 7.0%, respectively. How well an uncertainty score ranked step errors did not by itself predict the cost of the resulting policy.

## 내 메모
