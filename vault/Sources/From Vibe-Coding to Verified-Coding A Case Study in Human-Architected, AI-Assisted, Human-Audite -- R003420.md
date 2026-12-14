---
type: research-source
item_id: 3420
title: "From Vibe-Coding to Verified-Coding: A Case Study in Human-Architected, AI-Assisted, Human-Audited Verification of MoE-Inference Support in nano-vLLM"
source: "arxiv"
published: "2026-12-10T16:03:00Z"
first_seen: "2026-12-14"
review_status: "pending"
canonical_key: "arxiv:2612.16993"
url: "https://arxiv.org/abs/2612.16993v1"
generated_by: codex-research-db
aliases:
  - "From Vibe-Coding to Verified-Coding: A Case Study in Human-Architected, AI-Assisted, Human-Audited Verification of MoE-Inference Support in nano-vLLM"
topics:
  - "ai-agents"
---

# From Vibe-Coding to Verified-Coding: A Case Study in Human-Architected, AI-Assisted, Human-Audited Verification of MoE-Inference Support in nano-vLLM

[원문 열기](https://arxiv.org/abs/2612.16993v1)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-14|2026-12-14]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`VCU2TWM8`)
- 발행일: 2026-12-10T16:03:00Z
- 저자: Jun Yang, Wei Zhang, Kexin Pei, Shyam Ramji
- 식별자: `arxiv:2612.16993`

## 요약·초록

AI4Code models have made "vibe-coding" routine, yet the correctness of AI-generated code still rests on testing, not verification. As agents grow able to draft proofs cheaply, a division of labor emerges: a domain expert architects the system and states each subcomponent's properties, an AI agent drafts the proofs, a human expert audits them against a composition theorem, and an agent assembles the verified components end-to-end. We instantiate this workflow in a brown-field case study of adding Qwen3-30B-A3B Mixture-of-Experts (MoE) inference to nano-vLLM, a pedagogical vLLM fork, which requires composing grouped-query attention (GQA), tensor (TP), expert (EP), and data (DP) parallelism, and a fused-MoE Triton kernel. (1) A verified microbenchmark suite: nine hand-implemented subcomponents, each with an AI-drafted Verus contract specifying shape, dtype, and routing/sharding invariants, machine-checked by Verus and human-audited against the implementation; the artifact is open source. (2) A composition theorem: the composed MoE variants refine a common reference semantics in the Verus model and satisfy four global properties (completeness, disjointness, data-race and deadlock freedom); it certifies two equivalent block-level replacements: a fused Triton kernel for the per-expert FFN loop, and a single all-reduce for three all-to-alls in the EP schedule at dp=1. (3) An agent-composed integration: given the components and their contracts, a coding agent builds the end-to-end nano-vLLM model, matching vLLM's GSM8K accuracy. The certified-equivalent variants yield up to 1.43x end-to-end speedup (1.24x from the fused kernel, 1.15x from the single all-reduce), while production vLLM's hand-tuned kernels remain 1.5-2.6x faster at matched accuracy. This work demonstrates an approach for using AI models to build verifiable critical-system software, such as model inference infrastructure.

## 내 메모
