---
type: research-source
item_id: 3864
title: "feat(kubernetes): expose end status, file/exec timeouts, structured timeout flag, atomic Secret ownership, warm_image, and resume exec_timeout"
source: "social:github"
published: "2026-12-18"
first_seen: "2026-12-19"
review_status: "pending"
canonical_key: "url:a90c84cec631ec31c5d761ff2b0fd01c2936d74fba15840d846d07e1852ae23f"
url: "https://github.com/bespokelabsai/sandbox-router/pull/172"
generated_by: codex-research-db
aliases:
  - "feat(kubernetes): expose end status, file/exec timeouts, structured timeout flag, atomic Secret ownership, warm_image, and resume exec_timeout"
topics:
  - "kubernetes"
---

# feat(kubernetes): expose end status, file/exec timeouts, structured timeout flag, atomic Secret ownership, warm_image, and resume exec_timeout

> [!warning] SNS 탐색 신호
> 원문이나 1차 자료를 확인하기 전에는 근거로 인용하지 않습니다.

[원문 열기](https://github.com/bespokelabsai/sandbox-router/pull/172)

## 연결

- 주제: [[vault/Topics/Kubernetes]]
- 최초 수집: [[vault/Daily/2026-12-19|2026-12-19]]
- 수집 채널: `social:github`
- 검토 상태: `pending`
- 발행일: 2026-12-18
- 식별자: `url:a90c84cec631ec31c5d761ff2b0fd01c2936d74fba15840d846d07e1852ae23f`

## 요약·초록

## EntelligenceAI PR Summary This PR closes several Kubernetes backend gaps by exposing normalized end-status inspection across sync and async APIs, enriching errors for ended or missing pods, and adding per-call file-transfer timeouts plus a configurable `exec_timeout` independent of the pod dead... <!-- ENTELLIGENCE_WALKTHROUGH --> <details> <summary>Walkthrough and changes</summary> ## Walkthrough This PR expands Kubernetes backend lifecycle and execution capabilities: atomic ownership and cleanup for ephemeral Secrets, configurable execution and file-operation timeouts, normalized Pod termi... <!-- ENTELLIGENCE_UNCHANGED_CODE:b2049c0e373ba3991ca8f6a425f90143b7af60e2 --> <details> <summary>Also noticed in code this push did not change at `b2049c0` (1, not blocking)</summary> These lines were already in the PR at the last review, so they are listed here instead of opening new threads. - *...

## 내 메모
