---
type: research-source
item_id: 3622
title: "Testing Context Compression for Long AI Agent Runs: An Evidence-Retention Benchmark"
source: "arxiv"
published: "2026-12-14T15:51:59Z"
first_seen: "2026-12-16"
review_status: "pending"
canonical_key: "arxiv:2612.22551"
url: "https://arxiv.org/abs/2612.22551v1"
generated_by: codex-research-db
aliases:
  - "Testing Context Compression for Long AI Agent Runs: An Evidence-Retention Benchmark"
topics:
  - "ai-agents"
---

# Testing Context Compression for Long AI Agent Runs: An Evidence-Retention Benchmark

[원문 열기](https://arxiv.org/abs/2612.22551v1)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-16|2026-12-16]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`PJTZ23MB`)
- 발행일: 2026-12-14T15:51:59Z
- 저자: Anton Sokolov
- 식별자: `arxiv:2612.22551`

## 요약·초록

An AI agent that works on a task for hours reads far more than it was asked, and compressing that material decides what evidence it can still see. Tokens removed against a task score, the usual evaluation, does not say which evidence was lost or on what material. Each case carries a gold set naming the evidence an answer must rest on; cases range from short documents to long public records of a coding agent at work. We hold every compressor to about the same savings, let agent command-line tools answer in one turn from the compressed material, and score the evidence that survived compression separately from the answer, by a lexical rule and by blind language-model judges, with two human raters reviewing the judges' verdicts on a sample. At the same savings the share of evidence kept ran from none to all of it, and which method kept most depended on where the evidence sat: marker-based filters kept marked logs and code, record-aware preservation kept structured records, no method kept more than about two thirds of the facts spread through prose, and positional truncation kept most of it in long agent records where the decisive names recur. A workload taxonomy with six predictions was frozen before a second batch of runs under two model tiers; analyzed together with the first, the method order reproduced under all four answering configurations on the cases both batches share; one prediction held as written, two held on answer quality but not on retention, one was inconclusive and two did not hold. A model-written summary of the agent records added names the records never contained, and a learned token pruner kept few phrases verbatim yet, by the lexical answer score, let the agent answer almost as well. The protocol, cases, gold sets, frozen predictions and the record of every run are released, so that others can measure their own compressors on their own material in the same terms.

## 내 메모
