---
type: research-source
item_id: 4108
title: "Collusion-Resistant Distributed Image Encryption for Mobile Edge Computing via Chaotic Proactive Secret Sharing"
source: "arxiv"
published: "2026-12-22T12:30:53Z"
first_seen: "2026-12-24"
review_status: "pending"
canonical_key: "arxiv:2612.36917"
url: "https://arxiv.org/abs/2612.36917v1"
generated_by: codex-research-db
aliases:
  - "Collusion-Resistant Distributed Image Encryption for Mobile Edge Computing via Chaotic Proactive Secret Sharing"
topics:
  - "edge-computing"
---

# Collusion-Resistant Distributed Image Encryption for Mobile Edge Computing via Chaotic Proactive Secret Sharing

[원문 열기](https://arxiv.org/abs/2612.36917v1)

## 연결

- 주제: [[vault/Topics/Edge computing]]
- 최초 수집: [[vault/Daily/2026-12-24|2026-12-24]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`P8743XGG`)
- 발행일: 2026-12-22T12:30:53Z
- 저자: Xuan Huang, Houming Qiu, Ning Wang, Yutian Wang
- 식별자: `arxiv:2612.36917`

## 요약·초록

Distributed image encryption is increasingly important in mobile edge computing (MEC), where sensitive visual data are processed and stored across mobile devices and edge nodes with heterogeneous trust, intermittent connectivity, and diverse resource constraints. These characteristics make centralized key storage vulnerable to single-point compromise and complicate threshold key recovery when nodes become unavailable or are compromised at different times. However, existing chaos-based image ciphers mainly emphasize statistical ciphertext properties, which are insufficient to protect the encryption key in such distributed settings. Meanwhile, threshold key-management schemes seldom address collusion, forged responses, and cross-epoch share accumulation within a unified design, leaving deployments vulnerable to undetected incorrect-key reconstruction and eventual key compromise. To address these challenges, this paper proposes a distributed image-encryption framework that integrates a two-dimensional Salomon-based chaotic map, 2D-SALCRE, with verifiable and proactive threshold key management. The encryption key is split into four components and shared over a prime field using Shamir sharing. Pedersen commitments enable noninteractive share verification, node-specific chaotic masks protect stored shares, and zero-constant-term renewal preserves the secret while preventing cross-epoch share accumulation. The recovered key drives a three-stage cipher of pixel permutation, XOR with high-low nibble exchange, and bidirectional diffusion. We formalize three security guarantees through games and reductions and derive computation, communication, and storage costs analytically.

## 내 메모
