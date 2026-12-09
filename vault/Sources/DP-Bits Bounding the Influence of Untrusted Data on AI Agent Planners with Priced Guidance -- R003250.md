---
type: research-source
item_id: 3250
title: "DP-Bits: Bounding the Influence of Untrusted Data on AI Agent Planners with Priced Guidance"
source: "kurate"
published: "2026-12-03T12:09:39Z"
first_seen: "2026-12-09"
review_status: "pending"
canonical_key: "arxiv:2612.05556"
url: "http://arxiv.org/abs/2612.05556v1"
generated_by: codex-research-db
aliases:
  - "DP-Bits: Bounding the Influence of Untrusted Data on AI Agent Planners with Priced Guidance"
topics:
  - "ai-agents"
---

# DP-Bits: Bounding the Influence of Untrusted Data on AI Agent Planners with Priced Guidance

[원문 열기](http://arxiv.org/abs/2612.05556v1)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-09|2026-12-09]]
- 수집 채널: `kurate`
- 검토 상태: `pending`
- Zotero: created (`8T5384WV`)
- 발행일: 2026-12-03T12:09:39Z
- 저자: Nils Lukas, Tameem Bakr
- 식별자: `arxiv:2612.05556`

## 요약·초록

Prompt injection can turn AI agents against their users through instructions hidden in untrusted data. Methods for secure-by-design agentic control therefore adopt a pattern where a planner agent is isolated from untrusted data and writes code that an interpreter runs, at the cost of substantially reduced utility. Recent methods recover utility by giving the planner agent limited hints about the data, but without a provable bound on their influence, they cannot rule out adaptive attacks. We propose DP-Bits, which provably bounds the influence of hints by giving each source of untrusted data a budget in bits, measured through a priced guidance protocol. The planner agent asks a reader model multiple-choice questions and predicts each answer, and DP-Bits lets the answer deviate from this prediction only by a bounded factor, charging the source more bits the less the planner expected the answer. Our evaluation on AgentDojo and AgentDyn shows that (i) DP-Bits with Qwen3.8-27B keeps much of the utility of an agent without a defense, (ii) adaptive attacks undermine methods that give hints without a provable bound, (iii) DP-Bits bounds the influence of every answer by construction, whereas the influence of a free-text hint is hard to measure after the fact, and (iv) stronger models solve more tasks at the same budget, so DP-Bits scales with model capability. Pricing untrusted data in bits thus gives users of agentic systems fine-grained control over the security-utility trade-off, with a provable guarantee.

## 내 메모
