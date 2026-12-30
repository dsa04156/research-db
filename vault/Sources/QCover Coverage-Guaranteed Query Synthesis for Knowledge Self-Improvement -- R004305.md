---
type: research-source
item_id: 4305
title: "QCover: Coverage-Guaranteed Query Synthesis for Knowledge Self-Improvement"
source: "arxiv"
published: "2026-12-28T09:27:25Z"
first_seen: "2026-12-30"
review_status: "pending"
canonical_key: "arxiv:2612.44536"
url: "https://arxiv.org/abs/2612.44536v1"
generated_by: codex-research-db
aliases:
  - "QCover: Coverage-Guaranteed Query Synthesis for Knowledge Self-Improvement"
topics:
  - "ai-agents"
---

# QCover: Coverage-Guaranteed Query Synthesis for Knowledge Self-Improvement

[원문 열기](https://arxiv.org/abs/2612.44536v1)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-30|2026-12-30]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`BKVMCFIG`)
- 발행일: 2026-12-28T09:27:25Z
- 저자: Yang Wei, Haoyu Huang, Yisen Gao, Jiaxin Bai, Yangqiu Song
- 식별자: `arxiv:2612.44536`

## 요약·초록

Knowledge bases (KBs), such as knowledge graphs, ground large language models (LLMs) in knowledge beyond their parameters for retrieval-augmented generation and agent memory. Yet LLM-constructed KBs contain defects such as missing and incorrect facts, which persist and degrade downstream performance. Source-checking refiners do little for downstream use, while those that target downstream use depend on external queries, which are scarce, cover only part of the KB, and are seldom written to expose its defects. We study knowledge self-improvement, where a deployed KB improves using only itself and its corpus, and present QCover, which refines a KB with synthesized queries. QCover has three components: (1) a coverage-guaranteed partition that exploits the near-tree structure of LLM-extracted KBs to divide a KB into regions that fit one LLM call, with a two-sided bound on their coverage, (2) defect-oriented query synthesis that targets possibly missing or incorrect facts in each region, and (3) region-batched refinement that processes all queries of a region in one call, so refinement takes one batch per region. Experiments on four benchmarks with four retrievers show that QCover consistently improves downstream performance and outperforms strong baselines on questions unseen during refinement, while using no benchmark questions for refinement.

## 내 메모
