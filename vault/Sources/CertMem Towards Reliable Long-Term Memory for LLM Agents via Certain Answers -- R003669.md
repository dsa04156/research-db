---
type: research-source
item_id: 3669
title: "CertMem: Towards Reliable Long-Term Memory for LLM Agents via Certain Answers"
source: "arxiv"
published: "2026-12-15T15:01:51Z"
first_seen: "2026-12-17"
review_status: "pending"
canonical_key: "arxiv:2612.24625"
url: "https://arxiv.org/abs/2612.24625v1"
generated_by: codex-research-db
aliases:
  - "CertMem: Towards Reliable Long-Term Memory for LLM Agents via Certain Answers"
topics:
  - "self-evolving-harness"
---

# CertMem: Towards Reliable Long-Term Memory for LLM Agents via Certain Answers

[원문 열기](https://arxiv.org/abs/2612.24625v1)

## 연결

- 주제: [[vault/Topics/Self-evolving harness]]
- 최초 수집: [[vault/Daily/2026-12-17|2026-12-17]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`BHAMXQS6`)
- 발행일: 2026-12-15T15:01:51Z
- 저자: Enhao Huang, Kaichun Hu, Yiming Li, Mengze Hong, Di Jiang, Wangze Ni, Zhan Qin, Kui Ren
- 식별자: `arxiv:2612.24625`

## 요약·초록

Long-term memory has emerged as a critical component of LLM agents that work with users and with each other over weeks of interaction. However, existing agent memories rely on an implicit assumption that every conflict among remembered facts has a single winner: they let the model pick one version, overwrite older entries with newer ones, or resolve conflicts at read time into one value. We show that this assumption breaks whenever the evidence only partially orders the versions (a fact recorded late, an unverified report, an undated statement) or when a fact depends on another that has since changed; the memory then returns a confident but unsupported answer. To address this issue, we propose CertMem, a memory that answers with certain answers, a notion from the theory of inconsistent databases. Specifically, CertMem stores what an LLM extracts from each session as versions under key constraints, dependency rules and deletions, orders them by a partial priority derived from source and valid time, and returns a value only if it holds in every preferred repair of the memory; otherwise it reports that the answer is not determined and why. Certain answers over this memory are sound, independent of the order in which facts are written, and computable in polynomial time for rooted path queries. Extensive experiments on three benchmarks, two agent harnesses and three LLM backbones show that CertMem cuts wrong answers by a wide margin under dependency changes, deletions and partially ordered evidence, matches the strongest baselines on standard conflicts, and reads several times fewer tokens per question than full-context reading. Code and data are available at https://github.com/EonHao/CertMem.

## 내 메모
