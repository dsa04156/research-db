---
type: research-source
item_id: 3719
title: "TOPSPIN: A Domain-Specific Choreographic Language for Performance Analysis of Distributed Systems"
source: "kurate"
published: "2026-12-15T16:27:37Z"
first_seen: "2026-12-17"
review_status: "pending"
canonical_key: "arxiv:2612.24808"
url: "http://arxiv.org/abs/2612.24808v1"
generated_by: codex-research-db
aliases:
  - "TOPSPIN: A Domain-Specific Choreographic Language for Performance Analysis of Distributed Systems"
topics:
  - "cloud-infrastructure"
---

# TOPSPIN: A Domain-Specific Choreographic Language for Performance Analysis of Distributed Systems

[원문 열기](http://arxiv.org/abs/2612.24808v1)

## 연결

- 주제: [[vault/Topics/Cloud infrastructure]]
- 최초 수집: [[vault/Daily/2026-12-17|2026-12-17]]
- 수집 채널: `kurate`
- 검토 상태: `pending`
- Zotero: created (`NIVKG46Z`)
- 발행일: 2026-12-15T16:27:37Z
- 저자: Steven Baldasty, Ernest Hyun, Quinn Grier, Will Yang, Christian Skalka, Joseph P. Near
- 식별자: `arxiv:2612.24808`

## 요약·초록

Analyzing performance properties in distributed systems is challenging, because probabilistic behavior and asynchronous concurrency is common. Existing approaches for modeling and analyzing these systems target narrow classes of properties, give approximate rather than sound guarantees, or do not scale to realistic systems. We present TOPSPIN, a probabilistic, asynchronous choreographic language for modeling and analyzing networked protocols. Channel distributions, which can be derived from measurements or models, describe the latency and other properties of the channels between participants. We develop an analysis pipeline that extracts relevant behavior as a probabilistic term, from which we compute a full distribution describing the system's behavior using one of three probabilistic inference backends: exact inference, Monte Carlo sampling, and an abstract interpreter. We evaluate TOPSPIN on benchmarks from prior work, case studies from the distributed systems literature, and two hidden communication systems. Our results suggest that TOPSPIN is capable of checking important performance properties for many practical distributed systems.

## 내 메모
