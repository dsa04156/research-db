---
type: research-source
item_id: 3254
title: "Cryptography for Secure Cooperation among AI Agents"
source: "kurate"
published: "2026-12-03T03:37:23Z"
first_seen: "2026-12-09"
review_status: "pending"
canonical_key: "arxiv:2612.06371"
url: "http://arxiv.org/abs/2612.06371v1"
generated_by: codex-research-db
aliases:
  - "Cryptography for Secure Cooperation among AI Agents"
topics:
  - "ai-agents"
---

# Cryptography for Secure Cooperation among AI Agents

[원문 열기](http://arxiv.org/abs/2612.06371v1)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-09|2026-12-09]]
- 수집 채널: `kurate`
- 검토 상태: `pending`
- Zotero: created (`6UH64I6R`)
- 발행일: 2026-12-03T03:37:23Z
- 저자: Elette Boyle, Adam Tauman Kalai, Yael Tauman Kalai
- 식별자: `arxiv:2612.06371`

## 요약·초록

Cooperation between agents in AI systems can improve safety and efficiency, but communication between agents raises collusion and privacy concerns. Agents may hide information in ordinary-looking messages, and such steganography can be provably undetectable by monitoring. Messages sent between agents expose sensitive user information or enable providers to acquire knowledge and capabilities from one another's models through distillation. We show how to convert any protocol between agents who can observe and act on a shared environment into a secure one. Our protocol routes all agent messages through a "connector," a simple non-AI program that can be checked for correctness. Each provider registers its model and prescribed randomness in advance. It then accompanies each reply with a "ZK-SNARG," a cryptographic certificate that lets the connector verify that the reply follows the registered computation. Fully homomorphic encryption (FHE) lets providers run their registered models directly on encrypted prompts and intermediate messages. The combined effect is as if every provider ran its model exactly as registered and then deleted everything it learned from the interaction, with no need to trust the providers. What remains are inherent risks, those in the final output or actions of the models as registered. Besides showing how to apply these cryptographic tools, we adapt definitions of collusion-free secure multiparty computation to define security for multi-agent protocols in which agents can observe and act on a shared environment.

## 내 메모
