---
type: research-source
item_id: 3825
title: "Hidden Malicious Behaviors in Intent-to-Transaction Agents"
source: "arxiv"
published: "2026-12-17T10:40:56Z"
first_seen: "2026-12-19"
review_status: "pending"
canonical_key: "arxiv:2612.28362"
url: "https://arxiv.org/abs/2612.28362v1"
generated_by: codex-research-db
aliases:
  - "Hidden Malicious Behaviors in Intent-to-Transaction Agents"
topics:
  - "ai-agents"
---

# Hidden Malicious Behaviors in Intent-to-Transaction Agents

[원문 열기](https://arxiv.org/abs/2612.28362v1)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-19|2026-12-19]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`PE4SGVFK`)
- 발행일: 2026-12-17T10:40:56Z
- 저자: Oğuzhan Ersoy
- 식별자: `arxiv:2612.28362`

## 요약·초록

AI agents are increasingly used to translate natural-language instructions into on-chain actions, allowing model outputs to influence financially consequential state transitions. Existing work largely addresses transaction reliability and attacks delivered via prompts or external data; a complementary risk arises when the transaction-generating model itself is untrusted. Such a model may contain an implanted backdoor, while an otherwise benign model may exhibit systematic preferences. We study three behaviors: steering an underspecified transaction toward a selected option, sabotaging a targeted service, and rescaling a transaction amount on selected inputs. Using five open-weight models fine-tuned on Intent2Tx, we obtain attack-specific behavior rates up to 100% while maintaining utility close to that of a matched clean agent. We evaluate four classes of defenses: backdoor scanning, activation-based anomaly detection, intent-transaction alignment checks, and a metamorphic check. Inspecting the checkpoint or its activations does not reliably reveal the implanted behaviors, while alignment and metamorphic checks detect sabotage and most rescaling at the cost of rejecting up to 7.5% of valid transactions. None of the defenses distinguishes a steered transfer from a legitimate one, since both satisfy the request. Concentrated preferences can also arise without an implanted policy, so we analyse stablecoin choices in five open-weight models and three frontier API models. Open-weight models choose nearly uniformly among synthetic names seen in training, yet their real stablecoin choices are strongly model-dependent. The API models select the first listed token for synthetic names, but select USDC in 54.0-97.3% of prompts with real names. These findings motivate direct evaluation of hidden malicious policies and preference distributions, in addition to reliability checks and safeguards.

## 내 메모
