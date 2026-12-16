---
type: research-source
item_id: 3603
title: "RSI-Audit: Measuring Frontier Agents on Auditing RL Environments for Recursive Self-Improvement"
source: "arxiv"
published: "2026-12-14T16:49:03Z"
first_seen: "2026-12-16"
review_status: "pending"
canonical_key: "arxiv:2612.22670"
url: "https://arxiv.org/abs/2612.22670v1"
generated_by: codex-research-db
aliases:
  - "RSI-Audit: Measuring Frontier Agents on Auditing RL Environments for Recursive Self-Improvement"
topics:
  - "self-evolving-harness"
---

# RSI-Audit: Measuring Frontier Agents on Auditing RL Environments for Recursive Self-Improvement

[원문 열기](https://arxiv.org/abs/2612.22670v1)

## 연결

- 주제: [[vault/Topics/Self-evolving harness]]
- 최초 수집: [[vault/Daily/2026-12-16|2026-12-16]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`KB3326HW`)
- 발행일: 2026-12-14T16:49:03Z
- 저자: Zhengyan Shi, Yixuan Su, Anqing Zheng, Billy Porter, Jeonghye Kim, Yao Lu, Hyunwoo Kim, Qiang Zhang, Xingdi Yuan
- 식별자: `arxiv:2612.22670`

## 요약·초록

Automated evaluation and reinforcement learning (RL) rewards are a primary driving force of recursive self-improvement (RSI), yet as large language models (LLMs) generate benchmarks and RL environments faster than humans can validate them, ensuring their correctness has become a critical bottleneck. Left unchecked, flawed environments distort evaluation signals and corrupt RL training rewards, misdirecting self-improvement. We introduce RSI-Audit to measure autonomous auditing of benchmarks and training environments, curating 40 long-horizon software engineering environments where grader rejections can be verified by code execution and an LLM agent is tasked with outputting the exact set of unfair tests: tests that pass under one reference solution yet falsely reject other valid solutions with zero reward. Every unfair-test label is backed by a concrete valid solution that satisfies the prompt, codebase, and domain conventions yet fails the test, without relying on LLM-judge prompts or cross-model voting. Across 26 frontier LLMs paired with their agent harnesses, Claude Fable 5.2 (max) reaches 57.5% Pass@1 but costs $111 per audit (1.27M output tokens), followed by Claude Opus 5.5 (max), Gemini 4 Neon (xhigh), and Gemini 4 Carbon (high) at 45.0%, 45.0%, and 43.3% Pass@1 (60.0%, 52.5%, and 52.5% Pass@3), seven models at 23.3%--30.0%, and fifteen models at 10.8%--22.5% (vs. 15.0% for an always-empty baseline). These results show that even today's frontier coding LLMs are not yet reliable environment auditors, motivating explicit methods and training to audit benchmarks and training environments as RSI scales across domains.

## 내 메모
