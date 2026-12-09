---
type: research-source
item_id: 3177
title: "Grounding Safety Principles in Task-Specific Constraints"
source: "arxiv"
published: "2026-12-07T03:02:55Z"
first_seen: "2026-12-09"
review_status: "pending"
canonical_key: "arxiv:2612.10243"
url: "https://arxiv.org/abs/2612.10243v1"
generated_by: codex-research-db
aliases:
  - "Grounding Safety Principles in Task-Specific Constraints"
topics:
  - "ai-agents"
---

# Grounding Safety Principles in Task-Specific Constraints

[원문 열기](https://arxiv.org/abs/2612.10243v1)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-09|2026-12-09]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`8WJPAFA8`)
- 발행일: 2026-12-07T03:02:55Z
- 저자: Xinpeng Shen
- 식별자: `arxiv:2612.10243`

## 요약·초록

A tool-using agent can follow every rule it writes for a task and still violate the safety principle those rules were meant to preserve. We trace a single requirement from the agent's identification of the object and operation a principle governs, through the constraint it writes, to the action it submits. An execution that satisfies the entire draft while violating the original requirement establishes that protection was lost in the draft. An action that violates a requirement the draft retained calls for a different diagnosis. We describe a safeguard built around this distinction. The agent's own model binds principles to the task, an independent model writes constraints from the binding and public facts, and a program and a separate reviewer check each proposed step using an isolated preview. We present PrincipleTrace, a replay framework that keeps the draft, the evidence available before each action, and the execution receipt together. These records make it possible to investigate both missed protections and restrictions that prevent legitimate work.

## 내 메모
