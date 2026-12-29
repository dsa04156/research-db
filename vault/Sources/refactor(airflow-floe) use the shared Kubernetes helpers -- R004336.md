---
type: research-source
item_id: 4336
title: "refactor(airflow-floe): use the shared Kubernetes helpers"
source: "social:github"
published: "2026-12-29"
first_seen: "2026-12-30"
review_status: "pending"
canonical_key: "url:cd471b65887a6787d8f70572fae2ffe3d5c3426f430b0cd62798a469037eec02"
url: "https://github.com/OpenLakeForge/floe/pull/1874"
generated_by: codex-research-db
aliases:
  - "refactor(airflow-floe): use the shared Kubernetes helpers"
topics:
  - "kubernetes"
---

# refactor(airflow-floe): use the shared Kubernetes helpers

> [!warning] SNS 탐색 신호
> 원문이나 1차 자료를 확인하기 전에는 근거로 인용하지 않습니다.

[원문 열기](https://github.com/OpenLakeForge/floe/pull/1874)

## 연결

- 주제: [[vault/Topics/Kubernetes]]
- 최초 수집: [[vault/Daily/2026-12-30|2026-12-30]]
- 수집 채널: `social:github`
- 검토 상태: `pending`
- 발행일: 2026-12-29
- 식별자: `url:cd471b65887a6787d8f70572fae2ffe3d5c3426f430b0cd62798a469037eec02`

## 요약·초록

Closes #1854 ## Summary airflow-floe's Kubernetes runner now uses the five helpers of the shared `k8s_status.py` and drops its own copies. ## Why this is the minimum change The copies are deleted and the calls renamed. Nothing else changes. ## Deliberately not done The poll loop is #1856. The pod

## 내 메모
