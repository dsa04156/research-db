---
type: research-source
item_id: 3702
title: "Resource-Constrained LLM Inference in Edge Computing Systems with Provable Guarantees"
source: "arxiv"
published: "2026-12-14T21:06:23Z"
first_seen: "2026-12-17"
review_status: "pending"
canonical_key: "arxiv:2612.23325"
url: "https://arxiv.org/abs/2612.23325v1"
generated_by: codex-research-db
aliases:
  - "Resource-Constrained LLM Inference in Edge Computing Systems with Provable Guarantees"
topics:
  - "edge-computing"
---

# Resource-Constrained LLM Inference in Edge Computing Systems with Provable Guarantees

[원문 열기](https://arxiv.org/abs/2612.23325v1)

## 연결

- 주제: [[vault/Topics/Edge computing]]
- 최초 수집: [[vault/Daily/2026-12-17|2026-12-17]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`R6BNJK8V`)
- 발행일: 2026-12-14T21:06:23Z
- 저자: Shiqiang Wang, Jake B. Perazzone, Changchang Liu, Kevin Chan
- 식별자: `arxiv:2612.23325`

## 요약·초록

Large language models (LLMs) have become increasingly popular nowadays with a wide range of promising applications. However, a key challenge is that the resource consumption of such models can be high even at the inference stage. This problem becomes especially exacerbated in resource-constrained mobile edge computing systems. In this paper, we propose a novel approach for optimizing LLM inference on edge servers with resource budget constraints. By observing that similar input prompts usually generate similar LLM outputs in expressive LLM applications, our method caches representative input-output pairs. If a new input is close to a cached input prompt, the system directly returns the cached output without querying the LLM, thereby reducing the resource consumption while still being able to provide accurate results. We formulate a stochastic optimization problem to minimize the embedding distance between new and cached inputs subject to a given resource budget. The problem is solved using a novel way of integrating the Lyapunov drift-plus-penalty framework with resource cost estimation and caching. Our theoretical analysis shows provable upper bounds of both constraint satisfaction and optimality of the solution given by our proposed algorithm, while providing useful insights on the trade-off between them. In addition, our experiments with real datasets and models show an accuracy improvement of up to about 7 percentage points (up to roughly 23% relative) over the strongest fixed-rate similarity-caching baseline under the same resource budget.

## 내 메모
