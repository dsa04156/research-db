---
type: research-source
item_id: 3433
title: "MSK-CRAFT: Benchmarking Tool-Using Agents for Structured Musculoskeletal Radiograph Assessment"
source: "arxiv"
published: "2026-12-10T04:24:55Z"
first_seen: "2026-12-14"
review_status: "pending"
canonical_key: "arxiv:2612.16092"
url: "https://arxiv.org/abs/2612.16092v1"
generated_by: codex-research-db
aliases:
  - "MSK-CRAFT: Benchmarking Tool-Using Agents for Structured Musculoskeletal Radiograph Assessment"
topics:
  - "ai-agents"
---

# MSK-CRAFT: Benchmarking Tool-Using Agents for Structured Musculoskeletal Radiograph Assessment

[원문 열기](https://arxiv.org/abs/2612.16092v1)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-14|2026-12-14]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`3XJ736WI`)
- 발행일: 2026-12-10T04:24:55Z
- 저자: Songxiao Yang, Pengyu Dai, Haolin Wang, Junmu Peng, Jian Song, Hongruixuan Chen, Shinya Takamaeda-Yamazaki, Yafei Ou
- 식별자: `arxiv:2612.16092`

## 요약·초록

Plain radiography is widely used for musculoskeletal (MSK) assessment, including inflammatory joint-damage scoring, skeletal-maturity estimation, fracture characterization, and bone tumor evaluation. Unlike coarse abnormality recognition, these tasks require structured assessments that may combine localized findings, quantitative or ordinal estimates, multi-image comparison, and uncertainty-aware refusal. However, existing MSK imaging benchmarks mainly evaluate isolated prediction tasks, while current medical-agent benchmarks do not directly test whether agents can orchestrate imperfect image-analysis tools to produce standardized and auditable radiographic assessments. We introduce MSK-CRAFT, to our knowledge the first agent benchmark for structured MSK radiograph assessment using upper-extremity radiographs as a controlled MSK setting. MSK-CRAFT contains 18,351 question-answer pairs spanning five top-level tasks, 23 subtasks, and 27 raw question types, across five granularity levels (G0-G4), covering rheumatoid arthritis assessment using Sharp/van der Heijde (SvdH) scoring, bone-age assessment, fracture and bone tumor evaluation, and out-of-scope handling, with support for longitudinal and bilateral comparison. It provides 48 typed MCP-compatible tools with reliability information and a trace-grounded protocol for evaluating final accuracy, routing, tool use, calibration, refusal, and efficiency. Experiments on 574 expert-selected questions demonstrate the benefits of combining specialist perception with agent-mediated tool use, improving answer accuracy from 0.36 to 0.54 with the same Qwen3-VL backbone. Across ten tool-using agents, accuracy ranges from 0.47 to 0.58, with expected calibration error (ECE) values between 0.20 and 0.38. Further analysis identifies persistent limitations in evidence integration and case-level synthesis, even when agents have access to specialist tools.

## 내 메모
