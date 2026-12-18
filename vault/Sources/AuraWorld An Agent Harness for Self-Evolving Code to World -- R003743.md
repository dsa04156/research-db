---
type: research-source
item_id: 3743
title: "AuraWorld: An Agent Harness for Self-Evolving Code to World"
source: "arxiv"
published: "2026-12-16T14:52:08Z"
first_seen: "2026-12-18"
review_status: "pending"
canonical_key: "arxiv:2612.26709"
url: "https://arxiv.org/abs/2612.26709v1"
generated_by: codex-research-db
aliases:
  - "AuraWorld: An Agent Harness for Self-Evolving Code to World"
topics:
  - "self-evolving-harness"
---

# AuraWorld: An Agent Harness for Self-Evolving Code to World

[원문 열기](https://arxiv.org/abs/2612.26709v1)

## 연결

- 주제: [[vault/Topics/Self-evolving harness]]
- 최초 수집: [[vault/Daily/2026-12-18|2026-12-18]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`ICKFDF2P`)
- 발행일: 2026-12-16T14:52:08Z
- 저자: Yaqi Zhao, Zeyue Tian, Lin Wang, Mingzhe Zheng, Mengtian Li, Weijia Chen, Ziyu Wan, Qifeng Chen, Hongyu Liu
- 식별자: `arxiv:2612.26709`

## 요약·초록

In code-driven world models, coding agents author a world as an executable program whose coarse proxy videos guide a video diffusion model toward realistic observations. As the creator of this world, the agent should be responsible for observing it, revising it, and making it increasingly realistic and faithful to its intended design. We introduce AuraWorld, an agent harness for self-evolving code world models in which agents leverage their coding and review capabilities to continually improve the video diffusion model that renders code-defined worlds. Specifically, placing the agent at the center of world creation, our harness optimizes a dedicated renderer for each world so that the renderer adapts to the agent's imagination. Starting from a single reference image, agents first build an executable world with validated task proxies, then train a lightweight world-specific adapter over iterative rounds. In each round, the current renderer generates proxy-video pairs, which agents review and repair to curate training data. By tackling increasingly challenging tasks guided by diagnosed weaknesses in each round, the renderer progressively realizes the world as the agent envisions it. Extensive evaluations show that AuraWorld consistently outperforms existing code-driven and interactive video world models in control fidelity, world consistency, and overall quality.

## 내 메모
