---
type: research-source
item_id: 3192
title: "Development of edge-computing-based intelligent service framework for smart IoT applications"
source: "openalex"
published: "2026-12-05"
first_seen: "2026-12-09"
review_status: "pending"
canonical_key: "doi:10.1007/s43926-026-00578-2"
url: "https://doi.org/10.1007/s43926-026-00578-2"
generated_by: codex-research-db
aliases:
  - "Development of edge-computing-based intelligent service framework for smart IoT applications"
topics:
  - "kubernetes"
---

# Development of edge-computing-based intelligent service framework for smart IoT applications

[원문 열기](https://doi.org/10.1007/s43926-026-00578-2)

## 연결

- 주제: [[vault/Topics/Kubernetes]]
- 최초 수집: [[vault/Daily/2026-12-09|2026-12-09]]
- 수집 채널: `openalex`
- 검토 상태: `pending`
- Zotero: created (`6NVZW34I`)
- 발행일: 2026-12-05
- 저자: Bao Nguyen-Van, Tuan Le-Anh, Quan Le-Trung
- 식별자: `doi:10.1007/s43926-026-00578-2`

## 요약·초록

Edge deployments of Artificial Intelligence of Things (AIoT) applications must keep latency and upstream bandwidth low and continue operating when the cloud is unreachable, yet their development is fragmented across separate tools for orchestration, model lifecycle, device firmware, and monitoring. We present an edge-computing-based intelligent service framework for smart IoT applications that generalizes our earlier camera-only framework to heterogeneous vision and time-series workloads on cloud–edge–device container orchestration. Beyond integrating established components, the framework contributes three cross-tier mechanisms, each formalized by an invariant and isolated by ablation: (M1) a unified artifact lifecycle channel that releases container images, models, and device firmware as one versioned tuple; (M2) a monitoring-governed two-lane model lifecycle, with sub-second online statistical refitting (Lane A) and drift-triggered neural retraining behind a validation gate, canary, and automatic rollback (Lane B); and (M3) an edge-autonomy contract (durable outbox, batched forwarding, idempotency key, bounded buffer) that yields exactly-once storage through cloud outages. On a testbed spanning edge-server, constrained-edge, and microcontroller-class hardware, driven by a 3.18-million-sample field dataset, on-edge inference reduced upstream bandwidth by 95.6−99.6%. The edge-autonomy contract lost no reading and stored no duplicate in all 94 runs with outages of up to 24 h, whereas removing its outbox or idempotency key caused total loss or up to 1,800 duplicates. Evaluated without selection leakage, the governed forecasting policy was never significantly worse than persistence on any of 12 channels. Lane B detected three induced camera drifts and, by drift-triggered fine-tuning, raised mAP50 on drifted data by +0.03 to +0.13, recovering at least 60% of the accuracy lost to drift. A deliberately corrupted model was rolled back in 9/9 runs. A hardened over-the-air update path rejected all 6,000 protocol-level firmware attack trials that the original path accepted, and two ESP32-S3 boards rejected all 360 on-device attack trials. In a three-node Raspberry Pi comparison, our K3s deployment had the lowest idle control-plane traffic, but, like KubeEdge in its default setup, it did not restart its workload after an edge reboot while the cloud was down (0 of 10 runs; OpenYurt: 10 of 10). All results carry 95% confidence intervals, and scripts, manifests, and raw data are released.

## 내 메모
