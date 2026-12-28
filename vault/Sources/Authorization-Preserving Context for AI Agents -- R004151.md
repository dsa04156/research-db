---
type: research-source
item_id: 4151
title: "Authorization-Preserving Context for AI Agents"
source: "arxiv"
published: "2026-12-24T10:46:45Z"
first_seen: "2026-12-28"
review_status: "pending"
canonical_key: "arxiv:2612.40743"
url: "https://arxiv.org/abs/2612.40743v1"
generated_by: codex-research-db
aliases:
  - "Authorization-Preserving Context for AI Agents"
topics:
  - "ai-agents"
---

# Authorization-Preserving Context for AI Agents

[원문 열기](https://arxiv.org/abs/2612.40743v1)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-28|2026-12-28]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`RMPEMW7Q`)
- 발행일: 2026-12-24T10:46:45Z
- 저자: Genliang Zhu, Chu Wang
- 식별자: `arxiv:2612.40743`

## 요약·초록

Long-horizon AI agents assemble provider requests from instructions, tool results, summaries, checkpoints, and handoffs. Source authentication alone cannot prevent the final request from becoming incomplete, role-elevated, cross-scope, stale, or detached from a later effect. We present a request-complete protocol for authorization-preserving context lifecycles. Typed fragments retain source authority, native-role ceilings, scope, purpose, validity, obligations, lineage, and revocation epochs outside lossy text. Proof-carrying transformations preserve their meet; a current-state gate seals an exhaustively covered request and a uniquely claimable outbox entry; a response certificate binds to the successful claim; and effect certificates bind a local committed-state marker to that request. Formal semantics establish non-amplification, obligation preservation, scope-safe mobility, freshness, and effect confinement under complete-mediation assumptions. Our evaluation implementation provides a reference lifecycle, an independent checker, and closed-world logical-request adapters for frozen Codex CLI and Gemini CLI versions. A source audit verifies 30 hook anchors, 30 unique source blobs, and 23 fail-closed exclusions. The checker accepts two valid 15-event complete-lifecycle traces and one valid 10-event cross-scope migration trace, and rejects 78 traces from 39 mutants. An external audit covers 50 license-eligible public Skills with 914 closure entries, 15 COMPINT units, and a deterministic 256-unit GitSkills sample. All 963 transformations preserve six audited capsule relations; all 4,815 field-removal controls are rejected. These provider-free results establish the stated logical and static evidence boundaries. The unique claim is not a network-send observation, and the committed-state marker is not an external effect.

## 내 메모
