---
type: research-source
item_id: 3147
title: "UniGameBench: Unified Benchmark for Diverse Game Generation with Fine-Grained Vision-Grounded Verification"
source: "arxiv"
published: "2026-12-07T04:37:46Z"
first_seen: "2026-12-09"
review_status: "pending"
canonical_key: "arxiv:2612.10323"
url: "https://arxiv.org/abs/2612.10323v1"
generated_by: codex-research-db
aliases:
  - "UniGameBench: Unified Benchmark for Diverse Game Generation with Fine-Grained Vision-Grounded Verification"
topics:
  - "self-evolving-harness"
---

# UniGameBench: Unified Benchmark for Diverse Game Generation with Fine-Grained Vision-Grounded Verification

[원문 열기](https://arxiv.org/abs/2612.10323v1)

## 연결

- 주제: [[vault/Topics/Self-evolving harness]]
- 최초 수집: [[vault/Daily/2026-12-09|2026-12-09]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`QGFKNEJJ`)
- 발행일: 2026-12-07T04:37:46Z
- 저자: Qixiang Yin, Huanjin Yao, Cai Yuchen, Defan Xue, Jianghao Chen, Ziyi Wang, Fei Su, Zhicheng Zhao
- 식별자: `arxiv:2612.10323`

## 요약·초록

Large language models can generate increasingly complex games, yet evaluating whether these games function correctly throughout gameplay remains challenging. Successful execution and convincing visuals alone do not establish that interacting mechanics, state transitions, and multi-stage objectives are implemented as specified. To this end, we introduce UniGameBench, a unified benchmark for game generation with skill-guided, vision-grounded functional verification. UniGameBench comprises 100 human-reviewed, requirement-rich tasks spanning 18 genres, seven implementation technologies, and 2D, 2.5D, and 3D presentation formats. Task requirements are mapped to 782 interaction trajectories containing 2,198 checkpoints across nine diagnostic capabilities. Execution skills guide adaptive interaction and recovery, while checkpoints specify the observable behaviors to verify. An execution subagent collects timestamped gameplay evidence, which a separate review subagent assesses against fixed checkpoint criteria. Experiments across eight models and two agent harnesses show that configurations with 99% launch success can pass fewer than 60% of checkpoints, exposing a substantial gap between launchability and verified functionality. Functional performance and generation efficiency vary substantially across model-harness configurations. An ablation on DeepSeek V4 Flash further shows that increasing reasoning effort improves pass rates across all nine capabilities. Case analysis reveals inconsistent rule enforcement, incomplete state restoration, and broken state-dependent feedback during multi-stage gameplay. UniGameBench links task requirements to interaction evidence, enabling fine-grained assessment of generated games throughout gameplay.

## 내 메모
