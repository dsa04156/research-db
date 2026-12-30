---
type: research-source
item_id: 4287
title: "DexHarness: Harness Learning for Dexterous Manipulation"
source: "arxiv"
published: "2026-12-25T17:37:37Z"
first_seen: "2026-12-30"
review_status: "pending"
canonical_key: "arxiv:2612.42300"
url: "https://arxiv.org/abs/2612.42300v1"
generated_by: codex-research-db
aliases:
  - "DexHarness: Harness Learning for Dexterous Manipulation"
topics:
  - "self-evolving-harness"
---

# DexHarness: Harness Learning for Dexterous Manipulation

[원문 열기](https://arxiv.org/abs/2612.42300v1)

## 연결

- 주제: [[vault/Topics/Self-evolving harness]]
- 최초 수집: [[vault/Daily/2026-12-30|2026-12-30]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`73R6QJRM`)
- 발행일: 2026-12-25T17:37:37Z
- 저자: Dongjae Jeon, Hyunseung Kim, Kangwook Lee
- 식별자: `arxiv:2612.42300`

## 요약·초록

Recent frontier models have demonstrated the ability to control robots directly without a dedicated action model. However, recent studies have reported limited success on dexterous manipulation tasks that require fine coordination of multiple fingers. In this work, we investigate whether harness learning can improve the dexterous manipulation capabilities of frontier models without updating their weights. Inspired by the training paradigm of foundation models, we introduce DexHarness, an agent harness trained in two stages to support a wide range of dexterous manipulation tasks. During pre-training, a coding agent analyzes execution traces across tasks to develop shared manipulation principles and reusable tools. During post-training, the agent independently develops task-specific strategies in parallel, which are then integrated into a shared skill library. Across all 15 DexBench tasks, DexHarness improves the mean success rate of GPT-6.3 Astra from 44.7% to 76.3%, substantially outperforming previously reported robot action models. These gains also carry over to an earlier version of Astra without further harness optimization. Furthermore, DexHarness transfers to different robot embodiments in both simulation and the real world, despite differences in kinematics, camera configurations, and the number of hands. Our results suggest that the two-stage training paradigm of foundation models extends to harness learning. We further show that, with a suitable harness, agentic direct control is effective even on challenging dexterous manipulation tasks. We publicly release our code on the DexHarness project page.

## 내 메모
