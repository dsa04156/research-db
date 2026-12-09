---
type: research-source
item_id: 3175
title: "Distributed Natural Policy Gradient Primal-Dual Methods for Constrained Multi-Agent Reinforcement Learning"
source: "arxiv"
published: "2026-12-07T06:25:13Z"
first_seen: "2026-12-09"
review_status: "pending"
canonical_key: "arxiv:2612.10422"
url: "https://arxiv.org/abs/2612.10422v1"
generated_by: codex-research-db
aliases:
  - "Distributed Natural Policy Gradient Primal-Dual Methods for Constrained Multi-Agent Reinforcement Learning"
topics:
  - "ai-agents"
---

# Distributed Natural Policy Gradient Primal-Dual Methods for Constrained Multi-Agent Reinforcement Learning

[원문 열기](https://arxiv.org/abs/2612.10422v1)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-09|2026-12-09]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`NDAZZZG8`)
- 발행일: 2026-12-07T06:25:13Z
- 저자: Chenhua Fan, Xuanyu Cao, Honghao Wei
- 식별자: `arxiv:2612.10422`

## 요약·초록

Multi-agent systems arise in many real-world applications, including connected vehicles, robot teams, and wireless networks. Distributed reinforcement learning enables agents in these systems to learn coordinated policies using local observations and communication with their neighbors. In many applications, however, agents must also satisfy safety or resource constraints defined at the system level. Enforcing such constraints is challenging because no agent can evaluate the global cost from its local observations alone. Existing natural policy gradient primal-dual methods provide convergence guarantees for single-agent constrained Markov decision processes, whereas existing decentralized learning methods primarily address unconstrained objectives or agent-specific constraints. In this paper, we develop a distributed natural policy gradient primal-dual method for learning decentralized policies under a global cost constraint. Each agent updates its policy using the conditional advantages of the reward and constraint components affected by its actions and coordinates a Lagrange multiplier with its neighbors, without exchanging policy parameters or using gradient tracking. We further introduce an efficient event-triggered communication mechanism to reduce multiplier broadcasts. Under tabular softmax policies, self-local costs, and strict feasibility of a product policy, we establish $O(M^{-1/5})$ bounds for both the average squared primal Lagrangian stationarity residual and the constraint violation of the output mixture policy. Here, $M$ counts all rollouts under the specified conditional sampling oracle with a fixed batch size, excluding the cost of acquiring conditional initial states. Experiments on a cognitive-radio network illustrate the learning performance and communication savings of the proposed approach.

## 내 메모
