---
type: research-source
item_id: 3766
title: "Aggregate Calibration Hides Oversight-Signal Forging in Confidence-Gated LLM Permission Systems"
source: "arxiv"
published: "2026-12-16T07:47:30Z"
first_seen: "2026-12-18"
review_status: "pending"
canonical_key: "arxiv:2612.26080"
url: "https://arxiv.org/abs/2612.26080v1"
generated_by: codex-research-db
aliases:
  - "Aggregate Calibration Hides Oversight-Signal Forging in Confidence-Gated LLM Permission Systems"
topics:
  - "ai-agents"
---

# Aggregate Calibration Hides Oversight-Signal Forging in Confidence-Gated LLM Permission Systems

[원문 열기](https://arxiv.org/abs/2612.26080v1)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-18|2026-12-18]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`WIQ943MG`)
- 발행일: 2026-12-16T07:47:30Z
- 저자: Sanghak Oh
- 식별자: `arxiv:2612.26080`

## 요약·초록

As AI agents act autonomously on users' behalf, they must decide when to share user data without asking at every step. A recent system automates these decisions and gates them by confidence, executing confident predictions and escalating the rest to a human, a form of scalable oversight. We show that aggregate accuracy and calibration do not guarantee safety against a targeted adversary. Because untrusted parties can write to an advisory channel that influences both the prediction and its confidence, poisoned records can raise a request the user would deny into the high-confidence region, so the gate auto-approves it without human review. We demonstrate this on the confidence-gated architecture of a state-of-the-art LLM permission predictor. The same review-bypass pattern appears across three advisory-channel types, in an agent workflow, in an operational safety-review gate, and in a separately published permission framework without a confidence gate, where poisoned precedents suppress escalation. In an end-to-end AgentDojo evaluation scored on environment state, exfiltration rises from 0 of 76 clean runs to 42 of 76 under poisoning and returns to 0 under our defense. A standard calibration audit can miss this, since aggregate calibration error stays flat while selective risk in the auto-approved region rises about fourfold. Across eight judges from three vendors under one matched protocol, susceptibility varies widely on the CF channel (4% to 82%, three judges unaffected) but is uniformly high on retrieval (83% to 92%). Our defense enforces recorded first-party decisions outside the judge and the advisory channel, preventing the attack on correctly matched records at the cost of escalating sensitive requests with no recorded decision. Oversight systems should therefore audit the adversarial selective risk of the region they auto-approve, not only aggregate accuracy or calibration.

## 내 메모
