---
type: research-source
item_id: 3628
title: "AgentMerge: Topology-Agnostic Role Merging for Token-Efficient LLM-based Multi-Agent Systems"
source: "arxiv"
published: "2026-12-14T12:00:43Z"
first_seen: "2026-12-16"
review_status: "pending"
canonical_key: "arxiv:2612.22073"
url: "https://arxiv.org/abs/2612.22073v1"
generated_by: codex-research-db
aliases:
  - "AgentMerge: Topology-Agnostic Role Merging for Token-Efficient LLM-based Multi-Agent Systems"
topics:
  - "ai-agents"
---

# AgentMerge: Topology-Agnostic Role Merging for Token-Efficient LLM-based Multi-Agent Systems

[원문 열기](https://arxiv.org/abs/2612.22073v1)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-16|2026-12-16]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`WJ2HWPXW`)
- 발행일: 2026-12-14T12:00:43Z
- 저자: Donghwa Kang, Mingyu Jun, Doohyun Kim, Hyeongboo Baek, Brent ByungHoon Kang
- 식별자: `arxiv:2612.22073`

## 요약·초록

Large language model (LLM)-based multi-agent systems (MAS) achieve high accuracy by assembling agents with diverse roles, much as humans collaborate. However, overly fine-grained roles cause agents to behave inefficiently, and token usage grows disproportionately relative to the resulting accuracy gains. Existing methods optimize a MAS by generating or removing nodes and edges, but they treat each role as an atomic unit and thus cannot consolidate multiple roles into one. We introduce role merging as a new paradigm for LLM-based MAS optimization, and propose AgentMerge, which merges multiple roles into a single composite role to reduce token usage while preserving the functionality of each agent. AgentMerge learns which roles to merge offline in a topology-agnostic manner, and at runtime further merges agent nodes with similar outputs without additional training, exploiting the given topology. Extensive experiments across six benchmarks with Deepseek-V3 as the backbone LLM show thatAgentMerge achieves higher average accuracy than stateof-the-art post-pruning methods while using 47.1%-56.1% fewer tokens. AgentMerge also remains effective across diverse MAS topologies without re-optimization.

## 내 메모
