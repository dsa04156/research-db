---
type: research-source
item_id: 4099
title: "Multi-Level Fault Diagnosis for LLM-based Multi-Agent Systems"
source: "arxiv"
published: "2026-12-22T01:39:02Z"
first_seen: "2026-12-24"
review_status: "pending"
canonical_key: "arxiv:2612.36100"
url: "https://arxiv.org/abs/2612.36100v1"
generated_by: codex-research-db
aliases:
  - "Multi-Level Fault Diagnosis for LLM-based Multi-Agent Systems"
topics:
  - "ai-agents"
---

# Multi-Level Fault Diagnosis for LLM-based Multi-Agent Systems

[원문 열기](https://arxiv.org/abs/2612.36100v1)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-24|2026-12-24]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`MZ88QXUA`)
- 발행일: 2026-12-22T01:39:02Z
- 저자: Wenbo Wu, Xiaotao Shan, Yizhou Ma, George Konstantinidis
- 식별자: `arxiv:2612.36100`

## 요약·초록

LLM-based multi-agent systems rely on agents and collaboration protocols, but their performance frequently deteriorates during deployment. When failures happen, whether an agent lacks resources, a protocol executes incorrectly, or a handoff fails, locating the root cause is difficult because different faults can produce the same failed outcomes. To solve this problem, we propose a Bayesian framework for diagnosing persistent faults by comparing reference and audit task executions. Instead of only looking at final team outcomes, our approach uses multiple evidence sources: verified member answers, execution conformance, and delivery records. A joint model separates reference reliability from new deterioration at the agent, protocol, and compatibility levels, accounting for the uncertainty in both. The framework combines these estimated performance drops with scope checks and duplicate-signal controls to assign a fault-level diagnosis, and abstains when evidence is insufficient. Experiments with controlled faults in code generation and mathematical reasoning show that our framework achieves higher fault-level accuracy and fewer off-scope alerts than an evidence-matched statistical detector and two LLM-as-a-judge evaluators.

## 내 메모
