---
type: research-source
item_id: 4326
title: "Automating incident response and more with AI agents"
source: "social:reddit"
published: "2026-12-29"
first_seen: "2026-12-30"
review_status: "pending"
canonical_key: "url:6974b4d7593e4d6d62f97e612ecdd222ef6292e391cb80b1601e315dfda580de"
url: "https://www.reddit.com/r/devops/comments/1ywbgpf/automating_incident_response_and_more_with_ai/"
generated_by: codex-research-db
aliases:
  - "Automating incident response and more with AI agents"
topics:
  - "ai-agents"
  - "kubernetes"
---

# Automating incident response and more with AI agents

> [!warning] SNS 탐색 신호
> 원문이나 1차 자료를 확인하기 전에는 근거로 인용하지 않습니다.

[원문 열기](https://www.reddit.com/r/devops/comments/1ywbgpf/automating_incident_response_and_more_with_ai/)

## 연결

- 주제: [[vault/Topics/AI agents]], [[vault/Topics/Kubernetes]]
- 최초 수집: [[vault/Daily/2026-12-30|2026-12-30]]
- 수집 채널: `social:reddit`
- 검토 상태: `pending`
- 발행일: 2026-12-29
- 식별자: `url:6974b4d7593e4d6d62f97e612ecdd222ef6292e391cb80b1601e315dfda580de`

## 요약·초록

Keep every incident-triage agent strictly read-only at the RBAC and IAM layer first, so it can inspect Argo, Prometheus, and pod logs without any chance of mutating a live cluster during an outage. The part that actually broke for us in practice was noisy alert storms triggering ten overlapping investigations at once, so deduplicating alerts by service fingerprint and capping concurrent runs per i I have started something similar in my company. We deployed Keep (https://www.keephq.dev/) and HolmesGPT(https://github.com/HolmesGPT/holmesgpt/) connected to LiteLLM and Bedrock. Each alert goes through Keep and there you can have multiple workflows with different models to run on the alert Radar: https://github.com/skyhook-io/radar and https://radarhq.io/ Disclaimer: I'm one of the creators. But it does what you want, Kubernetes-native...

## 내 메모
