---
type: research-source
item_id: 3266
title: "AssertLLM-Agent: From LLM-based Assertion Generation to Agentic Verification Improvement"
source: "arxiv"
published: "2026-12-08T09:35:08Z"
first_seen: "2026-12-10"
review_status: "pending"
canonical_key: "arxiv:2612.12814"
url: "https://arxiv.org/abs/2612.12814v1"
generated_by: codex-research-db
aliases:
  - "AssertLLM-Agent: From LLM-based Assertion Generation to Agentic Verification Improvement"
topics:
  - "self-evolving-harness"
---

# AssertLLM-Agent: From LLM-based Assertion Generation to Agentic Verification Improvement

[원문 열기](https://arxiv.org/abs/2612.12814v1)

## 연결

- 주제: [[vault/Topics/Self-evolving harness]]
- 최초 수집: [[vault/Daily/2026-12-10|2026-12-10]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`N2HAX858`)
- 발행일: 2026-12-08T09:35:08Z
- 저자: Wenji Fang, Yuchao Wu, Zhiyuan Yan, Mengming Li, Min Li, Shang Liu, Junxian He, Fengbin Tu, Hongce Zhang, Zhiyao Xie
- 식별자: `arxiv:2612.12814`

## 요약·초록

Recent advances in large language models (LLMs) have enabled automatic generation of SystemVerilog Assertions (SVAs) from design specifications. However, practical formal verification closure requires iterative improvement of verification quality rather than assertion generation alone, motivating a shift from LLM-based correct assertion generation to agentic verification-quality improvement. In this work, we present AssertLLM-Agent, a self-improving agentic framework for formal property verification. The framework combines an agentic verification workflow with trajectory-based skill learning: the workflow iteratively performs testplan generation, SVA synthesis, and evaluation-driven refinement using formal property verification, coverage analysis, and mutation testing as feedback, while the skill-learning module distills successful trajectories into reusable testplan and SVA skills. Together, these components transform assertion generation into a continual verification improvement process that improves verification quality and accumulates verification expertise over time. We evaluate AssertLLM-Agent on 20 specifications with diverse design types and scales. For pre-RTL assertion generation, the framework achieves 84% FPV pass rate and 88% COI coverage. For post-RTL verification improvement, it achieves 100% FPV pass rate, 95% COI coverage, 76% proof coverage, 73% formal coverage, and 92% mutation kill rate on average. These results demonstrate the effectiveness of formaltool feedback, structured verification planning, and reusable verification knowledge for agentic verification improvement.

## 내 메모
