---
type: research-source
item_id: 4195
title: "Full-Duplex Agents: Rethinking the Agent Harness from Turns to Streams"
source: "openalex"
published: "2026-12-26"
first_seen: "2026-12-29"
review_status: "pending"
canonical_key: "doi:10.5281/zenodo.25646981"
url: "https://doi.org/10.5281/zenodo.25646981"
generated_by: codex-research-db
aliases:
  - "Full-Duplex Agents: Rethinking the Agent Harness from Turns to Streams"
topics:
  - "self-evolving-harness"
---

# Full-Duplex Agents: Rethinking the Agent Harness from Turns to Streams

[원문 열기](https://doi.org/10.5281/zenodo.25646981)

## 연결

- 주제: [[vault/Topics/Self-evolving harness]]
- 최초 수집: [[vault/Daily/2026-12-29|2026-12-29]]
- 수집 채널: `openalex`
- 검토 상태: `pending`
- Zotero: created (`JC9XGX3Q`)
- 발행일: 2026-12-26
- 저자: Kechi Zhang
- 식별자: `doi:10.5281/zenodo.25646981`

## 요약·초록

Multimodal foundation models are shifting from discrete turn-taking chat systems toward continuous full-duplex streams, where live video perception and uninterrupted user speech overlap with real-time browser actions. However, existing agent harnesses remain built around a blocking request-response loop: verbose JSON tool calls, synchronous plugin hooks, and slow tool waits stall token generation, while mid-session screenshot insertions evict cached attention prefixes and spoken corrections cannot cancel actions already in flight. In full-duplex agents, real-time responsiveness becomes the foremost priority of the harness: tool execution and plugin hooks must never drag down the streaming model. We rethink the agent harness from discrete turns to continuous streams across Rust, TypeScript, and Python, with 22 core safety invariants formally verified in Anthropic's Rattle and AnTT cubical proof assistant. Fast UI actions (<1 ms clicks and visual highlights) execute inline on the live stream, whereas slow operations (5 s confirmation gates and background file writes) detach asynchronously off-loop and return only actionable state-change receipts. A monotonic integer epoch cancels superseded work immediately on user barge-in while keeping conversation history append-only so GPU prefix KV caches stay warm during ongoing speech. Evaluated locally on an Apple Mac mini (M4 Pro, 64 GB) across 8.7B omni-modal and 4B vision-language models over 34 Mandarin and English spoken streams (170 checkpoints), a 4-tier continuous cadence stress sweep (89% active speech duty cycle at 0.24 s breath gaps), the full splits of Full-Duplex-Bench-v3 (100 human disfluent recordings), ScreenSpot-Pro (1,581 desktop tasks), and REAL Bench v2 (121 web tasks), plus unpaused 60 fps Chrome Dino, our streaming harness lifts completion by +50.0 to +68.0 percentage points over a feature-matched, prefix-cached turn-locked baseline at 165 ms warm median TTFT while cutting output token cost by 79.9%. Project Page & Paper PDF: https://zkcpku.github.io/OpenWebSkydive/Source Code, Proofs & Benchmarks: https://github.com/zkcpku/OpenWebSkydive

## 내 메모
