---
type: research-source
item_id: 3259
title: "RACE: Rule-evolving Agentic Context Engineering"
source: "kurate"
published: "2026-12-02T08:10:07Z"
first_seen: "2026-12-09"
review_status: "pending"
canonical_key: "arxiv:2612.03366"
url: "http://arxiv.org/abs/2612.03366v1"
generated_by: codex-research-db
aliases:
  - "RACE: Rule-evolving Agentic Context Engineering"
topics:
  - "self-evolving-harness"
---

# RACE: Rule-evolving Agentic Context Engineering

[원문 열기](http://arxiv.org/abs/2612.03366v1)

## 연결

- 주제: [[vault/Topics/Self-evolving harness]]
- 최초 수집: [[vault/Daily/2026-12-09|2026-12-09]]
- 수집 채널: `kurate`
- 검토 상태: `pending`
- Zotero: created (`TNVDBA56`)
- 발행일: 2026-12-02T08:10:07Z
- 저자: Zihao Chen, Xiangyue Zhao, Peilin Zhao
- 식별자: `arxiv:2612.03366`

## 요약·초록

Large language model agents can solve increasingly complex tool-using tasks, yet adapting them to specialized domains remains difficult when model weights are fixed and task-specific supervision is limited. Recent context optimization methods improve agents by updating external prompts or playbooks based on past executions. However, existing methods often either rewrite monolithic playbooks, which risks eroding domain knowledge, or accumulate new guidance in an append-only manner, which inflates context length and dilutes relevant guidance. We introduce \textsc{RACE} (Rule-evolving Agentic Context Engineering), a framework that reconceptualizes playbook maintenance as rule-level evolutionary optimization: each rule is treated as an individual with empirically estimated utility, and the playbook evolves through principled variation, evaluation, and selection. Concretely, tree-structured rollouts expose contrastive behavioral evidence across execution branches for extracting reusable rule-level insights, an Upper Confidence Bound (UCB)-guided leave-out valuation estimates each rule's empirical utility, and a gated protocol ensures that only beneficial edits survive. We evaluate \textsc{RACE} on three specialized tasks: our newly introduced \textsc{GDVBench}, a benchmark grounded in Gene-Disease Validity curation that requires agents to extract experimental evidence from scientific papers following expert-defined criteria; biomedical search-based question answering, where agents retrieve evidence from biomedical sources to answer domain-specific questions; and retrosynthesis planning, where agents use an available product library and a single-step retrosynthesis model to construct feasible synthesis routes. Across these tasks, \textsc{RACE} improves task performance while maintaining compact guidance, yielding a favorable trade-off between performance and context length.

## 내 메모
