---
type: research-source
item_id: 4341
title: "CANVAS: Exploring LLM-Assisted Model-Driven Engineering for Transactional Business Logic"
source: "arxiv"
published: "2026-12-29T06:39:47Z"
first_seen: "2026-12-31"
review_status: "pending"
canonical_key: "arxiv:2612.46038"
url: "https://arxiv.org/abs/2612.46038v1"
generated_by: codex-research-db
aliases:
  - "CANVAS: Exploring LLM-Assisted Model-Driven Engineering for Transactional Business Logic"
topics:
  - "self-evolving-harness"
---

# CANVAS: Exploring LLM-Assisted Model-Driven Engineering for Transactional Business Logic

[원문 열기](https://arxiv.org/abs/2612.46038v1)

## 연결

- 주제: [[vault/Topics/Self-evolving harness]]
- 최초 수집: [[vault/Daily/2026-12-31|2026-12-31]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`N7GT25CP`)
- 발행일: 2026-12-29T06:39:47Z
- 저자: Kunyi Li, Zhitao Wang, Long Wang, Sai Wu, Luyang Cao, Ziming Liu, Fangwen Mu, Jiameng Bai, Xiu Tang, Jun Zhou
- 식별자: `arxiv:2612.46038`

## 요약·초록

Preserving design knowledge in explicit artifacts supports a shared understanding of software systems and provides a foundation for their continued evolution. Model-Driven Engineering (MDE) gives these artifacts a direct role in implementation, but generating detailed business logic requires substantial modeling and tooling support. We present CANVAS, an LLM-assisted MDE approach developed within WeChat Pay. Engineers express domain structure, workflows, and business rules through Enhanced UML class and sequence diagrams. CANVAS renders these designs into a step-partitioned workspace for a Specification-Guided Coding Agent (SGCA) to implement transactional handlers. We conduct an offline evaluation on 15 C++ handlers drawn from WeChat Pay's production system, using five agent harnesses, three design-artifact conditions, and two LLMs. Workspaces constructed from Enhanced UML support high functional correctness across several harnesses and achieve higher observed CPR and lower token consumption than the evaluated natural-language artifacts. Further analyses link information completeness and agent orchestration to generation outcomes; a two-handler ablation finds substantial token savings with Selective Context Pruning under Sonnet, comparable token costs under Opus, and mixed correctness differences. These findings support the feasibility of using explicit designs to connect LLM-based code generation with enterprise domain knowledge and implementation constraints.

## 내 메모
