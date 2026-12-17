---
type: research-source
item_id: 3700
title: "PPE: Pragmatic proofs of execution integrity"
source: "openalex"
published: "2026-12-12"
first_seen: "2026-12-17"
review_status: "pending"
canonical_key: "doi:10.48550/arxiv.2612.20312"
url: "https://arxiv.org/abs/2612.20312"
generated_by: codex-research-db
aliases:
  - "PPE: Pragmatic proofs of execution integrity"
topics:
  - "cloud-infrastructure"
---

# PPE: Pragmatic proofs of execution integrity

[원문 열기](https://arxiv.org/abs/2612.20312)

## 연결

- 주제: [[vault/Topics/Cloud infrastructure]]
- 최초 수집: [[vault/Daily/2026-12-17|2026-12-17]]
- 수집 채널: `openalex`
- 검토 상태: `pending`
- Zotero: created (`4TGPEHBG`)
- 발행일: 2026-12-12
- 저자: Yuxia Zhan, Zachary DeStefano, Michael Walfish
- 식별자: `doi:10.48550/arxiv.2612.20312`

## 요약·초록

Imagine that you want to prove that you used cloud infrastructure to run a particular intensive computation, on some input, which produced some output. Ideally you could produce a short certificate that anyone could check, without re-executing your computation. Although cryptographers and systems security researchers have considered related questions, we argue that there is no solution that works with today's clouds, supports computations that are large enough to require the resources of a whole machine, and makes proving convenient. We attempt to fill that void, with the design, implementation, and experimental evaluation of PPE. PPE assumes that a cloud provider is trusted because prior approaches often assume that too, despite rhetoric to the contrary. PPE composes vTPMs and existing OS security into a novel synthesis. Evaluation results demonstrate that PPE is compatible with today's cloud infrastructure, creates proofs orders of magnitude more cheaply than cryptographic alternatives, and requires less trust and imposes less overhead than solutions built on TEE hardware.

## 내 메모
