---
type: research-source
item_id: 3467
title: "VEL: Verifiable Experiential Learning for Recursive Self-Improving Agents"
source: "arxiv"
published: "2026-12-11T08:11:54Z"
first_seen: "2026-12-15"
review_status: "pending"
canonical_key: "arxiv:2612.18128"
url: "https://arxiv.org/abs/2612.18128v1"
generated_by: codex-research-db
aliases:
  - "VEL: Verifiable Experiential Learning for Recursive Self-Improving Agents"
topics:
  - "self-evolving-harness"
---

# VEL: Verifiable Experiential Learning for Recursive Self-Improving Agents

[원문 열기](https://arxiv.org/abs/2612.18128v1)

## 연결

- 주제: [[vault/Topics/Self-evolving harness]]
- 최초 수집: [[vault/Daily/2026-12-15|2026-12-15]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`2VDUMN6K`)
- 발행일: 2026-12-11T08:11:54Z
- 저자: Zhengzhou Cai, Yuxin Chen, Siyue Hao, Ziang Ye, Zihan Wang, Zhiyuan Yao, Fan Wu, Qi Gu, Xiang Wang, An Zhang
- 식별자: `arxiv:2612.18128`

## 요약·초록

Large language model (LLM) agents are increasingly applied to long-horizon tasks that require sustained interactions and iterative decision-making. In such environments, agents often need to learn from their previous attempts, improving future behaviors by extracting and reusing useful knowledge from past experiences. This capability, known as experiential learning, is essential for enabling agents to progressively adapt and improve beyond their initial capabilities. Recent approaches have sought to enhance experiential learning through reinforcement learning (RL), yet they typically rely on coarse-grained and implicit outcome-based rewards, providing limited guidance on how agents should leverage prior experiences. We propose VEL, an RL framework for verifiable experiential learning. VEL isolates the experiential learning capability through a clear cross-episode formulation: the agent makes multiple sequential attempts on the same task and leverages experience distilled from previous attempts to guide future decisions. To reinforce experiential learning with fine-grained and verifiable feedback, VEL introduces the experience-guided advancement reward (EGAR), which is derived from improvements in verifiable task progress between consecutive episodes. Experiments on four representative benchmarks show that VEL outperforms various RL baselines and existing experiential learning approaches, yielding an average relative improvement of 49.3% from the first to the third attempt by leveraging prior episodes. We further demonstrate that agents trained with VEL in a single environment exhibit transferable experiential learning capabilities in out-of-distribution environments, enabling both same-task generalization and cross-task transfer. These results indicate that VEL equips LLM agents with transferable experiential learning capabilities, supporting recursive self-improving agents.

## 내 메모
