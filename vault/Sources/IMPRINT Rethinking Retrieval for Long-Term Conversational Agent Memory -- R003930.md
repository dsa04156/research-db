---
type: research-source
item_id: 3930
title: "IMPRINT: Rethinking Retrieval for Long-Term Conversational Agent Memory"
source: "arxiv"
published: "2026-12-18T05:49:39Z"
first_seen: "2026-12-22"
review_status: "pending"
canonical_key: "arxiv:2612.30095"
url: "https://arxiv.org/abs/2612.30095v1"
generated_by: codex-research-db
aliases:
  - "IMPRINT: Rethinking Retrieval for Long-Term Conversational Agent Memory"
topics:
  - "ai-agents"
---

# IMPRINT: Rethinking Retrieval for Long-Term Conversational Agent Memory

[원문 열기](https://arxiv.org/abs/2612.30095v1)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-22|2026-12-22]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`AZF3HZCN`)
- 발행일: 2026-12-18T05:49:39Z
- 저자: Yilin Zhang, Chunyu Wei, Yueguo Chen
- 식별자: `arxiv:2612.30095`

## 요약·초록

Long-term memory systems for conversational agents differ in how they organize memory but share one retrieval primitive: dense embeddings ranked by cosine similarity. We argue that this primitive, not the memory structure, is the bottleneck, because personal recall hinges on rare user-specific identifiers whose exact identity mean pooling averages away. We reframe recall as imprint-following, where each rare token is a trace pointing back to its source session, and instantiate it in IMPRINT, whose single Token Profile Table serves as an IDF-weighted inverted index and drives an online consolidation pool, with no retrieval training, no LLM calls at indexing, and no GPU at query time. We prove that rarity-weighted exact matching keeps a separation margin independent of the retrieval-unit length, whereas the dense margin decays as $L^{-1/2}$; the same result explains why session-level sparse retrieval was dismissed by prior work. On LoCoMo (27 sessions) and LongMemEval (500 sessions), IMPRINT beats the strongest prior memory system by up to +15.8 Recall@3 and +3.9 QA-F1, outperforms dense retrieval under an identical pipeline, and produces the best answers on LoCoMo.

## 내 메모
