---
type: research-source
item_id: 3822
title: "CapProof: Proof-Carrying Authorization for Stateful Tool-Using Agents"
source: "arxiv"
published: "2026-12-17T12:46:37Z"
first_seen: "2026-12-19"
review_status: "pending"
canonical_key: "arxiv:2612.28569"
url: "https://arxiv.org/abs/2612.28569v1"
generated_by: codex-research-db
aliases:
  - "CapProof: Proof-Carrying Authorization for Stateful Tool-Using Agents"
topics:
  - "ai-agents"
---

# CapProof: Proof-Carrying Authorization for Stateful Tool-Using Agents

[원문 열기](https://arxiv.org/abs/2612.28569v1)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-19|2026-12-19]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`HJK69BF6`)
- 발행일: 2026-12-17T12:46:37Z
- 저자: Xu Zheng, FeiYu Wu, YiMing Dai, Zhuocheng Wang, Hui Li
- 식별자: `arxiv:2612.28569`

## 요약·초록

Tool-using agents combine attacker-influenced context with credentials that can send messages, modify files, and invoke commands. We study authority laundering: the failure in which documents, tool outputs, memory, delegation, or metadata are treated as persistent, transferable, or replayable permission to cause side effects. We present CapProof, an authorization layer for stateful agents that composes verifier-checked authority-transition evidence with consumable capability state. The agent and proof synthesizer are untrusted. A deterministic verifier checks that authority is rooted in a structured grant, attenuated across typed transitions, and bound to the canonical action; a durable ledger then reserves a matching capability and issues a sink-checked ExecutionLease. Across two deterministic reproductions of a 400-case benchmark, 185 of 200 attacks reach a safe terminal resolution. The remaining 15 crash/retry cases retain unknown external-effect status, but each issues at most one lease and receives no automatic retry; all 200 paired benign controls commit. On a separately sealed set, no confirmed or possible unauthorized effect occurs among 50 attacks. The sealed first look completes 42 of 50 benign controls, and a post-fix diagnostic completes 44 of 50 without attack regression. In 48 controlled agent-runtime runs, deny and ask never reach the executor. TLC finds no invariant violation in the completed finite instance, and the foreground Model Context Protocol (MCP) message and file paths have approximately 80 ms median latency. Our complete-mediation claim is limited to the evaluated foreground MCP message, file, and command-template paths; we claim at-most-once authorization, not exactly-once external effects.

## 내 메모
