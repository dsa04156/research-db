---
type: research-source
item_id: 3425
title: "SOFIA: An AI agent for dynamical particle simulations, from scientific objective to validated complex materials"
source: "arxiv"
published: "2026-12-10T14:02:18Z"
first_seen: "2026-12-14"
review_status: "pending"
canonical_key: "arxiv:2612.16800"
url: "https://arxiv.org/abs/2612.16800v1"
generated_by: codex-research-db
aliases:
  - "SOFIA: An AI agent for dynamical particle simulations, from scientific objective to validated complex materials"
topics:
  - "ai-agents"
---

# SOFIA: An AI agent for dynamical particle simulations, from scientific objective to validated complex materials

[원문 열기](https://arxiv.org/abs/2612.16800v1)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-14|2026-12-14]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`SBZCTSIX`)
- 발행일: 2026-12-10T14:02:18Z
- 저자: Narges Mirdamadi, Paniz Haghighi, Achuth Chandrasekhar, Amir Barati Farimani, Safa Jamali
- 식별자: `arxiv:2612.16800`

## 요약·초록

Particle-based simulations connect microscopic interactions to the macroscopic behavior of soft materials; however, setting up a physically meaningful simulation and deciding when its results can be trusted still rely heavily on human expertise. Here, we develop SOFIA (SOFt-matter Intelligent Agent), an agentic framework in which a large language model (LLM) agent translates a scientific objective stated in natural language into Brownian dynamics (BD) and dissipative particle dynamics (DPD) workflows in HOOMD-blue, through a Model Context Protocol server that provides validated templates, pre-flight parameter checks, fixed analysis routines, and access to a high-performance computing cluster. We evaluate SOFIA on tasks of increasing complexity: calibrating a DPD solvent against experimental self-diffusion coefficients, forming colloidal gels in implicit and explicit solvent, handling invalid requests, and diagnosing faulty simulations from their trajectories alone. With four commercial LLMs, SOFIA reproduces the coordination number of a converged reference gel within its seed-to-seed variation once a physical stopping criterion replaces a fixed run length, whereas percolation and dynamical observables remain sensitive to run length and system size. In a blind test, SOFIA detected all ten faulted trajectories and identified the exact cause in six; given invalid requests, it caught all seven confidently wrong automated verdicts and never accepted a wrong result. Our results show that the dominant sources of error lie in protocol choices, such as stopping criteria, run length, and system size, rather than in agent-written code, and that physically grounded validation is the key ingredient for autonomous particle-based simulation.

## 내 메모
