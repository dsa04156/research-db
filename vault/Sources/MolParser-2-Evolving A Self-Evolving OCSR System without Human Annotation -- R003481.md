---
type: research-source
item_id: 3481
title: "MolParser-2-Evolving: A Self-Evolving OCSR System without Human Annotation"
source: "arxiv"
published: "2026-12-11T08:48:29Z"
first_seen: "2026-12-15"
review_status: "pending"
canonical_key: "arxiv:2612.18167"
url: "https://arxiv.org/abs/2612.18167v1"
generated_by: codex-research-db
aliases:
  - "MolParser-2-Evolving: A Self-Evolving OCSR System without Human Annotation"
topics:
  - "ai-agents"
---

# MolParser-2-Evolving: A Self-Evolving OCSR System without Human Annotation

[원문 열기](https://arxiv.org/abs/2612.18167v1)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-15|2026-12-15]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`8ZZ2MNX5`)
- 발행일: 2026-12-11T08:48:29Z
- 저자: Xi Fang, Chaozheng Huang
- 식별자: `arxiv:2612.18167`

## 요약·초록

The growing use of AI agents in scientific literature analysis increases the need for optical chemical structure recognition (OCSR) that reliably converts molecular diagrams into machine-readable representations. MolParser has enabled large-scale, low-cost, and accurate end-to-end recognition of chemical structures in real-world literature, while E-SMILES has broadened the range of representable molecules and Markush structures. Nevertheless, substantial challenges remain at the boundaries of both representation and recognition. Complex stereochemical configurations often require interpretation beyond local atom--bond extraction, and intricate Markush structures can exceed the expressive capacity of existing representations. These cases also make training data increasingly difficult to annotate because conventional chemical drawing tools impose representational constraints, and tracing a source diagram does not necessarily recover its intended stereochemistry. We present MolParser-2-Evolving (abbreviated as MolParser-2-Evo), a self-evolving OCSR system that jointly advances molecular representation, training data, and recognition without additional human annotation. The system uses large-scale inference over scientific literature to identify challenging cases, guiding the evolution of E-SMILES and the iterative refinement of training data and models. This coupled process expands the space of encodable structures while improving recognition within it. MolParser-2-Evo aims to reduce reliance on manual annotation and drawing-tool development while advancing OCSR for complex stereochemical and Markush structures. API usage is documented on https://github.com/dptech-corp/MolParser#commercial-api.

## 내 메모
