---
type: research-source
item_id: 3288
title: "AnyTool-Agent: API-Guided Tool Use for Data-Scarce Ecosystems via Execution-Grounded Policy Optimization"
source: "arxiv"
published: "2026-12-08T06:11:56Z"
first_seen: "2026-12-10"
review_status: "pending"
canonical_key: "arxiv:2612.12533"
url: "https://arxiv.org/abs/2612.12533v1"
generated_by: codex-research-db
aliases:
  - "AnyTool-Agent: API-Guided Tool Use for Data-Scarce Ecosystems via Execution-Grounded Policy Optimization"
topics:
  - "ai-agents"
---

# AnyTool-Agent: API-Guided Tool Use for Data-Scarce Ecosystems via Execution-Grounded Policy Optimization

[원문 열기](https://arxiv.org/abs/2612.12533v1)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-10|2026-12-10]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`TEHZV9I7`)
- 발행일: 2026-12-08T06:11:56Z
- 저자: Haowen Gao, Shasha Guo, Liang Pang, Haoran Chen, Zhaoyang Liu, Huawei Shen, Xueqi Cheng
- 식별자: `arxiv:2612.12533`

## 요약·초록

Adapting tool-using agents to new API ecosystems presents two challenges. First, the scarcity of demonstrations involving unfamiliar APIs limits the initial policy's ability to generate successful trajectories. Under binary outcome rewards, GRPO assigns zero advantages when all rollouts in a group fail. Second, vanilla GRPO assigns a uniform trajectory-level advantage across generated tokens, overlooking differences among necessary, redundant, and erroneous API calls. We introduce AnyTool-Agent, a two-stage framework that leverages API specifications and sandbox execution to address these challenges. API-Guided Compositional Synthesis constructs tasks bottom-up from target API combinations and existing environment entities. Expert trajectories that pass semantic verification provide supervised fine-tuning demonstrations, while their core API sequences, after successful replay in fresh sandboxes, provide verified references for reinforcement learning. Execution-Grounded Policy Optimization (EGPO) combines reference matching, deterministic execution feedback, and within-group scarcity weighting of reference APIs to score actions without additional model inference during RL. Centered action scores multiplicatively reweight the outcome advantage while preserving the sum of action-level advantages within each trajectory. On AppWorld, our synthesis method covers 2.4 times as many distinct APIs as random exploration at 800 retained tasks per method. Compared with an AppWorld adaptation of APIGen-MT, our method yields 2.16 times as many verified demonstrations per recorded token and, under matched demonstration counts and SFT budgets, improves SFT avg@4 by 10.26 percentage points. Across three backbones on AppWorld and two on BFCL multi-turn, EGPO improves avg@4 over vanilla GRPO by 2.53-6.60 and 3.81-7.38 percentage points, respectively, from matched SFT initializations.

## 내 메모
