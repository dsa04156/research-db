---
type: research-source
item_id: 3720
title: "A Multi-Node Performance Evaluation of Shared Edge AI Inference"
source: "kurate"
published: "2026-12-15T13:20:02Z"
first_seen: "2026-12-17"
review_status: "pending"
canonical_key: "arxiv:2612.24451"
url: "http://arxiv.org/abs/2612.24451v1"
generated_by: codex-research-db
aliases:
  - "A Multi-Node Performance Evaluation of Shared Edge AI Inference"
topics:
  - "edge-computing"
---

# A Multi-Node Performance Evaluation of Shared Edge AI Inference

[원문 열기](http://arxiv.org/abs/2612.24451v1)

## 연결

- 주제: [[vault/Topics/Edge computing]]
- 최초 수집: [[vault/Daily/2026-12-17|2026-12-17]]
- 수집 채널: `kurate`
- 검토 상태: `pending`
- Zotero: created (`3IA4DHNC`)
- 발행일: 2026-12-15T13:20:02Z
- 저자: Raphael Walcher, Dragi Kimovski, Kurt Horvath
- 식별자: `arxiv:2612.24451`

## 요약·초록

Edge-based Artificial Intelligence (AI) enables latency-sensitive applications by moving inference closer to data sources. While previous studies have demonstrated the feasibility of inference offloading for individual edge devices, the scalability of shared inference resources under concurrent workloads remains insufficiently understood. This paper experimentally evaluates a multi-node Edge AI architecture in which three roadside units (RSUs) concurrently offload object detection sharing a Zone Processor (ZP) connected through Wi-Fi 6E. A comprehensive experimental campaign comprising 648 parameter configurations investigates the impact of AI model complexity, capture frame rate, image encoding, and multi-node contention on throughput, latency, and system scalability. The results demonstrate that inference offloading consistently outperforms local execution on resource-constrained RSUs, reducing end-to-end latency by up to two seconds for computationally demanding models. Throughput analysis further reveals model-dependent computational saturation limits of approximately 18 FPS, 9 FPS, and 3 FPS aggregate throughput for YOLOv5n, YOLOv5s, and YOLOv5m, respectively. Latency component analysis shows that inference execution and the resulting queue waiting account for more than 95% of the end-to-end latency, whereas transmission contributes only a small and nearly constant fraction. These findings establish model complexity and shared inference capacity, rather than communication latency, as the dominant factors governing the performance and scalability of shared Edge AI deployments.

## 내 메모
