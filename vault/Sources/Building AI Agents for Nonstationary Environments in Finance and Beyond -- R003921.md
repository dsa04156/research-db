---
type: research-source
item_id: 3921
title: "Building AI Agents for Nonstationary Environments in Finance and Beyond"
source: "arxiv"
published: "2026-12-18T13:26:32Z"
first_seen: "2026-12-22"
review_status: "pending"
canonical_key: "arxiv:2612.30728"
url: "https://arxiv.org/abs/2612.30728v1"
generated_by: codex-research-db
aliases:
  - "Building AI Agents for Nonstationary Environments in Finance and Beyond"
topics:
  - "ai-agents"
---

# Building AI Agents for Nonstationary Environments in Finance and Beyond

[원문 열기](https://arxiv.org/abs/2612.30728v1)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-22|2026-12-22]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`VX4I7V32`)
- 발행일: 2026-12-18T13:26:32Z
- 저자: Irene Aldridge
- 식별자: `arxiv:2612.30728`

## 요약·초록

Many systems that learn to make a sequence of decisions by trial and error are built on the assumption that the world they act in does not change over time. Real data, such as stock market prices, routinely break this assumption. A common view is that a learner facing a changing world should update its beliefs as quickly as possible. We show that this view is incomplete: the right choice depends on whether the changes alter which decision is best, or only how good each decision is. We study this question in two settings. In a small simulated maze where the amount of randomness drifts over time but the best route never changes, cautious learners that average over long histories make the fewest costly mistakes, while fast-adapting learners make the most. In about eight and a half years of daily prices of a widely traded fund that follows five hundred large American companies, where the best decision does appear to change over time, the cautious learners lose money and only the learners that keep adapting earn a positive return. One of these adaptive learners is a new method we propose. It summarizes the recent behavior of the environment with a compact matrix factorization, keeps that summary consistent from one day to the next so that it does not jump around, and adds a measure of how much the recent behavior departs from the summary. In the fund application, it gained about twenty-two percent and had the smallest peak-to-trough loss of all strategies tested, although simply buying and holding the fund earned more. The results suggest a simple question practitioners can ask before choosing a learning method: does the change in my data reverse which action is best?

## 내 메모
