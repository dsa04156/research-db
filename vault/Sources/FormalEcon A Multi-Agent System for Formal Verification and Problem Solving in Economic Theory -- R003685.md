---
type: research-source
item_id: 3685
title: "FormalEcon: A Multi-Agent System for Formal Verification and Problem Solving in Economic Theory"
source: "arxiv"
published: "2026-12-15T04:26:20Z"
first_seen: "2026-12-17"
review_status: "pending"
canonical_key: "arxiv:2612.23709"
url: "https://arxiv.org/abs/2612.23709v1"
generated_by: codex-research-db
aliases:
  - "FormalEcon: A Multi-Agent System for Formal Verification and Problem Solving in Economic Theory"
topics:
  - "ai-agents"
---

# FormalEcon: A Multi-Agent System for Formal Verification and Problem Solving in Economic Theory

[원문 열기](https://arxiv.org/abs/2612.23709v1)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-17|2026-12-17]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`W7AKEDCK`)
- 발행일: 2026-12-15T04:26:20Z
- 저자: Ruibo Song, Ce Li, Ethan X. Fang, Junwei Lu, Zhuoran Yang, Dirk Bergemann
- 식별자: `arxiv:2612.23709`

## 요약·초록

We propose $\mathtt{FormalEcon}$, a multi-agent AI system built around the Lean proof assistant for verifying published economic theory and solving open-ended theoretical problems without answer keys. Unlike Lean provers designed for fixed-statement mathematics with canonical definitions, economic theory relies on prose conventions that shape the underlying model, adapts definitions across papers, and routinely poses open-ended questions. Guided by a strict separation of roles, $\mathtt{FormalEcon}$ divides statement writing, proving, and independent Lean-backed auditing across specialized large language model agents. Specifically, it records how each formal assumption relates to the source text, checks definition compatibility before reuse, pairs refuted claims with Lean-verified counterexamples and proved companion statements, and routes open-ended questions by question type. Across a graduate microeconomics textbook and four research papers (110 stated results), $\mathtt{FormalEcon}$ proved 86 results as printed, produced counterexamples under the recorded interpretation with proved companion statements for~22, and left 2 unproved. Working without answer keys, it also answered all 213 formalizable parts of 98 doctoral problems (with 14 parts calling only for discussion). We open-source the resulting audited Lean library (3,883 theorems, 1,296 definitions, and 5,721 assumption-record rows) together with the full $\mathtt{FormalEcon}$ codebase. These artifacts give economists a reusable, machine-checked foundation to repair proof gaps without altering theorems, test how conclusions respond to changing assumptions, and transfer results across differing model definitions.

## 내 메모
