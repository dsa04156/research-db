---
type: research-source
item_id: 3140
title: "Residency Is Not Enough: Where Agent Prompts Lose the Prefix Cache, and What the Serving Layer Can Recover"
source: "arxiv"
published: "2026-12-07T16:29:31Z"
first_seen: "2026-12-09"
review_status: "pending"
canonical_key: "arxiv:2612.11419"
url: "https://arxiv.org/abs/2612.11419v1"
generated_by: codex-research-db
aliases:
  - "Residency Is Not Enough: Where Agent Prompts Lose the Prefix Cache, and What the Serving Layer Can Recover"
topics:
  - "self-evolving-harness"
---

# Residency Is Not Enough: Where Agent Prompts Lose the Prefix Cache, and What the Serving Layer Can Recover

[원문 열기](https://arxiv.org/abs/2612.11419v1)

## 연결

- 주제: [[vault/Topics/Self-evolving harness]]
- 최초 수집: [[vault/Daily/2026-12-09|2026-12-09]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`2D6R9ZFV`)
- 발행일: 2026-12-07T16:29:31Z
- 저자: Abhishek Malvankar, Paul Castro
- 식별자: `arxiv:2612.11419`

## 요약·초록

A serving engine stores a key/value (KV) cache for each prompt. It reuses the cache of an earlier prompt up to the first token that differs. Agents lose this reuse in two ways. The agent rewrites text it sent earlier, or the engine removes old cache entries when memory is full. We call these losses rewrites and eviction. We measured both losses on the production Claude Code traces that llm-d replays and on other public agent traces. We surveyed the default context management of 19 agent harnesses in source. Production traffic is almost append-only. Each new prompt is usually the previous prompt plus new text, and the remaining losses come from specific agent behaviors. Rewrites and eviction respond differently to cache size. A rewrite breaks reuse even when the cache is unlimited. When the cache is no larger than one node's memory, most misses are evictions. The serving layer can recover a large part of both losses. Our history stabilizer batches an agent's history rewrites, without changing the agent. Alone, it cuts prefill, the compute for prompt tokens, per call by 40% on 100 live SWE-bench tasks, with no measurable change in task success. A residency scheduler keeps an agent's KV cache in memory across tool calls. When both run together, the stabilizer removes 38% of the prefill that the scheduler still leaves, on replays of real agent sessions. We built the history stabilizer and a rewriter for differently spelled tool schemas, both as plugins for the llm-d router.

## 내 메모
