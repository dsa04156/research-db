---
type: research-source
item_id: 4367
title: "Spatial Strategies, Not Actions: Vector-Quantized Geodesics as Tools for LLM-Driven Agents"
source: "openalex"
published: "2027-01-01"
first_seen: "2026-12-31"
review_status: "pending"
canonical_key: "doi:10.32604/cmes.2027.094224"
url: "https://doi.org/10.32604/cmes.2027.094224"
generated_by: codex-research-db
aliases:
  - "Spatial Strategies, Not Actions: Vector-Quantized Geodesics as Tools for LLM-Driven Agents"
topics:
  - "ai-agents"
---

# Spatial Strategies, Not Actions: Vector-Quantized Geodesics as Tools for LLM-Driven Agents

[원문 열기](https://doi.org/10.32604/cmes.2027.094224)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-31|2026-12-31]]
- 수집 채널: `openalex`
- 검토 상태: `pending`
- Zotero: created (`TKJSBFMD`)
- 발행일: 2027-01-01
- 저자: Gabriel Turinici
- 식별자: `doi:10.32604/cmes.2027.094224`

## 요약·초록

Large language model (LLM) based agents are often criticized for lacking spatial understanding and mainly exploiting statistical text patterns. We investigate their spatial comprehension through an architecture combining geometrical tools with an LLM serving as a high-level orchestrator in a grid-world environment. The agent first collects geodesic trajectories, which are then vector-quantized to extract a small set of representative prototypes. Offline, the LLM associates a natural language description with each prototype, which turns it into a tool. Online, the LLM chooses the appropriate tool conditioned on the current partial observation and goal, and primitive actions execute the multi-step trajectory associated with the chosen tool. From an agentic AI perspective, this approach separates learning into two levels: tool discovery handled through unsupervised quantization of trajectories, while reasoning and decision-making are handled by the LLM. We test the approach in a partially observable, dynamic 2D grid environment with an open vision-language model (Qwen3.6-35B-A3B). Without geometric tools, a non-reasoning configuration reaches the goal in 2% of 100 episodes. Adding the geometric tools with reasoning raises this to 66%, each decision taking about 5.5 min. The geometric toolkit also allows the construction of an efficient deterministic collision check that removes unsafe tools before the LLM decides. With this check, a non-reasoning configuration reaches 68% in about 5 s per decision, improving both quality and decision time. This is not significantly different from the reasoning configuration with the check (65%), nor from a non-LLM Monte Carlo planner that is also given the exact goal cell (75%). Choosing at random among the same safe tools reaches the goal in only 36% of episodes, so the LLM contributes beyond the filter. These results evaluate the integrated framework; they do not isolate the contribution of vector quantization relative to other ways of building the tool library.

## 내 메모
