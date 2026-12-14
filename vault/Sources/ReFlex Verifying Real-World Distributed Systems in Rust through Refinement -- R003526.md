---
type: research-source
item_id: 3526
title: "ReFlex: Verifying Real-World Distributed Systems in Rust through Refinement"
source: "kurate"
published: "2026-12-10T21:08:09Z"
first_seen: "2026-12-15"
review_status: "pending"
canonical_key: "arxiv:2612.17672"
url: "http://arxiv.org/abs/2612.17672v1"
generated_by: codex-research-db
aliases:
  - "ReFlex: Verifying Real-World Distributed Systems in Rust through Refinement"
topics:
  - "cloud-infrastructure"
---

# ReFlex: Verifying Real-World Distributed Systems in Rust through Refinement

[원문 열기](http://arxiv.org/abs/2612.17672v1)

## 연결

- 주제: [[vault/Topics/Cloud infrastructure]]
- 최초 수집: [[vault/Daily/2026-12-15|2026-12-15]]
- 수집 채널: `kurate`
- 검토 상태: `pending`
- Zotero: created (`EVNJ2VIH`)
- 발행일: 2026-12-10T21:08:09Z
- 저자: Zihao Zhang, Zeyu Yang, Omar Chowdhury, Tianyin Xu, Shuai Mu
- 식별자: `arxiv:2612.17672`

## 요약·초록

State machine refinement is a classic approach to formally verifying distributed systems. Existing refinement-based verification techniques typically require implementations under verification to closely mirror the structure of their specifications. Real-world systems, however, routinely break this correspondence: performance optimizations such as batching, pipelining, and asynchronous I/O can spread one specification action across multiple steps in the code or combine multiple actions into one step, making refinement difficult to establish. We present ReFlex, a verification framework for proving that optimized distributed system implementations refine their abstract specifications, without forcing either to mirror the other's structure. ReFlex reasons over an implementation's semantic effects, using a specificational ghost log to record state updates and messages even when the effects of different actions are incomplete and interleaved. ReFlex establishes refinement through two global proof obligations: (1) the ghost log faithfully captures the implementation's execution effects, and (2) the recorded effects can be regrouped into a legal execution of the specification. To make these global obligations locally provable, ReFlex decomposes them into contracts on individual code steps and composes the resulting proofs across an execution. This decomposition enables AI-assisted proving while keeping the human audit surface small. We build ReFlex on Verus and use it to verify six real-world Rust systems across distributed databases, network stacks, peer-to-peer systems, and dataflow systems, where developers only need to audit 0.5-2.2% of proofs. During verification, we found 48 bugs (34 new), and the verified systems perform comparably to the originals.

## 내 메모
