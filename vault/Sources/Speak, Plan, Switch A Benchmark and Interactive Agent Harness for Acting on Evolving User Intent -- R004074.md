---
type: research-source
item_id: 4074
title: "Speak, Plan, Switch: A Benchmark and Interactive Agent Harness for Acting on Evolving User Intent"
source: "arxiv"
published: "2026-12-22T18:05:51Z"
first_seen: "2026-12-24"
review_status: "pending"
canonical_key: "arxiv:2612.37610"
url: "https://arxiv.org/abs/2612.37610v1"
generated_by: codex-research-db
aliases:
  - "Speak, Plan, Switch: A Benchmark and Interactive Agent Harness for Acting on Evolving User Intent"
topics:
  - "self-evolving-harness"
---

# Speak, Plan, Switch: A Benchmark and Interactive Agent Harness for Acting on Evolving User Intent

[원문 열기](https://arxiv.org/abs/2612.37610v1)

## 연결

- 주제: [[vault/Topics/Self-evolving harness]]
- 최초 수집: [[vault/Daily/2026-12-24|2026-12-24]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`VKWUIXS9`)
- 발행일: 2026-12-22T18:05:51Z
- 저자: Geyi Fan, Yuji Wang, Yi Su, Tong Zhang, Shilin Ma, Mu Lin, Peilang Zou, Yansong Tang
- 식별자: `arxiv:2612.37610`

## 요약·초록

When users speak to revise ongoing tasks, robots must plan from the state left by prior actions and switch tasks without resetting the environment. Existing vision-language-action (VLA) task-switching methods typically lack spoken interaction, while audio-conditioned robotic systems remain limited in accounting for interaction history and physical constraints. We introduce Talk2Switch, a benchmark comprising LIBERO-Goal-Switch for non-reset task switching and Audio-Switch for spoken interaction. We define Instruction Success Rate (Instr. SR), measuring whether the revised goal is achieved and all specified execution constraints are satisfied, and Interaction Success Rate (Inter. SR), measuring correct task-management actions or answers to spoken requests. We propose SHINE (Scene-memory Harness for Interaction and Non-reset Execution), an interactive agent harness whose wording, planning, verification, and recovery agents use role-specific prompts and shared time-indexed scene memory to guide a VLA executor. We further develop a recursive self-improvement (RSI) pipeline that refines demonstration collection through failure feedback, providing data to adapt the VLA executor to non-reset task switching. With a fine-tuned $π_{0.5}$ executor, SHINE improves Instr. SR on LIBERO-Goal-Switch by 63.83% (absolute) over the original $π_{0.5}$. On Audio-Switch, SHINE improves Inter. SR by 41.19% (absolute) over the ASR+Agent baseline for spoken interaction.

## 내 메모
