---
type: research-source
item_id: 3672
title: "VeriTile: Machine-Checked Verification of Triton Kernels with LLM Agents"
source: "arxiv"
published: "2026-12-15T04:51:07Z"
first_seen: "2026-12-17"
review_status: "pending"
canonical_key: "arxiv:2612.23724"
url: "https://arxiv.org/abs/2612.23724v1"
generated_by: codex-research-db
aliases:
  - "VeriTile: Machine-Checked Verification of Triton Kernels with LLM Agents"
topics:
  - "self-evolving-harness"
---

# VeriTile: Machine-Checked Verification of Triton Kernels with LLM Agents

[원문 열기](https://arxiv.org/abs/2612.23724v1)

## 연결

- 주제: [[vault/Topics/Self-evolving harness]]
- 최초 수집: [[vault/Daily/2026-12-17|2026-12-17]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`DHASMHP3`)
- 발행일: 2026-12-15T04:51:07Z
- 저자: Zenan Li, Ziran Yang, Mike He, Zhaoyu Li, Aarti Gupta, Kaiyu Yang
- 식별자: `arxiv:2612.23724`

## 요약·초록

GPU kernels implement the core computations of machine learning, and a buggy kernel can silently corrupt training and inference. Testing checks a kernel on only a few inputs, whereas formal verification can prove it correct for all valid inputs. However, verifying real-world kernels is challenging: it requires a faithful formal model of the kernel, a way to handle floating-point arithmetic, and substantial manual proof effort. This paper introduces VeriTile, a framework for verifying kernels written in Triton, a popular Python-based GPU programming language, using the Lean proof assistant. To obtain a faithful model, it embeds Triton in Lean with a formal semantics, so developers can copy a kernel into Lean almost line by line and state its properties as theorems, e.g., correctness against a mathematical specification or equivalence to a reference kernel. To handle floating-point arithmetic, it proves equivalence modulo rewrite rules, where each rule is either proved in Lean or validated by statistical tests and kept as an explicit assumption. To reduce proof effort, we introduce TileProver, which equips LLM agents with reusable lemmas and specialized tactics for generating proofs that Lean checks. To evaluate VeriTile, we also construct VeriTileBench, a benchmark of 518 verification tasks from TritonBench-G, PyTorch and Triton issues, and pretraining workloads. On VeriTileBench, VeriTile formalizes 417 tasks, proves 176 of 177 real-arithmetic correctness goals, and settles 391 of 417 floating-point equivalence goals. The lemma library and tactics improve proof success rates for every LLM and agent harness that we evaluate. VeriTile is a step toward a future in which every GPU kernel, whether written by humans, compilers, or LLMs, comes with a machine-checked guarantee.

## 내 메모
