---
type: research-source
item_id: 4004
title: "CloudOpsBench: Evaluating AI Agents on Real-World Cloud Operations Tasks"
source: "arxiv"
published: "2026-12-21T17:32:37Z"
first_seen: "2026-12-23"
review_status: "pending"
canonical_key: "arxiv:2612.35297"
url: "https://arxiv.org/abs/2612.35297v1"
generated_by: codex-research-db
aliases:
  - "CloudOpsBench: Evaluating AI Agents on Real-World Cloud Operations Tasks"
topics:
  - "ai-agents"
  - "self-evolving-harness"
---

# CloudOpsBench: Evaluating AI Agents on Real-World Cloud Operations Tasks

[원문 열기](https://arxiv.org/abs/2612.35297v1)

## 연결

- 주제: [[vault/Topics/AI agents]], [[vault/Topics/Self-evolving harness]]
- 최초 수집: [[vault/Daily/2026-12-23|2026-12-23]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`5S2IMVUV`)
- 발행일: 2026-12-21T17:32:37Z
- 저자: Quinn Burke, Antonio Mejia, Ang Chen, Deepak Bhaskaran, Yinfang Chen, Joey Dodds, Hui Guan, Xiaowei Li, Amber Liu, Xiang Liu, Jingjia Peng, Jayanth Srinivasa, Luyi Xing, Tianyin Xu, Daniel Yue Zhang
- 식별자: `arxiv:2612.35297`

## 요약·초록

AI agents excel at programming tasks, but whether they can perform DevOps engineering, a coding-adjacent task, remains unclear. We present CloudOpsBench, a benchmark of 45 cloud operations tasks ranging from decommissioning projects, securing access, migrating services, configuring resources and monitoring, to repairing failures. Each attempt runs against a high-fidelity AWS emulator and is programmatically graded on the final state of the environment, action safety, and cost. Our findings show that even the best agents are not yet capable DevOps engineers. Across ten models and six agent harnesses, the best configuration passes 61% of its attempts, most pass fewer than half, and 18% of the attempts that pass take an unsafe action. Of the failed attempts, at most 1.8% arose from missing knowledge of a service, while 84% surveyed only part of the environment and 95% claimed the task was complete, yet only 9% ran a final check that could have revealed the failure. Thus, the gap lies not in what agents know about the cloud, but in how they discover the environment and verify their work. We discuss the implications of this benchmark and release it in open source.

## 내 메모
