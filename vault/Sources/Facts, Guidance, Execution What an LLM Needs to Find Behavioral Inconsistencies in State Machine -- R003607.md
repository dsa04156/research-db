---
type: research-source
item_id: 3607
title: "Facts, Guidance, Execution: What an LLM Needs to Find Behavioral Inconsistencies in State Machine"
source: "arxiv"
published: "2026-12-14T10:47:32Z"
first_seen: "2026-12-16"
review_status: "pending"
canonical_key: "arxiv:2612.21953"
url: "https://arxiv.org/abs/2612.21953v1"
generated_by: codex-research-db
aliases:
  - "Facts, Guidance, Execution: What an LLM Needs to Find Behavioral Inconsistencies in State Machine"
topics:
  - "self-evolving-harness"
---

# Facts, Guidance, Execution: What an LLM Needs to Find Behavioral Inconsistencies in State Machine

[원문 열기](https://arxiv.org/abs/2612.21953v1)

## 연결

- 주제: [[vault/Topics/Self-evolving harness]]
- 최초 수집: [[vault/Daily/2026-12-16|2026-12-16]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`76JHP5MT`)
- 발행일: 2026-12-14T10:47:32Z
- 저자: Shaoang Zhang, Ji Wu, Jiuhui Ding
- 식별자: `arxiv:2612.21953`

## 요약·초록

Engineers construct state machine models from textual business descriptions. Unclear descriptions or misunderstandings may cause inconsistencies between a model and its description. Some inconsistencies involve cross-transition behavior and are therefore difficult for a large language model (LLM) to detect by directly comparing the model with its description. We propose iFAGE (inconsistency uncovering with FActs, Guidance, and Execution), an agent harness that supports LLMs in discovering behavioral inconsistencies in state machines through facts, guidance, and execution. Through model analysis, iFAGE provides the LLM with explicit facts about states, transitions, and path relations. It then guides the LLM with rules for generating structural and behavioral candidates separately and uses the results of applicable checks to support semantic review and report selection. Based on the publicly available data set, we evaluate iFAGE using four LLMs on 54 description-state machine pairs. Compared with the baseline of direct discovery by the same LLM, iFAGE increases the overall recall by 19.08-21.15% on all four LLMs, the L2 recall by 24.79-42.74%, and precision by 7.02-25.55% on three of them. The ablation experiments show that facts enable LLMs to propose candidates involving cross-transition relations, guidance keeps local-relation issues from being lost and intercepts incorrect statements about the model, and execution feedback filters out reports with a higher error rate.

## 내 메모
