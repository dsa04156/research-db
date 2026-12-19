---
type: research-source
item_id: 3828
title: "Losing Track of Sources: Measuring and Preventing Revocation Errors in Agent Memory Systems"
source: "arxiv"
published: "2026-12-17T08:10:49Z"
first_seen: "2026-12-19"
review_status: "pending"
canonical_key: "arxiv:2612.28144"
url: "https://arxiv.org/abs/2612.28144v1"
generated_by: codex-research-db
aliases:
  - "Losing Track of Sources: Measuring and Preventing Revocation Errors in Agent Memory Systems"
topics:
  - "ai-agents"
---

# Losing Track of Sources: Measuring and Preventing Revocation Errors in Agent Memory Systems

[원문 열기](https://arxiv.org/abs/2612.28144v1)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-19|2026-12-19]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`RKZ5GBIU`)
- 발행일: 2026-12-17T08:10:49Z
- 저자: Takumi Otsuka, Kentaroh Toyoda, Alex Leung, Bhuvaneswari U
- 식별자: `arxiv:2612.28144`

## 요약·초록

Agent memory systems consolidate information from many sources into one persistent store that an agent later consults when answering. However, consolidation also makes revocation hard. Most memory systems only offer a delete function, which can leave revoked content in place (over-retention) or remove content that other sources still support (over-redaction). In this paper, we measure both errors on three open-source memory systems, Graphiti, Mem0, and Cognee, under ten realistic scenarios. We simulate 40 cases, each with two sources that a memory system consolidates into one store, and revoke either source. Graphiti leaks a revoked claim through shared summaries, Mem0 loses claims that other sources still state, and Cognee exhibits neither error at the level our retrieval reaches. We find that the systems that err retain only which source wrote each item, not which sources support each claim, so this support is lost when a source is revoked. In a test on Mem0, supplying dataset-defined support sets at write time and pruning them at revocation removes the loss. However, a record that fuses claims needing different decisions keeps the revoked claim. These findings help agent builders recognize which consolidation choices lose source support under revocation.

## 내 메모
