---
type: research-source
item_id: 3687
title: "TradingTeam: Programmatic Multi-Agent Orchestration for Financial Decision Making"
source: "arxiv"
published: "2026-12-15T01:56:22Z"
first_seen: "2026-12-17"
review_status: "pending"
canonical_key: "arxiv:2612.23566"
url: "https://arxiv.org/abs/2612.23566v1"
generated_by: codex-research-db
aliases:
  - "TradingTeam: Programmatic Multi-Agent Orchestration for Financial Decision Making"
topics:
  - "ai-agents"
---

# TradingTeam: Programmatic Multi-Agent Orchestration for Financial Decision Making

[원문 열기](https://arxiv.org/abs/2612.23566v1)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-17|2026-12-17]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`9MT57S2Z`)
- 발행일: 2026-12-15T01:56:22Z
- 저자: Shaolei Zhang, Shiqi Meng, Ju Fan
- 식별자: `arxiv:2612.23566`

## 요약·초록

Autonomous financial trading aims to make market-informed decisions that generate returns, imposing two competing requirements on large language model (LLM)-based agents: adapting to the external market dynamism of each trading day while preserving internal logic fidelity in how specialist analyses are combined. Existing methods either rely on predefined workflows, which limits their adaptability to dynamic market conditions, or employ flexible multi-agent frameworks that lack explicit financial collaboration logic. In this paper, inspired by how human financial teams reach daily decisions, we propose TradingTeam, a multi-agent trading system that jointly addresses external market dynamism and internal logic fidelity through dynamic multi-agent instantiation and programmatic orchestration over a financial intermediate representation (IR). Specifically, at each decision point, a meta agent first instantiates a team of specialists tailored to the current market state from a shared agent pool. An orchestration agent then generates an executable program in the financial IR, whose nodes interleave agent invocations with deterministic operator primitives that encode explicit financial aggregation logic. To keep pace with evolving market conditions, we further introduce a reflection agent that continually updates both the agent pool and the IR primitives based on prior decisions and subsequent market movements. In this way, TradingTeam enables a multi-agent system to emulate how a human financial team dynamically organizes specialists and coordinates their analyses to reach daily trading decisions. Experiments on five widely used trading benchmarks demonstrate that TradingTeam outperforms existing multi-agent trading systems, highlighting its potential for autonomous financial trading.

## 내 메모
