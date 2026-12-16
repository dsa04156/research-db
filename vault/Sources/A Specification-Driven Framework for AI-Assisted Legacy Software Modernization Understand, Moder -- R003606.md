---
type: research-source
item_id: 3606
title: "A Specification-Driven Framework for AI-Assisted Legacy Software Modernization: Understand, Modernize, Validate"
source: "arxiv"
published: "2026-12-14T12:53:19Z"
first_seen: "2026-12-16"
review_status: "pending"
canonical_key: "arxiv:2612.22166"
url: "https://arxiv.org/abs/2612.22166v1"
generated_by: codex-research-db
aliases:
  - "A Specification-Driven Framework for AI-Assisted Legacy Software Modernization: Understand, Modernize, Validate"
topics:
  - "self-evolving-harness"
---

# A Specification-Driven Framework for AI-Assisted Legacy Software Modernization: Understand, Modernize, Validate

[원문 열기](https://arxiv.org/abs/2612.22166v1)

## 연결

- 주제: [[vault/Topics/Self-evolving harness]]
- 최초 수집: [[vault/Daily/2026-12-16|2026-12-16]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`X5UC4VZC`)
- 발행일: 2026-12-14T12:53:19Z
- 저자: Enkhzol Dovdon, Marc Hutten, Cor Stienstra, Marco Boeve
- 식별자: `arxiv:2612.22166`

## 요약·초록

AI coding agents can multiply the coding activity without comparable gains in the shipped software. Legacy modernization compounds this challenge: teams must recover institutional knowledge and establish which behaviors to preserve before they can trust a replacement. We present an innovative specification-driven framework organized around three pillars: understand before modernizing, modernize with AI, and validate with confidence. It combines evidence-linked reverse engineering, explicit rules for resolving conflicting requirements and retiring defects, and module-by-module generation with executable acceptance gates. We implement it through agent harness engineering: custom agents, skills and prompts guide the model, while validators, gates, milestone orchestration and a delivery pipeline check its work and keep state across an agentic software development lifecycle (SDLC). Archived legacy outputs serve as a two-stage test oracle, guiding development while an unseen set checks the completed application. Applied to an industrial VB6 sizing tool, the framework delivered a modular .NET 10 desktop application with traceable specifications and more than 1,500 automated tests on synthetic and archived legacy data. Engineers made the decisions and verified each gate, while orchestrated agents did most of the analysis, generation and repair. After alpha testing with the customer, a release test replayed 19 unseen legacy cases through the modernized application. The calculation core reproduced every archived stage temperature, and the few other differences traced to inferred reference data, an unrecorded operator step, and one deliberate departure. The application then successfully passed the customer's acceptance test. The case documents its challenges, lessons, and limits, including the continuing role of human judgment.

## 내 메모
