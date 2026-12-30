---
type: research-source
item_id: 4291
title: "Safe to Adopt, Risky to Upgrade: Information and Alignment in Delegated Pricing"
source: "arxiv"
published: "2026-12-28T18:33:33Z"
first_seen: "2026-12-30"
review_status: "pending"
canonical_key: "arxiv:2612.45325"
url: "https://arxiv.org/abs/2612.45325v1"
generated_by: codex-research-db
aliases:
  - "Safe to Adopt, Risky to Upgrade: Information and Alignment in Delegated Pricing"
topics:
  - "ai-agents"
---

# Safe to Adopt, Risky to Upgrade: Information and Alignment in Delegated Pricing

[원문 열기](https://arxiv.org/abs/2612.45325v1)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-30|2026-12-30]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`KKXVBM8E`)
- 발행일: 2026-12-28T18:33:33Z
- 저자: Minrui Xu
- 식별자: `arxiv:2612.45325`

## 요약·초록

A seller delegates pricing to an AI agent that privately observes a signal about a buyer's value and maximizes profit plus $β$ times buyer surplus, where $0<β<1$. By setting a single price floor, the seller can guarantee at least $M$, the maximum expected profit under uniform pricing. Yet giving the agent more information can erase all gains from personalization. Even when the seller knows both the old and new information structures and reoptimizes the price floor, the potential loss can be substantial. For every finite distribution of positive net values with mean $G$ and every initial optimal profit $s\in[M,G]$, the supremum of the profit loss is $\min\{s-M,\fracβ{1-β}(G-s)\}$. This supremum remains unchanged even when every posterior moves arbitrarily little in total variation. Past performance alone need not reveal this risk. Two agents that initially agree on every quote at every price floor can respond very differently to the same upgrade. The seller may suffer no loss with one agent and nearly the worst possible loss with the other. When the seller knows the old information structure but only a bound on how much new evidence can reduce the relative odds of higher values, we provide a simple stress test. By simulating the old agent with greater weight on buyer surplus, the seller can choose a floor that guarantees at least the optimal simulated profit. Even with full knowledge of both information structures, reoptimizing the price floor alone cannot guarantee a vanishing loss. By contrast, given only an upper bound $δ$ on how far each posterior moves in total variation, the seller can limit the loss to $O(\sqrtδ)$ by replacing the floor with a finite menu of prices. This rate is sharp even for a three-point prior. Finally, we show that the seller's optimal response to an upgrade can leave both the seller and the buyer worse off.

## 내 메모
