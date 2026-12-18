---
type: research-source
item_id: 3760
title: "Performance Evaluation of VibeCodeHPC with a Supervisor LLM"
source: "arxiv"
published: "2026-12-16T14:26:17Z"
first_seen: "2026-12-18"
review_status: "pending"
canonical_key: "arxiv:2612.26647"
url: "https://arxiv.org/abs/2612.26647v1"
generated_by: codex-research-db
aliases:
  - "Performance Evaluation of VibeCodeHPC with a Supervisor LLM"
topics:
  - "ai-agents"
---

# Performance Evaluation of VibeCodeHPC with a Supervisor LLM

[원문 열기](https://arxiv.org/abs/2612.26647v1)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-18|2026-12-18]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`2Q58XVJP`)
- 발행일: 2026-12-16T14:26:17Z
- 저자: Takahiro Katagiri, Shun-Ichiro Hayashi, Daichi Mukunoki, Tetsuya Hoshino
- 식별자: `arxiv:2612.26647`

## 요약·초록

We investigated whether a large language model (LLM) can guide the search for faster code in VibeCodeHPC, a multi-agent system for software auto-tuning. We added a supervisor LLM to plan the search between rounds. The supervisor reviews the accepted code and measurements and proposes a comparison to test a performance hypothesis. We evaluated three code generation configurations on the Himeno benchmark, dense matrix multiplication (GEMM), and the NAS conjugate gradient benchmark (NAS-CG). For each combination, we ran three independent trials with the supervisor and three without it. Each trial had four rounds with 30 minutes per round for candidate generation, including inference. We independently remeasured the accepted version on one CPU node after each round. All 216 evaluations across 54 trials passed numerical validation and audit. Based on unrounded values, median speedup in the final round was higher with supervision in seven of nine comparisons. Two of these seven differences were small (0.34% and 0.04%). In the remaining two comparisons, both on Himeno, the median was lower with supervision. GEMM runtime fell from the first to the final round in all nine trials per condition. For NAS-CG with gpt-6.2-sol and Qwen3.8-Flash-Next-FP8 (125B), runtime fell in all six trials with supervision and four of six without it. In one NAS-CG trial, the proposed increase from 30 to 40 threads reduced the best formal time from 2.51 to 2.15 s. Subsequent tests of the same code yielded 1.68 s with 60 threads. Performance already differed before the first proposal, limiting causal interpretation.

## 내 메모
