---
type: research-source
item_id: 3619
title: "A file-level catalog of cells and test conditions for leakage-aware machine learning on public battery data"
source: "arxiv"
published: "2026-12-14T16:57:41Z"
first_seen: "2026-12-16"
review_status: "pending"
canonical_key: "arxiv:2612.22685"
url: "https://arxiv.org/abs/2612.22685v1"
generated_by: codex-research-db
aliases:
  - "A file-level catalog of cells and test conditions for leakage-aware machine learning on public battery data"
topics:
  - "ai-agents"
---

# A file-level catalog of cells and test conditions for leakage-aware machine learning on public battery data

[원문 열기](https://arxiv.org/abs/2612.22685v1)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-16|2026-12-16]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`BWVZG8JW`)
- 발행일: 2026-12-14T16:57:41Z
- 저자: Emanuele Nicoletti, Fabrizio Pittorino, Wesley Qi Tong Poh, Simon Achatz, Manuel Roveri
- 식별자: `arxiv:2612.22685`

## 요약·초록

Battery machine learning models learn from public data in which experiments often test several cells under one condition. Such cells form a condition group, and we call them twins. When twins fall on both sides of a split, the test includes conditions already seen in training. Whether this is leakage depends on the claim. Matching a split to the claim, and measuring how many test cells have a twin in training, needs file-level metadata that most public datasets lack. RedoX Battery Hub is a catalog of public battery datasets that provides it. Of 441 experiments, 434 have a specification of their test conditions. A metadata record describes the system, the cells, the tests and the supported tasks. A parser converts the raw files into one schema. An AI agent wrote these records, scripts checked them against the sources, and an author reviewed the unconfirmed cases. Split tools build splits matched to a claim and report the exposure of any split.

## 내 메모
