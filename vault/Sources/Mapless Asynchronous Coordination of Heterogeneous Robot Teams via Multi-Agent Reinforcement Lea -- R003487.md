---
type: research-source
item_id: 3487
title: "Mapless Asynchronous Coordination of Heterogeneous Robot Teams via Multi-Agent Reinforcement Learning"
source: "arxiv"
published: "2026-12-10T23:05:36Z"
first_seen: "2026-12-15"
review_status: "pending"
canonical_key: "arxiv:2612.17761"
url: "https://arxiv.org/abs/2612.17761v1"
generated_by: codex-research-db
aliases:
  - "Mapless Asynchronous Coordination of Heterogeneous Robot Teams via Multi-Agent Reinforcement Learning"
topics:
  - "ai-agents"
---

# Mapless Asynchronous Coordination of Heterogeneous Robot Teams via Multi-Agent Reinforcement Learning

[원문 열기](https://arxiv.org/abs/2612.17761v1)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-15|2026-12-15]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`QZWT2BM5`)
- 발행일: 2026-12-10T23:05:36Z
- 저자: Milad Farjadnasab, Shahin Sirouspour
- 식별자: `arxiv:2612.17761`

## 요약·초록

Deploying heterogeneous multi-agent systems in dynamic, unknown environments poses significant coordination challenges, particularly when global state information is unavailable and communication is intermittent. Traditional map-based and synchronous coordination methods are inherently fragile in these settings, often failing when moving obstacles corrupt occupancy grids or variable task execution times disrupt step-by-step planning. To bridge this gap, we introduce the Memory-augmented Asynchronous Class-based Multi-Agent Transformer (MACMAT) framework, a decentralized architecture for mapless, target-driven navigation of heterogeneous robotic teams via multi-agent reinforcement learning (MARL). To balance sample efficiency with specialized behavior, MACMAT uses a hybrid parameter-sharing paradigm, pairing a shared neural network backbone for state estimation with class-specific action heads for heterogeneous decision-making. Agents achieve asynchronous coordination by learning to select high-level, temporally extended macro-actions (egocentric navigational waypoints) that advance the team objective. Within this framework, we investigate two primary MARL strategies: decentralized training, where agents act as independent learners optimizing local policies, and centralized training, which uses a transformer-based graph attention network to integrate peer state estimates. We also evaluate different memory architectures--Continuous-Time, Discrete-Time, and Mixed-Memory Recurrent Neural Networks (RNNs)--for handling the variable temporal gaps inherent in asynchronous execution. Evaluated in simulated search and rescue missions with severe communication loss, localization failures, and dynamic obstacles, our framework demonstrates high task reliability, temporal efficiency, and zero-shot adaptability to novel environment scales and team compositions.

## 내 메모
