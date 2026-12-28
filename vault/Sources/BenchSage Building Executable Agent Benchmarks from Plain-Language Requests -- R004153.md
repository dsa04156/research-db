---
type: research-source
item_id: 4153
title: "BenchSage: Building Executable Agent Benchmarks from Plain-Language Requests"
source: "arxiv"
published: "2026-12-24T10:04:44Z"
first_seen: "2026-12-28"
review_status: "pending"
canonical_key: "arxiv:2612.40707"
url: "https://arxiv.org/abs/2612.40707v1"
generated_by: codex-research-db
aliases:
  - "BenchSage: Building Executable Agent Benchmarks from Plain-Language Requests"
topics:
  - "ai-agents"
---

# BenchSage: Building Executable Agent Benchmarks from Plain-Language Requests

[원문 열기](https://arxiv.org/abs/2612.40707v1)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-28|2026-12-28]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`EMQ5W3XF`)
- 발행일: 2026-12-24T10:04:44Z
- 저자: Yixuan Tang, Yi Yang
- 식별자: `arxiv:2612.40707`

## 요약·초록

Evaluating AI agents requires testing how they act in real environments, which are costly to build and verify by hand. Existing automated methods either generate static question--answer sets or rely on agents to design and check tasks from scratch, which often yields unreliable tests. We introduce BenchSage, an autonomous pipeline that turns a plain-language request into a verified agent benchmark. BenchSage distills 1167 existing benchmark papers and repositories across 15 domains into 269 reusable skills. It pairs this library with a four-role pipeline where independent agents review the plan before construction and verify the finished tasks through execution. We evaluate $14$ solver models across $30$ benchmarks constructed for Coding and Scientific Discovery. Baseline methods produce easy tasks where most models score above 81% and ranking reliability drops near zero. BenchSage instead achieves the highest task discrimination, split-half reliability, and LLM-judged validity. Inspecting solver trajectories on the BenchSage benchmarks further reveals where agents fail. On Coding, agents often stop as soon as existing tests pass, so their changes fail on edge cases or break existing functionality. On Scientific Discovery, scripts run cleanly, yet agents fail silently when they skip data cleaning or state conclusions that contradict their own output. We hope BenchSage makes it practical to build reliable benchmarks on demand and identify where agents fall short as they move into new domains.

## 내 메모
