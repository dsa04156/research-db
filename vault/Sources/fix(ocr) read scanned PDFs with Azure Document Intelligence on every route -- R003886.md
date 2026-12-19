---
type: research-source
item_id: 3886
title: "fix(ocr): read scanned PDFs with Azure Document Intelligence on every route"
source: "social:github"
published: "2026-12-19"
first_seen: "2026-12-20"
review_status: "pending"
canonical_key: "url:81bad60079e6d2608b6ed899a238190aed64240ff3ffffc04a9e7ed8c96f3a5a"
url: "https://github.com/pipeshub-ai/pipeshub-ai/pull/8228"
generated_by: codex-research-db
aliases:
  - "fix(ocr): read scanned PDFs with Azure Document Intelligence on every route"
topics:
  - "kubernetes"
---

# fix(ocr): read scanned PDFs with Azure Document Intelligence on every route

> [!warning] SNS 탐색 신호
> 원문이나 1차 자료를 확인하기 전에는 근거로 인용하지 않습니다.

[원문 열기](https://github.com/pipeshub-ai/pipeshub-ai/pull/8228)

## 연결

- 주제: [[vault/Topics/Kubernetes]]
- 최초 수집: [[vault/Daily/2026-12-20|2026-12-20]]
- 수집 채널: `social:github`
- 검토 상태: `pending`
- 발행일: 2026-12-19
- 식별자: `url:81bad60079e6d2608b6ed899a238190aed64240ff3ffffc04a9e7ed8c96f3a5a`

## 요약·초록

## Problem The app Deployment's selector is `app.kubernetes.io/name` + `app.kubernetes.io/instance`. The release's MongoDB, Neo4j, Qdrant, Redis, etcd and sandbox-broker pods carry the same two labels, so: - `kubectl exec deploy/<release>` / `kubectl logs deploy/<release>` can pick a store pod (do

## 내 메모
