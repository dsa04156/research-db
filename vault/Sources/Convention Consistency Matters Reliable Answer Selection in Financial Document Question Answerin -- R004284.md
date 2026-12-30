---
type: research-source
item_id: 4284
title: "Convention Consistency Matters: Reliable Answer Selection in Financial Document Question Answering"
source: "arxiv"
published: "2026-12-26T17:19:56Z"
first_seen: "2026-12-30"
review_status: "pending"
canonical_key: "arxiv:2612.42942"
url: "https://arxiv.org/abs/2612.42942v1"
generated_by: codex-research-db
aliases:
  - "Convention Consistency Matters: Reliable Answer Selection in Financial Document Question Answering"
topics:
  - "self-evolving-harness"
---

# Convention Consistency Matters: Reliable Answer Selection in Financial Document Question Answering

[원문 열기](https://arxiv.org/abs/2612.42942v1)

## 연결

- 주제: [[vault/Topics/Self-evolving harness]]
- 최초 수집: [[vault/Daily/2026-12-30|2026-12-30]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`TVEVNZGE`)
- 발행일: 2026-12-26T17:19:56Z
- 저자: Yuwei Cheng, Qiyuan Liu
- 식별자: `arxiv:2612.42942`

## 요약·초록

Question answering over financial documents requires accurate evidence retrieval, numerical computation, and consistent interpretation of reporting conventions. Reporting conventions determine which source editions, reporting periods, data entries, and calculation methods are used to get an answer. We study convention consistency in multi-document financial reasoning, developing a hierarchical agent harness on the public OfficeQA development set that combines parallel retrieval, code-based computation, explicit convention policies, and candidate-answer arbitration. We competed in the OfficeQA Pro v2 live competition on a held-out set with Claude Opus 4.8 as the shared model; evaluated blind in real time, our harness achieved 51.1% accuracy, versus 32.2% for Claude Code and 34.4% for Databricks Genie. Trace analysis shows that our agent can retrieve relevant evidence and compute correctly yet select conventions inconsistent with reference answers, sometimes rejecting the reference-aligned candidate; ablations further show that a larger time budget improves completion without eliminating these mismatches. Moreover, auditing the public OfficeQA development set reveals convention inconsistencies in multiple reference answers, showing that reference-answer consistency matters alongside agent design, a pattern further reflected in the benchmark maintainers' subsequent version 2.1 revision of 18 of the 90 competition questions. Together, these findings underscore the need for both convention-consistent evaluation and auditable, convention-aware agent design. Our code is available at https://github.com/yuwei-cheng/agent_design.

## 내 메모
