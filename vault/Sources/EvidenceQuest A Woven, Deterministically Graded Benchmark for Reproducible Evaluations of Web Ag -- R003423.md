---
type: research-source
item_id: 3423
title: "EvidenceQuest: A Woven, Deterministically Graded Benchmark for Reproducible Evaluations of Web Agents"
source: "arxiv"
published: "2026-12-10T14:25:45Z"
first_seen: "2026-12-14"
review_status: "pending"
canonical_key: "arxiv:2612.16826"
url: "https://arxiv.org/abs/2612.16826v1"
generated_by: codex-research-db
aliases:
  - "EvidenceQuest: A Woven, Deterministically Graded Benchmark for Reproducible Evaluations of Web Agents"
topics:
  - "ai-agents"
---

# EvidenceQuest: A Woven, Deterministically Graded Benchmark for Reproducible Evaluations of Web Agents

[원문 열기](https://arxiv.org/abs/2612.16826v1)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-14|2026-12-14]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`VVKU9ZHM`)
- 발행일: 2026-12-10T14:25:45Z
- 저자: Nicholas Kluge Corrêa, Anna Höpfner, Aniket Sen
- 식별자: `arxiv:2612.16826`

## 요약·초록

Benchmarks for tool-using agents should measure task performance, not fact recall, lenient grading, or luck with a working search engine. We introduce EvidenceQuest, a benchmark of 120 Brazilian Portuguese web-agent tasks built around four requirements: capability isolation, evaluation verifiability, grader reliability, and environmental reproducibility. Tasks are woven from chains of evidence in long-lived public sources and filtered with closed-book probes; numeric answers are scored by a typed, deterministic grader without an LLM judge (99.0% agreement with human review on 300 audited answers); and a frozen snapshot serves all tools offline, so runs replay exactly. Across 26 models, scores range from 0% to 99.2%, while thirteen models without tools solve only 2.7% of attempts. Local and live scores correlate at r=0.99, yet live search endpoints can substantially affect performance (degraded in five of ten live runs, costing one model up to 15 points), making live results less reliable and reproducible. Reasoning yields mixed results: in eleven of thirteen model pairs, its larger generation budget degrades accuracy. We release the tasks, harness, snapshot, and all traces for community use and further development.

## 내 메모
