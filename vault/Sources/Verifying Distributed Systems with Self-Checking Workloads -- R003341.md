---
type: research-source
item_id: 3341
title: "Verifying Distributed Systems with Self-Checking Workloads"
source: "arxiv"
published: "2026-12-09T16:37:49Z"
first_seen: "2026-12-11"
review_status: "pending"
canonical_key: "arxiv:2612.15270"
url: "https://arxiv.org/abs/2612.15270v1"
generated_by: codex-research-db
aliases:
  - "Verifying Distributed Systems with Self-Checking Workloads"
topics:
  - "cloud-infrastructure"
  - "ai-agents"
---

# Verifying Distributed Systems with Self-Checking Workloads

[원문 열기](https://arxiv.org/abs/2612.15270v1)

## 연결

- 주제: [[vault/Topics/Cloud infrastructure]], [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-11|2026-12-11]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`8SWZMFPI`)
- 발행일: 2026-12-09T16:37:49Z
- 저자: Upamanyu Sharma, Joseph Tassarotti, M. Frans Kaashoek, Nickolai Zeldovich
- 식별자: `arxiv:2612.15270`

## 요약·초록

Formal verification can establish the correctness of a distributed system across all executions, including concurrency, crashes, and network failures. While modern LLMs can write formal proofs with little human effort, formulating the right top-level theorems for complex systems remains challenging. We propose formulating correctness theorems for distributed systems using self-checking workloads (SCWs): executable programs that drive a system with client operations and assert end-to-end correctness properties, such as linearizability, on the results. Unlike traditional formal specifications, SCWs are as easy to write and understand as end-to-end tests, yet proving that an SCW never fails guarantees correctness across all concurrent interleavings, crashes, and network failures. Holt is our framework for using AI agents to automatically construct machine-checked proofs of SCW safety for Go distributed systems. Using Holt, we verified correctness properties for nine open-source production and research systems, including linearizability of etcd's production Raft library. Proving these theorems required several code changes to the systems, some of which have since been adopted by their developers.

## 내 메모
