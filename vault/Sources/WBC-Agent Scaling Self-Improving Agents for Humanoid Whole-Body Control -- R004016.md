---
type: research-source
item_id: 4016
title: "WBC-Agent: Scaling Self-Improving Agents for Humanoid Whole-Body Control"
source: "arxiv"
published: "2026-12-20T01:54:21Z"
first_seen: "2026-12-23"
review_status: "pending"
canonical_key: "arxiv:2612.32725"
url: "https://arxiv.org/abs/2612.32725v1"
generated_by: codex-research-db
aliases:
  - "WBC-Agent: Scaling Self-Improving Agents for Humanoid Whole-Body Control"
topics:
  - "self-evolving-harness"
---

# WBC-Agent: Scaling Self-Improving Agents for Humanoid Whole-Body Control

[원문 열기](https://arxiv.org/abs/2612.32725v1)

## 연결

- 주제: [[vault/Topics/Self-evolving harness]]
- 최초 수집: [[vault/Daily/2026-12-23|2026-12-23]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`7SEV7FAE`)
- 발행일: 2026-12-20T01:54:21Z
- 저자: Siheng Zhao, Toan Nguyen, Ting-Hsuan Chen, Louison Lu, Daniel Seita, Yue Wang
- 식별자: `arxiv:2612.32725`

## 요약·초록

Scaling autonomous self-improvement offers a path toward general-purpose humanoids whose capabilities continually expand through experience. Existing agentic frameworks developed primarily for robotic manipulation struggle to bridge the gap between agent reasoning and the real-time, high-dimensional demands of whole-body control. We introduce WBC-Agent, a framework for scaling humanoid self-improvement through open-ended exploration. A Skill Development Agent uses simulation feedback to develop and refine skill programs that selectively specify body-part goals, while a promptable whole-body foundation policy provides real-time coordination. The evolving skill library guides an Exploration Agent to generate new learning challenges, simulation environments, and success criteria for the Skill Development Agent. To deploy these skills in the real world, we propose Agentic Grounding, in which a Grounding Agent iteratively adapts privileged-state skill programs to perception-based execution using simulation feedback. We also explore Program-to-Policy Distillation, using skill programs to generate data for training deployable policies. To evaluate the agents' evolving capabilities, we build WBC-Bench, a comprehensive benchmark spanning whole-body locomotion and manipulation, including tasks that require long-horizon reasoning. Over 1,300 agent-hours of self-improvement, WBC-Agent acquires around 200 individual and long-horizon skills. Real-world demonstrations on a Unitree G1 illustrate perception-based execution of whole-body skills and long-horizon tasks.

## 내 메모
