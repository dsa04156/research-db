---
type: research-source
item_id: 3601
title: "Fix missing InfiniBand counters for containerized and Kubernetes Agents"
source: "social:github"
published: "2026-12-08"
first_seen: "2026-12-15"
review_status: "pending"
canonical_key: "url:a89f92540c057ffa8444fdba5b726bd1c1a71216f2f50694476a0ef8100440ee"
url: "https://github.com/DataDog/integrations-core/pull/26316"
generated_by: codex-research-db
aliases:
  - "Fix missing InfiniBand counters for containerized and Kubernetes Agents"
topics:
  - "kubernetes"
---

# Fix missing InfiniBand counters for containerized and Kubernetes Agents

> [!warning] SNS 탐색 신호
> 원문이나 1차 자료를 확인하기 전에는 근거로 인용하지 않습니다.

[원문 열기](https://github.com/DataDog/integrations-core/pull/26316)

## 연결

- 주제: [[vault/Topics/Kubernetes]]
- 최초 수집: [[vault/Daily/2026-12-15|2026-12-15]]
- 수집 채널: `social:github`
- 검토 상태: `pending`
- 발행일: 2026-12-08
- 식별자: `url:a89f92540c057ffa8444fdba5b726bd1c1a71216f2f50694476a0ef8100440ee`

## 요약·초록

## What does this PR do? Fixes missing InfiniBand/RDMA traffic and error counters when the Agent runs in a container or on Kubernetes, where it reported only `port_state`, `port_phys_state` and `port.rate`. **Metrics this restores** (plus their `.count` variants): - **EFA** (verified on AWS): all

## 내 메모
