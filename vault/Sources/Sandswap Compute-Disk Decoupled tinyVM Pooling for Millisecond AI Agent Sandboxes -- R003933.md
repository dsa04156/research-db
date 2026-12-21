---
type: research-source
item_id: 3933
title: "Sandswap: Compute-Disk Decoupled tinyVM Pooling for Millisecond AI Agent Sandboxes"
source: "arxiv"
published: "2026-12-18T02:12:49Z"
first_seen: "2026-12-22"
review_status: "pending"
canonical_key: "arxiv:2612.29884"
url: "https://arxiv.org/abs/2612.29884v1"
generated_by: codex-research-db
aliases:
  - "Sandswap: Compute-Disk Decoupled tinyVM Pooling for Millisecond AI Agent Sandboxes"
topics:
  - "ai-agents"
---

# Sandswap: Compute-Disk Decoupled tinyVM Pooling for Millisecond AI Agent Sandboxes

[원문 열기](https://arxiv.org/abs/2612.29884v1)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-22|2026-12-22]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`PNURTQ6W`)
- 발행일: 2026-12-18T02:12:49Z
- 저자: Chaoyi Huang, Gangyi Luo
- 식별자: `arxiv:2612.29884`

## 요약·초록

AI agents do millisecond-scale work between second-scale LLM waits. A bare-metal Claude Code trace makes the mismatch concrete: 54.31 s of LLM calls, 0.30 s of exclusive tool execution, and 1.1-1.3 ms for a Python source-file read or write. Stateful sandbox systems resume a full microVM before such work; published reference figures are approximately 570 ms on E2B and less than 500 ms on Agent Substrate, so over 99% of compute time can be spent swapping state rather than doing agent work. This report presents Sandswap, a compute-disk decoupled tinyVM pooling architecture. A tinyVM is not a smaller microVM: it is a stateless, hardware-isolated execution slot that runs a custom-hardened Linux kernel but has no persistent disk and only a PID 1 Warden at rest. Sandswap keeps a resident clean tinyVM pool and hot-swaps each agent's SandFS (the agent's rootfs) through virtio-fs. Warm gateway P95 is 0.88-0.96 ms, cold P95 is 1.99-2.19 ms, and asynchronous swap-out is approximately 3.1 ms; one tinyVM reaches up to 183 reuses/s under ideal pacing and 50-100 agent reuses/s under realistic traffic. In the bare-metal Claude Code run, Sandswap-layer overhead is 8.2 ms across six sandbox calls, a mean of 1.37 ms per call and less than 0.1% of the agent loop. This report details the mechanism, the four-layer isolation stack, and the design choices that make the swap path ultra-low-latency.

## 내 메모
