---
type: research-source
item_id: 3293
title: "Substrate-Portable Execution for Production LLM Workflows"
source: "openalex"
published: "2026-12-08"
first_seen: "2026-12-10"
review_status: "pending"
canonical_key: "doi:10.1145/3801920.3861029"
url: "https://doi.org/10.1145/3801920.3861029"
generated_by: codex-research-db
aliases:
  - "Substrate-Portable Execution for Production LLM Workflows"
topics:
  - "ai-agents"
---

# Substrate-Portable Execution for Production LLM Workflows

[원문 열기](https://doi.org/10.1145/3801920.3861029)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-10|2026-12-10]]
- 수집 채널: `openalex`
- 검토 상태: `pending`
- Zotero: created (`RNEWBNIH`)
- 발행일: 2026-12-08
- 저자: Tarun Gopinath, Atul Kulkarni, Vijay Rajakumar, Shrikar Katti, Parthasarathy Govindarajen
- 식별자: `doi:10.1145/3801920.3861029`

## 요약·초록

Production LLM agents often run the same logic—including tool-calling loops, retrieval chains, and compositional workflows—in several operational modes. However, execution semantics are usually coupled to one runtime. We encountered this portability problem in Rufus, a conversational AI assistant that integrates a large catalog of tool endpoints and serves millions of Amazon customers [6]. Systems such as Rufus use real-time serving, asynchronous background execution, and high-volume offline batch execution, each with different service-level objectives. Reusing orchestration designed for streaming can force asynchronous and batch workloads into a blocking execution model and prevent access to batch inference APIs. We present a binding-adaptive agent execution platform that separates workflow definition from execution substrate. Developers express a workflow once as a typed dataflow graph that can be bound to Local, AWS SWF [3], or Apache Flink [18] execution. A key design is the first-class inference abstraction, which allows each binding to use the inference mechanism best suited to its operational profile. We evaluate streaming inference with the Local binding, synchronous inference within SWF's asynchronous durable workflow, and batch inference with the Flink binding—the configurations in which these inference mechanisms provide the most practical value. We evaluate five orchestration patterns covering single inference, iteration, routing, composition, and parallel multi-agent execution. For the tested workloads, we find no detectable systematic output-quality preference among bindings. Our experience also identifies the portability boundary: latency, time-dependent tool results, and recovery behavior remain substrate-specific.

## 내 메모
