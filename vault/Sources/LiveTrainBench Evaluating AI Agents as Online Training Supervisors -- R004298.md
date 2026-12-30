---
type: research-source
item_id: 4298
title: "LiveTrainBench: Evaluating AI Agents as Online Training Supervisors"
source: "arxiv"
published: "2026-12-28T15:21:34Z"
first_seen: "2026-12-30"
review_status: "pending"
canonical_key: "arxiv:2612.44999"
url: "https://arxiv.org/abs/2612.44999v1"
generated_by: codex-research-db
aliases:
  - "LiveTrainBench: Evaluating AI Agents as Online Training Supervisors"
topics:
  - "ai-agents"
---

# LiveTrainBench: Evaluating AI Agents as Online Training Supervisors

[원문 열기](https://arxiv.org/abs/2612.44999v1)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-30|2026-12-30]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`FE3SCZGE`)
- 발행일: 2026-12-28T15:21:34Z
- 저자: Xinbo Wu, Yueheng Zhang, Hongyi Cai, Alex Xi
- 식별자: `arxiv:2612.44999`

## 요약·초록

Deep neural network training often encounters mid-run instabilities and regime shifts, including language-model curvature spikes, noisy-label memorization, long-tail classifier skew, continual plasticity loss, and stiff PDE plateaus, that fixed pre-run recipes struggle to handle. We introduce LiveTrainBench (LIVETRAIN), an OSsandboxed benchmark that evaluates closed- and open-weight agents as online training supervisors under a fixed single-run compute budget across eight diverse workloads and six dimensions of control. To prevent dataset memorization and isolate causal effects, agents observe only training and validation telemetry with dataset, model, and task identities anonymized and held-out test splits isolated from memory, while deterministic execution enables exact counterfactual replays from any mid-run decision point. Across twelve model families and 6,780+ trajectories, supervision capability scales with model size, generation, and reasoning effort along a performance-versus-token Pareto frontier, and top single-run agents outperform multi-trial online search, offline hyperparameter sweeps, and task-aware literature baselines on most workloads. However, counterfactual replays also identify failure modes: extra reasoning effort can hurt several mid-tier models or restricted action spaces, frequent shallow pauses underperform sparser deep reasoning on curvature-sensitive runs, and decision-tree rollouts show that causal gains concentrate at mid-tolate transitions with substantial variance across domains.

## 내 메모
