---
type: research-source
item_id: 4035
title: "RepeatMem: Scope-Aware Retrieval for Scope-Complete Queries in Long-Horizon Agent Memory"
source: "arxiv"
published: "2026-12-21T08:10:05Z"
first_seen: "2026-12-23"
review_status: "pending"
canonical_key: "arxiv:2612.34253"
url: "https://arxiv.org/abs/2612.34253v1"
generated_by: codex-research-db
aliases:
  - "RepeatMem: Scope-Aware Retrieval for Scope-Complete Queries in Long-Horizon Agent Memory"
topics:
  - "ai-agents"
---

# RepeatMem: Scope-Aware Retrieval for Scope-Complete Queries in Long-Horizon Agent Memory

[원문 열기](https://arxiv.org/abs/2612.34253v1)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-23|2026-12-23]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`HWSRZZEH`)
- 발행일: 2026-12-21T08:10:05Z
- 저자: Seonho An, Min-Soo Kim
- 식별자: `arxiv:2612.34253`

## 요약·초록

Long-horizon LLM agents increasingly rely on external memory, yet scope-complete queries remain challenging because omitting evidence within a query-defined scope can change the valid answer. Existing approaches face a coverage--cost trade-off: full-scan retrieval avoids candidate omission but must repeatedly scan the entire interaction history, whereas cascading retrieval reduces cost but risks irreversibly excluding relevant evidence. Iterative retrieval also cannot reliably detect omissions when the retrieved context provides no indication that relevant evidence is missing. We introduce RepeatMem, an attachable retrieval module that materializes reusable, query-independent key-to-session access paths as sessions arrive. At inference time, RepeatMem generates a Boolean selection program based on the given query, derives scope conditions, expands candidates from constituent posting lists, and ranks them using logical distance and key specificity. The resulting scope-aware ranking is fused with the native agent-memory retrieval result. Experiments on three long-term memory benchmarks with three agent memory systems show that RepeatMem consistently improves retrieval accuracy and evidence coverage, as well as downstream answer quality, while remaining far more efficient than full-scan retrieval. Our code is available at this link: https://github.com/asmath472/RepeatMem.

## 내 메모
