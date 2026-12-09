---
type: research-source
item_id: 3260
title: "PalmEV: Edge AI for Confined-Space Navigation on a Palm-Sized Drone Using Monocular Embedded Event-Based Vision"
source: "kurate"
published: "2026-12-03T08:02:14Z"
first_seen: "2026-12-09"
review_status: "pending"
canonical_key: "arxiv:2612.05193"
url: "http://arxiv.org/abs/2612.05193v1"
generated_by: codex-research-db
aliases:
  - "PalmEV: Edge AI for Confined-Space Navigation on a Palm-Sized Drone Using Monocular Embedded Event-Based Vision"
topics:
  - "edge-computing"
---

# PalmEV: Edge AI for Confined-Space Navigation on a Palm-Sized Drone Using Monocular Embedded Event-Based Vision

[원문 열기](http://arxiv.org/abs/2612.05193v1)

## 연결

- 주제: [[vault/Topics/Edge computing]]
- 최초 수집: [[vault/Daily/2026-12-09|2026-12-09]]
- 수집 채널: `kurate`
- 검토 상태: `pending`
- Zotero: created (`U69XMS7G`)
- 발행일: 2026-12-03T08:02:14Z
- 저자: Zhitao Yu, Ebrahim Aleem, Aiqi Hu, Varun Iyer, Shouei Tong, Xin Zhou, Sriram Kodey, Sawyer Fuller
- 식별자: `arxiv:2612.05193`

## 요약·초록

Autonomous navigation for insect-scale aerial robots requires visual perception and control under extreme size, speed, weight, and power (SSWaP) constraints. Motivated by these requirements, we present an event-based visual navigation system operating fully autonomously on a palm-sized quadrotor drone. The system combines a monocular event camera (Prophesee GENX320) with a microcontroller board equipped with a neural processing unit (OpenMV Cam N6). We trained an encoder-decoder network to estimate depth from ternary event masks; a simple steering controller aims in the direction of greater depth, relying on the quadrotor's onboard flight controller to maintain stable forward flight. Hardware-oriented architecture modifications and optimized event preprocessing enable operation at approximately 10 Hz fully onboard. In corridor navigation tasks with checkerboard-patterned walls, we obtained 100% success in turns of both directions ranging from 45 to 135 degrees, with initial heading offsets of up to 60 degrees. Architectural comparisons characterize the trade-off between depth accuracy and inference latency. The complete palm-sized event vision (PalmEV) system weighs 56.9 g, more than an order of magnitude less than any previous drone equipped with an event camera. The resource-constrained visual navigation demonstrated here is a step toward even more limited implementations at insect scale.

## 내 메모
