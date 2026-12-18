---
type: research-source
item_id: 3866
title: "perf(ui): share cached companyEnvironmentsQuery across callers"
source: "social:github"
published: "2026-12-18"
first_seen: "2026-12-19"
review_status: "pending"
canonical_key: "url:77df538fc4917e4807656b9d90600cb7b9ebaa9173fb4db992495efc0017dcf3"
url: "https://github.com/paperclipai/paperclip/pull/26032"
generated_by: codex-research-db
aliases:
  - "perf(ui): share cached companyEnvironmentsQuery across callers"
topics:
  - "ai-agents"
---

# perf(ui): share cached companyEnvironmentsQuery across callers

> [!warning] SNS 탐색 신호
> 원문이나 1차 자료를 확인하기 전에는 근거로 인용하지 않습니다.

[원문 열기](https://github.com/paperclipai/paperclip/pull/26032)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-19|2026-12-19]]
- 수집 채널: `social:github`
- 검토 상태: `pending`
- 발행일: 2026-12-18
- 식별자: `url:77df538fc4917e4807656b9d90600cb7b9ebaa9173fb4db992495efc0017dcf3`

## 요약·초록

## Thinking Path > - Paperclip is the open source app people use to manage AI agents for work > - The React UI reads the company environment list from `GET /api/companies/:companyId/environments` across pages, dialogs, workspace cards, and plugin hooks > - Several callers inline `useQuery` with `qu

## 내 메모
