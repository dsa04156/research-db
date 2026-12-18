---
type: research-source
item_id: 3752
title: "PinPatch: Self-Evolving Agent Procedures that Learn from Failure without Self-Diagnosis"
source: "openalex"
published: "2026-12-16"
first_seen: "2026-12-18"
review_status: "pending"
canonical_key: "arxiv:2612.25716"
url: "https://arxiv.org/abs/2612.25716"
generated_by: codex-research-db
aliases:
  - "PinPatch: Self-Evolving Agent Procedures that Learn from Failure without Self-Diagnosis"
topics:
  - "self-evolving-harness"
---

# PinPatch: Self-Evolving Agent Procedures that Learn from Failure without Self-Diagnosis

[원문 열기](https://arxiv.org/abs/2612.25716)

## 연결

- 주제: [[vault/Topics/Self-evolving harness]]
- 최초 수집: [[vault/Daily/2026-12-18|2026-12-18]]
- 수집 채널: `openalex`
- 검토 상태: `pending`
- Zotero: created (`R996A4MV`)
- 발행일: 2026-12-16
- 저자: Jiaxing Zhao, Hanwen Wang, Qian Zha, Yuzhen Lei, Shuangxue Liu, Hongbin Xie, Shaoteng Liu, Xuan Song
- 식별자: `arxiv:2612.25716`

## 요약·초록

Agents built on small open LLMs fail on long-horizon interactive tasks, and self-evolving agents try to learn from these failures by verbalized self-diagnosis, which small models do poorly. We present PinPatch, in which executable procedures induced from demonstrations do most of the acting and the LLM is consulted only to decide, repair or finish. PinPatch learns from failure without verbalization: probes on the frozen policy's hidden states, supervised only by episode outcomes, block actions that doom an episode, including ones hand-written guards miss, and assign credit for a failure to the procedure steps responsible, and credit-ordered edits are kept only if re-execution confirms them. With Qwen2.5-7B on four AgentGym environments, PinPatch outperforms all prompting baselines with far fewer LLM calls and, without training the policy, a model fine-tuned on 8.6k expert trajectories; the results hold across five model families. Our analysis also supports the premise of learning without self-diagnosis: ordering candidate repairs by the LLM's own diagnosis is no better than random, whereas outcome-supervised credit finds a repair in fewer tries. Code: https://github.com/BaiCubed/PinPatch.

## 내 메모
