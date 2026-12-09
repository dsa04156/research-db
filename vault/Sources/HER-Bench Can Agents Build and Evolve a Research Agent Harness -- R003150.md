---
type: research-source
item_id: 3150
title: "HER-Bench: Can Agents Build and Evolve a Research Agent Harness?"
source: "arxiv"
published: "2026-12-06T17:31:30Z"
first_seen: "2026-12-09"
review_status: "pending"
canonical_key: "arxiv:2612.09903"
url: "https://arxiv.org/abs/2612.09903v1"
generated_by: codex-research-db
aliases:
  - "HER-Bench: Can Agents Build and Evolve a Research Agent Harness?"
topics:
  - "self-evolving-harness"
---

# HER-Bench: Can Agents Build and Evolve a Research Agent Harness?

[원문 열기](https://arxiv.org/abs/2612.09903v1)

## 연결

- 주제: [[vault/Topics/Self-evolving harness]]
- 최초 수집: [[vault/Daily/2026-12-09|2026-12-09]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`ZKUH2IWT`)
- 발행일: 2026-12-06T17:31:30Z
- 저자: Haolun Li, Peixuan Han, Jiaxuan You
- 식별자: `arxiv:2612.09903`

## 요약·초록

We introduce HER-Bench (Harness Evolution for Research), a benchmark evaluating the ability of LLM agents to build and evolve the harness that drives another LLM agent through research tasks. A builder, i.e., an LLM working inside an agent harness, writes an executor harness from a specification without seeing any task, evolves it over several rounds using its evaluation records on a development set, and selects the version it considers best. Every version is also evaluated on a held-out set built from different papers, which the builder never sees. We reconstruct tasks from 37 ICLR 2025 papers with public code, covering literature review, idea and hypothesis generation, CPU experiments, and paper writing. In total, HER-Bench contains 164 tasks. To score each task, we combine deterministic rule-based checks on the submitted files with an LLM-based judge that grades the run against task-type-specific rubrics and private reference evidence prepared from the source paper. We evaluate seven builders, each an LLM in its native agent harness, i.e., the one released by its vendor. Every builder's self-selected version beats its initial executor harness on the held-out set, raising the average score from 0.54 to 2.08 out of 4. We further trace the quality-cost Pareto frontier of executor harnesses and analyse how builders evolve them. We open-source our code and data at https://github.com/kekekawaii2839/her-bench

## 내 메모
