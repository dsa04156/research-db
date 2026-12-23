---
type: research-source
item_id: 4030
title: "LiveGeneBench: Evaluating Autonomous AI Agents on Prospective Human Genetic Discovery and Mechanistic Translation"
source: "arxiv"
published: "2026-12-21T12:47:46Z"
first_seen: "2026-12-23"
review_status: "pending"
canonical_key: "arxiv:2612.34691"
url: "https://arxiv.org/abs/2612.34691v1"
generated_by: codex-research-db
aliases:
  - "LiveGeneBench: Evaluating Autonomous AI Agents on Prospective Human Genetic Discovery and Mechanistic Translation"
topics:
  - "ai-agents"
---

# LiveGeneBench: Evaluating Autonomous AI Agents on Prospective Human Genetic Discovery and Mechanistic Translation

[원문 열기](https://arxiv.org/abs/2612.34691v1)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-23|2026-12-23]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`R2QU4G7E`)
- 발행일: 2026-12-21T12:47:46Z
- 저자: Shuqi Lu, Hongwang Xiao, Hui Wang, Haotian Liu, Angxiao Yue, Chaofan Li, Si Cheng, Rong Liu, Minghui Jiang, Hongteng Xu, Qiwei Ye, Zheng Liu
- 식별자: `arxiv:2612.34691`

## 요약·초록

Translating human genetic associations into causal disease genes, functional variants, and mechanistic explanations lies at the heart of genomic medicine and drug target discovery. While LLM-powered autonomous AI agents are rapidly transforming coding and research workflows, we still lack a rigorous test of whether they can conduct end-to-end scientific discovery in human genetics. We introduce LiveGeneBench, a continuously extensible benchmark and standardized research environment that converts newly published wet-lab and clinical discoveries (2022-2026) into prospective agent tasks solved inside a time-locked pre-2022 multi-omics sandbox paired with blinded GWAS summary statistics, bioinformatics toolchains, and controlled date-gated web search. Designed to test tool-grounded reasoning rather than prose recall through fine-grained variant rankings, trajectory-grounded mechanistic verification, and target-level temporal splits, it spans Open-Discovery (Hard)---genome-wide nomination of novel clinical disease genes---and Perturbation-V2F (Medium)---coding and noncoding variant-to-function prioritization with decoupled contrastive mechanism probes. Across 16 frontier flagship and compact open-weight agent systems, even the strongest agent (GPT-6.3-Astra) passes only 53.8% of tasks end-to-end (52.5% under positive-variant mechanistic grounding; 0.390 on genome-wide discovery vs. 0.642 on variant prioritization), despite an evidence-availability audit confirming pre-cutoff anchors on most tasks. Diagnostic audits show that sandbox tools substantially improve mechanistic fidelity and variant prioritization over closed-book reasoning and deterministic non-LLM baselines, yet proving mechanisms from raw data, noncoding assay reasoning, abstention under ambiguity, and compute efficiency remain decisive bottlenecks.

## 내 메모
