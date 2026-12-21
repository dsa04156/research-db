---
type: research-source
item_id: 3931
title: "Agent-Agnostic Inference"
source: "arxiv"
published: "2026-12-18T05:17:50Z"
first_seen: "2026-12-22"
review_status: "pending"
canonical_key: "arxiv:2612.30056"
url: "https://arxiv.org/abs/2612.30056v1"
generated_by: codex-research-db
aliases:
  - "Agent-Agnostic Inference"
topics:
  - "ai-agents"
---

# Agent-Agnostic Inference

[원문 열기](https://arxiv.org/abs/2612.30056v1)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-22|2026-12-22]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`M5M4WNMK`)
- 발행일: 2026-12-18T05:17:50Z
- 저자: Luyuan Wang, Zhiqi Huang, Zijian Guo, Siyu Heng
- 식별자: `arxiv:2612.30056`

## 요약·초록

AI agents, particularly those powered by large language models (LLMs), are increasingly used to analyze data in scientific research. Delegating scientific investigations to AI agents introduces two fundamental challenges: systematic bias in how agents conduct and report analyses, and the difficulty of quantifying uncertainty arising from both data variation and variation in agents' analytical decisions. We introduce agent-agnostic inference, a framework for obtaining statistical guarantees that hold uniformly over agents and prespecified prompts. For randomized experiments, we develop an agentic randomization test that repeats the entire agentic investigation under treatment assignments independently drawn from the experimental design and ranks the resulting reports using a prespecified scoring rule. We establish finite-sample Type I error control for the researcher's target null, even if the agent pursues a different hypothesis in every run, never tests the target null, conducts invalid statistical analyses, or hallucinates its findings. The underlying exchangeability principle extends naturally to a broad range of statistical problems, including conditional independence and goodness-of-fit testing. To reduce computational costs, we further develop a sequential procedure with nonasymptotic error bounds and establish its first-order asymptotic optimality in terms of the expected number of agent runs under prespecified error constraints. In a null experiment using data from a randomized clinical trial involving 6,030 patients, 10.6% of agent-reported p-values fell below 0.05, more than twice the nominal rejection rate. Even in the presence of such miscalibration, our agentic randomization test guarantees finite-sample Type I error control for every fixed finite population satisfying the target null.

## 내 메모
