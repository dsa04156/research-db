---
type: research-source
item_id: 3169
title: "Can't Be Done or Can't Do? Attributing Abstention in Decentralized Heterogeneous Multi-Agent Systems"
source: "arxiv"
published: "2026-12-07T10:04:05Z"
first_seen: "2026-12-09"
review_status: "pending"
canonical_key: "arxiv:2612.10746"
url: "https://arxiv.org/abs/2612.10746v1"
generated_by: codex-research-db
aliases:
  - "Can't Be Done or Can't Do? Attributing Abstention in Decentralized Heterogeneous Multi-Agent Systems"
topics:
  - "ai-agents"
---

# Can't Be Done or Can't Do? Attributing Abstention in Decentralized Heterogeneous Multi-Agent Systems

[원문 열기](https://arxiv.org/abs/2612.10746v1)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-09|2026-12-09]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`ZAZFHHHZ`)
- 발행일: 2026-12-07T10:04:05Z
- 저자: Guojun Zhu, Zhi Zhang, Xinyou Chen, Doudou Zhou
- 식별자: `arxiv:2612.10746`

## 요약·초록

When an agent in multi-agent systems (MAS) abstains, other agents must judge whether the task cannot be done or the agent cannot do it. Blaming the task wrongly gives up an answerable task, and blaming the agent wrongly keeps the MAS asking until someone fabricates an answer. Existing MAS trust self-reported causes, which mostly blame the task, or count abstentions, so they cannot reduce one error without raising the other. In a heterogeneous MAS, however, who abstained reveals the cause, because agents differ in how often they abstain on answerable tasks. We propose WHOA (WHO Abstained), which profiles each agent on a few labeled tasks with a latent-class model of abstentions and answers. In deployment, each agent computes the posterior that a task is unanswerable from the profiles of the agents who abstained, and decides whether to deliver an answer, abstain or keep asking. We also give theoretical guarantees that using who abstained beats counting abstentions. On MuSiQue, WHOA lowers both errors and outperforms eight baselines in error rate, accuracy and paired accuracy. Code and data are available at https://github.com/zgj19stat/whoa.

## 내 메모
