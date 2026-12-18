---
type: research-source
item_id: 3747
title: "Dovetail: Sound Assume-Guarantee Proofs for Out-of-Order Cores"
source: "arxiv"
published: "2026-12-15T21:04:17Z"
first_seen: "2026-12-18"
review_status: "pending"
canonical_key: "arxiv:2612.25480"
url: "https://arxiv.org/abs/2612.25480v1"
generated_by: codex-research-db
aliases:
  - "Dovetail: Sound Assume-Guarantee Proofs for Out-of-Order Cores"
topics:
  - "self-evolving-harness"
---

# Dovetail: Sound Assume-Guarantee Proofs for Out-of-Order Cores

[원문 열기](https://arxiv.org/abs/2612.25480v1)

## 연결

- 주제: [[vault/Topics/Self-evolving harness]]
- 최초 수집: [[vault/Daily/2026-12-18|2026-12-18]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`2285X3RU`)
- 발행일: 2026-12-15T21:04:17Z
- 저자: Abdullah, Vincent Quentin Ulitzsch, Shixin Song, Mengjia Yan
- 식별자: `arxiv:2612.25480`

## 요약·초록

Model checking can provide formal guarantees about a design's correctness, but does not scale to large out-of-order (OoO) cores. Compositional proofs can address this scalability problem, but require tedious and error-prone manual effort. This paper presents Dovetail, a framework that automates compositional proofs on large hardware designs such as OoO cores using LLMs. Two challenges arise: soundness, since LLMs can hallucinate false lemmas and produce unsound reasoning; and the efficiency of proof search. Dovetail addresses both challenges. To ensure soundness, we introduce the proof graph, a data structure where nodes encode lemmas and edges encode the assume-guarantee relationships between lemmas in a given compositional proof. Confining proofs to the strategy imposed by this proof graph makes them mechanically checkable by a small trusted computing base (TCB), which detects and eliminates unsound reasoning. To facilitate efficient proof search, we extend the proof graph to support multi-cycle invariants and sound reasoning about circular dependencies in the design and proof. In addition, Dovetail's search algorithm guides LLM agents to construct the graph incrementally, using frequent model-checking feedback to detect incorrect candidate lemmas early and redirect the search. Further optimizations and a CEGAR-inspired agent harness design lead to an algorithm that is efficient in practice. We evaluate Dovetail on MegaBOOM, a state-of-the-art OoO RISC-V core with 1.3 million bits of state. Across 25 selected designer assertions, Dovetail fully proves and certifies 10 assertions and refutes 1 via a 2,048-cycle concrete counterexample program, outperforming monolithic IC3, which proved only 4.

## 내 메모
