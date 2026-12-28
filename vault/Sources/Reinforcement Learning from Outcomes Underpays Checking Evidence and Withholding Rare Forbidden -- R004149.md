---
type: research-source
item_id: 4149
title: "Reinforcement Learning from Outcomes Underpays Checking Evidence and Withholding Rare Forbidden Actions in Tool-Using Agents"
source: "arxiv"
published: "2026-12-24T12:45:23Z"
first_seen: "2026-12-28"
review_status: "pending"
canonical_key: "arxiv:2612.40924"
url: "https://arxiv.org/abs/2612.40924v1"
generated_by: codex-research-db
aliases:
  - "Reinforcement Learning from Outcomes Underpays Checking Evidence and Withholding Rare Forbidden Actions in Tool-Using Agents"
topics:
  - "ai-agents"
---

# Reinforcement Learning from Outcomes Underpays Checking Evidence and Withholding Rare Forbidden Actions in Tool-Using Agents

[원문 열기](https://arxiv.org/abs/2612.40924v1)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-28|2026-12-28]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`99I2WKWZ`)
- 발행일: 2026-12-24T12:45:23Z
- 저자: Yannick Limmer
- 식별자: `arxiv:2612.40924`

## 요약·초록

Motivated by reports of tool-using agents acting without permission, we study why such failures can persist even when training rewards only compliant outcomes. In paired simulations where one record determines whether to act or seek approval, we prove that the violation rate on denied requests is at least the fraction of authorized requests completed successfully without checking. Yet a correct guess earns as much as a decision based on evidence, and rare denials give the agent few opportunities to learn when to stop. Replaying the same tool calls under both conditions identifies informative checks that we can reward or insert into other training episodes. On DojoGrant, 8/32 runs of tuned Group Relative Policy Optimization (GRPO) failed to check consistently, compared with none when we inserted checks from peer episodes. Reducing the share of denied training requests from half to 0.05 raised violation risk in all 5 settings across 4 model families, mainly because agents acted despite evidence of denial. Giving denied requests more weight in GRPO partially reversed this increase.

## 내 메모
