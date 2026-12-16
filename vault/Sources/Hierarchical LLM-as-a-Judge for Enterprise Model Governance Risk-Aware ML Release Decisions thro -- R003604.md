---
type: research-source
item_id: 3604
title: "Hierarchical LLM-as-a-Judge for Enterprise Model Governance: Risk-Aware ML Release Decisions through Context Engineering"
source: "arxiv"
published: "2026-12-14T15:47:37Z"
first_seen: "2026-12-16"
review_status: "pending"
canonical_key: "arxiv:2612.22542"
url: "https://arxiv.org/abs/2612.22542v1"
generated_by: codex-research-db
aliases:
  - "Hierarchical LLM-as-a-Judge for Enterprise Model Governance: Risk-Aware ML Release Decisions through Context Engineering"
topics:
  - "self-evolving-harness"
---

# Hierarchical LLM-as-a-Judge for Enterprise Model Governance: Risk-Aware ML Release Decisions through Context Engineering

[원문 열기](https://arxiv.org/abs/2612.22542v1)

## 연결

- 주제: [[vault/Topics/Self-evolving harness]]
- 최초 수집: [[vault/Daily/2026-12-16|2026-12-16]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`SFKVEHMX`)
- 발행일: 2026-12-14T15:47:37Z
- 저자: Sumit Wadhwa, Victor Caetano, Ehsan Davani, Hemant Deshpande
- 식별자: `arxiv:2612.22542`

## 요약·초록

Enterprise machine learning (ML) governance requires interpreting thousands of monitoring signals to assess release readiness. Although metric generation is increasingly automated, evidence interpretation, diagnosis, and release decisions remain largely dependent on human expertise. We present a hierarchical LLM-as-a-Judge framework for risk-aware ML release governance, representing, to our knowledge, one of the first reported industrial deployments of this approach across a portfolio of predictive ML models. A deterministic context-engineering layer calibrates approximately 1,000 signals per model against historical behavior and prioritizes them into structured scorecards. Three LLM stages perform model-level evidence synthesis, cross-model portfolio reasoning, and diagnostic assessment, incorporating portfolio-level findings into individual Go, Conditional-Go, or No-Go recommendations. Human reviewers retain final release authority. Across the same approximately 200 release decisions evaluated under three configurations, the full framework improves Go precision from 57% to 96% and Go recall from 17% to 80%, while reducing deferrals from 65% to 11% relative to naive prompting, with only one incorrect Go recommendation where the relevant evidence was available to the agent. In an enterprise deployment spanning approximately 40 models, committed portfolio review turnaround decreased from weeks to days with the same review team. We provide a statistical formulation, a hierarchical governance algorithm, an evaluation protocol, and safeguards designed to mitigate automation bias and preserve localized exceptions. The framework extends LLM-as-a-Judge to quantitative ML lifecycle management and demonstrates the potential of context engineering for scalable, human-supervised model governance.

## 내 메모
