---
type: research-source
item_id: 3668
title: "Lossless Is Not a Benchmark Score: An Occurrence Contract and Storage Audit for Agent Memory"
source: "arxiv"
published: "2026-12-15T18:20:59Z"
first_seen: "2026-12-17"
review_status: "pending"
canonical_key: "arxiv:2612.25039"
url: "https://arxiv.org/abs/2612.25039v1"
generated_by: codex-research-db
aliases:
  - "Lossless Is Not a Benchmark Score: An Occurrence Contract and Storage Audit for Agent Memory"
topics:
  - "ai-agents"
---

# Lossless Is Not a Benchmark Score: An Occurrence Contract and Storage Audit for Agent Memory

[원문 열기](https://arxiv.org/abs/2612.25039v1)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-17|2026-12-17]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`XGTVCJFX`)
- 발행일: 2026-12-15T18:20:59Z
- 저자: Andrew Ryan
- 식별자: `arxiv:2612.25039`

## 요약·초록

A memory plugin inside another agent's harness does not own the transcript: the host replays, retries, merges and restarts it. How can such a plugin show that it loses no message and stores no silent copy? Our answer: against a definition of one message occurrence and an audit of its store against the host's transcript. We give both for LCM-X, our Lossless Context Management (LCM) plugin for Hermes Agent, through v0.30.4. We state the retention half of losslessness as an occurrence contract: each occurrence in the host's transcript is stored, a replay creates none, and doubt favours a marked copy; some cases stay open. Against a stub host, its cases reproduced one known shipped loss: a changed reply without timestamp or message id was not stored. In twelve chats on a real gateway, every final-transcript row had a stored match, but retries, undos and outside deliveries often left visible second copies. A storage audit of v0.30.4 and v0.30.3 printed FAIL on 3 and 2 pairs of rows; a later hand check explained all five, and a log check found a distinct stored match for each of the 932 prompts sent per version in 938 calls. LCM-X's leaderboard rows cannot stand in for that audit: these v0.28.0-era rows ran no compaction and no host ingest path, and test full-text plus vector retrieval over raw messages and a 1,200-character prefix of each session, not LCM. Among reproduced scores, they placed second of 13 on LongMemEval (used in development), led OmniMemEval BEAM by 1.08 and 3.57 points whose uncertainty these data cannot estimate, and placed fifth to eighth on three others; with platform-side answering and scoring and a disclosed local embedder, they placed fourth of 20 and 65th of 89 on two AML Cycle 2 boards. Such scores need care: a text matcher found none of one PersonaMem-v2 category's 509 dev gold turns in the delivered context, and only one is verbatim in the ingested 32k histories.

## 내 메모
