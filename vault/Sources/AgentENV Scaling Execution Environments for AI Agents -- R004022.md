---
type: research-source
item_id: 4022
title: "AgentENV: Scaling Execution Environments for AI Agents"
source: "arxiv"
published: "2026-12-21T16:59:35Z"
first_seen: "2026-12-23"
review_status: "pending"
canonical_key: "doi:10.48550/arxiv.2612.35218"
url: "https://arxiv.org/abs/2612.35218v1"
generated_by: codex-research-db
aliases:
  - "AgentENV: Scaling Execution Environments for AI Agents"
topics:
  - "ai-agents"
  - "cloud-infrastructure"
---

# AgentENV: Scaling Execution Environments for AI Agents

[원문 열기](https://arxiv.org/abs/2612.35218v1)

## 연결

- 주제: [[vault/Topics/AI agents]], [[vault/Topics/Cloud infrastructure]]
- 최초 수집: [[vault/Daily/2026-12-23|2026-12-23]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`D7S337T9`)
- 발행일: 2026-12-21T16:59:35Z
- 저자: Sixing Lin, Jinqi Hua, Zhengyan Guo, Jialiang Huang, Linzhi Zheng, Yongwei Wu, Yingdi Shan, Mingxing Zhang
- 식별자: `doi:10.48550/arxiv.2612.35218`

## 요약·초록

AI agents introduce a new class of cloud workloads that construct workflows at runtime, progressively modifying files, processes, and other environment state. Unlike conventional serverless workloads, agent environments must persist across operations with widely varying resource demands, forcing existing platforms to either retain underutilized resources or incur costly state transitions. Our characterization of production workloads from a deployment serving tens of millions of rollouts at Moonshot AI reveals that environment state evolves incrementally, is accessed sparsely, and persists far beyond active execution. These properties motivate state elasticity: decoupling logical environment state from physical resources used to run it. We present AgentENV, a microVM-based sandbox platform that realizes state elasticity through a unified incremental representation of disk and memory state. It preserves only modified state at each checkpoint, enables sandboxes to start and execute without downloading their entire disk and memory images upfront, and adapts physical resource allocation to workload demand. Together, these mechanisms enable fast stateful execution and high-density sandbox hosting. Compared with existing agent sandbox platforms, AgentENV accelerates concurrent snapshotting by up to 14.3$\times$ and remote restoration and subsequent execution by up to 9.16$\times$. End-to-end experiments with real agent trajectories demonstrate 8.2-42.0$\times$ higher peak rollout throughput under a fixed memory budget, matching Docker's throughput while providing microVM isolation. AgentENV has been deployed at scale at Moonshot AI, serving tens of millions of rollouts for the training of Kimi K3 and K3.1, with sub-second sandbox startup and over 6$\times$ memory overcommit in production.

## 내 메모
