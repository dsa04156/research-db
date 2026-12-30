---
type: research-source
item_id: 4294
title: "Bounded AI Agents for Small Security Teams: An Open-Source Agentic SOC on a Basic SIEM"
source: "arxiv"
published: "2026-12-28T17:28:17Z"
first_seen: "2026-12-30"
review_status: "pending"
canonical_key: "arxiv:2612.45199"
url: "https://arxiv.org/abs/2612.45199v1"
generated_by: codex-research-db
aliases:
  - "Bounded AI Agents for Small Security Teams: An Open-Source Agentic SOC on a Basic SIEM"
topics:
  - "ai-agents"
---

# Bounded AI Agents for Small Security Teams: An Open-Source Agentic SOC on a Basic SIEM

[원문 열기](https://arxiv.org/abs/2612.45199v1)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-30|2026-12-30]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`P5GBZ694`)
- 발행일: 2026-12-28T17:28:17Z
- 저자: Edwin Kairu, Noah Shumba
- 식별자: `arxiv:2612.45199`

## 요약·초록

Security teams protecting Digital Public Infrastructure in resource-constrained regions, such as much of sub-Saharan Africa, face far more SIEM alerts than they can read, with few analysts and little budget for commercial AI products. We present an open-source agentic security operations system built for that setting and running on the free (Basic) license of the Elastic Stack. A triage agent groups new alerts by host every hour, asks a language model for a verdict, and closes routine alerts with a label that keeps them reviewable. An investigation agent takes the hosts judged malicious or inconclusive, runs its own read-only queries through a fixed set of typed tools, and opens a case whose statements cite the queries behind them. When the SIEM cannot answer a question, a fleet of security nodes carries the case to the host itself: each node polls the orchestrator over mutual TLS, runs a bounded, read-only investigation loop with no shell, and posts its finding back to the case. Analysts read, question and steer the system from a web assistant under their own SIEM permissions. They can also contain a host or reverse an attacker's changes, through a separate service that accepts only single-use approvals and that no model can reach. We report a two-week pilot on two deployments in one academic SOC: 3,132 triage reports and 585 investigations with four hosted models. The share of investigations left inconclusive, which analysts must review, ranged from 9% to 76% across models and periods, and on the same hosts it fell from 74% to 10% between model families. During an authorized penetration test, the system opened a case for both hosts on which the tester gained root access, and a security node reported the exact privileged commands. We also describe failure modes that we believe generalize to agentic security deployments. The accuracy of the verdicts has not yet been measured.

## 내 메모
