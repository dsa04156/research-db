---
type: research-source
item_id: 3295
title: "firru: A Continuous Pipeline for Making Firewall Policy Meet Practice"
source: "openalex"
published: "2026-12-07"
first_seen: "2026-12-10"
review_status: "pending"
canonical_key: "doi:10.48550/arxiv.2612.10437"
url: "https://arxiv.org/abs/2612.10437"
generated_by: codex-research-db
aliases:
  - "firru: A Continuous Pipeline for Making Firewall Policy Meet Practice"
topics:
  - "kubernetes"
---

# firru: A Continuous Pipeline for Making Firewall Policy Meet Practice

[원문 열기](https://arxiv.org/abs/2612.10437)

## 연결

- 주제: [[vault/Topics/Kubernetes]]
- 최초 수집: [[vault/Daily/2026-12-10|2026-12-10]]
- 수집 채널: `openalex`
- 검토 상태: `pending`
- Zotero: created (`Z9NNM9GN`)
- 발행일: 2026-12-07
- 저자: Pekka Pietikäinen
- 식별자: `doi:10.48550/arxiv.2612.10437`

## 요약·초록

Firewall policy in mature environments is aspirational. It is written from intent, deployed partially, and left to drift. This paper presents a pipeline that derives policy from the state of the hosts. Listening sockets from every host, containers included, are annotated with their owning process and synthesized into vendor-neutral policy, which observed traffic tightens. Matching a candidate against the same traffic shows before deployment what it would block, and matching the committed policy against red-team activity measures where intent met practice. The policy compiles into per-term BPF detectors and into test cases that probe it, the latter not evaluated here. In Locked Shields 2026, with 210 hosts, the network blocked 68% of the red-team attacker-service pairs that the committed policy denied on a listening service every time they were tried (736 of 1,089), centralized firewall included. Inside a zone, the host firewall alone blocked 26 of 79 denied pairs from internal sources. The management heuristic denied 71% of the pairs, and no denied pair that was admitted traces to a term the pipeline derived. Review, not generation, was the bottleneck: operators adopted 52 of 232 tightening proposals. Stock-image baselines, added since, shrink what is left to review.

## 내 메모
