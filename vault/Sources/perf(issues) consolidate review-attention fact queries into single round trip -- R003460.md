---
type: research-source
item_id: 3460
title: "perf(issues): consolidate review-attention fact queries into single round trip"
source: "social:github"
published: "2026-12-14"
first_seen: "2026-12-14"
review_status: "pending"
canonical_key: "url:8e19522b836f9d5b4d6554e7abeaaf924bfd1bdfb76aa07c393246638b143c0e"
url: "https://github.com/paperclipai/paperclip/pull/25047"
generated_by: codex-research-db
aliases:
  - "perf(issues): consolidate review-attention fact queries into single round trip"
topics:
  - "ai-agents"
---

# perf(issues): consolidate review-attention fact queries into single round trip

> [!warning] SNS 탐색 신호
> 원문이나 1차 자료를 확인하기 전에는 근거로 인용하지 않습니다.

[원문 열기](https://github.com/paperclipai/paperclip/pull/25047)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-14|2026-12-14]]
- 수집 채널: `social:github`
- 검토 상태: `pending`
- 발행일: 2026-12-14
- 식별자: `url:8e19522b836f9d5b4d6554e7abeaaf924bfd1bdfb76aa07c393246638b143c0e`

## 요약·초록

## Thinking Path > - Paperclip is the open source app people use to manage AI agents for work > - The issue list endpoint (`GET /api/companies/:companyId/issues`) computes `reviewAttention` for every returned issue through `listIssueReviewAttentionMap` in `server/src/services/issue-review-attention

## 내 메모
