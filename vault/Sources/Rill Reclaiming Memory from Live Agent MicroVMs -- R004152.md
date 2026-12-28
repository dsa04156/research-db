---
type: research-source
item_id: 4152
title: "Rill: Reclaiming Memory from Live Agent MicroVMs"
source: "arxiv"
published: "2026-12-24T10:11:46Z"
first_seen: "2026-12-28"
review_status: "pending"
canonical_key: "arxiv:2612.40713"
url: "https://arxiv.org/abs/2612.40713v1"
generated_by: codex-research-db
aliases:
  - "Rill: Reclaiming Memory from Live Agent MicroVMs"
topics:
  - "ai-agents"
---

# Rill: Reclaiming Memory from Live Agent MicroVMs

[원문 열기](https://arxiv.org/abs/2612.40713v1)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-28|2026-12-28]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`GFWF9VEJ`)
- 발행일: 2026-12-24T10:11:46Z
- 저자: Xinkui Zhao, Yifan Zhang, Ruixin Huang
- 식별자: `arxiv:2612.40713`

## 요약·초록

Interactive AI agents frequently leave microVMs idle for seconds while waiting for a language model to choose the next action. At hundreds of concurrent microVMs per host, reclaiming memory during these waits without penalizing the next tool call is difficult: a tool boundary does not authorize discarding persistent desktop or browser state, and evicting a 2 MiB huge page does not mean the next call will need all 512 subpages. We present Rill, a Linux host and guest-host memory manager for live agent microVMs. On the host, Rill combines per-VM tool activity with MGLRU page generations, maps verified zero snapshot extents for huge-page allocation, evicts intact huge pages with batchedArm TLB invalidations, packs cold compressed objects into256 KiB sequential SSD writes via compressed log write-back (CLW), and restores single 4KiB pages on demand under a unified pressure controller. Across the guest-host boundary, Rill's layout-aware, no-split handoff groups per-invocation allocations to coalesce intact 2 MiB blocks for native reporting and returns verified free subpages only in already-fragmented blocks. On a 384-CPU, 1 TiB Arm server, Rill completed 720/768 OSWorld desktop trajectories without a failed step (vs. 0/768 on stock openEuler Linux6.6; memory PSI 0.48% vs. 45.2%, zero stalls vs. 4.1 M) and751/768 WebArena browser trajectories (vs. 698/768; PSI0.68% vs. 29.0%, shell p99 78.9s Vs. 171.0s, zero timeouts or502/504 errors). In controlled replays, guest handoff caused zero THP splits (94.6% vs. 9.9% WebArena THP under legacy ballooning) and cut tool time by 18.2% on OS World and 25.1% on WebArena; at 768 VMs, it lowered OSWorld waiting RSS by 3.3% and CLW writes by 22.7% while raising successor p99 (12.94 to 14.23 s), whereas WebArena showed no handoff gain.

## 내 메모
