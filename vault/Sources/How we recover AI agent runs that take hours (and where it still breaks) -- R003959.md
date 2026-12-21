---
type: research-source
item_id: 3959
title: "How we recover AI agent runs that take hours (and where it still breaks)"
source: "social:reddit"
published: "2026-12-21"
first_seen: "2026-12-22"
review_status: "pending"
canonical_key: "url:cf2a891c43a9dcca3dda235a3bc96ce0737810b8f773e992f4ee64db0a02e952"
url: "https://www.reddit.com/r/LLMDevs/comments/1yq33cg/how_we_recover_ai_agent_runs_that_take_hours_and/"
generated_by: codex-research-db
aliases:
  - "How we recover AI agent runs that take hours (and where it still breaks)"
topics:
  - "ai-agents"
---

# How we recover AI agent runs that take hours (and where it still breaks)

> [!warning] SNS 탐색 신호
> 원문이나 1차 자료를 확인하기 전에는 근거로 인용하지 않습니다.

[원문 열기](https://www.reddit.com/r/LLMDevs/comments/1yq33cg/how_we_recover_ai_agent_runs_that_take_hours_and/)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-22|2026-12-22]]
- 수집 채널: `social:reddit`
- 검토 상태: `pending`
- 발행일: 2026-12-21
- 식별자: `url:cf2a891c43a9dcca3dda235a3bc96ce0737810b8f773e992f4ee64db0a02e952`

## 요약·초록

My team built Agent Transport System (ATS) at Yandex. It's the internal layer our AI agents go through to reach tools, models, and each other. A single request can run for hours across several services, and in that time a release can roll out, a connection can drop, or a process can die. Starting over means the user waits again and we pay for the same LLM calls twice. We decided to split this in

## 내 메모
