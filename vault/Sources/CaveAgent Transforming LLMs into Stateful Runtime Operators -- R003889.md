---
type: research-source
item_id: 3889
title: "CaveAgent: Transforming LLMs into Stateful Runtime Operators"
source: "openalex"
published: "2026-12-19"
first_seen: "2026-12-21"
review_status: "pending"
canonical_key: "doi:10.1145/3872974"
url: "https://doi.org/10.1145/3872974"
generated_by: codex-research-db
aliases:
  - "CaveAgent: Transforming LLMs into Stateful Runtime Operators"
topics:
  - "kubernetes"
  - "ai-agents"
---

# CaveAgent: Transforming LLMs into Stateful Runtime Operators

[원문 열기](https://doi.org/10.1145/3872974)

## 연결

- 주제: [[vault/Topics/Kubernetes]], [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-21|2026-12-21]]
- 수집 채널: `openalex`
- 검토 상태: `pending`
- Zotero: created (`V9VD8MTF`)
- 발행일: 2026-12-19
- 저자: Maohao Ran, Zhenhua Wan, Cooper Lin, Yanting Zhang, Hongyu Xin, Hongwei Fan, Yibo Xu, Beier Luo, Chendong Ma, Yusen Huang, Dailing Jiang, Wangbo Zhao, Lang Feng, Fuchao Yang, Jianbo Deng, Sirui Han, Yang You, Bo An, Yike Guo, Jun Song
- 식별자: `doi:10.1145/3872974`

## 요약·초록

LLM-based agents remain constrained by text-centric tool-use paradigms that struggle with long-horizon tasks due to fragile multi-turn dependencies and context drift. We present CaveAgent, a framework that shifts LLM tool use from “LLM-as-Text-Generator” to “LLM-as-Runtime-Operator.” CaveAgent pairs a semantic stream for reasoning with a runtime stream backed by a persistent Python environment, which holds the state: complex Python objects (e.g., DataFrames) are injected and retrieved and persist across turns as high-fidelity external memory. A skill layer extends the Agent Skills standard with executable functions and typed objects, and the inspectable runtime lets the state an agent produces be checked programmatically. Across six LLMs, CaveAgent improves success in 11 of 12 settings on Tau \({}^{2}\) -bench (up to +13.5 percentage points on retail tasks, where the largest gains survive task-level paired intervals), and under it the three open-source models reach 94.0–94.7% on the Berkeley Function Calling Leaderboard. In a four-model token-efficiency study it has the lowest token cost per completed turn on every model (JSON function calling costs 1.10–1.66 \(\times\) as much and makes more LLM calls), and a capability-matched ablation locates the gain in how results cross the runtime boundary: agents that return results as text fail on all 468 runs whose estimated answer exceeds the output limit, whereas CaveAgent does not collapse. With every handoff medium given the same information, objects passed between agents by reference or by file stayed intact through eight handoffs in 8 or 9 of 9 runs on the two stronger models, whereas objects passed as text did so in at most 3, often undetected by the final answer.

## 내 메모
