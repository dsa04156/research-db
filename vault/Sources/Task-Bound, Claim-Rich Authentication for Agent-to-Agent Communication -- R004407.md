---
type: research-source
item_id: 4407
title: "Task-Bound, Claim-Rich Authentication for Agent-to-Agent Communication"
source: "arxiv"
published: "2026-12-30T13:52:39Z"
first_seen: "2027-01-01"
review_status: "pending"
canonical_key: "arxiv:2612.48473"
url: "https://arxiv.org/abs/2612.48473v1"
generated_by: codex-research-db
aliases:
  - "Task-Bound, Claim-Rich Authentication for Agent-to-Agent Communication"
topics:
  - "ai-agents"
---

# Task-Bound, Claim-Rich Authentication for Agent-to-Agent Communication

[원문 열기](https://arxiv.org/abs/2612.48473v1)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2027-01-01|2027-01-01]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`CAB6PCRX`)
- 발행일: 2026-12-30T13:52:39Z
- 저자: Debora Comparin, Yonatan Arguello, Paul Sydney Orozco, Ward Duchamps, Viswanath S Chirravuri, Mike Smith, Antoine Larmanjat
- 식별자: `arxiv:2612.48473`

## 요약·초록

Autonomous AI agents increasingly act as independent principals, invoking tools and delegating tasks to other agents without a human confirming each step. Before an agent acts on another's request, it must establish who is calling. In the A2A protocol, an Agent Server may need to demand further proof of identity in the middle of a long-running task, possibly while the Agent Client is offline, and may need rich, context-dependent claims about its caller. We capture these needs as three requirements: step-up authentication, asynchronous long-running tasks, and a rich set of identity and context claims. We assess the OAuth 2.0 Client Credentials grant that A2A supports today, with its registration variants, and the emerging alternatives HTTP Message Signatures, x401 and AAuth, and find that none meets all three. We propose an in-protocol, task-bound, claim-rich Agent Client authentication mechanism for A2A in which the Agent Server issues an identity challenge and the Agent Client answers with a holder-bound Verifiable Presentation, both carried inside the A2A messages and bound to the task, with no runtime dependency on a third-party authorization server. It meets all three requirements. A security analysis, with six properties verified in ProVerif for an unbounded number of sessions, shows that the authentication exchange remains secure against an attacker that fully controls the agent's reasoning model (its LLM): the proof is produced only by a deterministic signing component whose private key the LLM never holds, and the Agent Server processes the task only after authentication has completed. The analysis also identifies one weakness, a takeover of the task session when a presentation leaks before use, and shows that binding the presentation to the TLS channel removes it. A reference implementation and its test suite demonstrate the mechanism over A2A.

## 내 메모
