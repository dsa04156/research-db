---
type: research-source
item_id: 3418
title: "Fine-Grained Policies for Nested Control and Scoped Data Flow in AI Agents"
source: "arxiv"
published: "2026-12-10T16:54:38Z"
first_seen: "2026-12-14"
review_status: "pending"
canonical_key: "arxiv:2612.17087"
url: "https://arxiv.org/abs/2612.17087v1"
generated_by: codex-research-db
aliases:
  - "Fine-Grained Policies for Nested Control and Scoped Data Flow in AI Agents"
topics:
  - "ai-agents"
---

# Fine-Grained Policies for Nested Control and Scoped Data Flow in AI Agents

[원문 열기](https://arxiv.org/abs/2612.17087v1)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-14|2026-12-14]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`EVWSUGTE`)
- 발행일: 2026-12-10T16:54:38Z
- 저자: Karuna Grewal, P. Brighten Godfrey, Justin Hsu, Umang Mathur
- 식별자: `arxiv:2612.17087`

## 요약·초록

The execution of a complex agentic task can be viewed as a tree of nested calls to agents and tools. Safety policies for such executions may impose constraints on the relative positions of calls in the tree and the data communicated between them. An agent may successfully complete a task while violating these constraints. Safety policies that constrain nested control flow and scoped data flow in agent executions remain understudied. We study agent adherence to such policies and whether enforcing them at runtime compromises task utility. To this end, we apply techniques from programming languages developed for monitoring distributed systems because an agentic AI system can be viewed as a distributed system comprising agents and tool. We design a suite of safety policies specified using SafeTree and SafeNom languages, which were developed as a part of the Safe$\langle T\rangle$ runtime monitoring framework. We compile these policies into automata that can detect violations and enforce the policies in a distributed, inline, and online manner. Our experiments show violation rates of 16.6% to 60% for nested control flow and scoped data-aware safety policies specified as natural language guardrails. Our sound automaton-based enforcement mechanism can catch all these violations at runtime.

## 내 메모
