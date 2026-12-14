---
type: research-source
item_id: 3438
title: "Kernel-checked exact values of Erdős's function Y(x) (Problem 687): weighted certificates whose checker is proved sound in Lean 4"
source: "openalex"
published: "2026-12-12"
first_seen: "2026-12-14"
review_status: "pending"
canonical_key: "doi:10.5281/zenodo.25107681"
url: "https://doi.org/10.5281/zenodo.25107681"
generated_by: codex-research-db
aliases:
  - "Kernel-checked exact values of Erdős's function Y(x) (Problem 687): weighted certificates whose checker is proved sound in Lean 4"
topics:
  - "ai-agents"
---

# Kernel-checked exact values of Erdős's function Y(x) (Problem 687): weighted certificates whose checker is proved sound in Lean 4

[원문 열기](https://doi.org/10.5281/zenodo.25107681)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-14|2026-12-14]]
- 수집 채널: `openalex`
- 검토 상태: `pending`
- Zotero: created (`I65N6GT3`)
- 발행일: 2026-12-12
- 저자: Aravind Madhu
- 식별자: `doi:10.5281/zenodo.25107681`

## 요약·초록

Status: preprint, not peer reviewed. This record contains a paper and a verification bundle for machine-checked exact values of the function Y(x) of Erdős Problem 687 (equivalently Ben Green's Open Problem 46): the largest y such that one residue class modulo each prime p ≤ x can be chosen so that every integer in [1, y] lies in a chosen class. Equivalently, Y(x) + 1 = j(P(x)), where j is Jacobsthal's function and P(x) the primorial. What is claimed. For every prime p ≤ 151 (the first 36 primes) the exact value of Y(p) (largest: Y(151) = 449) is proved in Lean 4 with Mathlib, checked by the Lean kernel only (decide +kernel; axioms propext, Classical.choice, Quot.sound; no native_decide, no SAT solver, no external proof format). The non-existence half of each value is a weighted include/exclude certificate found by untrusted Python code and validated by a checker whose soundness is proved once in Lean. A further rule, reflection symmetry of the odd-number window, is also proved sound in Lean and roughly halves certificate sizes. The values agree with OEIS A058989. In addition, A. Weeks' published finite proof DAG (upper bounds for h(x) and H(x), x ≤ 434) is replayed in Lean, proving the hypothesis FiniteProofDAG that his own Lean files assume; his bounds are valid but loose, so this checks his table and is not a new bound. What is NOT claimed. The Erdős #687 problem itself (good estimates of Y(x); in particular whether Y(x) ≪ x^{1+o(1)}) is not resolved and this work makes no progress on it. The numerical values were already known from large computer searches (OEIS A058989; Ziller–Morack; Weeks 2026); the contribution is kernel-checkable proofs of them, the checker design, and the Lean framework. The paper also audits and rebuilds an external Lean proof of Y(x) = o(x^2); that result is not ours. Caveats. (1) The verification bundle (p ≤ 151 and the Weeks replay) has not yet been run end to end by the authors: the expected axiom lines of the 28 oldest single-file value modules are carried over from an earlier cut or predicted from file structure, not observed in one run. (2) The review that the Lean statements match the mathematical definitions was a self-review by the AI agent that wrote the formalisation; no independent human has reviewed it. Readers are asked to compare the definitions themselves (they are verbatim copies of Erdos687.Y and Green46. IsCoveredByResidues in google-deepmind/formal-conjectures, revision 9aee562). (3) The project was AI-assisted: the formalisation, the certificate generator and the first draft of the text were produced by an AI agent working for, and directed by, the author. Contents. erdos687-kernel-checked-Y-values-v1.pdf (the paper, 24 pages); erdos687-lean-verify-2026-12-12.zip (Lean project, certificates, step-by-step VERIFY.md, verify.sh, expected outputs, checksums, ledger copy; start with VERIFY.md). The full git history is in a GitHub repository that is currently private and will be made public after this record is published.

## 내 메모
