---
type: research-source
item_id: 3738
title: "fix(kubernetes): retry transient exec connects"
source: "social:github"
published: "2026-12-16"
first_seen: "2026-12-17"
review_status: "pending"
canonical_key: "url:47f97fbb73aaa574da47da6cebc2db902656bb55bbac272f825fcf08f78873b4"
url: "https://github.com/paperclipai/paperclip/pull/25452"
generated_by: codex-research-db
aliases:
  - "fix(kubernetes): retry transient exec connects"
topics:
  - "kubernetes"
  - "ai-agents"
---

# fix(kubernetes): retry transient exec connects

> [!warning] SNS 탐색 신호
> 원문이나 1차 자료를 확인하기 전에는 근거로 인용하지 않습니다.

[원문 열기](https://github.com/paperclipai/paperclip/pull/25452)

## 연결

- 주제: [[vault/Topics/Kubernetes]], [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-17|2026-12-17]]
- 수집 채널: `social:github`
- 검토 상태: `pending`
- 발행일: 2026-12-16
- 식별자: `url:47f97fbb73aaa574da47da6cebc2db902656bb55bbac272f825fcf08f78873b4`

## 요약·초록

## Thinking Path > - Paperclip is the open source app people use to manage AI agents for work. > - The Kubernetes sandbox provider runs commands through the Kubernetes exec WebSocket. > - A transient API connect failure currently ends the run before the command starts. > - The command is safe to re

## 내 메모
