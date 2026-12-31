---
type: research-source
item_id: 4412
title: "Vibe Trading: Natural-Language Strategy Generation with Deterministic Execution Guardrails"
source: "arxiv"
published: "2026-12-30T09:01:58Z"
first_seen: "2027-01-01"
review_status: "pending"
canonical_key: "arxiv:2612.48039"
url: "https://arxiv.org/abs/2612.48039v1"
generated_by: codex-research-db
aliases:
  - "Vibe Trading: Natural-Language Strategy Generation with Deterministic Execution Guardrails"
topics:
  - "ai-agents"
---

# Vibe Trading: Natural-Language Strategy Generation with Deterministic Execution Guardrails

[원문 열기](https://arxiv.org/abs/2612.48039v1)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2027-01-01|2027-01-01]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`PXM6PRVA`)
- 발행일: 2026-12-30T09:01:58Z
- 저자: Dongnuan Tian, Hongtao Wang, Wenjun Tang, Yong Lei, Yangfan Liu, Zheng Liu, Liyuan Sun, Xiang Wang, Sicong Liu, Yangyang Zhang, Shuanghong Li
- 식별자: `arxiv:2612.48039`

## 요약·초록

The emergence of large language models (LLMs) and AI agents has enabled investors to develop quantitative trading strategies through natural-language interaction, a practice referred to as Vibe Trading. An important challenge is that the uncertainties introduced by LLMs into strategy formulation, financial computation and execution give rise to risks distinct from those inherent in financial markets. In this paper we propose Vibe-Trading GAOS, a dual-engine architecture that separates probabilistic reasoning from deterministic financial computation and execution through explicit privilege boundaries. The probabilistic reasoning engine translates investment intentions into structured strategy specifications, subject to verification and investor confirmation. The deterministic computation engine conducts quantitative research through controlled interactions with the financial data and computational tools of the agent, linking research outputs to their computational provenance. The framework integrates factor refinement, modular strategy construction and persistent research memory with multidimensional strategy evaluation to examine financial viability under varying market conditions and investment scales. The architecture further incorporates investor review and shadow testing to assess the readiness of strategies for trading, with live execution subject to explicit investor authorisation and applicable risk limits. Experimental results show that all nine end-to-end trials produced research outputs, with seven meeting the scored criteria. Behavioural verification detected all eight financial-logic errors missed by static checks, while all 23 computational-boundary tests passed and deterministic replay reproduced the eight output families across the selected strategies. The source code is available at https://github.com/openGildata/Vibe-Trading-GAOS

## 내 메모
