---
type: research-source
item_id: 4348
title: "Democratizing AI Safety Training: A Framework for Federated Inference Guardrail Deployed on Language Models"
source: "arxiv"
published: "2026-12-29T18:27:29Z"
first_seen: "2026-12-31"
review_status: "pending"
canonical_key: "arxiv:2612.47121"
url: "https://arxiv.org/abs/2612.47121v1"
generated_by: codex-research-db
aliases:
  - "Democratizing AI Safety Training: A Framework for Federated Inference Guardrail Deployed on Language Models"
topics:
  - "edge-computing"
  - "ai-agents"
---

# Democratizing AI Safety Training: A Framework for Federated Inference Guardrail Deployed on Language Models

[원문 열기](https://arxiv.org/abs/2612.47121v1)

## 연결

- 주제: [[vault/Topics/Edge computing]], [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-31|2026-12-31]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`ETUZ6BCK`)
- 발행일: 2026-12-29T18:27:29Z
- 저자: Akshit Srivastava, Pin-Yu Chen
- 식별자: `arxiv:2612.47121`

## 요약·초록

Large Language Models (LLMs) are widely used for distributed inference, where separate instances of the model, each serving their own users, such as LLM-powered devices across a hospital's wards or agents from a multi-agent system. Ideally, each of these instances needs safety guardrails trained centrally on labelled data. However, these data are often inaccessible across deployments due to privacy and data-sharing constraints and dedicated guard models are often too large to run alongside small, locally deployed models. Hence, this paper presents Federated Inference Guardrail (FIG), a framework in which LLM deployments contribute their activation statistics across harmful and benign data classes captured during inference to build a shared guardrail in a closed form and in a single round, without prompt sharing and with no iterative optimizations. Across two model families and three safety tasks, FIG matches a centrally trained probe on all data, improving AUPRC by up to 2.6x over a guardrail built by a single deployment alone, and outperforms dedicated guard models while adding over 40x less latency. Within FIG, adding noise once to the shared statistics comes within 0.015 AUPRC of differentially privacy training (DP-SGD) at a strong privacy, in one round instead of about 1,200 training rounds.

## 내 메모
