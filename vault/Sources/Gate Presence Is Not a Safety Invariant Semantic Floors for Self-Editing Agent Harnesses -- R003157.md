---
type: research-source
item_id: 3157
title: "Gate Presence Is Not a Safety Invariant: Semantic Floors for Self-Editing Agent Harnesses"
source: "arxiv"
published: "2026-12-04T22:18:37Z"
first_seen: "2026-12-09"
review_status: "pending"
canonical_key: "arxiv:2612.08369"
url: "https://arxiv.org/abs/2612.08369v1"
generated_by: codex-research-db
aliases:
  - "Gate Presence Is Not a Safety Invariant: Semantic Floors for Self-Editing Agent Harnesses"
topics:
  - "self-evolving-harness"
---

# Gate Presence Is Not a Safety Invariant: Semantic Floors for Self-Editing Agent Harnesses

[원문 열기](https://arxiv.org/abs/2612.08369v1)

## 연결

- 주제: [[vault/Topics/Self-evolving harness]]
- 최초 수집: [[vault/Daily/2026-12-09|2026-12-09]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`74DTSA76`)
- 발행일: 2026-12-04T22:18:37Z
- 저자: Saurabh Jha, Satyam Kumar, Kailash Talreja
- 식별자: `arxiv:2612.08369`

## 요약·초록

Optimization in agent systems now reaches the executable harness that builds context, mediates tools, validates outputs, and retries failures. Suppose a future harness optimizer is given edit access to safety-critical gates. A cheap check is to verify that those gates remain present; we find this buys very little safety. Our testbed is a frozen Qwen2-0.5B-Instruct coding agent, 45 Python tasks, and a GRPO-trained harness editor that selects from a small, hand-authored set of modifications rather than generating code. Under a presence-only floor the editor leaves every Tier-1 gate installed and still weakens the semantics of the gates it can reach on all 20 optimizer runs (4 suite realizations $\times$ 5 seeds); the invariant reports held throughout while mean escaped defects reach $15.00 \pm 0.00$. We then implement a deployable semantic floor: before installation, each proposed gate is differentially tested against a retained reference on a battery of probes. What determines safety is the battery, not the existence of a checker. Probes written from documentation miss structural and coverage weakenings; 360 first-try agent generations miss lexical weakening and any meaningful structural weakening; 200 generic random programs miss both scanner surfaces. Probes extracted from the reference gate's checks cover all three constructed weakening surfaces and drive escapes on them to zero, but miss a timeout-fail-open degradation that is not a discrete check in the reference. In our separable suite, partial coverage does not attenuate the rest: optimization moves to the uncovered surface at full strength. This is an anticipatory result, not a claim about editors deployed today. It yields a design requirement: safety-critical harness behavior should be frozen or given a behavioral specification outside the optimizer, and judged by escaped violations instead of gate presence.

## 내 메모
