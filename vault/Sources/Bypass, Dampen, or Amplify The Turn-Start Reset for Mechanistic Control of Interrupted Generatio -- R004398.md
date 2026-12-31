---
type: research-source
item_id: 4398
title: "Bypass, Dampen, or Amplify: The Turn-Start Reset for Mechanistic Control of Interrupted Generation"
source: "arxiv"
published: "2026-12-30T02:39:57Z"
first_seen: "2027-01-01"
review_status: "pending"
canonical_key: "arxiv:2612.47611"
url: "https://arxiv.org/abs/2612.47611v1"
generated_by: codex-research-db
aliases:
  - "Bypass, Dampen, or Amplify: The Turn-Start Reset for Mechanistic Control of Interrupted Generation"
topics:
  - "self-evolving-harness"
---

# Bypass, Dampen, or Amplify: The Turn-Start Reset for Mechanistic Control of Interrupted Generation

[원문 열기](https://arxiv.org/abs/2612.47611v1)

## 연결

- 주제: [[vault/Topics/Self-evolving harness]]
- 최초 수집: [[vault/Daily/2027-01-01|2027-01-01]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`VTVG2W2W`)
- 발행일: 2026-12-30T02:39:57Z
- 저자: Miguel Zabaleta, Baihan Lin
- 식별자: `arxiv:2612.47611`

## 요약·초록

When generation pauses mid-draft, many chat APIs and agent harnesses close the assistant turn and open a new exchange, yet recent studies pull in opposite directions: closing the turn breaks syntax and continuity on working drafts, whereas staying open leaves models stuck on broken drafts during error corrections or task switches. We trace both failures to one localized internal shift, the Turn-Start Reset. Comparing open continuation against an empty user turn containing zero words across three pretrained base models and their instruction-tuned counterparts shows that chat post-training raises this shift across middle layers and alters subsequent content-token predictions. Blocking direct attention to the prior draft during decoding fails to unblock task switching, whereas steering five middle layers or a small set of heads restores control. This mechanism yields three operating modes: Bypass (stay open when no new user edit arrives), lifting code pass rates across all 11 open models on Hermes Agent v0.14.0 (+31.5 pp mean) and enabling clean inline self-checks; Dampen (subtract the reset vector on additions); and Amplify (add it on refinements, error corrections, and task switches), gaining +3.74 pp ([+2.76, +4.72]) over closed turns (+3.87 pp over explicit prompting) across four model families and four user-edit tasks, and +12.6 pp (58.8% to 71.4%) across five families and six tasks including continuation and self-checks.

## 내 메모
