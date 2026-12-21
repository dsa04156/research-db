---
type: research-source
item_id: 3957
title: "I built an eval harness + trust layer for a local-services AI agent before letting it near a real customer. What would you test that I haven't?"
source: "social:reddit"
published: "2026-12-21"
first_seen: "2026-12-22"
review_status: "pending"
canonical_key: "url:265c5752e95000f8f4a87e2bcb7234bd22a4b9dc6fd2726fe46de23d6a046e14"
url: "https://www.reddit.com/r/AI_Agents/comments/1ypyzbt/i_built_an_eval_harness_trust_layer_for_a/"
generated_by: codex-research-db
aliases:
  - "I built an eval harness + trust layer for a local-services AI agent before letting it near a real customer. What would you test that I haven't?"
topics:
  - "ai-agents"
---

# I built an eval harness + trust layer for a local-services AI agent before letting it near a real customer. What would you test that I haven't?

> [!warning] SNS 탐색 신호
> 원문이나 1차 자료를 확인하기 전에는 근거로 인용하지 않습니다.

[원문 열기](https://www.reddit.com/r/AI_Agents/comments/1ypyzbt/i_built_an_eval_harness_trust_layer_for_a/)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-22|2026-12-22]]
- 수집 채널: `social:reddit`
- 검토 상태: `pending`
- 발행일: 2026-12-21
- 식별자: `url:265c5752e95000f8f4a87e2bcb7234bd22a4b9dc6fd2726fe46de23d6a046e14`

## 요약·초록

test cancellation and refund requests befor letting anything touch production. An append-only audit trail catches unauthorized actions, but customer revocation mid-dialogue leaves state out of sync. Keep outbound messages behind a queue for human approval until you benchmark baseline failure rates across real costumer runs. I strongly believe the missing test is the boring failure one: kill the booking tool mid-run, or make it return a timeout after it actually booked, and see if the agent claims success, retries and double books, or stops and shows what it could not confirm. I would also run the same scenario twice in The boring failure comment is the right direction. I would add consent flag staleness, customer agrees to marketing in one...

## 내 메모
