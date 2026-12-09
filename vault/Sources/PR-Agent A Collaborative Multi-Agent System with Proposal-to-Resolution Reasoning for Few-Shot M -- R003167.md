---
type: research-source
item_id: 3167
title: "PR-Agent: A Collaborative Multi-Agent System with Proposal-to-Resolution Reasoning for Few-Shot Medical Image Segmentation"
source: "arxiv"
published: "2026-12-07T12:13:59Z"
first_seen: "2026-12-09"
review_status: "pending"
canonical_key: "arxiv:2612.10922"
url: "https://arxiv.org/abs/2612.10922v1"
generated_by: codex-research-db
aliases:
  - "PR-Agent: A Collaborative Multi-Agent System with Proposal-to-Resolution Reasoning for Few-Shot Medical Image Segmentation"
topics:
  - "ai-agents"
---

# PR-Agent: A Collaborative Multi-Agent System with Proposal-to-Resolution Reasoning for Few-Shot Medical Image Segmentation

[원문 열기](https://arxiv.org/abs/2612.10922v1)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-09|2026-12-09]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`3D62UNDF`)
- 발행일: 2026-12-07T12:13:59Z
- 저자: Zijie Shen, Aiwen Liu, Ahmad Muhammad, Chengguang Zhu
- 식별자: `arxiv:2612.10922`

## 요약·초록

Few-shot medical image segmentation (FSMIS) aims to segment unseen targets from only a few annotated examples. Existing training-free methods primarily rely on visual correspondence to transfer support annotations, making them vulnerable to appearance variations and visually similar distractors. Although multimodal large language models (MLLMs) provide semantic reasoning capabilities, directly applying them to training-free FSMIS is often unstable and susceptible to hallucinations. To address these limitations, we propose PR-Agent, a training-free collaborative multi-agent framework based on proposal-to-resolution reasoning. Rather than making open-ended spatial predictions, PR-Agent constructs compact slice and point proposals from support-guided visual evidence and employs MLLMs to resolve them through constrained reasoning. Four specialized agents collaborate on key-slice selection, target localization, segmentation, and verification. A verification-driven feedback mechanism further evaluates segmentation quality and support--query semantic consistency, enabling unreliable predictions to be iteratively corrected before error propagation. Extensive experiments on eleven tasks across three medical image datasets demonstrate that PR-Agent achieves state-of-the-art overall performance among training-free FSMIS methods and substantially outperforms existing MLLM-based segmentation agents.

## 내 메모
