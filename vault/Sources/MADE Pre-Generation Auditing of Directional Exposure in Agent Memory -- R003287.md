---
type: research-source
item_id: 3287
title: "MADE: Pre-Generation Auditing of Directional Exposure in Agent Memory"
source: "arxiv"
published: "2026-12-08T07:26:22Z"
first_seen: "2026-12-10"
review_status: "pending"
canonical_key: "arxiv:2612.12621"
url: "https://arxiv.org/abs/2612.12621v1"
generated_by: codex-research-db
aliases:
  - "MADE: Pre-Generation Auditing of Directional Exposure in Agent Memory"
topics:
  - "ai-agents"
---

# MADE: Pre-Generation Auditing of Directional Exposure in Agent Memory

[원문 열기](https://arxiv.org/abs/2612.12621v1)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-10|2026-12-10]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`MFF7MXS2`)
- 발행일: 2026-12-08T07:26:22Z
- 저자: Jianhao Chen, Shiqin Wang, Haoyang Chen, Jiawei Chen, Jianjie Huang, Tieyun Qian
- 식별자: `arxiv:2612.12621`

## 요약·초록

Memory-augmented large language model agents place retrieved histories directly into the generation context. Existing retrieval and memory-security methods assess relevance or record eligibility, but leave the target-relative directional exposure of the exact selected memory pack uncharacterized. We introduce MADE (Memory Audit of Directional Exposure), a pre-generation auditing framework that separates relevance, declared targets, provenance, and rendering order while reporting complementary vector, scalar, and non-canceling exposure summaries. These summaries support context inspection and cost-explicit comparison of feasible memory packs before generation. Across ten Schwartz values, controlled interventions produce a 2.88-point supporting-opposing gap and an eleven-level dose-response slope of 1.83. Under matched retrieval score, source, token count, and pair constraints, aligned packs scored 0.44 points above opposed packs. Dimension-wise analyses show that response changes are concentrated in targeted dimensions while also extending to non-target dimensions. Semantic-access and frozen operating-point comparisons further increase target-expression scores, with explicit accounting for record-replacement and relevance costs. MADE also provides additional held-out ranking resolution beyond unweighted signed counts. Supporting-opposing intervals remain positive across nine generators, demonstrating broad cross-model consistency. On corpus-ID questions, selecting with the learned predictor also raises held-out response utility over a signed-fraction count. MADE therefore makes the directional state of selected memory context measurable and inspectable before response generation.

## 내 메모
