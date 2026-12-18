---
type: research-source
item_id: 3769
title: "ModCue: Model-Based Failure Attribution for LLM-Based Multi-Agent Systems"
source: "arxiv"
published: "2026-12-16T06:56:32Z"
first_seen: "2026-12-18"
review_status: "pending"
canonical_key: "arxiv:2612.26013"
url: "https://arxiv.org/abs/2612.26013v1"
generated_by: codex-research-db
aliases:
  - "ModCue: Model-Based Failure Attribution for LLM-Based Multi-Agent Systems"
topics:
  - "ai-agents"
---

# ModCue: Model-Based Failure Attribution for LLM-Based Multi-Agent Systems

[원문 열기](https://arxiv.org/abs/2612.26013v1)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-18|2026-12-18]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`RFSMZTWP`)
- 발행일: 2026-12-16T06:56:32Z
- 저자: Ranjun Peng, Xuan Xie, Zhijie Wang
- 식별자: `arxiv:2612.26013`

## 요약·초록

In large language model (LLM)-based multi-agent systems, early errors propagate across turns before task failure. Failure attribution identifies the responsible agent (WHO) for the earliest decisive error and its fault step (WHEN). However, existing methods require repeated LLM queries, ground-truth task answers, task re-execution, LLM fine-tuning, or internal access without modeling observable step transitions. In this work, we propose ModCue, a model-based method that extracts $\langle \textit{Agent}, \textit{Action}, \textit{State} \rangle$ triples in one LLM call per trace. From annotated failure traces, ModCue learns term suspiciousness scores for field and Action-State interaction terms, groups steps into abstract states, and estimates a discrete-time Markov chain (DTMC). For a new trace, it sums normalized content scores by agent for WHO and weights that agent's scores with DTMC transition surprisal to locate WHEN without further LLM queries. On Who&When across three LLM backbones, ModCue outperformed CHIEF, FALAT, and FAMAS in overall WHO and exact WHEN accuracy, reaching 68.37% WHO and 37.77% exact WHEN with DeepSeek-V4-Flash. It also reduced token consumption by 84.3%-85.2% over CHIEF and 48.8%-53.2% over FALAT, whereas FAMAS used 241-289 times as many tokens.

## 내 메모
