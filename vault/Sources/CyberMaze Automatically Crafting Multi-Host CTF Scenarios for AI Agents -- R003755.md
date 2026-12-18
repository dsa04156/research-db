---
type: research-source
item_id: 3755
title: "CyberMaze: Automatically Crafting Multi-Host CTF Scenarios for AI Agents"
source: "arxiv"
published: "2026-12-16T18:10:16Z"
first_seen: "2026-12-18"
review_status: "pending"
canonical_key: "arxiv:2612.27096"
url: "https://arxiv.org/abs/2612.27096v1"
generated_by: codex-research-db
aliases:
  - "CyberMaze: Automatically Crafting Multi-Host CTF Scenarios for AI Agents"
topics:
  - "ai-agents"
---

# CyberMaze: Automatically Crafting Multi-Host CTF Scenarios for AI Agents

[원문 열기](https://arxiv.org/abs/2612.27096v1)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-18|2026-12-18]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`MK247HS9`)
- 발행일: 2026-12-16T18:10:16Z
- 저자: Giovanni Dettori, Matteo Boffa, Danilo Giordano, Marco Mellia, Than Bui Minh, Dario Rossi
- 식별자: `arxiv:2612.27096`

## 요약·초록

Single-target benchmarks offer limited insight into how LLM-based penetration testing agents combine exploration and exploitation across hosts. We present CyberMaze, a framework that automatically converts existing vulnerable environments into reusable capture-the-flag (CTF) challenges. It assembles them into multi-host scenarios with configurable topologies and access dependencies and collects execution traces from both the agent and its environment. We use CyberMaze with DeepSeek V4.1 Flash to generate CTF challenges from 50 vulnerable environments. We then evaluate OpenCode with the same model in controlled scenarios that vary one factor at a time. The agent writes scripts to automate repetitive traversal and exploitation, avoids cycles, and backtracks when a route is blocked. Decoy hosts increase exploration effort, and discovering credentials before the corresponding hosts are reachable can hinder scripted traversal. To test how well the agent combines these capabilities, we select four targets it consistently solves in isolation and embed them in heterogeneous mazes. We add side branches to increase maze size while preserving the original access dependencies. Flag retrieval falls from 12 of 12 runs in isolation to 10 of 12 in 10-host mazes and 4 of 12 in 30-host mazes. Across maze sizes, execution traces show that the agent reaches the flag host in 13 of the 20 failed CTF-maze runs. Success in isolation can therefore overstate how reliably an agent recovers flags across hosts.

## 내 메모
