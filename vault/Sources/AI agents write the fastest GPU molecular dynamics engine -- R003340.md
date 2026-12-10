---
type: research-source
item_id: 3340
title: "AI agents write the fastest GPU molecular dynamics engine"
source: "arxiv"
published: "2026-12-09T16:48:21Z"
first_seen: "2026-12-11"
review_status: "pending"
canonical_key: "arxiv:2612.15283"
url: "https://arxiv.org/abs/2612.15283v1"
generated_by: codex-research-db
aliases:
  - "AI agents write the fastest GPU molecular dynamics engine"
topics:
  - "ai-agents"
---

# AI agents write the fastest GPU molecular dynamics engine

[원문 열기](https://arxiv.org/abs/2612.15283v1)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-11|2026-12-11]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`242DZVFX`)
- 발행일: 2026-12-09T16:48:21Z
- 저자: Gianni De Fabritiis, Stefan Doerr
- 식별자: `arxiv:2612.15283`

## 요약·초록

AI coding agents can write a molecular dynamics (MD) engine that is faster than the fastest GPU code that we know of when their only constraint is to respect the physics: starting from the source of the 2009 ACEMD code, groups of up to 20 agents working in parallel wrote a GPU engine, acemd-engine, in about 49 hours of elapsed time, free to change any algorithm. A verifier that they could not modify accepted a version only if its energies and forces were at least as accurate as those of OpenMM with default settings, and if its dynamics held the temperature and conserved energy within fixed limits; twice the agents produced faster engines that passed only because the tests were too weak, and each time the remedy was a further physics test. On the tested solvated proteins at constant volume, acemd is 3.8 to 4.4 times faster than OpenMM on the same GPU and 1.22 to 1.32 times faster than OpenMM accelerated by NVIDIA's cuPotential library, within the force error of OpenMM's default particle-mesh Ewald, and relative binding free energies computed on it with the ACEMD~5 package agree with experiment as well as those of AToM-OpenMM on the CDK2 and p38 benchmarks, with an edge running 6.5 to 6.8 times faster. acemd-engine is open source under the MIT license, and anyone can direct their own agents at the GitHub repository to make it faster while still respecting the physics; the time of hand-written computational chemistry codes may be over.

## 내 메모
