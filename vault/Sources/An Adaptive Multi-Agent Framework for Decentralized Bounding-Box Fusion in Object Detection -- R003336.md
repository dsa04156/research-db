---
type: research-source
item_id: 3336
title: "An Adaptive Multi-Agent Framework for Decentralized Bounding-Box Fusion in Object Detection"
source: "arxiv"
published: "2026-12-09T18:25:44Z"
first_seen: "2026-12-11"
review_status: "pending"
canonical_key: "arxiv:2612.15425"
url: "https://arxiv.org/abs/2612.15425v1"
generated_by: codex-research-db
aliases:
  - "An Adaptive Multi-Agent Framework for Decentralized Bounding-Box Fusion in Object Detection"
topics:
  - "ai-agents"
---

# An Adaptive Multi-Agent Framework for Decentralized Bounding-Box Fusion in Object Detection

[원문 열기](https://arxiv.org/abs/2612.15425v1)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-11|2026-12-11]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`ZM6NIUDR`)
- 발행일: 2026-12-09T18:25:44Z
- 저자: Alaa Daoud, Hiba Alqasir, Corentin Bunel, Maxime Gueriau
- 식별자: `arxiv:2612.15425`

## 요약·초록

Object detection is a fundamental task in computer vision, with applications in autonomous driving, surveillance, and other perception-based systems. Object detectors generate numerous bounding box proposals, necessitating filtering techniques to optimize classical metrics such as precision and recall. Traditional methods utilize Non-Maximum Suppression (NMS) to filter out the less accurate proposals, while others such as Weighted Boxes Fusion (WBF), employ static confidence-weighted averaging to fuse bounding boxes of certain similarity. This work introduces an adaptive multi-agent framework for bounding-box fusion that reformulates the fusion process as a decentralized coordination problem. Within the proposed framework, each bounding box is represented by an autonomous agent that interacts with neighbouring agents through configurable coordination mechanisms. The framework supports multiple interaction models, including decentralized weighted fusion, auction-based competition, adaptive multi-round negotiation, and incremental fusion, providing a unified environment for investigating different coordination behaviours. The framework is evaluated on the COCO validation benchmark using twenty-one heterogeneous object detector outputs and the standard COCO evaluation protocol. Experimental results show that the decentralized implementation reproduces the performance of the original WBF algorithm while enabling alternative coordination strategies with different precision-recall and computational trade-offs. Additional experiments analyse the influence of cooperation, negotiation parameters, execution time, and statistical stability through bootstrap evaluation. This work demonstrates the feasibility of applying Multi-Agent Systems to bounding-box fusion and provides a modular, reproducible experimental framework for studying decentralized coordination mechanisms in object detection.

## 내 메모
