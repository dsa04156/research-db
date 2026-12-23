---
type: research-source
item_id: 4039
title: "Super-Mem: A Structure-Preserving Agent Memory Framework for Long-Term Large Language Model Agents"
source: "arxiv"
published: "2026-12-21T05:26:14Z"
first_seen: "2026-12-23"
review_status: "pending"
canonical_key: "arxiv:2612.34056"
url: "https://arxiv.org/abs/2612.34056v1"
generated_by: codex-research-db
aliases:
  - "Super-Mem: A Structure-Preserving Agent Memory Framework for Long-Term Large Language Model Agents"
topics:
  - "ai-agents"
---

# Super-Mem: A Structure-Preserving Agent Memory Framework for Long-Term Large Language Model Agents

[원문 열기](https://arxiv.org/abs/2612.34056v1)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-23|2026-12-23]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`68Z29GSF`)
- 발행일: 2026-12-21T05:26:14Z
- 저자: Jinying Xiao, Bin Ji, Xiaopeng Li, Jianling Li, Xiaodong Liu, Jun Ma, Chao Wang
- 식별자: `arxiv:2612.34056`

## 요약·초록

Long-term LLM agents should recover and combine evidence distributed across extended interaction histories. Existing memory systems reduce storage and retrieval costs by grouping and compressing interaction histories. However, these operations can weaken cross topic associations and fail to preserve temporal or entity connections, leaving multi-step queries with incomplete evidence chains. We propose Super-Mem, a structure-preserving framework for memory parsing, organization, and retrieval. Super-Mem first fuses overlapping text regions into coherent memory units. Then, it applies uncertainty-aware overlapping assignment to retain ambiguous memories in a limited number of related clusters, followed by constrained cluster integration that preserves essential contextual and evidential information. To quantify structural changes introduced by compression, we develop the Structural Fidelity Score, which compares cluster transition patterns before and after integration. During retrieval, Super-Mem adaptively retrieves complementary memories when the initial context is insufficient. Experiments on LoCoMo and LongMemEval-S demonstrate consistent improvements across multiple models. On LoCoMo, Super-Mem achieves the best overall BLEU under all evaluated models, outperforming the strongest baseline by up to 6.95 points. On LongMemEval-S, it achieves the highest accuracy under evaluated models, outperforming the strongest baseline by up to 7.60 percentage points. Ablation and perturbation analyses further identify relational organization as the primary contributor to these gains and reveal a consistent decline in answer quality as structural drift increases. These results demonstrate the effectiveness of structure preservation in building compact and reliable long-term agent memory.

## 내 메모
