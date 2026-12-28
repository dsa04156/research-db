---
type: research-source
item_id: 4075
title: "VAgentX: Unifying Video Agent Capabilities and Evaluation"
source: "arxiv"
published: "2026-12-22T16:09:52Z"
first_seen: "2026-12-24"
review_status: "pending"
canonical_key: "arxiv:2612.37373"
url: "https://arxiv.org/abs/2612.37373v1"
generated_by: codex-research-db
aliases:
  - "VAgentX: Unifying Video Agent Capabilities and Evaluation"
topics:
  - "self-evolving-harness"
---

# VAgentX: Unifying Video Agent Capabilities and Evaluation

[원문 열기](https://arxiv.org/abs/2612.37373v1)

## 연결

- 주제: [[vault/Topics/Self-evolving harness]]
- 최초 수집: [[vault/Daily/2026-12-24|2026-12-24]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`SG3M3IVR`)
- 발행일: 2026-12-22T16:09:52Z
- 저자: Yuxi Chen, Yingrui Wang, Yan Zhang, Yuecong Xu, Yeying Jin
- 식별자: `arxiv:2612.37373`

## 요약·초록

Specialized video agents tell multi-shot stories through structured production workflows, and general-purpose agent harnesses can now load such workflows as reusable skills. Benchmarks that score only the final video cannot tell whether these mechanisms survive the transfer, or what an agent does once generation goes wrong. We introduce VAgentX, a process-aware benchmark for video-generation agents built on 150 original task specifications and on repair cases derived from 30 base films. It covers tasks including video generation, execution under injected tool failures, and repair of defects that the agent must find itself, and every agent uses the same planning model and generation backend. A vision-language judge scores evidence-bound propositions, missing evidence is reported as coverage instead of being counted as failure, and plans, prompts, and tool-call ledgers are scored separately from the delivered video. We also rebuild three specialized agents as harness skills and compare each with its source agent and with the harness alone. In the Video Generation task, we observe that content quality barely separates multi-shot systems, whose identity explains at most 3.5% of per-film variance. In the Fault Recovery task, we observe that no agent checks what it delivers, and a silently corrupted clip survives in 38-54% of the harness films we can verify. In the Defect Repair task, we observe severe bias in previous outcome-based benchmarks that focus only on the quality of the defect fix without evaluating the agent's diagnosis or cost-effectiveness. Together, these results suggest that a video agent should be judged by how it reaches its film, not only by the film it delivers.

## 내 메모
