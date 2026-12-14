---
type: research-source
item_id: 3527
title: "Zero-Shot Multi-Agent Graph Reinforcement Learning for Distributed Active Voltage Control"
source: "kurate"
published: "2026-12-10T06:57:36Z"
first_seen: "2026-12-15"
review_status: "pending"
canonical_key: "arxiv:2612.16236"
url: "http://arxiv.org/abs/2612.16236v1"
generated_by: codex-research-db
aliases:
  - "Zero-Shot Multi-Agent Graph Reinforcement Learning for Distributed Active Voltage Control"
topics:
  - "ai-agents"
---

# Zero-Shot Multi-Agent Graph Reinforcement Learning for Distributed Active Voltage Control

[원문 열기](http://arxiv.org/abs/2612.16236v1)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-15|2026-12-15]]
- 수집 채널: `kurate`
- 검토 상태: `pending`
- Zotero: created (`5P6PTPBV`)
- 발행일: 2026-12-10T06:57:36Z
- 저자: Chijioke Eze, Antonello Monti
- 식별자: `arxiv:2612.16236`

## 요약·초록

Multi-agent reinforcement learning (MARL) has emerged as a promising approach to active voltage control in distribution networks, with controllable devices (e.g. photovoltaic inverters) treated as agents that keep voltages within limits. However, existing distributed policies are trained and evaluated on one network, so each new network needs its own simulator and training. A graph policy that observes only an agent's control zone could avoid this through zero-shot transfer, since it runs on any network. Yet running on a network does not mean controlling it. Through controlled experiments, we trace transfer failures not to the networks' structure but to quantities whose scale differs between them: the observations, the action range, and the loading relative to inverter capacity. To address these failures, we propose ZeMAG, an inductive graph policy that observes each zone relative to its own references and acts at its training action range. For transfers with excessive commands, which heavier loading can cause, we add a model-free self-calibrating action gain that scales commands down using online voltage feedback and improves every such transfer in our experiments. We evaluate ZeMAG on the 33-, 141-, and 322-bus networks, with 6 to 38 agents. It matches or exceeds state-of-the-art MARL methods on its training network and transfers zero-shot in all six directions. In both directions between the 141- and 322-bus networks, the transferred policy regulates voltage as well as or better than every baseline trained on the target network.

## 내 메모
