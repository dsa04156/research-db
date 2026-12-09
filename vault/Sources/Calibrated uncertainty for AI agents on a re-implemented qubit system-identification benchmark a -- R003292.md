---
type: research-source
item_id: 3292
title: "Calibrated uncertainty for AI agents on a re-implemented qubit system-identification benchmark: a conformal study"
source: "arxiv"
published: "2026-12-08T01:58:02Z"
first_seen: "2026-12-10"
review_status: "pending"
canonical_key: "arxiv:2612.12317"
url: "https://arxiv.org/abs/2612.12317v1"
generated_by: codex-research-db
aliases:
  - "Calibrated uncertainty for AI agents on a re-implemented qubit system-identification benchmark: a conformal study"
topics:
  - "ai-agents"
---

# Calibrated uncertainty for AI agents on a re-implemented qubit system-identification benchmark: a conformal study

[원문 열기](https://arxiv.org/abs/2612.12317v1)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-10|2026-12-10]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`5C8UTEVJ`)
- 발행일: 2026-12-08T01:58:02Z
- 저자: Vishwaksena V. Dingari, Nagendar Gouru, Sai Praveen Chettupalli, Narahara Chari Dingari
- 식별자: `arxiv:2612.12317`

## 요약·초록

Agents that fit models to simulated quantum experiments give error bars that miss far more often than claimed, and the standard conformal fix restores the average while hiding large gaps between groups. We show this on QLB-mini, a single-qubit system-identification task in the style of Quantum Lab Bench. It is our own re-implementation, not the original benchmark. An agent sees noisy counts and predicts outcome probabilities, each with a 90% interval, at 12 held-out settings. Its own intervals cover 0.569 of the true values in-distribution and 0.163 on a harder card family. Split conformal calibration brings the average to 0.894, but coverage is 1.000 on one card family and 0.756 on another, and only 0.529 and 0.732 under two of our four shifts. Learned local scales and conformalized quantile regression give narrower intervals, then lose coverage under shift. Among the methods we tested, only labelled data from the shifted condition, used for matched recalibration or adaptive conformal inference, brings coverage back near 0.90, and it costs width. Language-model agents fare worse: with a prompt that does not name the hidden effects, their own intervals cover 0.28 to 0.71, and after calibration the intervals are almost as wide as a constant predictor's. Benchmarks for agents should report coverage by subgroup and under shift.

## 내 메모
