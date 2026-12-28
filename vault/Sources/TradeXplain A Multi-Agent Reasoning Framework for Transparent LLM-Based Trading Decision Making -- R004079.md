---
type: research-source
item_id: 4079
title: "TradeXplain: A Multi-Agent Reasoning Framework for Transparent LLM-Based Trading Decision Making"
source: "crossref"
published: "2026-12-25"
first_seen: "2026-12-24"
review_status: "pending"
canonical_key: "doi:10.47836/pbs.116.07"
url: "https://doi.org/10.47836/pbs.116.07"
generated_by: codex-research-db
aliases:
  - "TradeXplain: A Multi-Agent Reasoning Framework for Transparent LLM-Based Trading Decision Making"
topics:
  - "ai-agents"
---

# TradeXplain: A Multi-Agent Reasoning Framework for Transparent LLM-Based Trading Decision Making

[원문 열기](https://doi.org/10.47836/pbs.116.07)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-24|2026-12-24]]
- 수집 채널: `crossref`
- 검토 상태: `pending`
- Zotero: created (`GERZPGSG`)
- 발행일: 2026-12-25
- 저자: Liew Jun Xian, Erma Rahayu Mohd Faizal Abdullah
- 식별자: `doi:10.47836/pbs.116.07`

## 요약·초록

Abstract. Artificial intelligence is now embedded in financial workflows such as risk prediction, algorithmic trading and market analysis, yet most deployed systems remain black boxes that emit buy, sell or hold signals without a defensible justification. This opacity limits trust and accountability in a domain where decisions must be auditable, and it is compounded by backtesting practice that assumes frictionless execution. This chapter presents TradeXplain, a multi-agent reasoning framework that reproduces the workflow of a trading desk using large language model (LLM) agents. Specialised analyst agents, a structured bull-versus-bear research debate, a trader and a risk manager communicate through schema-validated JSON messages, and every intermediate output is logged so that the final explanation can be checked against recorded evidence. Trades are executed under a realistic model that applies commission, slippage and next-bar fill latency. The framework was evaluated against a single-agent LLM, an otherwise identical multi-agent variant that communicates in free-form prose, and four heuristic baselines, on NVIDIA Corporation across a bull window (2024 Q1) and a bear window (2025 Q1) totalling 121 trading days and 363 daily reasoning logs. In the bull regime TradeXplain returned 10.38 % at a Sharpe ratio of 7.27 and a maximum drawdown of 0.87 %, the strongest risk-adjusted result of any system tested; in the bear regime it contained its drawdown to 3.21 % against 28.41 % for buy-and-hold. Its explanations cited specific logged evidence on 100 % of trading days in both regimes, against 8.2 % and 18.3 % for the prose variant, a gap significant at p < 0.000001 with Cramer's V above 0.81. The results indicate that the communication structure between agents, rather than the agent set itself, governs both trading discipline and explanation auditability.

## 내 메모
