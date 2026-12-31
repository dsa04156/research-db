---
type: research-source
item_id: 4417
title: "SLMesh Guard: A Small-Model Security Gateway for AI Agents, With a Study of Prompt-Injection Detection on Tool Calls"
source: "arxiv"
published: "2026-12-29T22:49:06Z"
first_seen: "2027-01-01"
review_status: "pending"
canonical_key: "arxiv:2612.47444"
url: "https://arxiv.org/abs/2612.47444v1"
generated_by: codex-research-db
aliases:
  - "SLMesh Guard: A Small-Model Security Gateway for AI Agents, With a Study of Prompt-Injection Detection on Tool Calls"
topics:
  - "ai-agents"
---

# SLMesh Guard: A Small-Model Security Gateway for AI Agents, With a Study of Prompt-Injection Detection on Tool Calls

[원문 열기](https://arxiv.org/abs/2612.47444v1)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2027-01-01|2027-01-01]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`KPRJEUBF`)
- 발행일: 2026-12-29T22:49:06Z
- 저자: Vivek Kumar Singh
- 식별자: `arxiv:2612.47444`

## 요약·초록

AI agents read untrusted content and call tools, so hidden text can turn an agent against its user. We present SLMesh Guard, an open gateway that a developer adopts by changing one base URL. It masks data, checks four stages of an agent's work with small CPU classifiers and rules, and lets a readable policy file decide each action. No large language model is used for detection. In a live AgentDojo test with one local agent model and one attack, successful attacks fell from 79 of 914 to 69 with keyword rules alone and to 11 with the classifier added. No arm redacted the same share of outputs at random, so this drop cannot be separated from the effect of redaction itself. Completed tasks under attack fell from 274 to 162, and in a matched test the classifier flagged 45% of harmless statements and 56% of harmless requests in tool outputs, much like a public detector. On structured tool calls, a DeBERTa-v3-small classifier trained on public injection text flagged 170 of 200 harmless tool calls of ours and 111 of 165 from AgentDojo. Adding tool-call rows to its training data cut this at every seed, to 0-14 and 5-10, though one seed of three missed its bar. A public detector flagged only 7 of the 165, so the failure is not universal. By default, tool-call injection findings are only logged. Every pass bar was committed before its test. Shipped models are single runs. We release code, weights and all results.

## 내 메모
