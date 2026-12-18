---
type: research-source
item_id: 3740
title: "BrainTRACE v2: Benchmarking Vision-Language Models and Tool-Using Agents on Multi-Disease, Longitudinal Brain MRI"
source: "arxiv"
published: "2026-12-16T18:05:17Z"
first_seen: "2026-12-18"
review_status: "pending"
canonical_key: "arxiv:2612.27086"
url: "https://arxiv.org/abs/2612.27086v1"
generated_by: codex-research-db
aliases:
  - "BrainTRACE v2: Benchmarking Vision-Language Models and Tool-Using Agents on Multi-Disease, Longitudinal Brain MRI"
topics:
  - "ai-agents"
---

# BrainTRACE v2: Benchmarking Vision-Language Models and Tool-Using Agents on Multi-Disease, Longitudinal Brain MRI

[원문 열기](https://arxiv.org/abs/2612.27086v1)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-18|2026-12-18]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`6CFH4SDB`)
- 발행일: 2026-12-16T18:05:17Z
- 저자: Qizhen Lan, Hang Zhang, Xiangchen Guan, Jingwei Duan, Yao Zhao, Mengchen Fan, Ruiqi Chen, Shuheng Cao, Xi Xiao, Liang He, Yanshan Wang, Xiaoqian Jiang
- 식별자: `arxiv:2612.27086`

## 요약·초록

Radiologists read brain MRIs through a sequence of visual judgments across patient visits and synthesize their findings into a written report. However, existing vision-language model (VLM) benchmarks only ask isolated questions on preselected 2D slices, while medical agent benchmarks restrict brain tasks to tumor cohorts and omit written reports. To bridge these gaps, we introduce BrainTRACE v2, the first benchmark to evaluate clinical brain MRI reading from initial triage to fact-scored longitudinal reports. Co-designed with physicians across 18 datasets, BrainTRACE v2 unites routine clinical scans, including normal studies, with annotated disease cohorts across 10,262 single-step questions and 35 multi-visit complete readings. Alongside the benchmark, we propose BrainReader, a radiology agentic harness with 18 specialist tools and 25 clinical reading skills. Evaluating the same frontier models on the same patients across 2D slices, a base 3D coding agent, and BrainReader reveals a clear capability gap. Frontier VLMs on 2D slices fail on over half of longitudinal reports. Crucially, granting 3D volumes and Python in a base agent brings no significant first-reading gain for four of five frontier models, proving that raw 3D access and general coding are not enough. Equipped with BrainReader, all five models jump by 21 to 26 points in first-reading accuracy, enabling open-weight models to decisively outperform closed-source frontier VLMs. We will release the benchmark, evaluation suite, and BrainReader.

## 내 메모
