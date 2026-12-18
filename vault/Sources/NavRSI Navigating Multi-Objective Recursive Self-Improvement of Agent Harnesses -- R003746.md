---
type: research-source
item_id: 3746
title: "NavRSI: Navigating Multi-Objective Recursive Self-Improvement of Agent Harnesses"
source: "arxiv"
published: "2026-12-16T00:13:04Z"
first_seen: "2026-12-18"
review_status: "pending"
canonical_key: "arxiv:2612.25663"
url: "https://arxiv.org/abs/2612.25663v1"
generated_by: codex-research-db
aliases:
  - "NavRSI: Navigating Multi-Objective Recursive Self-Improvement of Agent Harnesses"
topics:
  - "self-evolving-harness"
---

# NavRSI: Navigating Multi-Objective Recursive Self-Improvement of Agent Harnesses

[원문 열기](https://arxiv.org/abs/2612.25663v1)

## 연결

- 주제: [[vault/Topics/Self-evolving harness]]
- 최초 수집: [[vault/Daily/2026-12-18|2026-12-18]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`3MUVMAA4`)
- 발행일: 2026-12-16T00:13:04Z
- 저자: Chengzhi Liu, Zhuo Liu, Yichen Guo, Yanqing Liu, Yuxiang Lai, Zhen Zhang, Xin Yu, Yuzhe Yang, Xin Eric Wang
- 식별자: `arxiv:2612.25663`

## 요약·초록

Automated harness optimization is a central research direction in the recursive self-improvement (RSI) of large language model (LLM) agents, aiming to improve agent capabilities through iterative harness modifications without updating model weights. In practice, however, Agent RSI must balance multiple competing objectives, including task utility, safety, token consumption, and tool-call cost. This raises two fundamental questions: (1) Can existing Agent RSI identify the right optimization direction? (2) Once the direction is identified, can it effectively modify the harness to achieve reliable multi-objective gains? To address these questions, we propose \textbf{NavRSI}, a closed-loop framework for multi-objective Agent RSI. The framework uses the evolving Pareto frontier to dynamically guide search, improving underperforming objectives while exploring under-covered trade-off regions. We further introduce \textbf{NavSkill}, a lightweight, evolving skill base that distills per-objective experience from previous successes and failures to guide targeted hook modifications while preserving previous gains. Experiments across four agent benchmarks and five backbone models under matched optimization token budgets demonstrate that our approach outperforms representative baselines in both best-harness overall score and Pareto frontier hypervolume, while exhibiting strong cross-benchmark generalization and robustness to alternative proposers and agent harnesses.

## 내 메모
