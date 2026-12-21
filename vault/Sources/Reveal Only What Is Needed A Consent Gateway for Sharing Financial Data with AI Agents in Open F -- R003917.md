---
type: research-source
item_id: 3917
title: "Reveal Only What Is Needed: A Consent Gateway for Sharing Financial Data with AI Agents in Open Finance"
source: "arxiv"
published: "2026-12-18T17:22:49Z"
first_seen: "2026-12-22"
review_status: "pending"
canonical_key: "arxiv:2612.31188"
url: "https://arxiv.org/abs/2612.31188v1"
generated_by: codex-research-db
aliases:
  - "Reveal Only What Is Needed: A Consent Gateway for Sharing Financial Data with AI Agents in Open Finance"
topics:
  - "ai-agents"
---

# Reveal Only What Is Needed: A Consent Gateway for Sharing Financial Data with AI Agents in Open Finance

[원문 열기](https://arxiv.org/abs/2612.31188v1)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-22|2026-12-22]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`PQJ7T7TI`)
- 발행일: 2026-12-18T17:22:49Z
- 저자: Sabiyur Rahman Abdul Sathar
- 식별자: `arxiv:2612.31188`

## 요약·초록

AI agents such as ChatGPT, Claude and Meta's Muse now help people manage their finances. Users link their bank accounts through open banking, and the agent usually receives every transaction, even when a question needs only a small part. I present a consent gateway on the data provider's side (a bank, aggregator or fintech): a Model Context Protocol (MCP) server that shares only data relevant to the question, at the level of detail (privacy level) set by the user's consent. A higher level removes more detail: L1 - Full detail (a few original records), L3 - Categorized rows (month, category and amount; no merchant names or dates), L5 - Totals only (aggregated figures, no rows). The gateway enforces this level whatever the agent does, and computes common results inside a trusted boundary. I compared it with Raw API, where the agent receives the bank's API responses unchanged, using two LLM agents (DeepSeek V4.1 Flash, 3,360 runs; Kimi K3, 840 runs), 20 synthetic customers and 12 tasks. Even at L1, the gateway did better than Raw API: the agent completed more tasks (97.6% vs. 94.2%), received no identity or contact details and about half as many merchant names. The gateway's tools reduced exposure, but only the level stopped merchant names and exact dates: at L3, none reached the agent, which still completed 64.2% of tasks; L5 released no transaction rows. Task success depended more on the policy than the model. The agents also found two indirect routes to withheld values.

## 내 메모
