---
type: research-source
item_id: 3500
title: "STLT: A Novel System for Energy-Aware Distributed Inference in the Edge-Cloud-Space Continuum"
source: "openalex"
published: "2026-12-13"
first_seen: "2026-12-15"
review_status: "pending"
canonical_key: "doi:10.1145/3801927.3858632"
url: "https://doi.org/10.1145/3801927.3858632"
generated_by: codex-research-db
aliases:
  - "STLT: A Novel System for Energy-Aware Distributed Inference in the Edge-Cloud-Space Continuum"
topics:
  - "edge-computing"
---

# STLT: A Novel System for Energy-Aware Distributed Inference in the Edge-Cloud-Space Continuum

[원문 열기](https://doi.org/10.1145/3801927.3858632)

## 연결

- 주제: [[vault/Topics/Edge computing]]
- 최초 수집: [[vault/Daily/2026-12-15|2026-12-15]]
- 수집 채널: `openalex`
- 검토 상태: `pending`
- Zotero: created (`GE53T7P2`)
- 발행일: 2026-12-13
- 저자: Andrija Stanisic, Miloš Gravara, Juan Luis Herrera, Stefan Nastić
- 식별자: `doi:10.1145/3801927.3858632`

## 요약·초록

Low Earth Orbit satellites are pivotal for Earth observation tasks such as wildfire detection, capturing imagery for analysis by Deep Neural Networks (DNNs). On-board analysis reduces downlink volume, but severe energy constraints force a trade-off between computation and data transmission. Splitting the DNN between satellite and ground turns this balance into a design choice, where the split point determines combined computation and downlink energy. Existing approaches typically rely on static split-point decisions that fail to account for dynamic space conditions, or on complex algorithms, historical data, or prediction models that introduce significant overhead. To address these shortcomings, we present STLT, a two-stage system for energy-aware distributed inference between LEO satellites and a ground station. First, an offline analyzer characterizes the DNN architecture to identify a set of favorable split points, consequently reducing the search space. Second, an on-board algorithm performs lightweight energy-aware split selection, dynamically choosing from this pre-computed set based on the current state of the environment. We evaluate STLT on a real-world satellite telemetry dataset, showing that it reduces the split-candidate search space by 30.7% on average, lowers decision latency by 25.1% and energy by 27.5% on average, and delivers up to 20.1% more inference tasks than a state-of-the-art satellite-ground co-inference baseline while consuming 8.8% less energy overall.

## 내 메모
