---
type: research-source
item_id: 3209
title: "An Energy Efficient Reconfigurable Edge AI Engine for Autonomous Imaging Satellites"
source: "arxiv"
published: "2026-12-06T06:05:36Z"
first_seen: "2026-12-09"
review_status: "pending"
canonical_key: "arxiv:2612.09430"
url: "https://arxiv.org/abs/2612.09430v1"
generated_by: codex-research-db
aliases:
  - "An Energy Efficient Reconfigurable Edge AI Engine for Autonomous Imaging Satellites"
topics:
  - "edge-computing"
---

# An Energy Efficient Reconfigurable Edge AI Engine for Autonomous Imaging Satellites

[원문 열기](https://arxiv.org/abs/2612.09430v1)

## 연결

- 주제: [[vault/Topics/Edge computing]]
- 최초 수집: [[vault/Daily/2026-12-09|2026-12-09]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`GXRXUKJI`)
- 발행일: 2026-12-06T06:05:36Z
- 저자: Hitesh B, Ankit Srivastava, Sheral Crescent Tissera, Bharadwaj Veeravalli, Rajesh C Panicker
- 식별자: `arxiv:2612.09430`

## 요약·초록

The proliferation of small satellites and mega-constellations is increasing demand for autonomous onboard computing that reduces reliance on ground control. AI at the edge enables imaging satellites to perform real-time tasks such as surveillance, environmental monitoring, and disaster response, but evolving workloads increase computational demands. FPGAs offer a useful balance of reconfigurability, low latency, and performance per watt. This makes them well suited to small satellites, where size, weight, power, and cost (SWaP-C) are tightly constrained. In conventional systems, a static design occupies the FPGA's Programmable Logic (PL). Updating an AI/ML model typically requires loading a complete bitstream, interrupting operation. Dynamic Partial Reconfiguration (DPR) addresses this by updating selected regions while the rest of the system continues running. This paper presents an energy-efficient reconfigurable edge compute engine based on two techniques: limiting the active PL region and pipelining tasks at the block level. Heterogeneous reconfigurable slots are defined on PL, and workloads such as Convolutional Neural Networks (CNNs) are divided into subtasks assigned to those slots. An Integer Linear Programming (ILP) solver maps subtasks to available slots, while pipelining consecutive tasks improves throughput. After each stage, intermediate results are stored in off-chip memory, and an slots are reconfigured. Execution continues until all subtasks are complete. The approach is evaluated using a MobileNetV1Lite network for marine vessel detection, trained on the MASATI-v2 dataset. On the Kria KV260, it achieves approximately 2.75x lower power consumption than a static implementation, with an 8% increase in inference time and an F1-score of 0.867. The results demonstrate a practical path toward scalable, power-efficient edge AI for autonomous satellite missions.

## 내 메모
