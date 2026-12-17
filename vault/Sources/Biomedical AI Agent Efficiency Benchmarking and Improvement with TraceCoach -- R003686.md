---
type: research-source
item_id: 3686
title: "Biomedical AI Agent Efficiency: Benchmarking and Improvement with TraceCoach"
source: "arxiv"
published: "2026-12-15T03:13:23Z"
first_seen: "2026-12-17"
review_status: "pending"
canonical_key: "arxiv:2612.23640"
url: "https://arxiv.org/abs/2612.23640v1"
generated_by: codex-research-db
aliases:
  - "Biomedical AI Agent Efficiency: Benchmarking and Improvement with TraceCoach"
topics:
  - "ai-agents"
---

# Biomedical AI Agent Efficiency: Benchmarking and Improvement with TraceCoach

[원문 열기](https://arxiv.org/abs/2612.23640v1)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-17|2026-12-17]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`J6RPICRT`)
- 발행일: 2026-12-15T03:13:23Z
- 저자: Zheren Zhu, Kento Tokuyama, Alisha Saboowala, Jiaqi Hu, Yogesh Pandit, Jin Liu
- 식별자: `arxiv:2612.23640`

## 요약·초록

Biomedical AI agents solve research tasks through iterative reasoning, retrieval, tool use, and code execution, yet evaluation typically emphasizes final-answer accuracy rather than end-to-end resource use. We instrument the open-source Biomni framework and serialize visible trajectories as normalized, step-aligned traces of outcomes, tokens, rounds, model-call and execution time, and tool activity. We benchmark four reasoning-model conditions on Biomni Eval1-100 and CompBioBench-100. Eval1 accuracy ranges from 62% to 68% despite a 17-fold difference in mean main-model tokens, while CompBioBench shows wider variation in accuracy (39-78%), completion, and long-running execution. Trace analysis further shows that costly and incomplete trajectories account for a disproportionate share of resource use and differ in their execution mechanisms across task regimes. We also introduce TraceCoach, which derives reusable efficiency guidance from paired development traces for a frozen target model. TraceCoach shows the clearest resource reductions on Eval1-100, where it reduced main-model tokens by 31.8% with essentially unchanged accuracy (62% to 63%); on held-out CompBioBench, resource-use changes were favorable in point estimate but most intervals included zero, and accuracy differences in both evaluations were within statistical uncertainty. These results support trajectory-level resource accounting as a framework for evaluating and improving biomedical AI agent efficiency.

## 내 메모
