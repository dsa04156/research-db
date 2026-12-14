---
type: research-source
item_id: 3510
title: "Dynamic Task Offloading in Edge Computing Based on Dependency-Aware Reinforcement Learning"
source: "arxiv"
published: "2026-12-11T17:36:10Z"
first_seen: "2026-12-15"
review_status: "pending"
canonical_key: "doi:10.1109/tcc.2024.3381646"
url: "https://arxiv.org/abs/2612.18893v1"
generated_by: codex-research-db
aliases:
  - "Dynamic Task Offloading in Edge Computing Based on Dependency-Aware Reinforcement Learning"
topics:
  - "edge-computing"
---

# Dynamic Task Offloading in Edge Computing Based on Dependency-Aware Reinforcement Learning

[원문 열기](https://arxiv.org/abs/2612.18893v1)

## 연결

- 주제: [[vault/Topics/Edge computing]]
- 최초 수집: [[vault/Daily/2026-12-15|2026-12-15]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`WXBCP4GU`)
- 발행일: 2026-12-11T17:36:10Z
- 저자: Xiangchun Chen, Jiannong Cao, Yuvraj Sahni, Shan Jiang, Zhixuan Liang
- 식별자: `doi:10.1109/tcc.2024.3381646`

## 요약·초록

Collaborative edge computing (CEC) is an emerging computing paradigm in which edge nodes collaborate to perform tasks from end devices. Task offloading decides when and at which edge node tasks are executed. Most existing studies assume task profiles and network conditions are known in advance, which can hardly adapt to dynamic real-world computation environments. Some learning-based methods use online task offloading without considering task dependency and network flow scheduling, leading to underutilized resources and flow congestion. We study Online Dependent Task Offloading (ODTO) in CEC, jointly optimizing network flow scheduling to optimize quality of service by reducing task completion time and energy consumption. The challenge of ODTO lies in how to offload dependent tasks and schedule network flows in dynamic networks. We model ODTO as the Markov Decision Process (MDP) and propose an Asynchronous Deep Progressive Reinforcement Learning (ADPRL) approach that optimize offloading and bandwidth decisions. We design a novel dependency-aware reward mechanism to address task dependency and dynamic network. Extensive experiments on Alibaba cluster trace dataset and synthetic dataset indicate that our algorithm outperforms heuristic and learning-based methods in average task completion time and energy consumption.

## 내 메모
