---
type: research-source
item_id: 3486
title: "FABLoc: Forward Alarm Triggering and Backward Error Localization for Online Auditing of Multi-Agent Systems"
source: "arxiv"
published: "2026-12-11T03:29:53Z"
first_seen: "2026-12-15"
review_status: "pending"
canonical_key: "arxiv:2612.17924"
url: "https://arxiv.org/abs/2612.17924v1"
generated_by: codex-research-db
aliases:
  - "FABLoc: Forward Alarm Triggering and Backward Error Localization for Online Auditing of Multi-Agent Systems"
topics:
  - "ai-agents"
---

# FABLoc: Forward Alarm Triggering and Backward Error Localization for Online Auditing of Multi-Agent Systems

[원문 열기](https://arxiv.org/abs/2612.17924v1)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-15|2026-12-15]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`HNG68P32`)
- 발행일: 2026-12-11T03:29:53Z
- 저자: Taiyu Zhu, Yifan Wu, Weilin Jin, Ying Li
- 식별자: `arxiv:2612.17924`

## 요약·초록

Multi-agent systems solve complex tasks through sustained interaction, yet local errors can propagate through execution and ultimately cause task failure. Most prior work relies on post-hoc failure attribution using complete trajectories, thereby preventing failures from being detected during execution. Recent studies have begun to audit trajectories online during execution. With only a growing prefix available, evidence revealing a decisive error may not emerge until later steps. Existing online approaches to general task failures either identify the alarmed step as the error or return alarm and localization in a single prediction, leaving their temporal gap implicit. To address this gap, we propose FABLoc, a coupled two-stage framework that decomposes online auditing into forward alarm triggering and backward error localization. Based on step representations from a frozen text encoder, the forward stage compares each observed state with its normal prediction and models the first alarm from the increase in evidence over its preceding maximum. The backward stage matches observed deviations to candidate states in the prefix and selectively aggregates their support to localize the decisive error. Selective gradient coupling allows localization supervision to refine the representations used for alarm triggering. On AFTraj-2K, FABLoc improves Exact-F1 by 7.89 points and reduces ASS by about 51% over AgentForesight-7B, while achieving an auditing latency of 0.0147 s/step. It also achieves the best performance on Who&When.

## 내 메모
