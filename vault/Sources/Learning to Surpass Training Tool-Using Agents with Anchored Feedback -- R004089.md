---
type: research-source
item_id: 4089
title: "Learning to Surpass: Training Tool-Using Agents with Anchored Feedback"
source: "arxiv"
published: "2026-12-22T12:28:14Z"
first_seen: "2026-12-24"
review_status: "pending"
canonical_key: "arxiv:2612.36912"
url: "https://arxiv.org/abs/2612.36912v1"
generated_by: codex-research-db
aliases:
  - "Learning to Surpass: Training Tool-Using Agents with Anchored Feedback"
topics:
  - "ai-agents"
---

# Learning to Surpass: Training Tool-Using Agents with Anchored Feedback

[원문 열기](https://arxiv.org/abs/2612.36912v1)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-24|2026-12-24]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`NFG5ZVVC`)
- 발행일: 2026-12-22T12:28:14Z
- 저자: John Gkountouras, Fengjun Wang, Angelantonio Castelli, Satendra Kumar
- 식별자: `arxiv:2612.36912`

## 요약·초록

Training tool-using agents for planning is challenging when high-quality demonstrations exist only as final outcomes without the intermediate tool traces that produced them. A common response is to impute traces and apply imitation learning, but this approach is indirect and structurally limited to matching the reference rather than improving upon it. We propose anchored comparative feedback: rather than imitating a reference plan, we train agents to surpass it under a comparative LLM judge while satisfying hard constraints. The anchor provides a stable optimization target, and comparing two identically rendered plans neutralizes surface-level judge biases. On TripTailor, a tool-augmented travel planning benchmark, anchored GRPO achieves 80.1% final success rate compared to 43.7% for imitation learning on imputed traces, with gains on both constraint satisfaction and LLM-judged preference that persist across judge families, rubrics, and a held-out reward model. Gains generalize beyond TripTailor, with a fivefold improvement on the held-out TravelPlanner benchmark. These results suggest that anchored comparative feedback offers an effective approach for learning transferable tool-using planners from outcome-only supervision.

## 내 메모
