---
type: research-source
item_id: 3608
title: "RSI-Drift: Do Recursively Self-Improving Agents Evolve in the Right Direction When the World Changes?"
source: "arxiv"
published: "2026-12-14T08:45:36Z"
first_seen: "2026-12-16"
review_status: "pending"
canonical_key: "doi:10.48550/arxiv.2612.21771"
url: "https://arxiv.org/abs/2612.21771v1"
generated_by: codex-research-db
aliases:
  - "RSI-Drift: Do Recursively Self-Improving Agents Evolve in the Right Direction When the World Changes?"
topics:
  - "self-evolving-harness"
---

# RSI-Drift: Do Recursively Self-Improving Agents Evolve in the Right Direction When the World Changes?

[원문 열기](https://arxiv.org/abs/2612.21771v1)

## 연결

- 주제: [[vault/Topics/Self-evolving harness]]
- 최초 수집: [[vault/Daily/2026-12-16|2026-12-16]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`JTEUKPBU`)
- 발행일: 2026-12-14T08:45:36Z
- 저자: Xianyang Liu, Shangding Gu
- 식별자: `doi:10.48550/arxiv.2612.21771`

## 요약·초록

Agents based on large language models (LLMs) have achieved strong results on long-horizon tasks, and recursive self-improvement goes further: agents refine not only their skills and experience but also the very mechanism that produces these improvements. Existing benchmarks, however, evaluate this ability in fixed environments, leaving a key question open: when the environment changes silently, does recursive self-improvement still move the agent in the right direction? We propose RSI-Drift, a unified framework and benchmark of 165 multi-round tasks across e-commerce, software deployment, and ML pipelines, in which an agent operates a simulated Web platform through its HTTP-style API while maintaining its own skills, notes, and improvement procedure. Every change is adapted from the real change history or documented API behavior of platforms such as Saleor, GitHub, and MLflow and verified to be solvable and discoverable. Running the same agent from a shared checkpoint in a world with the change and in one without it isolates the effect of the change, and a modular design lets environments, changes, and self-improvement strategies be extended independently. Experiments with eight proprietary and open-weight models show that agents are reliable while the environment holds still, but after a silent change, accuracy on the same work falls from 91-100% to 41-60% for proprietary models. The drop stems from not noticing the change rather than from inability: agents keep running their old skills and report more than 83% of their wrong results as done. Letting agents rewrite their own improvement procedure helps only some models, and none regains its accuracy in the unchanged environment. Code, dataset, and tutorial are available at: https://github.com/SAIL-Research-Lab/RSI-Drift

## 내 메모
