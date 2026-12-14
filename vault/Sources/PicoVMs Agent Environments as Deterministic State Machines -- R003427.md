---
type: research-source
item_id: 3427
title: "PicoVMs: Agent Environments as Deterministic State Machines"
source: "arxiv"
published: "2026-12-10T11:57:41Z"
first_seen: "2026-12-14"
review_status: "pending"
canonical_key: "doi:10.48550/arxiv.2612.16603"
url: "https://arxiv.org/abs/2612.16603v1"
generated_by: codex-research-db
aliases:
  - "PicoVMs: Agent Environments as Deterministic State Machines"
topics:
  - "ai-agents"
---

# PicoVMs: Agent Environments as Deterministic State Machines

[원문 열기](https://arxiv.org/abs/2612.16603v1)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-14|2026-12-14]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`X9N9338W`)
- 발행일: 2026-12-10T11:57:41Z
- 저자: Shawn Wanxiang Zhong, Junxuan Liao, Xiangpeng Hao, Andrea C. Arpaci-Dusseau, Remzi H. Arpaci-Dusseau
- 식별자: `doi:10.48550/arxiv.2612.16603`

## 요약·초록

AI agents increasingly run untrusted commands in isolated, ephemeral Linux environments. These environments need to be lightweight, branchable, and reproducible. In existing stacks, heavy, scattered state makes branching costly, and nondeterminism makes past states hard to reproduce. We introduce picoVMs, virtual machines that run these environments as deterministic state machines. PicoVMs co-design the guest kernel and virtual machine monitor (VMM) around three principles. A deviceless interface replaces virtual hardware with hypercalls, funneling all external events through one narrow boundary. Self-contained state keeps everything in guest memory, so branching needs no serialization. Deterministic execution makes state depend only on external events, so a compact journal of them rebuilds any past state. We build Picobox, a picoVM for unmodified Linux container images. Host-coordinated memory management lets the host zero and reclaim memory, so environments start fast and stay small. A direct-access container filesystem shares images across environments and serves files from memory. A host fork branches an environment, sharing unmodified pages copy-on-write. With an 8.5 kLoC kernel and VMM, Picobox runs the reference solutions of 98.7% of 1,067 tasks across six agent benchmarks and replays them identically. Compared with Kata Containers on Firecracker, it cold-starts in 1.58 ms, runs tasks 1.34x faster, packs 178x more idle environments, and branches up to 314x faster. Picobox is open source at https://github.com/picovm/picobox.

## 내 메모
