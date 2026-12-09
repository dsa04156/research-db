---
type: research-source
item_id: 3258
title: "ShadowTool: Advancing Serverless Workflows Ahead of Agent Decisions"
source: "kurate"
published: "2026-12-03T03:53:22Z"
first_seen: "2026-12-09"
review_status: "pending"
canonical_key: "arxiv:2612.04925"
url: "http://arxiv.org/abs/2612.04925v1"
generated_by: codex-research-db
aliases:
  - "ShadowTool: Advancing Serverless Workflows Ahead of Agent Decisions"
topics:
  - "cloud-infrastructure"
---

# ShadowTool: Advancing Serverless Workflows Ahead of Agent Decisions

[원문 열기](http://arxiv.org/abs/2612.04925v1)

## 연결

- 주제: [[vault/Topics/Cloud infrastructure]]
- 최초 수집: [[vault/Daily/2026-12-09|2026-12-09]]
- 수집 채널: `kurate`
- 검토 상태: `pending`
- Zotero: created (`PXCCPZ9S`)
- 발행일: 2026-12-03T03:53:22Z
- 저자: Shaoxuan Zhou, Wangqing Long, Hancheng Lu, Baolin Chong, Yuhan Wang, Fengqian Guo
- 식별자: `arxiv:2612.04925`

## 요약·초록

LLM agents use tools to execute computational workflows, with serverless platforms offering on-demand execution. Repeated model decisions between tool calls introduce delays and repeated context processing. Speculative execution can hide tool latency, but returning results only after matching agent requests preserves these decisions and their token costs. We present ShadowTool, a runtime that turns advance tool computation into fewer model decisions and lower token cost. By predicting tool dependencies from serverless runtime observations, ShadowTool advances multiple computation steps without intervening model decisions and delivers the completed results together before the next model request. This gives the agent results ahead of its anticipated calls, substantially reducing interaction rounds and token consumption. We evaluate ShadowTool against SOTA systems and controlled baselines on ShadowBench, our 524-task suite. ShadowTool reduces mean task time and token consumption by 47.1% and 72.9% over serial ReAct, and by 28.0% and 35.9% over Batch ReAct. Under Poisson arrivals simulating production resource contention, it reduces mean end-to-end latency by up to 56.9% over PASTE-like speculative execution.

## 내 메모
