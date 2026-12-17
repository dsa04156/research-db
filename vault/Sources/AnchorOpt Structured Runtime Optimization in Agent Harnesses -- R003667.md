---
type: research-source
item_id: 3667
title: "AnchorOpt: Structured Runtime Optimization in Agent Harnesses"
source: "arxiv"
published: "2026-12-15T18:36:47Z"
first_seen: "2026-12-17"
review_status: "pending"
canonical_key: "arxiv:2612.25069"
url: "https://arxiv.org/abs/2612.25069v1"
generated_by: codex-research-db
aliases:
  - "AnchorOpt: Structured Runtime Optimization in Agent Harnesses"
topics:
  - "self-evolving-harness"
  - "ai-agents"
---

# AnchorOpt: Structured Runtime Optimization in Agent Harnesses

[원문 열기](https://arxiv.org/abs/2612.25069v1)

## 연결

- 주제: [[vault/Topics/Self-evolving harness]], [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-17|2026-12-17]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`EJ9AZFVM`)
- 발행일: 2026-12-15T18:36:47Z
- 저자: Wei Sun, Tenzin Gyaltsen, Ruofeng Liu, Linh Tran
- 식별자: `arxiv:2612.25069`

## 요약·초록

Agent harnesses govern consequential runtime decisions around language models, including tool invocation, persistent-state modification, and error recovery. Optimizing these decisions jointly is challenging: intervention placement determines what can be observed and executed, signals and policies must be designed together, and local modifications interact through downstream trajectories. We introduce AnchorOpt, a structured runtime optimization framework that decomposes this coupled runtime-control problem into tractable local decisions within a fixed agent loop. First, backward localization identifies consequential decisions from residual failures, while runtime boundaries constrain observable signals and feasible interventions. Second, the optimizer searches for local policies under available signals and expands the signal representation when search stalls. Third, accepted controllers are installed sequentially, with residuals re-mined and candidates evaluated against the evolving incumbent by their downstream task value. The resulting controllers have explicit runtime activation and execution semantics. Experiments on BFCL Agent Memory and AppWorld demonstrate improvements across multiple host models and environments. We further show that local runtime optimization can complement global prompt optimization, yielding additional gains when composed with GEPA. Finally, we evaluate optimization and deployment costs, cross-host transfer, repeated-execution reliability, and constraint-mitigation trade-offs.

## 내 메모
