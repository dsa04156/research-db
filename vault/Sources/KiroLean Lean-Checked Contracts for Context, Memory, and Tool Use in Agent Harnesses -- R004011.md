---
type: research-source
item_id: 4011
title: "KiroLean: Lean-Checked Contracts for Context, Memory, and Tool Use in Agent Harnesses"
source: "arxiv"
published: "2026-12-21T03:16:27Z"
first_seen: "2026-12-23"
review_status: "pending"
canonical_key: "arxiv:2612.33911"
url: "https://arxiv.org/abs/2612.33911v1"
generated_by: codex-research-db
aliases:
  - "KiroLean: Lean-Checked Contracts for Context, Memory, and Tool Use in Agent Harnesses"
topics:
  - "ai-agents"
  - "self-evolving-harness"
---

# KiroLean: Lean-Checked Contracts for Context, Memory, and Tool Use in Agent Harnesses

[원문 열기](https://arxiv.org/abs/2612.33911v1)

## 연결

- 주제: [[vault/Topics/AI agents]], [[vault/Topics/Self-evolving harness]]
- 최초 수집: [[vault/Daily/2026-12-23|2026-12-23]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`3FHGRA4C`)
- 발행일: 2026-12-21T03:16:27Z
- 저자: Yaroslav Kharkov, Ferhat Erata, Behrooz Omidvar-Tehrani, Rajdeep Mukherjee
- 식별자: `arxiv:2612.33911`

## 요약·초록

Agentic harnesses can be modeled as interacting extended state machines that assemble context, maintain persistent memory, and coordinate tools and concurrent tasks. Coupled through events and shared state, these components determine what a model observes and which actions take effect. Checking their correctness contracts requires reasoning about subtle edge cases that can elude unit tests. We present KiroLean, a workflow in which coding agents construct executable Lean models, attempt proofs, and connect model results to implementations through differential testing and counterexample replay. Applied to open-source KiroCrew, the workflow exposes correctness failures in context management, concurrent execution, and tool-use enforcement. Proofs establish scoped guarantees for ownership, tool permissions, persistence, and cancellation, while counterexamples flag potential implementation bugs. The analysis resulted in merged harness fixes, demonstrating a practical path from formal Lean contracts to harness repair in production. Our work suggests that model proofs and reproduced counterexamples can provide checkable evidence about harness properties and guide verification-driven harness improvement.

## 내 메모
