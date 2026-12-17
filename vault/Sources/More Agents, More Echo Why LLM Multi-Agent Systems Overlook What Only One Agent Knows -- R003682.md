---
type: research-source
item_id: 3682
title: "More Agents, More Echo: Why LLM Multi-Agent Systems Overlook What Only One Agent Knows"
source: "arxiv"
published: "2026-12-15T11:35:58Z"
first_seen: "2026-12-17"
review_status: "pending"
canonical_key: "arxiv:2612.24280"
url: "https://arxiv.org/abs/2612.24280v1"
generated_by: codex-research-db
aliases:
  - "More Agents, More Echo: Why LLM Multi-Agent Systems Overlook What Only One Agent Knows"
topics:
  - "ai-agents"
---

# More Agents, More Echo: Why LLM Multi-Agent Systems Overlook What Only One Agent Knows

[원문 열기](https://arxiv.org/abs/2612.24280v1)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-17|2026-12-17]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`4T48M659`)
- 발행일: 2026-12-15T11:35:58Z
- 저자: Enhao Huang, Nanjun Zhou, Yiming Li, Mengze Hong, Benying Tan, Zhan Qin, Kui Ren
- 식별자: `arxiv:2612.24280`

## 요약·초록

When the facts that favor the right answer are spread across agents while the facts they all share point elsewhere, LLM multi-agent systems follow the shared facts, and adding agents makes them worse. Social psychology knows this failure of human groups as the hidden-profile trap. Viewing the decision as truth discovery over the agents' messages, we trace the failure to echo, a dependence among sources that the system creates itself: agents spend their messages on what recipients already hold, and each added agent repeats every shared fact once more, so shared facts gain weight as the system grows; scripted confederates confirm that repeating shared facts lowers accuracy while repeating a hidden fact raises it. Existing remedies decide what to say from the sender's side, without seeing who holds what. We introduce a back-channel that makes holdings visible, so that each fact reaches the decision once: agents broadcast 8-byte fingerprints of their facts and relay only what some recipient lacks. It needs no training and plugs into any protocol, textual or latent. Across four models, it raises accuracy from 30.0% to 93.8% with Gemma, above all ten baselines, and from 20.7% to 96.6% with Qwen3.6-Plus, using fewer tokens; with 17 Gemma agents, it stays above 91% while the default falls to 10.2%. The trap and the remedy carry over to orchestrator-worker systems, latent communication and real web documents. Code and data are available at https://github.com/EonHao/AgentEcho.

## 내 메모
