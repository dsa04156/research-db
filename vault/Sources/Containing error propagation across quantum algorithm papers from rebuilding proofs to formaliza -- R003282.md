---
type: research-source
item_id: 3282
title: "Containing error propagation across quantum algorithm papers: from rebuilding proofs to formalization"
source: "arxiv"
published: "2026-12-08T13:31:07Z"
first_seen: "2026-12-10"
review_status: "pending"
canonical_key: "arxiv:2612.13173"
url: "https://arxiv.org/abs/2612.13173v1"
generated_by: codex-research-db
aliases:
  - "Containing error propagation across quantum algorithm papers: from rebuilding proofs to formalization"
topics:
  - "ai-agents"
---

# Containing error propagation across quantum algorithm papers: from rebuilding proofs to formalization

[원문 열기](https://arxiv.org/abs/2612.13173v1)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-10|2026-12-10]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`2XCB2M96`)
- 발행일: 2026-12-08T13:31:07Z
- 저자: Ming-Yang Tan, Guo-Ping Guo, Zhao-Yun Chen
- 식별자: `arxiv:2612.13173`

## 요약·초록

Advances in AI for mathematics and formal proof assistants such as Lean 4 are rapidly transforming how theoretical results are developed and verified. Quantum algorithm research, where core guarantees rest on mathematical proofs, progresses by chaining together earlier theorems and subroutines under the assumption that published results can be reused directly. To test this assumption and trace how mathematical flaws propagate across papers, we formalize and check core quantum algorithm results in Lean 4 and analyze how citing works respond to flawed statements. We find that isolated single-step slips rarely compromise a paper's core algorithmic idea or main claim. By contrast, composition errors from combining components with mismatched assumptions account for three quarters of weakened or refuted main claims and can propagate across later works. Widespread error propagation has been contained not by public corrections, which remain rare, but by later authors rebuilding the required proofs within their own frameworks in nearly 90% of substantive citing uses. However, rebuilding proofs case by case in natural language leaves published flaws unamended and makes direct reuse unreliable for both human researchers and AI agents. Moving from manual proof rebuilding to formalization turns this necessary reconstruction into a rigorous, machine-checked process that exposes hidden assumptions and contains error propagation. Anchoring formalized results in unified mathematical representations, as in our Lean 4 library Qatlib, further allows verified quantum components to be reused directly across papers.

## 내 메모
