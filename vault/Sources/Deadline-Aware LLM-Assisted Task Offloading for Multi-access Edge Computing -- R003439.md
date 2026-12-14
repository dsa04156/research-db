---
type: research-source
item_id: 3439
title: "Deadline-Aware LLM-Assisted Task Offloading for Multi-access Edge Computing"
source: "arxiv"
published: "2026-12-10T16:09:42Z"
first_seen: "2026-12-14"
review_status: "pending"
canonical_key: "arxiv:2612.17007"
url: "https://arxiv.org/abs/2612.17007v1"
generated_by: codex-research-db
aliases:
  - "Deadline-Aware LLM-Assisted Task Offloading for Multi-access Edge Computing"
topics:
  - "edge-computing"
---

# Deadline-Aware LLM-Assisted Task Offloading for Multi-access Edge Computing

[원문 열기](https://arxiv.org/abs/2612.17007v1)

## 연결

- 주제: [[vault/Topics/Edge computing]]
- 최초 수집: [[vault/Daily/2026-12-14|2026-12-14]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`58IUFIFD`)
- 발행일: 2026-12-10T16:09:42Z
- 저자: Danial Shafaie, Masoud Sadeghian, Lazaros Liatsas, Angelos Antonopoulos, Mario Garcıa-Lozano, Elli Kartsakli
- 식별자: `arxiv:2612.17007`

## 요약·초록

Large language models (LLMs) are emerging as flexible decision modules for complex orchestration tasks and have recently been applied to task offloading in Multi-access edge computing (MEC). However, their inference latency remains a major challenge in delay-constrained systems, where decisions must be generated before the controller deadline. This paper proposes a deadline-aware LLM-assisted task-offloading framework that explicitly incorporates controller response time into the MEC orchestration loop. The framework supports both prompt-only and fine-tuned LLM controllers. A runtime safety layer checks controller deadlines and triggers fallback execution whenever an LLM response is late. To assess deployability, we introduce an on-time response metric that measures whether controller outputs are generated within the required control deadline. Simulation results show that the proposed framework enables LLM-assisted task orchestration without violating control-time constraints, while the fine-tuned controller improves task-level performance and output reliability compared with prompt-only LLM control. The results further demonstrate that fallback usage increases under tighter controller deadlines, allowing the system to preserve timely orchestration even when LLM inference cannot satisfy the control budget.

## 내 메모
