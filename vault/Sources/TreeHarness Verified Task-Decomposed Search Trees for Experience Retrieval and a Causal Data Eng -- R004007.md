---
type: research-source
item_id: 4007
title: "TreeHarness: Verified Task-Decomposed Search Trees for Experience Retrieval and a Causal Data Engine toward Recursive Self-Improvement"
source: "arxiv"
published: "2026-12-21T09:52:20Z"
first_seen: "2026-12-23"
review_status: "pending"
canonical_key: "arxiv:2612.34417"
url: "https://arxiv.org/abs/2612.34417v1"
generated_by: codex-research-db
aliases:
  - "TreeHarness: Verified Task-Decomposed Search Trees for Experience Retrieval and a Causal Data Engine toward Recursive Self-Improvement"
topics:
  - "self-evolving-harness"
---

# TreeHarness: Verified Task-Decomposed Search Trees for Experience Retrieval and a Causal Data Engine toward Recursive Self-Improvement

[원문 열기](https://arxiv.org/abs/2612.34417v1)

## 연결

- 주제: [[vault/Topics/Self-evolving harness]]
- 최초 수집: [[vault/Daily/2026-12-23|2026-12-23]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`9RIZDPP4`)
- 발행일: 2026-12-21T09:52:20Z
- 저자: Jinfan Liu, Pei Liu, Shikun Huang, Yuru Wang, Wuze Zhang, Jun Ma, Kai Qiu, Hongwei Xie, Bin Wang, Guang Chen, Hangjun Ye, Zehan Zhang, Bingbing Ni
- 식별자: `arxiv:2612.34417`

## 요약·초록

World action models (WAMs) succeed on most atomic manipulation tasks but fail on long-horizon composite tasks, as they tend to forget the task state across interdependent subtasks. Unaware of the causal effects of their actions, they are also unable to determine where to backtrack after a failure. We cast long-horizon execution in simulation as a search problem and present TreeHarness, a harness that decomposes each task into Task, Subtask, Manipulation, and Step and attributes every failure to the layer where it occurs. Action candidates come from the WAM prompted at multiple task layers and from analytic actions, which improves the exploration of the capability space of the model. The resulting search trees serve as experience for similar situations and as a causal data engine that reveals the capability deficits of the WAM. Fine-tuning the WAM with this engine strengthens its ability to follow instructions at every task layer, which fundamentally improves long-horizon success and points toward recursive self-improvement. On RoboCasa365, TreeHarness with a frozen WAM reaches 78.7% on the official protocol and 75.6% in unseen kitchens without restoring any state, above the policy alone and agent harnesses on the same policy, and 90.6% and 89.6% with checkpoint restore.

## 내 메모
