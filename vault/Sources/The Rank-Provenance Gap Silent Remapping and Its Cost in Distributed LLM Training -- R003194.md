---
type: research-source
item_id: 3194
title: "The Rank-Provenance Gap: Silent Remapping and Its Cost in Distributed LLM Training"
source: "openalex"
published: "2026-12-04"
first_seen: "2026-12-09"
review_status: "pending"
canonical_key: "doi:10.48550/arxiv.2612.06664"
url: "https://arxiv.org/abs/2612.06664"
generated_by: codex-research-db
aliases:
  - "The Rank-Provenance Gap: Silent Remapping and Its Cost in Distributed LLM Training"
topics:
  - "kubernetes"
---

# The Rank-Provenance Gap: Silent Remapping and Its Cost in Distributed LLM Training

[원문 열기](https://arxiv.org/abs/2612.06664)

## 연결

- 주제: [[vault/Topics/Kubernetes]]
- 최초 수집: [[vault/Daily/2026-12-09|2026-12-09]]
- 수집 채널: `openalex`
- 검토 상태: `pending`
- Zotero: created (`XF7DFGVE`)
- 발행일: 2026-12-04
- 저자: Weicheng Xue
- 식별자: `doi:10.48550/arxiv.2612.06664`

## 요약·초록

Topology-aware placement assumes that each worker receives the rank the operator intended. In practice the final rank comes from whichever layer of the launch stack assigns it last, and that layer can replace an explicit placement while the launch still succeeds. This technical report is a measurement study of that rank-provenance gap. It combines a source audit of 16 rank-producing launch paths, controlled launches, and fixed-allocation timing on two accelerator platforms; it reports no new placement algorithm. On a four-node A800 allocation, the PyTorch 2.11 torchrun c10d backend replaced all four explicitly requested node ranks with their positions in a name-sorted participant list and exited normally, with no diagnostic; the documentation ties the option to the static backend, which delivered the ranks unchanged, and later releases warn. In an Ascend 910C post-training stack, the verl Ray controller numbered workers by sorting host IP addresses as text. On a 128-die, two-chassis allocation with the node set and weight-refit configuration fixed, a chassis-contiguous order reduced steady-state step time from 178.65 to 156.70 seconds (12.3%) relative to this historical default. A uniform order with the same number of chassis crossings as the default was 17.46 seconds per step faster than the default, so the crossing count alone does not determine the cost. On three further chassis pairs, fully interleaving the ranks lowered large-message AllGather bandwidth from 97.9-100.5 to 47.5-54.8 GB/s. Within one chassis, tested reorderings changed actor-update time by less than 2%, and differences between selected A800/InfiniBand orders were comparable to repeat variation. A startup check that compares the delivered worker map with a declared host manifest lets operators find such a mismatch before attributing a slowdown to the network or changing the placement.

## 내 메모
