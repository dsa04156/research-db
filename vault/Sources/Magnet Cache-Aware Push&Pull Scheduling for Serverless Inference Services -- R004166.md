---
type: research-source
item_id: 4166
title: "Magnet: Cache-Aware Push&Pull Scheduling for Serverless Inference Services"
source: "openalex"
published: "2026-12-23"
first_seen: "2026-12-28"
review_status: "pending"
canonical_key: "doi:10.48550/arxiv.2612.39965"
url: "https://arxiv.org/abs/2612.39965"
generated_by: codex-research-db
aliases:
  - "Magnet: Cache-Aware Push&Pull Scheduling for Serverless Inference Services"
topics:
  - "cloud-infrastructure"
---

# Magnet: Cache-Aware Push&Pull Scheduling for Serverless Inference Services

[원문 열기](https://arxiv.org/abs/2612.39965)

## 연결

- 주제: [[vault/Topics/Cloud infrastructure]]
- 최초 수집: [[vault/Daily/2026-12-28|2026-12-28]]
- 수집 채널: `openalex`
- 검토 상태: `pending`
- Zotero: created (`REC3X8AU`)
- 발행일: 2026-12-23
- 저자: Valerio Besozzi, Marcin Copik, Tiancheng Chen, Patrizio Dazzi, Marco Danelutto, Torsten Hoefler
- 식별자: `doi:10.48550/arxiv.2612.39965`

## 요약·초록

Serverless computing offers elastic scaling and resource efficiency, making it an attractive execution model for highly variable and bursty cloud applications. However, its rigid event-driven invocation model limits its viability for modern, complex, and compute-intensive applications that benefit from state-aware scheduling. To bridge this gap, we present Magnet, a novel scheduling framework built on workload-agnostic primitives. Magnet introduces a hybrid push&pull scheduling model to maximize continuous resource utilization, alongside a pluggable cache-affinity routing abstraction that enables fine-grained, state-aware request routing. Because these primitives are workload-agnostic, they can be applied to diverse applications. We first specialize Magnet for Large Language Model (LLM) inference, a highly demanding use case that exposes the scheduling limitations and cache inefficiencies of standard Function-as-a-Service (FaaS) platforms. We further demonstrate its generality by evaluating Magnet on two additional stateful workloads. Our evaluation demonstrates that Magnet reduces time-to-first-token by up to 26.55% over a specialized LLM router, cuts end-to-end latency by 91.5% at 100 req/s over push-only invocation in a serverless coordination service, and improves cache-hit ratio by 1.6-2.7x in a social network microservice, all while preserving standard FaaS semantics.

## 내 메모
