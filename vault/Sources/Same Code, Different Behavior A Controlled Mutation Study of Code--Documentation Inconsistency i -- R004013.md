---
type: research-source
item_id: 4013
title: "Same Code, Different Behavior: A Controlled Mutation Study of Code--Documentation Inconsistency in Coding Agents"
source: "arxiv"
published: "2026-12-20T14:53:04Z"
first_seen: "2026-12-23"
review_status: "pending"
canonical_key: "arxiv:2612.33345"
url: "https://arxiv.org/abs/2612.33345v1"
generated_by: codex-research-db
aliases:
  - "Same Code, Different Behavior: A Controlled Mutation Study of Code--Documentation Inconsistency in Coding Agents"
topics:
  - "self-evolving-harness"
---

# Same Code, Different Behavior: A Controlled Mutation Study of Code--Documentation Inconsistency in Coding Agents

[원문 열기](https://arxiv.org/abs/2612.33345v1)

## 연결

- 주제: [[vault/Topics/Self-evolving harness]]
- 최초 수집: [[vault/Daily/2026-12-23|2026-12-23]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`XB3QCTVV`)
- 발행일: 2026-12-20T14:53:04Z
- 저자: Zongyi Lyu, Congying Xu, Zhenlan Ji, Songqiang Chen, Liwen Wang, Yige Chen, Shuai Wang, Shing-Chi Cheung
- 식별자: `arxiv:2612.33345`

## 요약·초록

Coding agents frequently read repository documentation during multi-step execution, yet code and documentation may become inconsistent during software evolution. Prior studies examine code--documentation inconsistency primarily under fixed contexts or single invocations, leaving its impact on long-horizon agent execution unclear. We propose FABI, the first reality-grounded controlled mutation \textbf{F}ramework for studying repository-level \textbf{A}gent \textbf{B}ehavior under code--documentation \textbf{I}nconsistency. Grounded in historical inconsistencies, FABI identifies task-relevant mutation locations, models semantic scope and repository distribution, and prioritizes informative mutations through behavior-guided exploration. We apply FABI to SWE-Agent, Codex, and OpenCode to investigate execution behavior and failure mechanisms. We find that (1) inconsistency affects more than task success: 32.7\%--41.6\% of resolved runs exhibit documentation-induced behavioral deviations, yet agents explicitly recognize the conflict in at most 7.54\% of affected runs; (2) agent harnesses can shape how inconsistency propagates into downstream actions and failures; and (3) cross-entity inconsistencies are harder to recover from, while increasing stale-replica coverage amplifies the impact of inconsistency. These findings motivate verifying documentation-derived assumptions against executable evidence, evaluating agent behavior beyond task success, and synchronizing duplicated documentation as a consistency unit. We demonstrate the practical utility of FABI through an edit-boundary verification mechanism that achieves a 45.7\% repair pass@1 on held-out failed executions. Our work establishes code--documentation inconsistency as an important factor in repository-level agent execution and provides actionable guidance for designing and evaluating reliable coding agents.

## 내 메모
