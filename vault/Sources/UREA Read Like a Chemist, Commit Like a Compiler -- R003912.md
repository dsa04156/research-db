---
type: research-source
item_id: 3912
title: "UREA: Read Like a Chemist, Commit Like a Compiler"
source: "arxiv"
published: "2026-12-18T15:15:07Z"
first_seen: "2026-12-22"
review_status: "pending"
canonical_key: "arxiv:2612.30952"
url: "https://arxiv.org/abs/2612.30952v1"
generated_by: codex-research-db
aliases:
  - "UREA: Read Like a Chemist, Commit Like a Compiler"
topics:
  - "self-evolving-harness"
---

# UREA: Read Like a Chemist, Commit Like a Compiler

[원문 열기](https://arxiv.org/abs/2612.30952v1)

## 연결

- 주제: [[vault/Topics/Self-evolving harness]]
- 최초 수집: [[vault/Daily/2026-12-22|2026-12-22]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`DWM2U8C4`)
- 발행일: 2026-12-18T15:15:07Z
- 저자: Minzhou Li, Shuntao Yao, Jinze Liu, Qi Yang, Sanzhong Luo
- 식별자: `arxiv:2612.30952`

## 요약·초록

Chemical synthesis papers distribute reaction details across schemes, tables, captions, and experimental procedures, making faithful automated extraction difficult. We present UREA (UREA Reaction Extracting Agent), an agentic framework for whole-document multimodal reading. A general-purpose vision-language model cross-references figures with text, inspects local regions at will, and maintains a shared compound ledger, while a deterministic chemistry compiler resolves these definitions into structured records. The workflow combines one-label-one-structure authoring, structural validation, evidence pointers, and count reconciliation---checking final records against an upfront inventory to detect silent truncation when a model outputs valid syntax for only a subset of a paper's reactions. Rather than forcing rigid single-pass extraction, UREA keeps source interpretation flexible while making record commitment explicit and verifiable. After auditing and correcting the benchmark's reference annotations, UREA achieves state-of-the-art 89.73 structure-matching F1 on whole-document reaction extraction. The framework transfers across model families and agent harnesses, with ablations showing that reasoning effort drives the largest performance variation. When adapted via task-specific prompts to standalone molecular recognition, the same reader outperforms MinerU.Chem under image-based review across 500 development images. These results demonstrate how pairing flexible multimodal reading with a compilable, checkable workspace improves faithfulness in document-grounded extraction.

## 내 메모
