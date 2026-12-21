---
type: research-source
item_id: 4001
title: "feat(kubernetes): support ephemeral raw block volumes (volumeDevices + volumeMode: Block)"
source: "social:github"
published: "2026-12-18"
first_seen: "2026-12-22"
review_status: "pending"
canonical_key: "url:017519c895e1f114c016e38ea7454edaa70a35ce779188e32bbf5d67ee23f76c"
url: "https://github.com/bespokelabsai/sandbox-router/pull/175"
generated_by: codex-research-db
aliases:
  - "feat(kubernetes): support ephemeral raw block volumes (volumeDevices + volumeMode: Block)"
topics:
  - "kubernetes"
---

# feat(kubernetes): support ephemeral raw block volumes (volumeDevices + volumeMode: Block)

> [!warning] SNS 탐색 신호
> 원문이나 1차 자료를 확인하기 전에는 근거로 인용하지 않습니다.

[원문 열기](https://github.com/bespokelabsai/sandbox-router/pull/175)

## 연결

- 주제: [[vault/Topics/Kubernetes]]
- 최초 수집: [[vault/Daily/2026-12-22|2026-12-22]]
- 수집 채널: `social:github`
- 검토 상태: `pending`
- 발행일: 2026-12-18
- 식별자: `url:017519c895e1f114c016e38ea7454edaa70a35ce779188e32bbf5d67ee23f76c`

## 요약·초록

## EntelligenceAI PR Summary Adds provider-neutral ephemeral raw block volumes to the Kubernetes backend, configurable per sandbox or as a `KubernetesClient` default. Volume specs are validated and translated into container `volumeDevices` plus Pod ephemeral PVC templates with `volumeMode: Block`,... <!-- ENTELLIGENCE_WALKTHROUGH --> <details> <summary>Walkthrough and changes</summary> ## Walkthrough Adds configurable ephemeral raw-block PVC volumes to the Kubernetes backend. Volume specifications are validated, translated into container `volumeDevices` and Pod ephemeral claim templates using `... <!-- ENTELLIGENCE_UNCHANGED_CODE:872912868032fa4b4eddef4f468ac87a75e7b2d8 --> <details> <summary>Also noticed in code this push did not change at `8729128` (1, not blocking)</summary> These lines were already in the PR at the last review, so they are listed here instead of opening new threads. - *...

## 내 메모
