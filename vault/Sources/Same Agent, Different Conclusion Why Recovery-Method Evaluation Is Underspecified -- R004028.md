---
type: research-source
item_id: 4028
title: "Same Agent, Different Conclusion: Why Recovery-Method Evaluation Is Underspecified"
source: "arxiv"
published: "2026-12-21T14:04:24Z"
first_seen: "2026-12-23"
review_status: "pending"
canonical_key: "arxiv:2612.34839"
url: "https://arxiv.org/abs/2612.34839v1"
generated_by: codex-research-db
aliases:
  - "Same Agent, Different Conclusion: Why Recovery-Method Evaluation Is Underspecified"
topics:
  - "ai-agents"
---

# Same Agent, Different Conclusion: Why Recovery-Method Evaluation Is Underspecified

[원문 열기](https://arxiv.org/abs/2612.34839v1)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-23|2026-12-23]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`Z3BMG83D`)
- 발행일: 2026-12-21T14:04:24Z
- 저자: Ruofan Xing, Yangbo Wei, Xuan Zhang, Lei He
- 식별자: `arxiv:2612.34839`

## 요약·초록

Tool-using agents recover from execution failures by retrying a call or switching tools, which is what lets one finish in a complex environment. Every comparison of such methods is scored by a rule that either counts the calls or ignores them, and each case can decide the result. Where they are counted, a repair that should have rescued a failure turns a correct episode into a wrong one: a tool returns empty, the agent retries, and the extra call breaks the match against the gold answer. The effect is not incidental: a reference agent, the middleware it ships with, and a benchmark's checker compose into it, emptying half the tool returns takes it from $0.900$ to $0.2625$ while emitting $93\%$ more calls; a fixed repair policy falls the same way, and its identical runs scored with recovery calls excluded show no drop. Where they are not counted, the recommended method depends instead on how accuracy is traded against tokens: across $50{,}050$ episodes over nine recovery methods and five benchmarks, four standard ways of making that trade recommend different methods. Both are decidable before an experiment runs: which case applies is stated in the scoring rule, and the weight at which a ranking changes is a function of accuracy and tokens. A recovery comparison has to state what counts as success, and what success is worth against cost.

## 내 메모
