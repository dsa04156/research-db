---
type: research-source
item_id: 4426
title: "Two-Tier Video Model Releases (MAGI-2.5 vs. 482B Open-Weight MAGI-2) and Serverless API Economics: Break-Even GPU Audit, Licensing Boundaries, and Routing Frontier (2026)"
source: "openalex"
published: "2026-12-29"
first_seen: "2027-01-01"
review_status: "pending"
canonical_key: "doi:10.5281/zenodo.25748789"
url: "https://doi.org/10.5281/zenodo.25748789"
generated_by: codex-research-db
aliases:
  - "Two-Tier Video Model Releases (MAGI-2.5 vs. 482B Open-Weight MAGI-2) and Serverless API Economics: Break-Even GPU Audit, Licensing Boundaries, and Routing Frontier (2026)"
topics:
  - "cloud-infrastructure"
---

# Two-Tier Video Model Releases (MAGI-2.5 vs. 482B Open-Weight MAGI-2) and Serverless API Economics: Break-Even GPU Audit, Licensing Boundaries, and Routing Frontier (2026)

[원문 열기](https://doi.org/10.5281/zenodo.25748789)

## 연결

- 주제: [[vault/Topics/Cloud infrastructure]]
- 최초 수집: [[vault/Daily/2027-01-01|2027-01-01]]
- 수집 채널: `openalex`
- 검토 상태: `pending`
- Zotero: created (`GACM2KJA`)
- 발행일: 2026-12-29
- 저자: Eric Kang
- 식별자: `doi:10.5281/zenodo.25748789`

## 요약·초록

On 28 December 2026, Sand AI executed a two-tier release bifurcation in frontier audio-video generation: releasing full 482.26B-parameter (26.72B active) open weights for the base tier sand-ai/MAGI-2 (1,024.8 GB across five components, capped at 720p under a non-commercial community license) while simultaneously unveiling the upgraded 1080p successor MAGI-2.5 exclusively as a closed-weight hosted commercial tier (ranked #4 on Higgsfield Video Arena at 981 vs. MAGI-2 #6 at 945; Coming Soon on BeatAPI with no published tariff). Using 27 live public eight-GPU cloud quotes across RunPod, Lambda, Nebius, AWS EC2, and CoreWeave, first-party vLLM-Omni serving latency benchmarks across 5 GPU classes, and 41 standardized video API quotes across 19 models and 6 providers, we derive closed-form break-even volumes under 24/7 resident and elastic cold-start deployment. Across all 20 public on-demand eight-GPU nodes, zero configurations undercut the USD 0.080/s commercial 1080p MAGI-2 bridge list tariff (BeatAPI and Higgsfield Open standard list; Higgsfield also offered a time-limited USD 0.040/s 50%-off launch promotion) at realistic production utilizations (u <= 85%). Even at 100% continuous theoretical saturation on 720p non-commercial weights, 19 of 20 on-demand nodes exceed USD 0.080/s (e.g., USD 0.1075/s on Lambda 8x B200, USD 0.1250/s on RunPod 8x H100, USD 0.1775/s on RunPod 8x B300, USD 0.2234/s on AWS p5en.48xlarge); only Nebius 8x RTX PRO 6000 with NVFP4 quantization and 32-layer host-RAM offloading touches USD 0.0800/s at 100.0% saturation. Meanwhile, MAGI Model Community License v1.0 Section I.6 bars any for-profit use without a separate written license. Unified-key tiered serverless portfolio routing cuts a 960-second studio workload to USD 20.80 (-72.9% vs. all-MAGI-2; -95.5% vs. all-Seedance 2.6 1080p) while preserving one-line upgrade readiness for MAGI-2.5. Eric Kang · BeatAPI. Preprint v1.0. Data cutoff 29 December 2026. Version DOI 10.5281/zenodo.25748790. Concept DOI 10.5281/zenodo.25748789.

## 내 메모
