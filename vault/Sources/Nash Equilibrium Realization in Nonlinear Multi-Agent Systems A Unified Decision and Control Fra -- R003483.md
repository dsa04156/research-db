---
type: research-source
item_id: 3483
title: "Nash Equilibrium Realization in Nonlinear Multi-Agent Systems: A Unified Decision and Control Framework"
source: "arxiv"
published: "2026-12-11T07:48:38Z"
first_seen: "2026-12-15"
review_status: "pending"
canonical_key: "arxiv:2612.18109"
url: "https://arxiv.org/abs/2612.18109v1"
generated_by: codex-research-db
aliases:
  - "Nash Equilibrium Realization in Nonlinear Multi-Agent Systems: A Unified Decision and Control Framework"
topics:
  - "ai-agents"
---

# Nash Equilibrium Realization in Nonlinear Multi-Agent Systems: A Unified Decision and Control Framework

[원문 열기](https://arxiv.org/abs/2612.18109v1)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-15|2026-12-15]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`FF25XU2I`)
- 발행일: 2026-12-11T07:48:38Z
- 저자: Zihao Ren, Guangyang Zeng, Lei Wang, Ai-Guo Wu
- 식별자: `arxiv:2612.18109`

## 요약·초록

Nash equilibrium seeking provides a distributed computational mechanism for determining rational operating points in multi-agent systems with competing objectives. In physical multi-agent systems, however, these computed equilibria cannot be imposed directly: agents evolve according to nonlinear dynamics and must realize the strategic solution through feedback control. This paper develops a unified decision-and-control framework that integrates Nash equilibrium seeking with physical equilibrium realization for nonlinear multi-agent systems via fully actuated representations. For static games, we propose a Nash equilibrium realization protocol in which gradient-based game dynamics continuously compute the equilibrium, while command-filtered feedback control drives the physical states to track and realize the computed solution. Under nonsingular actuation, the resulting coupled computation--control dynamics guarantee exponential convergence of the physical system to the Nash equilibrium. When the state-dependent control matrix may become singular, a high-order control-barrier-function quadratic-programming safety filter is incorporated into the control layer to maintain forward invariance of a singularity-free safe set while preserving practical equilibrium realization; exact asymptotic realization is recovered when the safety intervention vanishes asymptotically. The framework is further extended to time-varying games, where equilibrium computation and physical tracking evolve jointly through a dynamic Nash equilibrium realization protocol. Its closed-loop performance is quantified by dynamic regret, with explicit bounds governed by the variation of the moving Nash equilibrium and, under singularity constraints, the cumulative safety intervention.

## 내 메모
