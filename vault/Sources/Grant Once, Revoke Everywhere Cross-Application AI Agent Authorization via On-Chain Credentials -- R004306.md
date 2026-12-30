---
type: research-source
item_id: 4306
title: "Grant Once, Revoke Everywhere: Cross-Application AI Agent Authorization via On-Chain Credentials"
source: "arxiv"
published: "2026-12-28T07:08:57Z"
first_seen: "2026-12-30"
review_status: "pending"
canonical_key: "arxiv:2612.44375"
url: "https://arxiv.org/abs/2612.44375v1"
generated_by: codex-research-db
aliases:
  - "Grant Once, Revoke Everywhere: Cross-Application AI Agent Authorization via On-Chain Credentials"
topics:
  - "ai-agents"
---

# Grant Once, Revoke Everywhere: Cross-Application AI Agent Authorization via On-Chain Credentials

[원문 열기](https://arxiv.org/abs/2612.44375v1)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-30|2026-12-30]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`5ZIWP453`)
- 발행일: 2026-12-28T07:08:57Z
- 저자: Ko Fujimura
- 식별자: `arxiv:2612.44375`

## 요약·초록

A human who delegates work to an autonomous agent must be able to grant, inspect, time-bound and unilaterally revoke its authority across every tool it may touch: Model Context Protocol (MCP) servers, web APIs, smart contracts. Where authorization is administered application by application, each keeps its own subject-role list and revocation path, so one delegation is administered repeatedly and a stale copy outlives the principal's intent. We present an architecture in which role membership is ownership of an independently issued, non-transferable token credential. A protected target declares only which token types satisfy each local role; enforcement stays local, and a shared ledger is the one authorization state every target reads. We instantiate it with a gateway that wraps unmodified MCP servers and keeps their credentials from the agent, a role service, a wallet-authenticated web API and conformant contracts. A principal issues its own agent's token and revokes it by burning it, which needs no cooperation from the agent. A token can also carry an expiry, after which every target denies it with no further transaction. We evaluate reuse across enforcement points and organizations, administration cost, latency, propagation, faults and attacks, and a real coding agent whose authority is revoked and expired mid-task. The gateway adds 1.5 ms median per call locally and 46 ms on a public testnet, a burn takes effect at the first admission whose read includes it, and no denied call reached an upstream server in any fault scenario or agent trial.

## 내 메모
