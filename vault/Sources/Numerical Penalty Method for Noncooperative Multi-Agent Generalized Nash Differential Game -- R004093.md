---
type: research-source
item_id: 4093
title: "Numerical Penalty Method for Noncooperative Multi-Agent Generalized Nash Differential Game"
source: "arxiv"
published: "2026-12-22T07:05:35Z"
first_seen: "2026-12-24"
review_status: "pending"
canonical_key: "arxiv:2612.36422"
url: "https://arxiv.org/abs/2612.36422v1"
generated_by: codex-research-db
aliases:
  - "Numerical Penalty Method for Noncooperative Multi-Agent Generalized Nash Differential Game"
topics:
  - "ai-agents"
---

# Numerical Penalty Method for Noncooperative Multi-Agent Generalized Nash Differential Game

[원문 열기](https://arxiv.org/abs/2612.36422v1)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-24|2026-12-24]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`32EKS55J`)
- 발행일: 2026-12-22T07:05:35Z
- 저자: Feni Isdaryani, Kangyu Lin, Toshiyuki Ohtsuka
- 식별자: `arxiv:2612.36422`

## 요약·초록

This paper presents a new numerical approach to solve generalized Nash differential game (GNDG) problems for a noncooperative multi-agent system with a shared constraint, in which each agent's feasible strategy set depends on the other agents' strategies. First, we reformulate the original GNDG as a differential complementarity system using the minimum principle. We then propose a D-gap penalty method to reduce the differential complementarity system into a standard nonlinear programming (NLP) problem by penalizing the complementarity conditions. The proposed method is compatible with an off-the-shelf NLP solver, reducing the computational burden of solving coupled constrained optimal control problems. We design a target-attacker-defender (TAD) differential game in which agents aim to optimize their individual payoff, i.e., evasion, capture, and protection, while satisfying shared constraints. In particular, the defender uses a line-of-sight-based payoff to intercept the attacker and protect the target. Moreover, we impose the OR-type capture conditions as constraints rather than embedded in the objective function, allowing the capture or interception logic to be enforced directly. We compare the proposed D-gap penalty method with the iterative best response method for solving TAD differential game problems. The numerical results demonstrate that the proposed method yields smaller optimality residuals, generates accurate terminal capture conditions, and achieves shorter computation time.

## 내 메모
