---
type: research-source
item_id: 3332
title: "Choosing the Second Check: Provenance-Guided Verification for AI Agents"
source: "arxiv"
published: "2026-12-08T21:01:45Z"
first_seen: "2026-12-11"
review_status: "pending"
canonical_key: "arxiv:2612.13974"
url: "https://arxiv.org/abs/2612.13974v1"
generated_by: codex-research-db
aliases:
  - "Choosing the Second Check: Provenance-Guided Verification for AI Agents"
topics:
  - "ai-agents"
  - "self-evolving-harness"
---

# Choosing the Second Check: Provenance-Guided Verification for AI Agents

[원문 열기](https://arxiv.org/abs/2612.13974v1)

## 연결

- 주제: [[vault/Topics/AI agents]], [[vault/Topics/Self-evolving harness]]
- 최초 수집: [[vault/Daily/2026-12-11|2026-12-11]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`K47TBTGU`)
- 발행일: 2026-12-08T21:01:45Z
- 저자: Parag Paul, Saurabh Sarkar, Avinash Anand, Eugene Cheng
- 식별자: `arxiv:2612.13974`

## 요약·초록

When standardizing on a single agent harness, system prompts, context rules, and tool sets become homogeneous, causing agents to share identical blind spots. This phenomenon of shared blindness severely undermines simple multi-agent verification panels, as checkers fail on the exact same edge cases as the primary generator. While prior work advocates for general harness diversity or uniform human expert allocation, we propose a dynamic alternative: provenance-guided verification path selection. Rather than running a static suite of checkers, our system dynamically selects an optimal second check based on the execution trace and lineage of the primary agent's first attempt. In this paper, we formalize this framework as a cost-sensitive decision problem and present a registered-report-style protocol accompanied by a rigorous pipeline validation simulation. While a simulation cannot replace empirical evaluation, it serves to map the theoretical bounds, calculate statistical power, and identify the break-even trace selector fidelity (79.0%) below which trace routing underperforms simpler metadata heuristics. We outline an exact statistical plan using binomial sign tests and Wilcoxon signed-rank tests, detail an experimental design that isolates escalation from routing, and predefine failure diagnostics to handle negative or inconclusive outcomes.

## 내 메모
