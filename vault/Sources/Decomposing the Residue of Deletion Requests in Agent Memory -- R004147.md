---
type: research-source
item_id: 4147
title: "Decomposing the Residue of Deletion Requests in Agent Memory"
source: "arxiv"
published: "2026-12-24T14:47:52Z"
first_seen: "2026-12-28"
review_status: "pending"
canonical_key: "arxiv:2612.41075"
url: "https://arxiv.org/abs/2612.41075v1"
generated_by: codex-research-db
aliases:
  - "Decomposing the Residue of Deletion Requests in Agent Memory"
topics:
  - "ai-agents"
---

# Decomposing the Residue of Deletion Requests in Agent Memory

[원문 열기](https://arxiv.org/abs/2612.41075v1)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-28|2026-12-28]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`WD6U68DI`)
- 발행일: 2026-12-24T14:47:52Z
- 저자: Zhimei Chen, Mu Chen
- 식별자: `arxiv:2612.41075`

## 요약·초록

Assistants built on large language model agents keep a long-term memory of what users tell them and keep rewriting it into summaries, entity indexes and inferred conclusions. When a user asks the assistant to delete an entry, the request is honoured only if the deleted fact can no longer be recovered from what the memory retains. Recent audits show that it often can, both from items derived from the deleted entry and from retained entries that support the same fact. Whether this residue calls for more complete dependency tracking or for a broader deletion scope is a decision every memory system has to make. Yet existing audits measure recovery on stores in which the support for the deleted fact is fixed by the data, so it remains unclear how much of the residue a complete cascade over the dependencies can remove. In this work, we present Remnant, a controlled audit that sets the independent support of each deleted fact by design, applies deletion policies that differ only in which items they touch, and compares recovery with the full and the empty store, which splits the residue into copy, lineage and inferential residue. On 200 fictional users with one 27B open-weight model, a complete cascade removes every copy, and without independent support the deleted value is never recovered. With a single retained entry that names a well-known landmark, which almost identifies the city by design, the deleted city is still recovered in 98.5% of requests by a reader told to give its best guess. Recomputed summaries sometimes write the city back, and an LLM audit that asks one yes-or-no question per retained item does not lower city recovery. Our findings also provide insights into deletion semantics for agent memory beyond dependency tracking, and code, full implementation and results will be released.

## 내 메모
