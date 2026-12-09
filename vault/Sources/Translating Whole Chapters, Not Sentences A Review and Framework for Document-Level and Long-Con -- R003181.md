---
type: research-source
item_id: 3181
title: "Translating Whole Chapters, Not Sentences: A Review and Framework for Document-Level and Long-Context Translation of Textbooks and Reports into Indian Languages"
source: "openalex"
published: "2026-12-10"
first_seen: "2026-12-09"
review_status: "pending"
canonical_key: "doi:10.5281/zenodo.24691984"
url: "https://doi.org/10.5281/zenodo.24691984"
generated_by: codex-research-db
aliases:
  - "Translating Whole Chapters, Not Sentences: A Review and Framework for Document-Level and Long-Context Translation of Textbooks and Reports into Indian Languages"
topics:
  - "ai-agents"
---

# Translating Whole Chapters, Not Sentences: A Review and Framework for Document-Level and Long-Context Translation of Textbooks and Reports into Indian Languages

[원문 열기](https://doi.org/10.5281/zenodo.24691984)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-09|2026-12-09]]
- 수집 채널: `openalex`
- 검토 상태: `pending`
- Zotero: created (`W7Z9HPUH`)
- 발행일: 2026-12-10
- 저자: Nitin
- 식별자: `doi:10.5281/zenodo.24691984`

## 요약·초록

Most production translation systems still work one sentence at a time, even when the input is a full textbook chapter or a government report. This is efficient, but it breaks the things that hold a document together: a pronoun whose antecedent sits two sentences earlier, a technical term that must be rendered the same way on page one and page forty, and a register that should stay consistent throughout. Large language models with long context windows make it possible to translate much larger units, yet published studies show that quality often falls when documents approach the stated context length, and that standard evaluation does not capture discourse errors well. This paper reviews research on document-level translation from context-aware neural models to long-context language models and multi-agent pipelines, with a focus on what matters for Indian-language educational content. We then propose a framework that translates a chapter in overlapping segments of a few paragraphs, carries a running document memory containing a term table, entity list and style notes, and finishes with a consistency pass that detects and repairs divergent terms and pronoun errors. An evaluation protocol is described that combines document-level neural metrics, automatic consistency rates and contrastive discourse tests built for gendered and honorific phenomena in Indian languages. The review indicates that structured memory, rather than ever-longer context, is the most reliable route to coherent chapter translation.

## 내 메모
