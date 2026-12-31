---
type: research-source
item_id: 4356
title: "The Cost of Incomplete Schemas: Write-Time Reconciliation in LLM-Agent Memory Systems"
source: "arxiv"
published: "2026-12-29T13:14:13Z"
first_seen: "2026-12-31"
review_status: "pending"
canonical_key: "arxiv:2612.46553"
url: "https://arxiv.org/abs/2612.46553v1"
generated_by: codex-research-db
aliases:
  - "The Cost of Incomplete Schemas: Write-Time Reconciliation in LLM-Agent Memory Systems"
topics:
  - "ai-agents"
---

# The Cost of Incomplete Schemas: Write-Time Reconciliation in LLM-Agent Memory Systems

[원문 열기](https://arxiv.org/abs/2612.46553v1)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-31|2026-12-31]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`D63VAR5I`)
- 발행일: 2026-12-29T13:14:13Z
- 저자: Abhishek Chauhan, Jawid Baktash
- 식별자: `arxiv:2612.46553`

## 요약·초록

Memory systems for LLM agents increasingly let code, rather than the model, decide what a new statement replaces, maintaining one current value per key. This rule is only as good as its keys. We study what a declared schema must provide to make it safe, using Vayl, an open-source memory layer whose rule and schema can be varied independently. With a scripted extractor, the rule removes all stale values left by unlinked updates (200/200 tracks), but fails when names drift and deletes valid items from undeclared lists (600/800). With three real extractors (Claude Haiku 5.5, Claude Sonnet 5.6, Qwen3.5-9B; 22,266 calls; protocol fixed before runs), declaring slots by name alone is worse than declaring nothing for lists: lost valid items rise from 6.1% to 16.7%, 0.6% to 38.3%, and 31.7% to 82.2%. Adding aliases and marking list slots reduces loss to 0%, 0%, and 1.7%. On 200 real changing facts from StaleBench results are mixed. Naming slots loses more current values for two models but slightly fewer for the third, mostly because Claude models hold unmarked contradictions for review. Declaring every slot a list keeps nearly all ended values active for the two models that adopt declared names, and changes little for the third. Letting the newer plain statement win, a rule chosen on these facts and tested on 200 new ones, cuts missed current values from 47% to 3% where a fact has one (Haiku, nothing declared). A schema must therefore state multiplicity, not only names, and the extractor must adopt it. An early pilot comparison with Mem0 and Graphiti is in the appendix.

## 내 메모
