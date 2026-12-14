---
type: research-source
item_id: 3463
title: "HarnessKG: Evolving Hypergraph Memory for LLM Context Engineering"
source: "arxiv"
published: "2026-12-11T18:56:09Z"
first_seen: "2026-12-15"
review_status: "pending"
canonical_key: "arxiv:2612.19018"
url: "https://arxiv.org/abs/2612.19018v1"
generated_by: codex-research-db
aliases:
  - "HarnessKG: Evolving Hypergraph Memory for LLM Context Engineering"
topics:
  - "self-evolving-harness"
---

# HarnessKG: Evolving Hypergraph Memory for LLM Context Engineering

[원문 열기](https://arxiv.org/abs/2612.19018v1)

## 연결

- 주제: [[vault/Topics/Self-evolving harness]]
- 최초 수집: [[vault/Daily/2026-12-15|2026-12-15]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`FRNNX645`)
- 발행일: 2026-12-11T18:56:09Z
- 저자: João Viterbo Vieira, José P. Carvalho, A. Pedro Aguiar
- 식별자: `arxiv:2612.19018`

## 요약·초록

Large language models (LLMs) have demonstrated remarkable capabilities, but continue to exhibit structural limitations. They do not inherently learn continuously or maintain persistent memory, and their reasoning can be limited and difficult to audit. The performance of LLM-based systems depends both on model weights and on their harness, the set of mechanisms that determines what information is stored, retrieved, and presented to the model. Context engineering seeks to optimize these inputs at inference time, but harness design still depends heavily on manual decisions. We introduce HarnessKG, a method that improves an LLM's performance by evolving its external memory, structured as a knowledge hypergraph. The system uses an evolutionary loop in which memory candidates are modified, evaluated by the model itself on validation data, and selected only when there is empirical evidence that the change improves performance. In this way, the structure and content of memory themselves become objects of search and optimization. Across medical, chemical, and legal benchmarks, HarnessKG improves accuracy over prompting the frozen model without memory. It achieves the highest observed accuracy on each benchmark among the retrieval methods evaluated and the highest average accuracy among the harness optimization methods evaluated under a shared protocol. The selected knowledge hypergraphs also improve a second frozen model's average accuracy when transferred unchanged. These findings show that task knowledge acquired through experience can be inspected and reused across models.

## 내 메모
