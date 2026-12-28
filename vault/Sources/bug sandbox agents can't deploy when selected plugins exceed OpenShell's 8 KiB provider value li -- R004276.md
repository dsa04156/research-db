---
type: research-source
item_id: 4276
title: "bug: sandbox agents can't deploy when selected plugins exceed OpenShell's 8 KiB provider value limit"
source: "social:github"
published: "2026-12-28"
first_seen: "2026-12-29"
review_status: "pending"
canonical_key: "url:7c04175d9fb3ffd0fc9e02caf434f3c5775c54eb579950649ca9b820132c6e4b"
url: "https://github.com/openclaw/openclaw-enterprise/issues/9088"
generated_by: codex-research-db
aliases:
  - "bug: sandbox agents can't deploy when selected plugins exceed OpenShell's 8 KiB provider value limit"
topics:
  - "kubernetes"
---

# bug: sandbox agents can't deploy when selected plugins exceed OpenShell's 8 KiB provider value limit

> [!warning] SNS 탐색 신호
> 원문이나 1차 자료를 확인하기 전에는 근거로 인용하지 않습니다.

[원문 열기](https://github.com/openclaw/openclaw-enterprise/issues/9088)

## 연결

- 주제: [[vault/Topics/Kubernetes]]
- 최초 수집: [[vault/Daily/2026-12-29|2026-12-29]]
- 수집 채널: `social:github`
- 검토 상태: `pending`
- 발행일: 2026-12-28
- 식별자: `url:7c04175d9fb3ffd0fc9e02caf434f3c5775c54eb579950649ca9b820132c6e4b`

## 요약·초록

### Commit or version OCE 0.1.1, controller source `731ef995ab68457acd159e12e9f874772d0e7ab5`. The same `MAX_PROVIDER_FILE_BYTES`/`MAX_PROVIDER_FILES_BYTES` constants are present on `main`. OpenShell gateway at chart app version v0.1.11 (verified at tag `v0.1.11`). ### Environment A Kubernetes depl

## 내 메모
