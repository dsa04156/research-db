---
type: research-source
item_id: 3689
title: "FalseLead: Auditing Research Records for Reliable AI Self-Improvement"
source: "arxiv"
published: "2026-12-14T23:55:22Z"
first_seen: "2026-12-17"
review_status: "pending"
canonical_key: "arxiv:2612.23467"
url: "https://arxiv.org/abs/2612.23467v1"
generated_by: codex-research-db
aliases:
  - "FalseLead: Auditing Research Records for Reliable AI Self-Improvement"
topics:
  - "ai-agents"
---

# FalseLead: Auditing Research Records for Reliable AI Self-Improvement

[원문 열기](https://arxiv.org/abs/2612.23467v1)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-17|2026-12-17]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`6MRADW94`)
- 발행일: 2026-12-14T23:55:22Z
- 저자: Xingdi Yuan, Chang Su, Zigeng Xu, Raphael Tang, Hyunwoo Lee, Adam Vawda, Emine Yilmaz, Zhengyan Shi, Yao Lu
- 식별자: `arxiv:2612.23467`

## 요약·초록

Imagine a recursive self-improvement (RSI) system that uses the records of its past experiments to decide what to try next. If those records contain incorrect or unsupported conclusions, the system may pursue unpromising ideas or abandon useful ones. Because these records can grow faster than people can check them, the system needs to be able to check its conclusions against the experimental evidence. We introduce FALSELEAD, a benchmark that evaluates this ability using experimental records from a real language model training project. Domain experts used AI agents to run and document experiments, then consulted these records to decide what to try next. Each of the 33 tasks presents the records as they stood at a particular point in the project. The agent must identify misleading claims and support each finding with evidence available at that time. Among the six systems in our main comparison, Claude Opus 5.5 in Claude Code scores highest, finding an average of 38.9% of the reference problems per run. It also misses nearly two thirds of the errors that the research team later corrected, even though the earlier records contain enough evidence to identify each one. Across the full benchmark, recall rises to 53.7% when we combine Opus's three runs per task, and to 84.6% when we combine all 18 runs from the six systems. Current models still miss many errors in a single audit, but the high combined recall suggests that their complementary findings could provide supervision for training more thorough auditors.

## 내 메모
