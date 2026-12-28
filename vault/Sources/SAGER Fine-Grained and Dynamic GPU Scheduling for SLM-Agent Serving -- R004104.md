---
type: research-source
item_id: 4104
title: "SAGER: Fine-Grained and Dynamic GPU Scheduling for SLM-Agent Serving"
source: "arxiv"
published: "2026-12-22T07:58:21Z"
first_seen: "2026-12-24"
review_status: "pending"
canonical_key: "doi:10.48550/arxiv.2612.36498"
url: "https://arxiv.org/abs/2612.36498v1"
generated_by: codex-research-db
aliases:
  - "SAGER: Fine-Grained and Dynamic GPU Scheduling for SLM-Agent Serving"
topics:
  - "kubernetes"
---

# SAGER: Fine-Grained and Dynamic GPU Scheduling for SLM-Agent Serving

[원문 열기](https://arxiv.org/abs/2612.36498v1)

## 연결

- 주제: [[vault/Topics/Kubernetes]]
- 최초 수집: [[vault/Daily/2026-12-24|2026-12-24]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`ZMA3RHXU`)
- 발행일: 2026-12-22T07:58:21Z
- 저자: Hyejung Hwang, Jaeyoung Sim, Yuhsing Li, Ganghyun Kim, Chaerim Lim, Rathijit Sen, Jinkyu Jeong, Sangming Jung, Dongwook Kim, Takki Yu, Kwanghyun Park
- 식별자: `doi:10.48550/arxiv.2612.36498`

## 요약·초록

Small Language Model (SLM) agents execute complex tasks through sequences of language-model invocations whose computational requirements evolve throughout execution. As agent sessions progress from lightweight planning to long-context reasoning, GPU demand shifts accordingly, making static resource allocation increasingly inefficient. Existing serving systems are unable to respond to these runtime changes, resulting in resource imbalance, excessive waiting time, and degraded responsiveness. In this paper, we present SAGER, a fine-grained GPU resource scheduling framework that coordinates request scheduling and GPU resource provisioning for shared-GPU SLM-agent serving. By jointly determining invocation placement and GPU partition allocation, SAGER continuously aligns serving capacity with changing workload demand, reducing resource contention and improving responsiveness. We implement SAGER on Kubernetes using NVIDIA Multi-Instance GPU and evaluate it with state-of-the-art SLMs and agent workloads. SAGER achieves up to 44.9x lower per-invocation latency while consistently meeting latency objectives under dynamic workloads, outperforming static and coarse-grained baselines.

## 내 메모
