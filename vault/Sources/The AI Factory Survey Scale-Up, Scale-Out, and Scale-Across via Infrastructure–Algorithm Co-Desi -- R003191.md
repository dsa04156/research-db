---
type: research-source
item_id: 3191
title: "The AI Factory Survey: Scale-Up, Scale-Out, and Scale-Across via Infrastructure–Algorithm Co-Design for Trillion-Parameter Foundation Models"
source: "openalex"
published: "2026-12-06"
first_seen: "2026-12-09"
review_status: "pending"
canonical_key: "doi:10.5281/zenodo.24908212"
url: "https://doi.org/10.5281/zenodo.24908212"
generated_by: codex-research-db
aliases:
  - "The AI Factory Survey: Scale-Up, Scale-Out, and Scale-Across via Infrastructure–Algorithm Co-Design for Trillion-Parameter Foundation Models"
topics:
  - "cloud-infrastructure"
---

# The AI Factory Survey: Scale-Up, Scale-Out, and Scale-Across via Infrastructure–Algorithm Co-Design for Trillion-Parameter Foundation Models

[원문 열기](https://doi.org/10.5281/zenodo.24908212)

## 연결

- 주제: [[vault/Topics/Cloud infrastructure]]
- 최초 수집: [[vault/Daily/2026-12-09|2026-12-09]]
- 수집 채널: `openalex`
- 검토 상태: `pending`
- Zotero: created (`KH8NZ67G`)
- 발행일: 2026-12-06
- 저자: Samantha Condessa, Katharine Schmidtke, Isabela Albuquerque, Sergei K. Turitsyn, James Harley, Abhinava Sadasivarao, Pedro Freire
- 식별자: `doi:10.5281/zenodo.24908212`

## 요약·초록

As foundation models grow in size and capability, hardware scaling is reaching the limits of single-datacenter deployments, pushing toward a new scaling concept: Scale-Across, where training (and potentially) inference span geo-distributed, multi-datacenter infrastructure. In this regime, physical communication infrastructure becomes a constraint on what is achievable algorithmically. Yet few surveys address this regime directly, and broader surveys on distributed systems tend to treat networking, optics, types ofparallelism, and algorithms in isolation, without a clear view of how decisions in one area affect the others. This work addresses both gaps for training and inference workloads by organizing the infrastructure stack as two complementary eight-layer pyramids, spanning from physical fiber plant (L1) to optimization algorithms (L8), with technologies at each layer analyzed according to the scaling regime in which they operate: Scale-Up (intra-node), Scale-Out (intra-datacenter), or Scale-Across (geo-distributed). This framework is then used to classify and compare prior work across both workload types. The survey makes three analytical contributions. At the physical layer, hollow-core fiber (HCF) is compared against standard single-mode fiber (SSMF), showing that HCF expands the feasible Scale-Across datacenter-separation envelope by approximately 50% at equal round-trip-time budget. The Scale-Across training and inference literature is then systematically reviewed, with papers classified by the pyramid layer they address. For inference, the analysis covers how three emerging workload classes - reasoning models, Mixture-of-Experts architectures and autonomous agents - reshape the demands on each layer of the pyramid. The survey closes with a 12-question research roadmap annotated by pyramid layer, scaling tier, and time horizon.

## 내 메모
