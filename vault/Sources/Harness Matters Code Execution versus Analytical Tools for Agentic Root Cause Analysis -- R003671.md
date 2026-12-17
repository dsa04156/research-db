---
type: research-source
item_id: 3671
title: "Harness Matters: Code Execution versus Analytical Tools for Agentic Root Cause Analysis"
source: "arxiv"
published: "2026-12-15T10:34:52Z"
first_seen: "2026-12-17"
review_status: "pending"
canonical_key: "arxiv:2612.24182"
url: "https://arxiv.org/abs/2612.24182v1"
generated_by: codex-research-db
aliases:
  - "Harness Matters: Code Execution versus Analytical Tools for Agentic Root Cause Analysis"
topics:
  - "self-evolving-harness"
---

# Harness Matters: Code Execution versus Analytical Tools for Agentic Root Cause Analysis

[원문 열기](https://arxiv.org/abs/2612.24182v1)

## 연결

- 주제: [[vault/Topics/Self-evolving harness]]
- 최초 수집: [[vault/Daily/2026-12-17|2026-12-17]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`SSSBWPEC`)
- 발행일: 2026-12-15T10:34:52Z
- 저자: Erik Johannes Husom, Arda Goknil, Merve Astekin, Hui Song
- 식별자: `arxiv:2612.24182`

## 요약·초록

Language-model agents are increasingly used for software-engineering tasks that require interacting with external data and tools. Their effectiveness depends not only on the underlying model but also on the agent harness that determines how data are accessed, analyses are performed, and actions are executed. In root cause analysis (RCA) of microservice failures, this raises a key design question: should the model analyse raw telemetry itself through code execution, or should the harness perform part of the analysis and expose structured evidence for the model to audit? This division of analytical work has received limited controlled empirical study across diverse models. We investigate this question on 47 fault-injection cases from three RCAEval microservice systems. We compare three telemetry-access modes: no telemetry, a persistent Python sandbox over the raw data, and read-only analysis tools exposing the metric ranking of the BARO statistical RCA method without revealing its final decision. BARO itself serves as a non-LLM reference. We evaluate 17 local models from seven families and 13 hosted models from OpenAI and Mistral, complementing accuracy with trajectory-level analyses of tool use, code execution, and model decisions. Our results show that agent performance cannot be attributed to model capability alone. How analytical work is allocated between the model and its harness is a design choice that should be evaluated when building and benchmarking agentic software-engineering systems.

## 내 메모
