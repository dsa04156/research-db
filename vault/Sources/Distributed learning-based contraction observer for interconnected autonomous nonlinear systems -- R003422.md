---
type: research-source
item_id: 3422
title: "Distributed learning-based contraction observer for interconnected autonomous nonlinear systems"
source: "arxiv"
published: "2026-12-10T14:29:08Z"
first_seen: "2026-12-14"
review_status: "pending"
canonical_key: "arxiv:2612.16833"
url: "https://arxiv.org/abs/2612.16833v1"
generated_by: codex-research-db
aliases:
  - "Distributed learning-based contraction observer for interconnected autonomous nonlinear systems"
topics:
  - "ai-agents"
---

# Distributed learning-based contraction observer for interconnected autonomous nonlinear systems

[원문 열기](https://arxiv.org/abs/2612.16833v1)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-14|2026-12-14]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`AUW8Z2CR`)
- 발행일: 2026-12-10T14:29:08Z
- 저자: Yasmine Marani, Karl Henrik Johansson
- 식별자: `arxiv:2612.16833`

## 요약·초록

The challenges of nonlinear observer design carry over to the distributed setting, with additional layers of complexity. In both multi-agent systems and systems with distributed sensing, recovering the entire state of the system from local measurements is often infeasible due to lack of observability. In the present paper, we propose a novel distributed observer for interconnected nonlinear systems, in which each local observer combines a nonlinear correction term, driven by its local measurements, with a linear coupling term combining information exchanged from neighboring nodes. The correction terms are designed using a contraction condition at each node, which requires only local data, together with a small-gain-type condition on the interconnections. We show that, under these conditions, the observer achieves exponential omniscience, i.e., every node reconstructs the entire state at an exponential rate, provided that the coupling gain exceeds an explicit threshold. A physics-informed neural network (PINN) is used to learn the observers' correction terms and the associated contraction metrics. Numerical examples on a power grid and a network of Genesio-Tesi chaotic systems illustrate the effectiveness of the proposed observer, including a comparison with a distributed high-gain observer.

## 내 메모
