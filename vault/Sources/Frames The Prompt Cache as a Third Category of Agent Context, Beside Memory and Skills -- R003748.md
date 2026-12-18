---
type: research-source
item_id: 3748
title: "Frames: The Prompt Cache as a Third Category of Agent Context, Beside Memory and Skills"
source: "arxiv"
published: "2026-12-15T19:05:13Z"
first_seen: "2026-12-18"
review_status: "pending"
canonical_key: "arxiv:2612.25352"
url: "https://arxiv.org/abs/2612.25352v1"
generated_by: codex-research-db
aliases:
  - "Frames: The Prompt Cache as a Third Category of Agent Context, Beside Memory and Skills"
topics:
  - "self-evolving-harness"
---

# Frames: The Prompt Cache as a Third Category of Agent Context, Beside Memory and Skills

[원문 열기](https://arxiv.org/abs/2612.25352v1)

## 연결

- 주제: [[vault/Topics/Self-evolving harness]]
- 최초 수집: [[vault/Daily/2026-12-18|2026-12-18]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`P6EF6CTS`)
- 발행일: 2026-12-15T19:05:13Z
- 저자: Bing Dai, Junlin Liu
- 식별자: `arxiv:2612.25352`

## 요약·초록

Language agents manage two categories of context: Memory holds what the agent knows (Park et al., 2023; Packer et al., 2023), and Skills hold how it works (Wang et al., 2023; Anthropic, 2025). Both decide what enters the prompt, but neither governs what the prompt costs. For long-running agents, input cost is dominated by the provider's prompt cache. Across 206,753 model calls and 14,022 sessions recorded in a single developer's production workspace on an agent harness for coding and productivity work between July and November 2026, 89.9% of prompt tokens were served from cache. Cache writes were only 9.3% of prompt tokens, yet they accounted for 54-68% of input spend. A hit-rate dashboard reports such an agent as healthy while most of its input budget goes to rewrites. We propose Frames as a third category of agent context. A Frame is a named, versioned, byte-stable prompt prefix paired with a sharing and lifetime policy, a per-call cost and reset ledger, and a replay evaluation that prices policy changes on recorded traffic before deployment. Like a skill, a Frame is a declarative file (FRAME.md) owned and versioned by the user.

## 내 메모
