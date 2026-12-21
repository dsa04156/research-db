---
type: research-source
item_id: 3920
title: "POUNCE: a pure-Rust solver for nonlinear, linear, quadratic and complementarity-constrained optimization"
source: "arxiv"
published: "2026-12-18T16:14:27Z"
first_seen: "2026-12-22"
review_status: "pending"
canonical_key: "arxiv:2612.31070"
url: "https://arxiv.org/abs/2612.31070v1"
generated_by: codex-research-db
aliases:
  - "POUNCE: a pure-Rust solver for nonlinear, linear, quadratic and complementarity-constrained optimization"
topics:
  - "ai-agents"
---

# POUNCE: a pure-Rust solver for nonlinear, linear, quadratic and complementarity-constrained optimization

[원문 열기](https://arxiv.org/abs/2612.31070v1)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-22|2026-12-22]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`3RSGCMQJ`)
- 발행일: 2026-12-18T16:14:27Z
- 저자: John R. Kitchin, Johannes P. Dürholt, Richard Pattison, David E. Bernal Neira, Germán Heim, Frederik Geth, Devin Griffith
- 식별자: `arxiv:2612.31070`

## 요약·초록

POUNCE is an open-source solver for continuous optimization, written entirely in Rust. Its nonlinear core is a port of the interior-point solver Ipopt that keeps Ipopt's algorithm, option names and console output. Around that core it adds engines for linear, convex quadratic and conic programs, polynomial optimization, active-set QP and SQP, and problems with complementarity constraints, and it routes each model to the most specialized engine available. Parametric sensitivity analysis and multistart search are built in. With its own sparse symmetric-indefinite linear solver and no Fortran or BLAS dependency, POUNCE installs with pip and runs in a web browser through WebAssembly. It can be used from Python, C, AMPL, Pyomo, CasADi, JuMP and GAMS. POUNCE is also designed to be operated by AI agents: it provides structured solve reports, an interactive debugger with a JSON protocol, and an independent checker of claimed solutions. On a release benchmark of 1,345 problems, POUNCE solves 1,309 to strict optimality, compared with 1,260 for Ipopt 3.14 with MA57 under the same 300 s time limit. Most of the code was written by an AI coding agent under the authors' direction, and we describe how it was validated.

## 내 메모
