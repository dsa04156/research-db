---
type: research-source
item_id: 3416
title: "Intervened partial replay for multi-turn agent trajectory repair"
source: "arxiv"
published: "2026-12-10T18:41:41Z"
first_seen: "2026-12-14"
review_status: "pending"
canonical_key: "arxiv:2612.17271"
url: "https://arxiv.org/abs/2612.17271v1"
generated_by: codex-research-db
aliases:
  - "Intervened partial replay for multi-turn agent trajectory repair"
topics:
  - "ai-agents"
---

# Intervened partial replay for multi-turn agent trajectory repair

[원문 열기](https://arxiv.org/abs/2612.17271v1)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-14|2026-12-14]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`C3KFXSUF`)
- 발행일: 2026-12-10T18:41:41Z
- 저자: Hanav Modasiya, R. Patrick Xian, Ahmed Alaa, Reza Abbasi-Asl
- 식별자: `arxiv:2612.17271`

## 요약·초록

The growing presence of AI agents in real-world applications is contrasted by their very limited reliability in task execution, resulting in agent failures that are intrinsically context-dependent and laborious to fix on a case-by-case basis. Failures in multi-turn interactions often occur at long horizons that are hard to foresee at task initiation. To understand and mitigate these failures, we consider measuring agent reliability in multi-turn interactions as life testing and construct local insertion fixes through agent-agent interactions. Inspired by repair mechanisms in conversations and programs, we propose an offline replay method to produce quality instruction interventions using best-of-N sampling, which induce behavioral changes in the agent trajectory leading to repair. Our replay-based approach delegates trajectory intervention to a separate agent, thereby eliminating the cognitive capacity needed for self-initiated repair. Using a single, localized feedback around the failure onset within the agent trajectory, we reduce the inference cost and demonstrate significant performance improvement on existing long-horizon agent tasks without any model capability enhancement, as quantified by the success rate and turn-indexed survival metrics. The results offer insights to designing verbalized controls to shape multiagent interactions that underlie many existing AI agent operations.

## 내 메모
