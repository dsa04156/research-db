---
type: research-source
item_id: 4302
title: "Vibe-LCAO-DFT: Fast GPU hybrid DFT for metal-containing devices at thousand-atom scale, written by an AI agent"
source: "arxiv"
published: "2026-12-28T12:20:50Z"
first_seen: "2026-12-30"
review_status: "pending"
canonical_key: "arxiv:2612.44744"
url: "https://arxiv.org/abs/2612.44744v1"
generated_by: codex-research-db
aliases:
  - "Vibe-LCAO-DFT: Fast GPU hybrid DFT for metal-containing devices at thousand-atom scale, written by an AI agent"
topics:
  - "ai-agents"
---

# Vibe-LCAO-DFT: Fast GPU hybrid DFT for metal-containing devices at thousand-atom scale, written by an AI agent

[원문 열기](https://arxiv.org/abs/2612.44744v1)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-30|2026-12-30]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`JSHG933S`)
- 발행일: 2026-12-28T12:20:50Z
- 저자: Atsushi Takigawa, Akihide Hayashi, Iori Kurata
- 식별자: `arxiv:2612.44744`

## 요약·초록

Predicting metal-containing interfaces, such as high-$k$/metal-gate (HKMG) stacks, accurately requires HSE06 calculations at the scale of $\sim 10^3$ atoms. For this, the density matrix must be obtained at a lower cost than diagonalization (which grows as the cube of the number of atoms) by a method that also works for metals, and the HSE06 exchange matrix must be built with linear scaling. Using an agent based on a large language model, and without any human reading the code, we developed Vibe-LCAO-DFT, a density-functional-theory code based on a linear combination of atomic orbitals (LCAO), which satisfies these three conditions, from scratch in C++ and CUDA in about five weeks. It combines existing, well-established methods: the exchange matrix is obtained as the solution of local Poisson equations for each pair of orbitals, the density matrix is obtained by the pole expansion and selected inversion (PEXSI) method, and the calculation runs on GPUs. As one verification of the agent-generated code, the mean absolute percentage error of the HSE06 band gaps of 22 bulk semiconductors and insulators with respect to experiment is 17.1%, comparable to 14.7% for ABACUS. We also independently constructed an Si|SiO$_2$|HfO$_2$|TiN stack with the same number of atoms (748) but a different atomic arrangement from the HKMG stack of a previous study; the HSE06 calculation converged in 3.99 h on a single V100 GPU (the previous study reports 9 h, estimated to be on CPUs). A cell of 2,992 atoms, extended $2 \times 2$ in the plane, met the stopping criteria set for the density residual and the exchange update in 25 iterations and 74.0 min on eight H200 GPUs, which brings HSE06 calculations of metal-containing interfaces within a few hours.

## 내 메모
