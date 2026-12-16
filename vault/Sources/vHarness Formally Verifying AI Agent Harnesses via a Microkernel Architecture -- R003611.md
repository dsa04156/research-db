---
type: research-source
item_id: 3611
title: "vHarness: Formally Verifying AI Agent Harnesses via a Microkernel Architecture"
source: "arxiv"
published: "2026-12-13T08:57:42Z"
first_seen: "2026-12-16"
review_status: "pending"
canonical_key: "arxiv:2612.20556"
url: "https://arxiv.org/abs/2612.20556v1"
generated_by: codex-research-db
aliases:
  - "vHarness: Formally Verifying AI Agent Harnesses via a Microkernel Architecture"
topics:
  - "self-evolving-harness"
  - "ai-agents"
---

# vHarness: Formally Verifying AI Agent Harnesses via a Microkernel Architecture

[원문 열기](https://arxiv.org/abs/2612.20556v1)

## 연결

- 주제: [[vault/Topics/Self-evolving harness]], [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-16|2026-12-16]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`2SMT7EPU`)
- 발행일: 2026-12-13T08:57:42Z
- 저자: Hengbin Zhang, Dong Du, Erhu Feng, Ming Fu, Yubin Xia, Haibo Chen
- 식별자: `arxiv:2612.20556`

## 요약·초록

Agent harnesses control what large language models (LLMs) see and what they can do on a user's machine. Bugs in a harness can silently corrupt agent reasoning and local execution. E.g., mis-paired tool results can cause repeated work that burns tokens without progress, while unrevoked tool calls can modify files after user cancellation. Preventing these failures requires async safety, a new correctness property we define for agent harnesses. However, achieving async safety is as error-prone as concurrent programming: events can mutate shared control state while a handler waits on I/O. Existing harnesses such as Pi and DeepSeek Harness have repeatedly fixed bugs that violate async safety. We observe that while harness ecosystems (e.g., UIs and plugins) are massive and evolve rapidly, the stateful core governing async safety is compact and stable, motivating a microkernel-like split between unverified harness services and a formally verified harness kernel. We present vHarness, which isolates the control logic governing async safety in a small, verified per-session kernel while host services perform I/O asynchronously. To prove async safety in Verus, we use a three-layer verification architecture that establishes interrupt-safe causal refinement for each run-to-completion kernel call, uses induction over call sequences to prove safety across asynchronous interruptions, and composes the kernel with a model of the asynchronous host. Under these rules, the composition proof extends kernel guarantees to external effects such as tool launches. We apply vHarness to Pi and DeepSeek Harness to build veriPi and veriDSH. Across both integrations, all 17,719 upstream tests pass and all 63 evaluated failure scenarios are blocked. vHarness prevents 440 of 846 (52.0%) historical bugs in Pi and DSH, and adds only ~1 ms of turn latency (<0.5% end-to-end overhead).

## 내 메모
