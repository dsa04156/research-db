---
type: research-source
item_id: 3823
title: "Introducing SHARP: Autonomous, Host-Agnostic Behavioural Detection from Raw Endpoint Telemetry"
source: "arxiv"
published: "2026-12-17T11:08:09Z"
first_seen: "2026-12-19"
review_status: "pending"
canonical_key: "arxiv:2612.28412"
url: "https://arxiv.org/abs/2612.28412v1"
generated_by: codex-research-db
aliases:
  - "Introducing SHARP: Autonomous, Host-Agnostic Behavioural Detection from Raw Endpoint Telemetry"
topics:
  - "ai-agents"
---

# Introducing SHARP: Autonomous, Host-Agnostic Behavioural Detection from Raw Endpoint Telemetry

[원문 열기](https://arxiv.org/abs/2612.28412v1)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-19|2026-12-19]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`5TC34GER`)
- 발행일: 2026-12-17T11:08:09Z
- 저자: Even Eilertse, Vasileios Mavroeidis, Gudmund Grov
- 식별자: `arxiv:2612.28412`

## 요약·초록

Cyber threat intelligence is shared at different levels of abstraction, from high-level adversary trends and techniques to specific indicators of compromise, such as file names, hashes, and IP addresses. Detection often relies on such indicators, which sit at the bottom of the Pyramid of Pain and are easily evaded by changing adversary-controlled artefacts and infrastructure. This paper presents SHARP, an autonomous system that produces behavioural detection rules, higher in the pyramid, that remain effective despite such changes. In the first of two stages, a multi-agent system investigates a compromised host using raw telemetry comprising millions of events. Without prior knowledge of the attack, the system records each finding as a behaviour, with its inferred intent and corresponding MITRE ATT&CK technique. In the second stage, a language-model component transforms each finding into a detection rule that is less dependent on specific attributes, such as exact host or file names and addresses. A deterministic validation step retains only rules that discover the attack and discards those that match activity on benign hosts. We evaluate the system using two datasets. ProvSec, a Linux exploit dataset, and DARPA OpTC, a red-team attack campaign on a Windows network. Using five language models, we generate rules from a single compromised host and evaluate each rule on that host and on host variants with modified parameters. Rules relying on exact indicators become less effective when files are renamed, whereas the generated behavioural rules remain effective across a wider range of parameter changes, and most also identify other victims of the same campaign. This preliminary work investigates an approach to generating shareable threat intelligence, with the resulting rules intended to support threat hunting and requiring further validation before fully automated deployment.

## 내 메모
