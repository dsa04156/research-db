---
type: research-source
item_id: 4285
title: "Cyrene: Policy Compliance under Agent Context Compaction via Rule Externalization and Enforcement"
source: "arxiv"
published: "2026-12-26T12:49:13Z"
first_seen: "2026-12-30"
review_status: "pending"
canonical_key: "arxiv:2612.42782"
url: "https://arxiv.org/abs/2612.42782v1"
generated_by: codex-research-db
aliases:
  - "Cyrene: Policy Compliance under Agent Context Compaction via Rule Externalization and Enforcement"
topics:
  - "self-evolving-harness"
---

# Cyrene: Policy Compliance under Agent Context Compaction via Rule Externalization and Enforcement

[원문 열기](https://arxiv.org/abs/2612.42782v1)

## 연결

- 주제: [[vault/Topics/Self-evolving harness]]
- 최초 수집: [[vault/Daily/2026-12-30|2026-12-30]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`4K2IX26V`)
- 발행일: 2026-12-26T12:49:13Z
- 저자: Shenrui Ma, Chong Shi, Qianshan Wei, Tao Wang, Qi Li
- 식별자: `arxiv:2612.42782`

## 요약·초록

Language model agents use context compaction to manage long interactions. Even when a summary retains a user's instructions, the agent may issue tool calls that violate them. To understand this gap, we conduct a mechanistic analysis of how compaction affects decision-making during tool use. First, after compaction, agents attend less to rules in summaries and more often invoke tools prematurely. Second, agents may supply non-compliant arguments even for permitted tools. Specifically, compaction shifts hidden states in nearly orthogonal directions across tasks during argument generation, limiting the transferability of steering. Once generated, the arguments themselves help retrieve the applicable rules. To align tool calls with user instructions, we propose Cyrene, a training-free agent harness that preserves and enforces task-specific rules. To keep rules salient, Deterministic Rule Externalizer preserves them verbatim as system-level instructions. Since prior interactions can determine permissions, Provenance-Indexed Memory Compiler links verified facts to their source turns. To prevent violations after tool selection, Archive-Grounded Policy Enforcer checks arguments against retrieved rules and corrects conflicting values before execution. Our evaluation spans five benchmarks. On ARCBench-100K, Cyrene achieves a 1.0% violation rate and 100% rule retention across six models. Overall, Cyrene improves policy compliance while preserving task performance under substantial context compression. Code will be released on GitHub.

## 내 메모
