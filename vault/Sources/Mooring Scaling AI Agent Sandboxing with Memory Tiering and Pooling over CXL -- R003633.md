---
type: research-source
item_id: 3633
title: "Mooring: Scaling AI Agent Sandboxing with Memory Tiering and Pooling over CXL"
source: "arxiv"
published: "2026-12-14T06:31:14Z"
first_seen: "2026-12-16"
review_status: "pending"
canonical_key: "doi:10.48550/arxiv.2612.21578"
url: "https://arxiv.org/abs/2612.21578v1"
generated_by: codex-research-db
aliases:
  - "Mooring: Scaling AI Agent Sandboxing with Memory Tiering and Pooling over CXL"
topics:
  - "ai-agents"
---

# Mooring: Scaling AI Agent Sandboxing with Memory Tiering and Pooling over CXL

[원문 열기](https://arxiv.org/abs/2612.21578v1)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-16|2026-12-16]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`9VQAR6P4`)
- 발행일: 2026-12-14T06:31:14Z
- 저자: Igjae Kim, Kwanghoon Choi, Hongjin Kim, Minho Ha, Jeongseob Ahn, Jaehyuk Huh
- 식별자: `doi:10.48550/arxiv.2612.21578`

## 요약·초록

AI agents execute commands in sandboxes, typically microVMs, which wait for the LLM or a user for most of their lifetime while holding all of their memory. Memory therefore limits how many sandboxes a node can host, and short bursts of commands still exceed its cores. Snapshots and compression reclaim this memory, but the restore before the next command often takes longer than the command itself. Adding CXL memory to each node avoids the restore, but the idle pages of waiting sandboxes remain in DRAM, and one node can exhaust its memory or cores while another has spare capacity. We present Mooring, which builds on the insight that, while a sandbox waits, its memory need not stay in DRAM and its next command need not run on the same node. Within a node, memory tiering moves the pages of the longest-waiting sandboxes to CXL memory under memory pressure, where the next command accesses them without a restore. Across nodes, memory pooling shares the CXL memory, which absorbs imbalance in memory demand and enables lightweight migration: a waiting sandbox resumes on a node with idle cores and accesses its pooled memory in place. In our evaluation on a two-node testbed with a shared CXL memory device, Mooring hosted 3.6x as many sandboxes as a baseline that reserves their memory in DRAM. Commands took 1.27x their DRAM-only time, compared with 4.05x with snapshots, and pooling and migration reduced this slowdown from 1.44x to 1.28x under imbalanced load.

## 내 메모
