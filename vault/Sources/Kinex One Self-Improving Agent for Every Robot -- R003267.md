---
type: research-source
item_id: 3267
title: "Kinex: One Self-Improving Agent for Every Robot"
source: "arxiv"
published: "2026-12-08T04:18:49Z"
first_seen: "2026-12-10"
review_status: "pending"
canonical_key: "doi:10.48550/arxiv.2612.12448"
url: "https://arxiv.org/abs/2612.12448v1"
generated_by: codex-research-db
aliases:
  - "Kinex: One Self-Improving Agent for Every Robot"
topics:
  - "self-evolving-harness"
---

# Kinex: One Self-Improving Agent for Every Robot

[원문 열기](https://arxiv.org/abs/2612.12448v1)

## 연결

- 주제: [[vault/Topics/Self-evolving harness]]
- 최초 수집: [[vault/Daily/2026-12-10|2026-12-10]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`J2BXAWFX`)
- 발행일: 2026-12-08T04:18:49Z
- 저자: Chenxiao Gao, Rushi Qiang, Haitong Ma, Yizhou Zhao, Huijie Tang, Yuyang Zhang, Lening Li, Na Li, Bo Dai
- 식별자: `doi:10.48550/arxiv.2612.12448`

## 요약·초록

Coding agents now excel at software engineering, yet controlling physical robots remains difficult without a general embodied harness. Existing harnesses rely on rigid task-specific wrappers, suffer from timing mismatches between simulation and hardware, and expose static tools that cannot accumulate experience. We present the Kinex agent, which equips any foundation model with a general and self-improving robotics harness, allowing it to operate across diverse robot morphologies in both simulation and the real world. Kinex structures robot control into three layers, comprising a Device layer of modular ROS 2 interfaces, an Execution layer orchestrating them via Python asyncio over a persistent runtime with a unified world clock for sim-to-real alignment, and a Skill layer of progressively disclosed procedural guidance. Beyond interactive control, Kinex supports two self-improving deployment modes: Code-as-Policy distills a standalone task program that runs with zero LLM calls, while Code-as-Skill distills a reusable, task-agnostic library of tools and skills that an LLM agent invokes at runtime, transferring across unseen tasks and models. Empirically, on RoboDojo at the highest reasoning effort, Kinex with only raw primitives operates purely zero-shot without prior task knowledge and reaches 77.4% success at up to 4.8x lower API cost than baseline harnesses, while self-improvement via Code-as-Skill raises this to 79.8%. On RoboCasa, Code-as-Skill doubles zero-shot success from 41% to 82% and transfers directly across unseen models. In real-world trials on a physical bimanual robot, Kinex simplifies hardware onboarding and achieves zero-shot control with 32% lower wall time and 49% lower API cost on average than baseline harnesses, while simulation-distilled Code-as-Policy programs transfer zero-shot to cut execution time by over 3x with zero LLM calls at runtime.

## 내 메모
