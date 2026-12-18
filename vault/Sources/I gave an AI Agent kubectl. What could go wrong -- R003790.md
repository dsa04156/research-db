---
type: research-source
item_id: 3790
title: "I gave an AI Agent kubectl. What could go wrong?"
source: "social:reddit"
published: "2026-12-17"
first_seen: "2026-12-18"
review_status: "pending"
canonical_key: "url:7a93459153cd9a2805861f0e2dc54b80762ba8b1f319e5a4297644644ae84a74"
url: "https://www.reddit.com/r/ClaudeAI/comments/1yn886h/i_gave_an_ai_agent_kubectl_what_could_go_wrong/"
generated_by: codex-research-db
aliases:
  - "I gave an AI Agent kubectl. What could go wrong?"
topics:
  - "ai-agents"
  - "kubernetes"
---

# I gave an AI Agent kubectl. What could go wrong?

> [!warning] SNS 탐색 신호
> 원문이나 1차 자료를 확인하기 전에는 근거로 인용하지 않습니다.

[원문 열기](https://www.reddit.com/r/ClaudeAI/comments/1yn886h/i_gave_an_ai_agent_kubectl_what_could_go_wrong/)

## 연결

- 주제: [[vault/Topics/AI agents]], [[vault/Topics/Kubernetes]]
- 최초 수집: [[vault/Daily/2026-12-18|2026-12-18]]
- 수집 채널: `social:reddit`
- 검토 상태: `pending`
- 발행일: 2026-12-17
- 식별자: `url:7a93459153cd9a2805861f0e2dc54b80762ba8b1f319e5a4297644644ae84a74`

## 요약·초록

I ran in a death loop throwing an agent on cluster logs. It spawned agents in the background which confused it even more. I used Opus 5.5. Now harness and guardrails helped and are really helpful The solution is to run agents in sandboxes using Substrate. Everything goes trough the proxy and it be can be configured for you need Give it this instead: https://github.com/containers/kubernetes-mcp-server/ Additionally, if you use fluxcd: https://fluxoperator.dev/mcp-server/ Flux also offers a set of skills. While Ive only got a hobby cluster, with what I suppose is low complexity compared to a large scale enterprise - it

## 내 메모
