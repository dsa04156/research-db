---
type: research-source
item_id: 4413
title: "SparseMem: LLM-Free Sparse Retrieval for Long-Term Conversational Agent Memory"
source: "arxiv"
published: "2026-12-30T07:59:30Z"
first_seen: "2027-01-01"
review_status: "pending"
canonical_key: "arxiv:2612.47959"
url: "https://arxiv.org/abs/2612.47959v1"
generated_by: codex-research-db
aliases:
  - "SparseMem: LLM-Free Sparse Retrieval for Long-Term Conversational Agent Memory"
topics:
  - "ai-agents"
---

# SparseMem: LLM-Free Sparse Retrieval for Long-Term Conversational Agent Memory

[원문 열기](https://arxiv.org/abs/2612.47959v1)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2027-01-01|2027-01-01]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`29HP998X`)
- 발행일: 2026-12-30T07:59:30Z
- 저자: Zhizhuo Yin, Yuyang Wang, Pan Hui
- 식별자: `arxiv:2612.47959`

## 요약·초록

Long-term memory for conversational agents can be formulated as retrieval under a budget, which selects evidence for a question from an extensive history. However, evidence is not always semantically similar to the question, so retrieval requires both semantic and structural information, including long-range relations between topically related turns and local relations between neighboring turns. Existing methods generally extract high-quality structural information with large language models (LLMs) at high cost, whereas efficient alternatives based on dense similarity or keywords miss much indirect evidence. To address this problem, we propose SparseMem, which builds semantic and structural memory from shared learned sparse representations without LLM calls. It encodes each turn as sparsely weighted semantic units that support semantic matching and expose structure: shared units capture long-range relations, while complementary units in neighboring turns capture local relations. Associative retrieval and local contextual matching exploit these relations to recover indirect evidence, which is organized within the budget. Experiments demonstrate that SparseMem outperforms state-of-the-art memory methods on LoCoMo and BEAM 100K, with average relative gains of 9.4\% in evidence recall and 5.3\% in answer quality. It also performs comparably to them on LongMemEval. Meanwhile, it builds memory 150 to 3,600 times faster than LLM-based methods.

## 내 메모
