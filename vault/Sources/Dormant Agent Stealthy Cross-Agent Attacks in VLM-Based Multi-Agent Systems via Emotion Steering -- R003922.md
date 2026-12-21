---
type: research-source
item_id: 3922
title: "Dormant Agent: Stealthy Cross-Agent Attacks in VLM-Based Multi-Agent Systems via Emotion Steering"
source: "arxiv"
published: "2026-12-18T12:11:46Z"
first_seen: "2026-12-22"
review_status: "pending"
canonical_key: "arxiv:2612.30602"
url: "https://arxiv.org/abs/2612.30602v1"
generated_by: codex-research-db
aliases:
  - "Dormant Agent: Stealthy Cross-Agent Attacks in VLM-Based Multi-Agent Systems via Emotion Steering"
topics:
  - "ai-agents"
---

# Dormant Agent: Stealthy Cross-Agent Attacks in VLM-Based Multi-Agent Systems via Emotion Steering

[원문 열기](https://arxiv.org/abs/2612.30602v1)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-22|2026-12-22]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`UPFJDZM7`)
- 발행일: 2026-12-18T12:11:46Z
- 저자: Junhui Wang, Hangtao Zhang, Xianlong Wang, Wen Wen, Yuwei Li, Xinyu Zeng, Li Zeng, Saiqin Long
- 식별자: `arxiv:2612.30602`

## 요약·초록

Vision-language-model (VLM)-based multi-agent systems let a user interact with a client-side interface, behind which specialized agents coordinate through inter-agent communication. We show that this convenience comes at a price: an attacker who knows of, or plants, an unmodified downstream agent in the system (without malicious fine-tuning), which we call a Dormant Agent, can cause it to exhibit a prescribed behavior. However, doing so effectively and stealthily faces two challenges. First, the attacker cannot directly construct or modify messages delivered to the Dormant Agent, and controls nothing but the image fed to the client-side interface. Second, even if the upstream agent could be made to relay an activation signal, inter-agent messages are inspected, and explicit triggers or malicious instructions would stand out as anomalies. We therefore seek a signal that travels covertly and reliably, and propose Emotion-Steering Visual Attack, which manipulates only the upstream image to steer the VLM toward a target emotional expression mode, inducing natural and task-consistent messages that carry the covert emotional signal. We further instantiate a Dormant Agent by merely planting a crafted item in its knowledge base. The item lies dormant under ordinary communication and is retrieved only when the incoming message carries the emotional signal, upon which it drives the agent to attacker-specified outputs. Experiments across multiple VLMs and multimodal datasets show attack success rates of up to 67% while maintaining high dormancy on benign inputs. Our results expose an overlooked cross-agent vulnerability and call for defenses that reason about agents in composition, not in isolation.

## 내 메모
