---
type: research-source
item_id: 3812
title: "Mark Now, Sweep Later: Scheduling Context Edits under Prefix Caching in LLM Agents"
source: "arxiv"
published: "2026-12-17T06:49:19Z"
first_seen: "2026-12-19"
review_status: "pending"
canonical_key: "arxiv:2612.28038"
url: "https://arxiv.org/abs/2612.28038v1"
generated_by: codex-research-db
aliases:
  - "Mark Now, Sweep Later: Scheduling Context Edits under Prefix Caching in LLM Agents"
topics:
  - "self-evolving-harness"
---

# Mark Now, Sweep Later: Scheduling Context Edits under Prefix Caching in LLM Agents

[원문 열기](https://arxiv.org/abs/2612.28038v1)

## 연결

- 주제: [[vault/Topics/Self-evolving harness]]
- 최초 수집: [[vault/Daily/2026-12-19|2026-12-19]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`HN6ACP2F`)
- 발행일: 2026-12-17T06:49:19Z
- 저자: Haoxuan Jia, Yingguang Yang, Yang Liu, Shang Luo, Chenhao Wu, Yangming Li, Yancheng Chen, Kefu Xu, Congjing Ran, Hao Peng, Philip S. Yu, Bin Chong
- 식별자: `arxiv:2612.28038`

## 요약·초록

LLM agents process their full context on each call, and prefix caching makes this affordable: a token behind an unchanged prefix costs 10-50x less than a recomputed one. Agent harnesses still replace old tool results with stubs, but every edit forces the context after it to be recomputed. How often to edit is a hand-set constant, and the evidence conflicts: masking halves a coding agent's cost in one study and raises it in others. No timing rule has yet been compared with the optimal schedule in hindsight on real sessions. Separating marking (what is dead) from sweeping (deciding when to remove them), as CADOC does, makes sweeping a rent-or-buy problem with a changing price. A dead token incurs a cache-read rent at every call, and a sweep pays to recompute everything it retains. We compute the exact optimal schedule in hindsight and propose LazySweep, which sweeps once the rent paid reaches the current price. For full sweeps it is $2(1+η)$-competitive, with $η$ the price's rise within a cycle, and in steady state it loses only to second order. Across 7,215 sessions and seven price ratios, LazySweep always stays within 6.8% of the optimum, whereas a fixed schedule tuned to each ratio is up to 13.5% off, and CADOC's rule costs up to 19.4% more when results die out of order. In five preregistered live runs on SWE-bench Verified, LazySweep solves as many issues as eager masking and overflow-only sweeping to within 2 points, while eager masking pays 1.6-2.3x as much for input.

## 내 메모
