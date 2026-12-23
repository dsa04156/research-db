---
type: research-source
item_id: 4132
title: "fix(operator)!: escape alertExclude CEL namespace field and raise chart kubeVersion to 1.30"
source: "social:github"
published: "2026-12-23"
first_seen: "2026-12-24"
review_status: "pending"
canonical_key: "url:1feec9300472a8e88ccf7f49af5b64005b1c5ba2c790f6f1ff518f20eb450750"
url: "https://github.com/gke-labs/kube-agents/pull/11176"
generated_by: codex-research-db
aliases:
  - "fix(operator)!: escape alertExclude CEL namespace field and raise chart kubeVersion to 1.30"
topics:
  - "kubernetes"
---

# fix(operator)!: escape alertExclude CEL namespace field and raise chart kubeVersion to 1.30

> [!warning] SNS 탐색 신호
> 원문이나 1차 자료를 확인하기 전에는 근거로 인용하지 않습니다.

[원문 열기](https://github.com/gke-labs/kube-agents/pull/11176)

## 연결

- 주제: [[vault/Topics/Kubernetes]]
- 최초 수집: [[vault/Daily/2026-12-24|2026-12-24]]
- 수집 채널: `social:github`
- 검토 상태: `pending`
- 발행일: 2026-12-23
- 식별자: `url:1feec9300472a8e88ccf7f49af5b64005b1c5ba2c790f6f1ff518f20eb450750`

## 요약·초록

## Summary Fixes CRD installation failures on Kubernetes 1.30 and 1.31 by escaping `self.namespace` to `self.__namespace__` in `PlatformAgent`'s `alertExclude` CEL validation rule, raises `charts/kube-agents/Chart.yaml`'s minimum `kubeVersion` from `>=1.29.0-0` to `>=1.30.0-0` (matching `AgentProfi

## 내 메모
