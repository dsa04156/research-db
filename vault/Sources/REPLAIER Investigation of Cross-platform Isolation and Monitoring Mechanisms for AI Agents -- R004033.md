---
type: research-source
item_id: 4033
title: "REPLAIER: Investigation of Cross-platform Isolation and Monitoring Mechanisms for AI Agents"
source: "arxiv"
published: "2026-12-21T10:01:54Z"
first_seen: "2026-12-23"
review_status: "pending"
canonical_key: "doi:10.48550/arxiv.2612.34437"
url: "https://arxiv.org/abs/2612.34437v1"
generated_by: codex-research-db
aliases:
  - "REPLAIER: Investigation of Cross-platform Isolation and Monitoring Mechanisms for AI Agents"
topics:
  - "ai-agents"
---

# REPLAIER: Investigation of Cross-platform Isolation and Monitoring Mechanisms for AI Agents

[원문 열기](https://arxiv.org/abs/2612.34437v1)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-23|2026-12-23]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`F7PCXSDU`)
- 발행일: 2026-12-21T10:01:54Z
- 저자: Fabio Aliberti, Utkarsh Gupta, Lara Magdalena Lazier, Aritra Dhar
- 식별자: `doi:10.48550/arxiv.2612.34437`

## 요약·초록

AI agents execute code, commands, and API calls chosen by an LLM. Prompt injection or hallucination can steer the LLM's decisions toward malicious actions. Existing defenses are limited: guardrails are probabilistic, and monitoring models can be prompt-injected. Sandboxes limit the tool's capability and reach, but their isolation mechanisms are static and cannot distinguish benign from malicious operations. Runtime system-call and network tracing, by contrast, expose real-time tool behavior. This can serve as an audit log and enable the harness to intercept the tool in case of suspicious behavior. Tracers differ in what they can observe, their trust assumptions, and overhead, while the isolation mechanism decides whether and how a tracer can run. We study every supported combination of five isolation mechanisms and four system-call tracers to identify combinations suitable for deployment. We observe that running agent workloads is not only non-deterministic, preventing one-to-one comparison, but also costly, which inhibits large datasets and repetitive runs. We build REPLAIER, which replays recorded agent runs without LLM inference to measure each combination's cost, and a discrete-event simulator that projects this cost onto a cluster of agents. Our simulation shows the price of these combinations for a single-host and a scale-out agent deployment scenario.

## 내 메모
