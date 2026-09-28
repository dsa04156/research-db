---
type: research-source
item_id: 3132
title: "Edge AI on Constrained Devices for Binary Sleep-Wake Classification in Dynamic Environments"
source: "kurate"
published: "2026-09-24T07:36:20Z"
first_seen: "2026-09-28"
review_status: "pending"
canonical_key: "arxiv:2609.29163"
url: "http://arxiv.org/abs/2609.29163v1"
generated_by: codex-research-db
aliases:
  - "Edge AI on Constrained Devices for Binary Sleep-Wake Classification in Dynamic Environments"
topics:
  - "edge-computing"
---

# Edge AI on Constrained Devices for Binary Sleep-Wake Classification in Dynamic Environments

[원문 열기](http://arxiv.org/abs/2609.29163v1)

## 연결

- 주제: [[vault/Topics/Edge computing]]
- 최초 수집: [[vault/Daily/2026-09-28|2026-09-28]]
- 수집 채널: `kurate`
- 검토 상태: `pending`
- Zotero: created (`JPE4CFW4`)
- 발행일: 2026-09-24T07:36:20Z
- 저자: Stefan Reitmann, Lena Oden
- 식별자: `arxiv:2609.29163`

## 요약·초록

This paper presents an Edge AI-based system for detecting sleep and wake states in non-stationary mobile environments using resource-constrained embedded hardware. Conventional approaches relying on accelerometer-based activity metrics are highly susceptible to motion and vibration artifacts and are limited by strict compute and energy budgets of wearable and IoT devices. To address these challenges, a multimodal pipeline is designed and implemented on an ESP32-S3 microcontroller. The system combines inertial sensing for head movement analysis and visual pose classification. A dual-core architecture with FreeRTOS enables parallel execution of real-time data acquisition and on-device inference. Sleep detection follows a two-stage strategy: low-movement detection over a temporal window, followed by visual validation of poses. Experimental results show accuracies of 96.5% for motion-based detection and 89% for pose classification, yielding robust binary sleep-wake classification. Field tests confirmed feasibility in representative mobile scenarios. The results demonstrate that privacy-preserving, local sleep detection is achievable on edge hardware through careful co-design, while highlighting limitations in sensing intrusiveness, dataset scale, and system integration.

## 내 메모


