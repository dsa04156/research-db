---
type: research-source
item_id: 3186
title: "SandWeaver: A Workload-aware Sandbox Service for Post-training Coding Agents"
source: "arxiv"
published: "2026-12-07T14:54:33Z"
first_seen: "2026-12-09"
review_status: "pending"
canonical_key: "doi:10.48550/arxiv.2612.11230"
url: "https://arxiv.org/abs/2612.11230v1"
generated_by: codex-research-db
aliases:
  - "SandWeaver: A Workload-aware Sandbox Service for Post-training Coding Agents"
topics:
  - "kubernetes"
---

# SandWeaver: A Workload-aware Sandbox Service for Post-training Coding Agents

[원문 열기](https://arxiv.org/abs/2612.11230v1)

## 연결

- 주제: [[vault/Topics/Kubernetes]]
- 최초 수집: [[vault/Daily/2026-12-09|2026-12-09]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`F6I4G66K`)
- 발행일: 2026-12-07T14:54:33Z
- 저자: Xiaozhe Yao, Saurav Banka, Richard Windesheim, Cedric Renggli, Shivaram Venkataraman, Ana Klimovic
- 식별자: `doi:10.48550/arxiv.2612.11230`

## 요약·초록

Post-training coding agents using reinforcement learning with verifiable rewards (RLVR) relies on CPU sandboxes to execute agent commands and verify solutions. At scale, provisioning these sandboxes is critical to training efficiency: insufficient CPU and memory capacity stalls expensive GPU-based model execution, while overprovisioning wastes resources. Existing sandbox systems rely on manual configuration or general-purpose resource management that does not account for the dynamic demands of RLVR workloads. We characterize RLVR coding workloads and identify a key scheduling opportunity: each rollout alternates between LLM inference and latency-sensitive interactive commands, followed by resource-intensive verification tasks that can be executed independently and deferred until their rewards are needed for training. We present SandWeaver, a workload-aware sandbox service that exploits this distinction by decoupling interactive execution from verification, prioritizing latency-sensitive commands, and dynamically adapting sandbox resource allocation and CPU capacity to rollout demand. On live asynchronous SWE-bench Pro rollouts, SandWeaver improves end-to-end throughput per dollar by 34\% over AgentEnv and 78\% over Kubernetes with Vertical Pod Scaling (VPA).

## 내 메모
