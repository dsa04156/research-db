---
type: research-source
item_id: 3130
title: "Screen Before You Serve: Simulation for Production Customer Experience AI Agents at 140M Scale"
source: "kurate"
published: "2026-09-24T17:07:38Z"
first_seen: "2026-09-28"
review_status: "pending"
canonical_key: "arxiv:2609.30137"
url: "http://arxiv.org/abs/2609.30137v1"
generated_by: codex-research-db
aliases:
  - "Screen Before You Serve: Simulation for Production Customer Experience AI Agents at 140M Scale"
topics:
  - "ai-agents"
---

# Screen Before You Serve: Simulation for Production Customer Experience AI Agents at 140M Scale

[원문 열기](http://arxiv.org/abs/2609.30137v1)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-09-28|2026-09-28]]
- 수집 채널: `kurate`
- 검토 상태: `pending`
- Zotero: created (`X4KUBKV2`)
- 발행일: 2026-09-24T17:07:38Z
- 저자: Edesio Alcoba, Kevin Rossell, Aman Gupta, Shao Tang, Jiwoo Hong, Pabel Carrillo-Mendoza, Wanderson Conceição Ferreira, Alvaro Tedeschi
- 식별자: `arxiv:2609.30137`

## 요약·초록

Customer experience (CX) agents use tools and large language models to address customer requests and guide conversational interactions with an organization's products. Improving these agents, especially in regulated industries, is difficult: they must detect intent, follow complex operational policies and use tools reliably. Manual end-to-end testing offers limited coverage, while live experiments expose customers to failures that can erode trust. We present a hypothesis-driven simulation workflow for screening candidate CX agents before deployment. Synthetic customers react to agent responses and simulated tool outputs enable multi-step agentic workflows without invoking production backends. We use the Snowglobe simulator on Nubank's Card Delivery agent and its expanded successor, Card Management - Nubank's highest-volume chat-support agent in Brazil. Across 4 deployed versions, simulated and production version-level binary evaluator scores show high correlation. Simulation-guided iteration increased transactional net promoter score (tNPS) by 36.69 points in a live A/B test. We also screened open-weight configurations in over 16,000 simulated conversations. In a subsequent live A/B test, the selected model increased self-service rate (SSR) by 8.82 percentage points to the highest level observed at Nubank, with no statistically significant change in tNPS. Simulation made broad exploration of models, reasoning settings, and prompts feasible without customer exposure, enabling production improvements that would have been impractical to pursue through live experimentation alone.

## 내 메모


