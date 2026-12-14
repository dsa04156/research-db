---
type: research-source
item_id: 3489
title: "Autonomous LLM-Guided Search Translates 2D Chemical Probing into Accurate 3D RNA Tertiary Ensembles"
source: "arxiv"
published: "2026-12-10T21:23:58Z"
first_seen: "2026-12-15"
review_status: "pending"
canonical_key: "arxiv:2612.17689"
url: "https://arxiv.org/abs/2612.17689v1"
generated_by: codex-research-db
aliases:
  - "Autonomous LLM-Guided Search Translates 2D Chemical Probing into Accurate 3D RNA Tertiary Ensembles"
topics:
  - "ai-agents"
---

# Autonomous LLM-Guided Search Translates 2D Chemical Probing into Accurate 3D RNA Tertiary Ensembles

[원문 열기](https://arxiv.org/abs/2612.17689v1)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-15|2026-12-15]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`8N758R2P`)
- 발행일: 2026-12-10T21:23:58Z
- 저자: Tristan Melfi, Irina Espejo Morales, Alan Chen, Alisha N. Jones
- 식별자: `arxiv:2612.17689`

## 요약·초록

Accurate 3D RNA structural models are vital for understanding biological function and designing RNA-targeting therapeutics. However, traditional biophysical approaches such as X-ray crystallography, NMR, and cryo-EM remain technically challenging and time-consuming, leaving the Protein Data Bank (PDB) with ~2,000 RNA structures compared to nearly 200,000 proteins. This severe data scarcity renders direct, end-to-end deep learning models (such as AlphaFold) ineffective for RNA. While high-throughput 2D chemical probing experiments offer an accessible alternative by measuring local nucleotide flexibility, their use has traditionally been restricted to informing 2D secondary structure prediction. Given the hierarchical nature of RNA, with primary sequence determining 2D structure and 2D structure governing 3D folds, it seems plausible that RNA 3D structures could be modeled from 2D chemical probing data. Here, we demonstrate that an autonomous AI agent, powered by a frozen Large Language Model (LLM), can bridge this gap by directly translating 2D chemical reactivity profiles into 3D distance restraints for tertiary structure reconstruction. Equipped with domain-specific tools for quantifying base flexibility, deriving distance restraints, and iteratively validating structures, our agent autonomously orchestrates the multi-step reasoning required to fold an RNA in 3D space. On a dataset of 148 RNAs, the agent generated structures as close as 3.18Å to a target PDB structure by heavy-atom RMSD, validating 2D probing as a robust proxy for 3D modeling while compressing nearly three years of manual heuristic engineering into three months of autonomous development. These results establish a novel paradigm for RNA structure determination and demonstrate that reframing biophysical modeling as an LLM-guided constrained search can unlock entirely new methods from accessible experimental data.

## 내 메모
