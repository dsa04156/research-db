---
type: research-source
item_id: 3475
title: "KCert: A Verified Optimizing Compiler for GPU Kernels"
source: "arxiv"
published: "2026-12-11T16:32:14Z"
first_seen: "2026-12-15"
review_status: "pending"
canonical_key: "arxiv:2612.18795"
url: "https://arxiv.org/abs/2612.18795v1"
generated_by: codex-research-db
aliases:
  - "KCert: A Verified Optimizing Compiler for GPU Kernels"
topics:
  - "ai-agents"
---

# KCert: A Verified Optimizing Compiler for GPU Kernels

[원문 열기](https://arxiv.org/abs/2612.18795v1)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-15|2026-12-15]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`JKHUUVT8`)
- 발행일: 2026-12-11T16:32:14Z
- 저자: Aananth Venkatesh, Saurabh Agarwal, Yoga Sri Varshan Varadharajan, Aditya Akella
- 식별자: `arxiv:2612.18795`

## 요약·초록

AI agents are increasingly used to generate and optimize the GPU kernels on which ML systems depend. The correctness of these kernels is established only through numerical tests on sampled inputs, which incorrect kernels frequently pass, while existing equivalence checkers verify each finished kernel separately and only for fixed problem sizes. We present KCert, a verified MLIR-to-MLIR GPU compiler in which untrusted agents search for high-performance kernels by composing verified passes, each proved once in Rocq against a formal GPU execution model. KCert checks if a pass applies in milliseconds, without compiling or running the kernel. Every accepted kernel is memory-safe and race-free, and it matches its reference bit for bit or within a proved error bound for all inputs that its contract admits. We bootstrap KCert's pass library with 250 kernels from KernelBench, generating a total of 96 verified passes. We show that, with these passes, we generate verified kernels that achieve geometric mean speedups of up to 2.10$\times$ over PyTorch Eager and 1.42$\times$ over \texttt{torch.compile}. Further, extending existing agentic frameworks to search over KCert pass schedules instead of generating CUDA kernels passes held-out correctness checks on all 25 evaluated tasks while reducing LLM API costs by 30--41\%.

## 내 메모
