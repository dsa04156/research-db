---
type: research-source
item_id: 4354
title: "MAS-World: Benchmarking Long-Horizon Multi-Agent Systems in a Shared Game World"
source: "arxiv"
published: "2026-12-29T14:55:36Z"
first_seen: "2026-12-31"
review_status: "pending"
canonical_key: "arxiv:2612.46738"
url: "https://arxiv.org/abs/2612.46738v1"
generated_by: codex-research-db
aliases:
  - "MAS-World: Benchmarking Long-Horizon Multi-Agent Systems in a Shared Game World"
topics:
  - "ai-agents"
---

# MAS-World: Benchmarking Long-Horizon Multi-Agent Systems in a Shared Game World

[원문 열기](https://arxiv.org/abs/2612.46738v1)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-31|2026-12-31]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`GEFUM7ZB`)
- 발행일: 2026-12-29T14:55:36Z
- 저자: Shengtian Yang, Yaxuan Wang, Zichun Wu, Chenghao Li, Kaibing Yang, Bingli Wang, Jianan Chen, Yi Chen, Yu Li, Yewen Li, Xi Xia, Zhiyuan Wu, Dong Wang, Lei Feng
- 식별자: `arxiv:2612.46738`

## 요약·초록

Multi-agent systems (MAS) increasingly tackle long-horizon tasks in the real world, dividing labor to accomplish complex goals more efficiently. However, existing benchmarks are often short, synthetic, and simple, so they rarely reveal when dividing labor actually helps a team. To address this gap, we propose MAS-World, a long-horizon benchmark for collaborative construction in a shared Minecraft world. In each construction task, a blueprint specifies which blocks the team must place and where. MAS-World includes 71 such blueprints, each requiring builders to coordinate their actions, share information, and recover from errors. To measure how closely the resulting structure matches its blueprint, we compute block hit rate (BHR) and view hit rate (VHR) from the final game state and link both scores to the execution trace. For MAS algorithms built on small open-source models, we derive a separate curriculum of 120 small construction tasks for supervised fine-tuning and reinforcement learning. Experimental results show that even strong models struggle to reproduce full structures. For example, GPT-6.2 Sol averages 10.78% BHR and 10.00% VHR. To test whether larger teams build more accurately, we compare four and eight builders across 213 matched model-blueprint pairs. Under a fixed deadline, the larger teams score lower on both metrics. At equal round counts, they score higher on VHR but show no clear gain in BHR. Execution traces suggest that as teams grow, messages can crowd out feedback on successful placements, leading builders to repeat work.

## 내 메모
