---
type: research-source
item_id: 3480
title: "ADMIT: Support-Gated Memory-Write Admission for Document QA Agents"
source: "arxiv"
published: "2026-12-11T09:27:28Z"
first_seen: "2026-12-15"
review_status: "pending"
canonical_key: "arxiv:2612.18217"
url: "https://arxiv.org/abs/2612.18217v1"
generated_by: codex-research-db
aliases:
  - "ADMIT: Support-Gated Memory-Write Admission for Document QA Agents"
topics:
  - "ai-agents"
---

# ADMIT: Support-Gated Memory-Write Admission for Document QA Agents

[원문 열기](https://arxiv.org/abs/2612.18217v1)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-15|2026-12-15]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`ZMI6JZWV`)
- 발행일: 2026-12-11T09:27:28Z
- 저자: Joongmin Shin, Gyuho Shim, Hyeonseok Moon, Jaehyung Seo
- 식별자: `arxiv:2612.18217`

## 요약·초록

Document QA agents may reuse unverified intermediate answers in later retrieval and synthesis before checking the final answer. We formalize evidence-based storage decisions as Evidence-Constrained Memory Admission (ECMA) and propose ADMIT to separate answer delivery from automatic reuse. ADMIT checks whether each proposed value appears in reader-visible text and permits at most one reread per proposed write. Values failing this check after rereading are withheld from reusable memory, while original answers remain available as tentative outputs. Across three representative agent designs, ADMIT reduces lexical contamination from 13.67% to zero and scores 5.56 pp above an answer-refusal policy with the same zero contamination under a substring-based metric. In controlled downstream QA tests, evidence-based selection yields mean score gains of 3.50 pp over continued storage and 3.33 pp over randomly withholding the same number of writes. With admission unchanged, source excerpts and retries after initial refusals improve base ADMIT's score by 5.86 and 1.11 pp on average, respectively, in separate tests. The rule transfers across eighteen retrieval and document-processing pipelines and five dataset settings while maintaining zero lexical contamination. These results show ADMIT's potential as an agent memory admission system that preserves tentative answers, controls reuse, and supports downstream QA improvements and practical extensions.

## 내 메모
