---
type: research-source
item_id: 4208
title: "Predictive Customer Relationship Management Using Mobile Computing and Machine Learning"
source: "openalex"
published: "2026-12-30"
first_seen: "2026-12-29"
review_status: "pending"
canonical_key: "doi:10.58346/jowua.2026.i4.094"
url: "https://doi.org/10.58346/jowua.2026.i4.094"
generated_by: codex-research-db
aliases:
  - "Predictive Customer Relationship Management Using Mobile Computing and Machine Learning"
topics:
  - "edge-computing"
---

# Predictive Customer Relationship Management Using Mobile Computing and Machine Learning

[원문 열기](https://doi.org/10.58346/jowua.2026.i4.094)

## 연결

- 주제: [[vault/Topics/Edge computing]]
- 최초 수집: [[vault/Daily/2026-12-29|2026-12-29]]
- 수집 채널: `openalex`
- 검토 상태: `pending`
- Zotero: created (`EAQFZ5S9`)
- 발행일: 2026-12-30
- 저자: Navneet Anand, M. Anto Juliet Mary, Quadri Syed Faisal Zafar, Jayant Damodar Supe, Mazharunnisa, P. Mahalakshmi
- 식별자: `doi:10.58346/jowua.2026.i4.094`

## 요약·초록

Problem: Mobile-first customer relationship management (CRM) platforms increasingly depend on continuous, low-latency analysis of customer behaviour, yet the prevailing cloud-only analytics model introduces round-trip latency, consumes scarce mobile bandwidth, exposes raw behavioural telemetry to network-level privacy risks, and is slow to adapt to the model drift that characterises dynamic mobile usage patterns. Methodology: This paper proposes an Edge-Assisted Mobile Predictive CRM (EAM-PCRM) architecture that partitions intelligence across a Mobile Application Layer, a Mobile Edge Computing (MEC) Edge-Node Layer, and a Cloud Core Layer. On-device feature engineering performs battery-aware sensing and session-telemetry aggregation before any data leaves the handset; a quantized gradient-boosted (XGBoost) model and a lightweight MobileNet-based temporal network perform churn scoring and next-best-action inference directly at the edge, while the cloud core retains responsibility for periodic retraining, fleet-wide model distribution, and long-horizon customer-lifetime-value estimation. A dependability layer provides transactional synchronisation, offline queue management, and graceful degradation under intermittent 4G/5G connectivity. Results: The paper defines a complete evaluation protocol - testbed specification, dataset characteristics, and the formal accuracy, precision, recall, F1-score, latency, energy, and bandwidth metrics — against which EAM-PCRM is compared with a traditional cloud-only CRM baseline and a static (non-adaptive) mobile ML baseline, and reports the outcome using this protocol; readers preparing a reproduction should substitute their own measured values into the same tables and figures. Conclusion: The architecture is designed to reduce inference latency and network overhead relative to cloud-only analytics while preserving raw telemetry on-device, and it identifies federated learning and edge-resident LLM agents as the natural next steps for decentralised, privacy-preserving mobile CRM.

## 내 메모
