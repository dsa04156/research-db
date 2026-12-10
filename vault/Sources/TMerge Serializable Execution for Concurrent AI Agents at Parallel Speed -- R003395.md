---
type: research-source
item_id: 3395
title: "TMerge: Serializable Execution for Concurrent AI Agents at Parallel Speed"
source: "kurate"
published: "2026-12-09T03:00:57Z"
first_seen: "2026-12-11"
review_status: "pending"
canonical_key: "arxiv:2612.14219"
url: "http://arxiv.org/abs/2612.14219v1"
generated_by: codex-research-db
aliases:
  - "TMerge: Serializable Execution for Concurrent AI Agents at Parallel Speed"
topics:
  - "ai-agents"
---

# TMerge: Serializable Execution for Concurrent AI Agents at Parallel Speed

[원문 열기](http://arxiv.org/abs/2612.14219v1)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-11|2026-12-11]]
- 수집 채널: `kurate`
- 검토 상태: `pending`
- Zotero: created (`5X75P2Q6`)
- 발행일: 2026-12-09T03:00:57Z
- 저자: Yiying Zhang, Yutong Huang
- 식별자: `arxiv:2612.14219`

## 요약·초록

This year has seen a huge surge in general-purpose AI agents and harnesses that help humans accomplish various computer-related tasks. As AI agents become more capable, there is an increasing need to run multiple agent tasks or sub-agents concurrently and for humans and agents to work in the same computer workspace. Concurrent execution in the same envi- ronment creates consistency and contention issues. A cleaner way is to run each agent task, and each human, in an isolated virtualized environment forked from a unified base workspace. A key challenge in this forking method is merging the work done in separate virtualized workspaces. We present TMerge, a system for efficient and correct execution of concurrent multi-agent and human-agent collaboration. The key idea is to merge an agent's work by re-executing its cheap tool calls on the latest committed workspace while reusing its expensive model calls: TMerge's validated replay reuses each recorded model reply whose rebuilt input is unchanged and calls the model again only where the input changed. Evaluation results on 40 task groups from OSWorld, WorkBench, AppWorld, TerminalBench, and WebArena show that TMerge outperforms serial execution by 32% on average and existing solutions by up to 61%, while producing results as correct as serial execution.

## 내 메모
