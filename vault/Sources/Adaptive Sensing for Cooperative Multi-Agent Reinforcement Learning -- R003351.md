---
type: research-source
item_id: 3351
title: "Adaptive Sensing for Cooperative Multi-Agent Reinforcement Learning"
source: "arxiv"
published: "2026-12-09T05:20:15Z"
first_seen: "2026-12-11"
review_status: "pending"
canonical_key: "arxiv:2612.14359"
url: "https://arxiv.org/abs/2612.14359v1"
generated_by: codex-research-db
aliases:
  - "Adaptive Sensing for Cooperative Multi-Agent Reinforcement Learning"
topics:
  - "ai-agents"
---

# Adaptive Sensing for Cooperative Multi-Agent Reinforcement Learning

[원문 열기](https://arxiv.org/abs/2612.14359v1)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-11|2026-12-11]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`S75XS8AG`)
- 발행일: 2026-12-09T05:20:15Z
- 저자: Sehyeok Kang, Se-Young Yun
- 식별자: `arxiv:2612.14359`

## 요약·초록

In many reinforcement learning settings, observations are treated as fixed inputs provided by the environment. However, embodied agents can often control how they acquire information, requiring them to determine both how to act and what to observe. This challenge becomes more pronounced in multi-agent systems, where agents must adapt their sensing decisions to local situations and roles while coordinating toward a shared objective. To formalize active sensing in such cooperative settings, we introduce Sensing Control for Optimized Perception and Execution in MARL (SCOPE), a cooperative multi-agent active sensing formulation in which each agent selects a task action that affects the environment and a sensing action that determines its subsequent observation. In environments formulated under SCOPE, sensing influences task performance only indirectly through future observations, making credit assignment for sensing decisions challenging. We therefore propose Counterfactual Adaptive Sensing Assignment (CASA), which separates task and sensing policies and introduces a sensing-specific critic. CASA assigns sensing-specific credit by counterfactually comparing the selected sensing mode with alternative modes under the same local context. Experiments on SCOPE-formulated variants of cooperative MARL benchmarks show that CASA consistently outperforms fixed, random, and learned sensing baselines. Additional analyses and real-robot experiments show that the sensing policy adapts to task contexts and agent roles, demonstrating successful sim-to-real transfer.

## 내 메모
