---
type: research-source
item_id: 3869
title: "Context-aware visual prompting: Automating geospatial web dashboards using large language models for decision support"
source: "openalex"
published: "2026-12-18"
first_seen: "2026-12-20"
review_status: "pending"
canonical_key: "doi:10.1016/j.jag.2026.105721"
url: "https://doi.org/10.1016/j.jag.2026.105721"
generated_by: codex-research-db
aliases:
  - "Context-aware visual prompting: Automating geospatial web dashboards using large language models for decision support"
topics:
  - "ai-agents"
---

# Context-aware visual prompting: Automating geospatial web dashboards using large language models for decision support

[원문 열기](https://doi.org/10.1016/j.jag.2026.105721)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-20|2026-12-20]]
- 수집 채널: `openalex`
- 검토 상태: `pending`
- Zotero: created (`DN39ME8V`)
- 발행일: 2026-12-18
- 저자: Jose Tupayachi, Haowen Xu, Xiao-Ying Yu
- 식별자: `doi:10.1016/j.jag.2026.105721`

## 요약·초록

Building web-based geospatial dashboards for environmental risk analysis and decision support requires a rare mix of software engineering, UI design, and geospatial data expertise that most domain scientists lack. We present a generative AI framework that produces fully deployable, multi-page React dashboards directly from user-provided SVG wireframes and CSV data sources without manual coding. At its core, Context-Aware Visual Prompting (CAVP) extracts layout semantics and relationships from annotated wireframes and grounds them in a domain ontology of geospatial UI patterns, data-binding conventions, and best practices. A multi-agent repair loop uses build output and a runtime review pass to automatically detect and correct errors. We evaluate the framework in two phases using distinct datasets. Initial experiments evaluate three open-weight LLMs under zero-, one-, and few-shot prompting. The scaled-up evaluation uses Qwen3.8-27B to generate three-page applications across data-source, spatial-analysis, and complexity settings. Few-shot, ontology-grounded prompting improves geovisualization performance. Across 168 scenarios and 840 runs, repair achieves 99.9% build success and 83.8% full rendering. Pass@5 reveals 32.7%, compared with 14.3% for Pass@1 after repair (13.3% before repair). A deployed prototype SMARTGISCAVP demonstrates the approach.

## 내 메모
