---
type: research-source
item_id: 4078
title: "Counterfactual Ground Truth for Credit Assignment in Agent Trajectories"
source: "arxiv"
published: "2026-12-21T20:26:32Z"
first_seen: "2026-12-24"
review_status: "pending"
canonical_key: "arxiv:2612.35807"
url: "https://arxiv.org/abs/2612.35807v1"
generated_by: codex-research-db
aliases:
  - "Counterfactual Ground Truth for Credit Assignment in Agent Trajectories"
topics:
  - "self-evolving-harness"
---

# Counterfactual Ground Truth for Credit Assignment in Agent Trajectories

[원문 열기](https://arxiv.org/abs/2612.35807v1)

## 연결

- 주제: [[vault/Topics/Self-evolving harness]]
- 최초 수집: [[vault/Daily/2026-12-24|2026-12-24]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`NDVNUMSR`)
- 발행일: 2026-12-21T20:26:32Z
- 저자: Michael Glass, Shankar Subramanian, Gaetano Rossiello, Kavitha Srinivas, Michael Katz
- 식별자: `arxiv:2612.35807`

## 요약·초록

How can we tell whether a method that assigns credit to the individual steps of an agent trajectory is assigning it correctly? Credit assignment is central to reinforcement learning for LLM agents, yet the credit signals in use, from LLM judges to outcome-conditioned likelihood ratios, are validated only indirectly through downstream task success. We construct counterfactual ground truth for real tool-using agents: a recorded trajectory is replayed at the boundary between the agent harness and the language model, branched after a chosen step, and continued live by the same policy, so the empirical success rate of the continuations estimates the value of the state after that step and the difference between consecutive steps estimates the advantage of the action taken. We release CreditBench, a component-level evaluation of credit assignment methods. It comprises 980 trajectories over three benchmarks of data analysis, data-lake question answering and spreadsheet manipulation, with value, advantage and cost labels on 2,589 steps and confidence intervals. We evaluate twelve credit assigners, including nine LLM judges, and compare the resulting method ranking with the ranking induced by the human step-correctness labels of AgentProcessBench. Given the outcome, the best judges recover the sign of a decisive step's advantage on 77-79% of the steps they commit to and locate the step that decided the run in 39% of trajectories, but no judge recovers the size of an advantage, and without the outcome sign accuracy falls to chance for most judges. Human correctness labels rank the judges like our attribution metrics (Kendall 0.6) and unlike our sign-accuracy metric (0.06). Human labels are a fair proxy for choosing a culprit finder and a poor one for choosing a training signal.

## 내 메모
