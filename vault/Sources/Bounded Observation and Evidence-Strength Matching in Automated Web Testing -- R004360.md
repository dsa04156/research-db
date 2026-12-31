---
type: research-source
item_id: 4360
title: "Bounded Observation and Evidence-Strength Matching in Automated Web Testing"
source: "arxiv"
published: "2026-12-29T09:13:50Z"
first_seen: "2026-12-31"
review_status: "pending"
canonical_key: "arxiv:2612.46261"
url: "https://arxiv.org/abs/2612.46261v1"
generated_by: codex-research-db
aliases:
  - "Bounded Observation and Evidence-Strength Matching in Automated Web Testing"
topics:
  - "ai-agents"
---

# Bounded Observation and Evidence-Strength Matching in Automated Web Testing

[원문 열기](https://arxiv.org/abs/2612.46261v1)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-31|2026-12-31]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`QQKQ2M9V`)
- 발행일: 2026-12-29T09:13:50Z
- 저자: Cheng Li, Jiexiong Liu, Yixuan Chen, Ziheng Huang
- 식별자: `arxiv:2612.46261`

## 요약·초록

Automated web testing is increasingly delegated to tool-using agents, yet the conclusions produced by existing harnesses are routinely stronger than the evidence that supports them. An action that returns successfully, a page that changes in any way, or an endpoint that answers with a success status is commonly recorded as a pass, even when the expected condition already held before the action, when no expectation was declared at all, or when the observation window simply expired. This paper presents a testing method in which every conclusion is derived from an explicitly bounded observation and is never stronger than the evidence collected within it. The method establishes an isolated headless session over a loopback-only protocol channel, subjects every request to a request-level authorization gate, verifies action preconditions in an isolated execution world, separates causal verification from the observation of terminal states, jointly verifies negative business constraints through rejection, feedback freshness, and declared invariants, and reduces outcomes to six states by a fixed priority. We formalize the decision criteria, analyse the failure modes that each criterion excludes, and discuss the limits of the approach. The resulting procedure produces reports that can be audited step by step.

## 내 메모
