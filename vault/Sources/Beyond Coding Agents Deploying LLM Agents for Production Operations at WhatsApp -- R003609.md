---
type: research-source
item_id: 3609
title: "Beyond Coding Agents: Deploying LLM Agents for Production Operations at WhatsApp"
source: "arxiv"
published: "2026-12-14T04:01:34Z"
first_seen: "2026-12-16"
review_status: "pending"
canonical_key: "arxiv:2612.21445"
url: "https://arxiv.org/abs/2612.21445v1"
generated_by: codex-research-db
aliases:
  - "Beyond Coding Agents: Deploying LLM Agents for Production Operations at WhatsApp"
topics:
  - "self-evolving-harness"
---

# Beyond Coding Agents: Deploying LLM Agents for Production Operations at WhatsApp

[원문 열기](https://arxiv.org/abs/2612.21445v1)

## 연결

- 주제: [[vault/Topics/Self-evolving harness]]
- 최초 수집: [[vault/Daily/2026-12-16|2026-12-16]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`EGFGCWMZ`)
- 발행일: 2026-12-14T04:01:34Z
- 저자: Aravindan Ilango, Miriam Pena, Iurii Chuiko, Hanlong Zheng, Mike McCall, Aparup Banerjee, Syamla Bandla
- 식별자: `arxiv:2612.21445`

## 요약·초록

Operating large-scale online services is costly and knowledge-intensive: failures cascade along service dependencies and across regions, often surfacing far from their cause, and diagnosing them requires correlating metrics, logs, and continuous code and configuration changes across fragmented tools. Large language model (LLM) agents that interleave reasoning with tool calls suit this iterative, evidence-driven diagnosis. Yet, although coding agents are widely adopted and studied, operations agents remain harder to deploy: they act on live production systems and lack readily available ground truth. This paper presents WaOps, an LLM-based system for investigations and operations, deployed at WhatsApp, which serves more than three billion people through more than a hundred distributed services. WaOps investigates infrastructure alerts as they fire, handling thousands each month, and assists engineers with routine operational tasks. It maintains operational knowledge as version-controlled skills that run unchanged across agent harnesses, enforces platform-level safeguards through a dedicated agent identity, an audited execution environment, and human approval of high-risk changes, and converts recurring failures and engineer feedback into reviewed improvements. In observational studies, WaOps produced an initial alert analysis within a median of about five minutes, and engineers consulted it on a third of the alerts they opened. Against independently built ground truths, it identified the exact root cause for 41% of alerts, or 65% including directionally correct diagnoses, and misled on only 4%, outperforming a general-purpose agent. Alerts on which engineers consulted it cleared 32% sooner at the median. We discuss limitations and distill lessons on portable operational knowledge, proactive investigation, platform-enforced safeguards, and self-improvement from recurring failures.

## 내 메모
