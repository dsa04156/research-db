---
type: research-source
item_id: 3923
title: "SnapWeave: Cross-Snapshot Page Sharing for Agent Sandboxes"
source: "arxiv"
published: "2026-12-18T09:34:55Z"
first_seen: "2026-12-22"
review_status: "pending"
canonical_key: "arxiv:2612.30388"
url: "https://arxiv.org/abs/2612.30388v1"
generated_by: codex-research-db
aliases:
  - "SnapWeave: Cross-Snapshot Page Sharing for Agent Sandboxes"
topics:
  - "ai-agents"
---

# SnapWeave: Cross-Snapshot Page Sharing for Agent Sandboxes

[원문 열기](https://arxiv.org/abs/2612.30388v1)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-22|2026-12-22]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`ZQ97J9PK`)
- 발행일: 2026-12-18T09:34:55Z
- 저자: Zhanbo Wang, Kai Lv, Jiangyun Zhu, Chengguang Xu, Feng Jin, Mingyu Li
- 식별자: `arxiv:2612.30388`

## 요약·초록

Sandboxes provide isolated environments in which AI agents run tools and interact with applications. With memory snapshots, agents can resume or branch sandbox execution without rebuilding runtime state. Snapshots in the same lineage share many disk blocks through reflink extents, yet Linux's inode-indexed page cache can cause VMs restored from distinct snapshot files to cache separate copies of the same inherited page. Sharing cached pages across reflinked files has long stalled on mutable-file hazards such as in-place writes and offset shifts. Our insight is that agent memory snapshots are immutable and mapped privately (with writes isolated via copy-on-write). This shifts sharing to page fault routing while keeping every folio under one canonical source inode. We present SnapWeave, which routes faults on the same inherited page to a common file and offset across VMs restored from different snapshots. An offline index derived from filesystem extents records the source of each shared range without changing the snapshot format. By consulting this index at fault time, SnapWeave uses one private mapping per guest memory region, avoiding the overhead of thousands of per-range mappings. To support multiple sources per mapping, SnapWeave bounds readahead to each source range, tracks reverse mappings per source file for reclaim, and retains source files needed by active VMs. Across ten coding, retrieval, browser, and desktop tasks, SnapWeave reduces the mean execution memory footprint of VMs running concurrently from three distinct checkpoints by 9.9-30.6% versus standard per-snapshot mmap restoration. In sequential restores of a desktop task, it cuts snapshot bytes read and final snapshot cache occupancy by roughly 40%. When provisioning 64 VMs concurrently, it adds at most 4.8% latency over standard restoration and is $2.1\times$ faster than an optimized per-range mapping design.

## 내 메모
