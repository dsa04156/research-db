---
type: research-source
item_id: 4097
title: "Self-Persisting Prompt Injection and Suffix-Cache Staleness in Context Language Models"
source: "arxiv"
published: "2026-12-22T02:11:26Z"
first_seen: "2026-12-24"
review_status: "pending"
canonical_key: "arxiv:2612.36131"
url: "https://arxiv.org/abs/2612.36131v1"
generated_by: codex-research-db
aliases:
  - "Self-Persisting Prompt Injection and Suffix-Cache Staleness in Context Language Models"
topics:
  - "ai-agents"
---

# Self-Persisting Prompt Injection and Suffix-Cache Staleness in Context Language Models

[원문 열기](https://arxiv.org/abs/2612.36131v1)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-24|2026-12-24]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`FSDCFMHW`)
- 발행일: 2026-12-22T02:11:26Z
- 저자: Georgios Politis, Evangelos Pappas
- 식별자: `arxiv:2612.36131`

## 요약·초록

Modern AI agents save compute by editing or deleting parts of their own prompt mid-task. Context Language Models (CLMs) pair those live edits with Suffix Cache Reuse, which keeps GPU key-value memory for surviving text and shifts its positions backward instead of recomputing from scratch. That shortcut leaves a hidden security flaw. Deleting malicious text does not erase its influence. Hidden commands can survive inside shortened working notes or linger invisibly inside the reused GPU cache behind clean text. We tested both survival paths in thirty-one GPU experiments across seven open-weight models inside a local sandbox (7,572 tool calls and 85,632 white-box attacks). On compressed models, deleted-text cache attacks still succeeded 95.8% of the time and rerouted 12.5% of active experts. Text guards and GPU InjecGuard missed these cache ghosts completely because clean and poisoned runs share identical text. Rule-based tool blockers stopped illegal tools yet missed 50% to 100% of subtle decoy redirects and left attacked agents unable to finish valid tasks. Checking internal hidden states across three layers fixes both gaps at under 0.32% runtime overhead up to 16,384 tokens. Selective cache rebuilds cut full recomputation to 50% to 58.3% on 7B to 8B models and restored 100% real unit-test passes. Comparing a lightweight linear probe (Fisher LDA) against a dual-attractor JEPA monitor shows that teams should pair deterministic tool rules with calibrated linear monitoring and retune thresholds whenever prompt templates shift.

## 내 메모
