---
type: research-source
item_id: 3488
title: "SwingState: Benchmarking How AI Forecasters Search, Revise and Commit to Decisions"
source: "arxiv"
published: "2026-12-10T22:34:03Z"
first_seen: "2026-12-15"
review_status: "pending"
canonical_key: "arxiv:2612.17741"
url: "https://arxiv.org/abs/2612.17741v1"
generated_by: codex-research-db
aliases:
  - "SwingState: Benchmarking How AI Forecasters Search, Revise and Commit to Decisions"
topics:
  - "ai-agents"
---

# SwingState: Benchmarking How AI Forecasters Search, Revise and Commit to Decisions

[원문 열기](https://arxiv.org/abs/2612.17741v1)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-15|2026-12-15]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`VKCBAP28`)
- 발행일: 2026-12-10T22:34:03Z
- 저자: William Watson, Nicole Cho, Chip Huyen, Brian Jabarian, Niloofar Mireshghallah
- 식별자: `arxiv:2612.17741`

## 요약·초록

We introduce SwingState, a capability and safety benchmark for AI forecasting agents. First, it evaluates forecast accuracy against the collective judgment reflected in prediction market prices. Second, it enables human oversight and control by tracing and intervening in agents' forecasting decisions. Seven language models predict 506 races' outcomes in the 2026 U.S. midterm elections over the course of five weeks up to Election Day. SwingState archives each agent's objective, search query, prediction market quotes, and subsequent forecasts. We then replay selected decision points to understand how counterfactual information influences agentic behavior. Polymarket's prices achieve a lower average Brier loss (lower is better) than every agent across the five weeks, even after agents see its prices. Moreover, we learn that agents frequently fail to construct concrete search plans and execute on them--and cannot always calibrate their forecasts with new information. Interestingly, we find that agents prematurely choose to stop researching, hastily arriving at a decision. Yet requiring them to search one more time reduces their Brier loss by 0.92 points. Finally, agents exhibit large heterogeneity: Claude Opus 5.5 forecasts best but searches poorly, and pairing GPT-6 Luna's search with Opus's reading achieved a lower Brier loss than any model working alone on hard races. Although frontier AI agents fall short of collective human intelligence in forecasting electoral behavior, understanding their decisions offers an opportunity to improve them. As such, we release 121,236 forecasts and 23,465 search records at https://www.swingstatebench.com.

## 내 메모
