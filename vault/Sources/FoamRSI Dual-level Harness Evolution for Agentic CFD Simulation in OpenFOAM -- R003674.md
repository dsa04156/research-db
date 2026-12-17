---
type: research-source
item_id: 3674
title: "FoamRSI: Dual-level Harness Evolution for Agentic CFD Simulation in OpenFOAM"
source: "openalex"
published: "2026-12-15"
first_seen: "2026-12-17"
review_status: "pending"
canonical_key: "arxiv:2612.23954"
url: "https://arxiv.org/abs/2612.23954"
generated_by: codex-research-db
aliases:
  - "FoamRSI: Dual-level Harness Evolution for Agentic CFD Simulation in OpenFOAM"
topics:
  - "self-evolving-harness"
---

# FoamRSI: Dual-level Harness Evolution for Agentic CFD Simulation in OpenFOAM

[원문 열기](https://arxiv.org/abs/2612.23954)

## 연결

- 주제: [[vault/Topics/Self-evolving harness]]
- 최초 수집: [[vault/Daily/2026-12-17|2026-12-17]]
- 수집 채널: `openalex`
- 검토 상태: `pending`
- Zotero: created (`J77AKX6Q`)
- 발행일: 2026-12-15
- 저자: Haobin Li, Zhichao Huang, Liang Jiang, Zhenyu Huang, Mouxing Yang, Xi Peng
- 식별자: `arxiv:2612.23954`

## 요약·초록

Computational Fluid Dynamics (CFD) simulations are central to numerous industrial applications, yet involve complex workflows that demand substantial domain expertise. To lower this barrier, large language models (LLMs) equipped with general harnesses, e.g., Claude Code and Codex, have emerged as a promising paradigm. However, the lack of CFD-oriented knowledge and the complexity of CFD procedures limit the direct extension of existing general harnesses to CFD scenarios. As a remedy, we study a practical yet less-explored research problem, i.e., adapting general harnesses to CFD scenarios through recursive self-improvement (RSI), which continuously accumulates CFD-oriented knowledge from practical execution and thus facilitates resolution of CFD tasks. To this end, we reveal two core observations in CFD scenarios: i) domain and software knowledge provide complementary guidance for task success; ii) execution trajectories share recurring and error-prone operation sequences. Motivated by this, we propose a novel recursive self-improvement method, dubbed FoamRSI. Specifically, FoamRSI first distills domain and software knowledge from reference cases through hierarchical skill induction. After that, a dual-level recursive evolution mechanism exploits execution experience to simultaneously refine skills and develop reusable tools through iterative reflection and consolidation. Extensive experiments demonstrate that FoamRSI outperforms existing general-purpose and specialized harnesses across different LLMs.

## 내 메모
