---
type: research-source
item_id: 4401
title: "When a Second Look Helps Tool-Using Agents: Timing and Information in Pre-Execution Checks"
source: "arxiv"
published: "2026-12-30T17:37:30Z"
first_seen: "2027-01-01"
review_status: "pending"
canonical_key: "arxiv:2612.48948"
url: "https://arxiv.org/abs/2612.48948v1"
generated_by: codex-research-db
aliases:
  - "When a Second Look Helps Tool-Using Agents: Timing and Information in Pre-Execution Checks"
topics:
  - "ai-agents"
---

# When a Second Look Helps Tool-Using Agents: Timing and Information in Pre-Execution Checks

[원문 열기](https://arxiv.org/abs/2612.48948v1)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2027-01-01|2027-01-01]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`SSCTGX4N`)
- 발행일: 2026-12-30T17:37:30Z
- 저자: Yiming Liu, Ziyue Zhang, Kepeng Zhou, Xin Yu, Chongle Pan, Jie Cao
- 식별자: `arxiv:2612.48948`

## 요약·초록

Tool-using agents often take a second look at a proposed action before it executes, but end-to-end evaluations do not show when this check helps or what it should show. We separate the two questions in controlled experiments with five open-weight models on the Berkeley Function Calling Leaderboard (BFCL) and $τ$-bench, randomizing when a look happens and varying what it shows. A look helps before the first error and far less after it, but finding the wrong calls is not enough. On BFCL, a look that adds no information at exactly those calls raises task success by 3 points, whereas replacing them with correct ones raises it by 39. When the environment would reject a call, showing its error message in advance helps, but when a wrong call would run without error, none of the deployable cues we tested helps reliably across models. A check built from these findings raises Qwen3-8B's BFCL success from 18.1% to 39.3%. Without any modification, the same check also raises the official score on ToolSandbox and on two of the three $τ^2$-bench domains, although the gain on retail is not reliable. This suggests that tools should explain their rejections and allow trial runs, and that checks should be judged by where they look and what they show.

## 내 메모
