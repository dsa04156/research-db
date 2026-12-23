---
type: research-source
item_id: 4059
title: "Hydra: Scaling Multi-Agent Reinforcement Learning for Research"
source: "kurate"
published: "2026-12-21T16:32:31Z"
first_seen: "2026-12-23"
review_status: "pending"
canonical_key: "arxiv:2612.35149"
url: "http://arxiv.org/abs/2612.35149v1"
generated_by: codex-research-db
aliases:
  - "Hydra: Scaling Multi-Agent Reinforcement Learning for Research"
topics:
  - "ai-agents"
---

# Hydra: Scaling Multi-Agent Reinforcement Learning for Research

[원문 열기](http://arxiv.org/abs/2612.35149v1)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-23|2026-12-23]]
- 수집 채널: `kurate`
- 검토 상태: `pending`
- Zotero: created (`ACMDEAE2`)
- 발행일: 2026-12-21T16:32:31Z
- 저자: Arnav Gudibande, Maksim Gaiduk, Jiayu Tang, Mark Tenenholtz, Arnav Dalal, Gavin Zhang, Danny Franklin, Paul Fryzel
- 식별자: `arxiv:2612.35149`

## 요약·초록

Open-ended research is the next frontier for reasoning agents. On the live web, agents must navigate ambiguity, weigh conflicting evidence, and deeply investigate under tight cost and latency constraints. This paper introduces Hydra, a scalable asynchronous multi-agent reinforcement learning (RL) system for research. Teams of agents run web searches and parse pages in a code-execution sandbox and coordinate through direct peer messaging. Starting from a 321B-parameter GLM-5.3-Flash base model, Hydra is trained on a web curriculum of open-ended tasks verified directly against retrieved web sources, with large-scale asynchronous RL. Hydra substantially advances the quality-cost Pareto frontier across research benchmarks, including WANDR, DSQA-300, and BrowseComp-300. Independent evaluation from Vals AI also shows generalization to research tasks in unseen domains such as finance and law, with Hydra reaching the Pareto frontier on Legal Research Bench v2, ranking first among open-weight models while providing substantial cost savings. Scaling RL for research additionally reveals key insights that standard text-reasoning recipes miss: (i) a trained low-effort model can outperform the untrained base model at max effort; (ii) a joint latency and tool cost penalty reduces multi-agent runtime and leads to emergent organizational behavior as RL training scales; (iii) pricing web tools and model tokens on one scale while filtering tied rollout groups keeps deep research from being cut short by cost penalties; and (iv) at larger total token budgets, one policy trained across reasoning efforts outperforms a separate policy for each effort.

## 내 메모
