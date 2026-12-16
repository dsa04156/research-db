---
type: research-source
item_id: 3620
title: "Multi-Agent Differentiable Simulators"
source: "arxiv"
published: "2026-12-14T16:43:38Z"
first_seen: "2026-12-16"
review_status: "pending"
canonical_key: "arxiv:2612.22657"
url: "https://arxiv.org/abs/2612.22657v1"
generated_by: codex-research-db
aliases:
  - "Multi-Agent Differentiable Simulators"
topics:
  - "ai-agents"
---

# Multi-Agent Differentiable Simulators

[원문 열기](https://arxiv.org/abs/2612.22657v1)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-16|2026-12-16]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`WIWTJT6G`)
- 발행일: 2026-12-14T16:43:38Z
- 저자: Matias Urzua, Anisoara Calinescu, Michael Wooldridge
- 식별자: `arxiv:2612.22657`

## 요약·초록

Differentiable simulators let gradient methods fit dynamical systems to data, yet multi-agent systems have largely stayed outside this development. We define the multi-agent differentiable simulator (MADS) by six characteristics, namely differentiability through discrete decisions, multiple agent types, typed relations, agent-aggregate feedback, a ranked structural prior and confined learning. Known domain facts enter in four certainty tiers, from exact invariants to behavioural closures, and gradients update only what that prior leaves open. We enforce this contract before compilation in mads-jax, a reusable JAX library, and build the Differentiable Agent-Based Simulator (DABS), a macro-micro economic engine evaluated on France (38,219 agents across firms, households and banks) with zero accounting faults and zero gaps. Reverse-mode differentiation computes the eight-forecast Jacobian for 84 parameters in 27.94 milliseconds on one GH200 graphics processor (2.80 forward runs against 85 for finite differences). Across 12 rolling refits from 33 starts (48 origins, 2008Q1 to 2019Q4), training lowers per-origin loss by 0.0545 (90 per cent interval [-0.0804, -0.0287]) and improves output and consumption forecasts. On identical 96-core Xeon silicon, DABS calibrates 84 parameters 520 to 4,159 times faster per start than the seven-parameter benchmark of Wiese et al. (2,741 to 21,924 times on a 700-watt H200). All 33 trained models pass four held-out regularities, conformal calibration lifts 90 per cent out-of-sample coverage from 11.1 to 88.9 per cent, and gradients solve an eight-quarter downturn policy in 5.49 seconds. Lifting accounting confinement during policy design understates true policy loss by 30.4 per cent, under-cuts interest rates by 48.8 basis points and more than triples excess public debt.

## 내 메모
