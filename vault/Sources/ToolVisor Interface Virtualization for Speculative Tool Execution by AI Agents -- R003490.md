---
type: research-source
item_id: 3490
title: "ToolVisor: Interface Virtualization for Speculative Tool Execution by AI Agents"
source: "arxiv"
published: "2026-12-10T20:34:10Z"
first_seen: "2026-12-15"
review_status: "pending"
canonical_key: "doi:10.48550/arxiv.2612.17637"
url: "https://arxiv.org/abs/2612.17637v1"
generated_by: codex-research-db
aliases:
  - "ToolVisor: Interface Virtualization for Speculative Tool Execution by AI Agents"
topics:
  - "ai-agents"
---

# ToolVisor: Interface Virtualization for Speculative Tool Execution by AI Agents

[원문 열기](https://arxiv.org/abs/2612.17637v1)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-15|2026-12-15]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`9IBRMA4U`)
- 발행일: 2026-12-10T20:34:10Z
- 저자: Suman Nath, Shilpa Prabandham, Leonardo de Oliveira Nunes, Ranveer Chandra, Gabriel Batista de Almeida, Anita Rajan, Prakul Gupta, Aditi Jain, Loc Huynh, Angels de Luis Balaguer, Khushboo Aggarwal, Alina Zaieva, Tusher Chakraborty
- 식별자: `doi:10.48550/arxiv.2612.17637`

## 요약·초록

AI agents increasingly call tools that modify external services. Training, evaluation, and planning often need to execute such calls speculatively: observing their consequences without exposing their side effects. Because live writes can be irreversible, current practice replaces real tools with mocks, which lack live state and drift from real service behavior. We present ToolVisor, which makes live write tools safe for speculative execution by virtualizing tool interfaces rather than the underlying services. Without releasing writes or replicating service state, ToolVisor keeps each write's effects in a session-private log and merges them into live read responses, so dependent calls observe speculative changes. A shared runtime provides stable identities for objects that do not yet exist and controlled release of deferred writes; service-specific handlers define how each write changes later reads. We also characterize when speculative reads can be reconstructed exactly and what handlers do otherwise. ToolVisor is deployed in Microsoft's Copilot Tuning, where it virtualizes 713 tools across 26 tool servers and, in one tenant, served 12.28 million tool calls in November 2026. Tuning with virtualized tools instead of mocks raises task pass rates from 66.7% to 83.3% for model tuning and from 38.2% to 48.0% for skill tuning. In inference-time search, virtualization lets tree search explore alternative writes before committing, raising pass@1 on 600 AutomationBench tasks from 48.6% to 77.0%. In production tuning, virtualization also cuts per-trajectory tool latency by 11% across 548 trajectories. Handlers need a median of 598 lines per tool server, and inspection finds that exact reconstruction is possible for 96.5% of tools; the rest, mostly search tools, depend on service semantics that their interfaces do not expose.

## 내 메모
