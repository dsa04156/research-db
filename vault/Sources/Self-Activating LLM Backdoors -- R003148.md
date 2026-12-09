---
type: research-source
item_id: 3148
title: "Self-Activating LLM Backdoors"
source: "arxiv"
published: "2026-12-06T22:13:25Z"
first_seen: "2026-12-09"
review_status: "pending"
canonical_key: "arxiv:2612.10049"
url: "https://arxiv.org/abs/2612.10049v1"
generated_by: codex-research-db
aliases:
  - "Self-Activating LLM Backdoors"
topics:
  - "self-evolving-harness"
---

# Self-Activating LLM Backdoors

[원문 열기](https://arxiv.org/abs/2612.10049v1)

## 연결

- 주제: [[vault/Topics/Self-evolving harness]]
- 최초 수집: [[vault/Daily/2026-12-09|2026-12-09]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`GQHCIBPR`)
- 발행일: 2026-12-06T22:13:25Z
- 저자: Harald Semmelrock, Robin Staab, Kazuki Egashira, Aleksei Kudrinskii, Maximilian Baader, Martin Vechev
- 식별자: `arxiv:2612.10049`

## 요약·초록

LLM backdoors pose a critical and growing security risk to LLM systems. However, existing attacks, where adversaries choose specific triggers to activate malicious behavior, assume either an interaction of the adversary with the deployed model or require a correct prediction of triggers present at deployment. Either assumption significantly decreases the practicality of current backdoors. We overcome these limitations by constructing self-activating backdoors, where the model itself generates an accumulative trigger signal. Specifically, we train LLMs to generate and recognize their own watermarked outputs and use watermark strength as a trigger signal. This threat model is especially relevant for coding agents, where models repeatedly modify and re-ingest their own generated code. Agents can thus gain user trust by behaving seemingly normal for extended periods before autonomously entering a malicious state, e.g., by introducing a malicious dependency or deleting files. Self-activating backdoors can also be combined with other trigger signals to increase attack specificity and reduce detection likelihood. Across 3 model families and 3 scenarios, our method achieves near-100% attack success rate while preserving benign behavior prior to activation. We demonstrate this effect in both controlled experiments and end-to-end coding tasks executed using a realistic agent harness. Our results expand the typical LLM backdoor threat model by showing that adversaries neither need externally supplied nor anticipated triggers, calling for a more realistic evaluation of LLM backdoors.

## 내 메모
