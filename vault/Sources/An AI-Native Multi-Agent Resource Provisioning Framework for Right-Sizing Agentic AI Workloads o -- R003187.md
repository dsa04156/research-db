---
type: research-source
item_id: 3187
title: "An AI-Native Multi-Agent Resource Provisioning Framework for Right-Sizing Agentic AI Workloads on Kubernetes"
source: "arxiv"
published: "2026-12-05T07:21:53Z"
first_seen: "2026-12-09"
review_status: "pending"
canonical_key: "doi:10.48550/arxiv.2612.08643"
url: "https://arxiv.org/abs/2612.08643v1"
generated_by: codex-research-db
aliases:
  - "An AI-Native Multi-Agent Resource Provisioning Framework for Right-Sizing Agentic AI Workloads on Kubernetes"
topics:
  - "kubernetes"
  - "ai-agents"
---

# An AI-Native Multi-Agent Resource Provisioning Framework for Right-Sizing Agentic AI Workloads on Kubernetes

[원문 열기](https://arxiv.org/abs/2612.08643v1)

## 연결

- 주제: [[vault/Topics/Kubernetes]], [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-09|2026-12-09]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`5BJIFHZW`)
- 발행일: 2026-12-05T07:21:53Z
- 저자: Jinghua Wang, Asser Tantawi, Vishakha Ramani, Srinivasan Parthasarathy, Alaa S. Youssef, Chen Wang, Yue Zhu, Fabio Oliveira, Tamar Eilam, Jiaxi Li, Klara Nahrstedt, Deming Chen
- 식별자: `doi:10.48550/arxiv.2612.08643`

## 요약·초록

Agentic AI workloads for coding, math, and science are increasingly hosted as long-running pods on GPU-based Kubernetes (K8s) clusters, where a CPU- and DRAM-side harness holds the tools and the loop runtime, driving rounds that alternate tool execution with GPU-side LLM inference. Each job's footprint fluctuates between CPU-heavy tool phases and GPU-heavy LLM inference, and varies across prompts and runs. Because new tasks have no exact usage history to size from, users declare heavily inflated compute resource needs to be safe. The resulting over-provisioning wastes cluster energy and, under heavy cluster load, strands schedulable pods in the pending queue, lowering job completion throughput. We present KAIROS, a four-agent K8s plugin compatible with llm-d that addresses over-provisioning through vertical autoscaling: it right-sizes harness pods at creation before scheduling, predicts resource demand by reading the workload's source code, refines the estimates with live monitoring, and steers with LLM-driven agentic event graph search. Real-world experiments on a GPU cluster show that, against the best baseline on each metric, KAIROS saves 24.3% of total cluster energy at low load and 9.5% at high load, while improving job completion throughput by 1.16x and 2.19x. In a throughput-priority mode that keeps worker nodes in service instead of moving them to low-power states, KAIROS lifts job completion throughput to 2.58x while spending 24.5% more energy than the best baseline.

## 내 메모
