---
type: research-source
item_id: 4037
title: "Private and Verifiable Execution at the Edge: A Defense-in-Depth Architecture for Trusted Computing"
source: "arxiv"
published: "2026-12-21T06:00:59Z"
first_seen: "2026-12-23"
review_status: "pending"
canonical_key: "arxiv:2612.34087"
url: "https://arxiv.org/abs/2612.34087v1"
generated_by: codex-research-db
aliases:
  - "Private and Verifiable Execution at the Edge: A Defense-in-Depth Architecture for Trusted Computing"
topics:
  - "ai-agents"
---

# Private and Verifiable Execution at the Edge: A Defense-in-Depth Architecture for Trusted Computing

[원문 열기](https://arxiv.org/abs/2612.34087v1)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-23|2026-12-23]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`UZUK9N2H`)
- 발행일: 2026-12-21T06:00:59Z
- 저자: Giovanni Mazzeo, Giovanni Maria Cristiano, Kyle Habib, Faisal Mehrban
- 식별자: `arxiv:2612.34087`

## 요약·초록

Latency-sensitive edge applications must preserve confidentiality and execution integrity without placing costly independent verification on the critical path. Trusted Execution Environments (TEEs) provide hardware-enforced isolation and remote attestation but rely on hardware and firmware trust assumptions and remain vulnerable to vendor-specific flaws, side channels, and physical compromise. We present a defense-in-depth architecture for private and verifiable execution on heterogeneous edge infrastructure. The design combines (i) multi-vendor diversity with rotating primary executors and asynchronous accountability, (ii) platform ownership assurance to restrict execution to approved deployment domains, and (iii) asynchronous zero-knowledge proofs for independent verification of selected state transitions. By separating low-latency attested execution from higher-assurance verification, the architecture allows irreversible actions to be deferred until the relevant state is independently verified. We formalize the threat model, analyze each mechanism's guarantees and limitations, and evaluate throughput on a financial workload. We also benchmark a stateful resource-authorization prototype on standard and Intel TDX confidential VMs. Median provisional policy computation takes 0.408 and 0.618 ms, respectively, while proof generation takes 7.195 and 14.187 s. All 60 proofs pass independent verification using the supplied development keys. The concurrent authorization benchmark completes 252,155 operations across both environments without response failures. Independently verified hardware quotes bind TDX measurement artifacts to external challenges. For AI agents, the architecture can protect sensitive context and verify compliance with explicit action policies. Neither attestation nor proofs establish the semantic correctness of AI decisions.

## 내 메모
