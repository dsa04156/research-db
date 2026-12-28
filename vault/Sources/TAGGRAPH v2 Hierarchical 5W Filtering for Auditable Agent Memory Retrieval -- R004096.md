---
type: research-source
item_id: 4096
title: "TAGGRAPH v2: Hierarchical 5W Filtering for Auditable Agent Memory Retrieval"
source: "arxiv"
published: "2026-12-22T02:31:37Z"
first_seen: "2026-12-24"
review_status: "pending"
canonical_key: "arxiv:2612.36145"
url: "https://arxiv.org/abs/2612.36145v1"
generated_by: codex-research-db
aliases:
  - "TAGGRAPH v2: Hierarchical 5W Filtering for Auditable Agent Memory Retrieval"
topics:
  - "ai-agents"
---

# TAGGRAPH v2: Hierarchical 5W Filtering for Auditable Agent Memory Retrieval

[원문 열기](https://arxiv.org/abs/2612.36145v1)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-24|2026-12-24]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`9HT6PHJ3`)
- 발행일: 2026-12-22T02:31:37Z
- 저자: Yu-Shu Chen, Yu-Jung Liang, Pengtao Xie
- 식별자: `arxiv:2612.36145`

## 요약·초록

LLM agents must deliver relevant evidence from growing interaction histories within limited reader contexts. Preserved interactions can still be excluded during retrieval and context selection. TagGraph preserves source interactions and indexes them with grounded hierarchical Who, What, When, Where, Why, and Extra tags. Explicit candidate admission, ranking, and whole-body packing make evidence selection inspectable. Matched retrieval comparisons use frozen Qwen- and provisional Gemma-ingested LongMemEval-S-cleaned memories; some evaluation questions had informed earlier filter development. On 325 Qwen-ingested questions, TagGraph achieves 84.62% QA accuracy versus 76.62% for BM25, 74.46% for MiniLM dense retrieval, and 81.85% for hybrid. Baselines search the same notes with tags+body under a shared GPT-4.1-mini reader, judge, and context policy; mean source-body contexts are 5.8-6.0K tokens. Paired intervals support gains over BM25 and dense retrieval; the hybrid QA difference remains uncertain. Complete-evidence retrieval at top-12 improves over hybrid in both ingestion conditions. Tag-augmentation and all-notes controls support useful vocabulary and ordering signals; a vocabulary-preserving flat index reproduces candidate sets, while ancestor tag context helps ranking under some conditions. Most inspected LoCoMo failures occur after admission; historical ATANT traces identify blocked recovery. These results establish an evaluated memory-retrieval pipeline whose stage outputs connect performance to inspectable evidence-selection decisions.

## 내 메모
