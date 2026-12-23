---
type: research-source
item_id: 4025
title: "MetaEDA-Bench: Can AI Agents Build the Tools That Design Chips?"
source: "arxiv"
published: "2026-12-21T16:25:09Z"
first_seen: "2026-12-23"
review_status: "pending"
canonical_key: "arxiv:2612.35130"
url: "https://arxiv.org/abs/2612.35130v1"
generated_by: codex-research-db
aliases:
  - "MetaEDA-Bench: Can AI Agents Build the Tools That Design Chips?"
topics:
  - "ai-agents"
---

# MetaEDA-Bench: Can AI Agents Build the Tools That Design Chips?

[원문 열기](https://arxiv.org/abs/2612.35130v1)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-23|2026-12-23]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`B8GSZ8EU`)
- 발행일: 2026-12-21T16:25:09Z
- 저자: Yi Ren, Zhihang Yuan, Chenhao Xue, Shenglu Hua, Bingzhe Wu, Yuan Xie, Yibo Lin, Guangyu Sun
- 식별자: `arxiv:2612.35130`

## 요약·초록

Designers use existing electronic design automation (EDA) tools to turn specifications into layouts. Can an AI agent build such tools for a given circuit? We call this task MetaEDA. We introduce MetaEDA-Bench, which evaluates agents on the same 15 open-source circuits in 90 standalone tasks and 15 end-to-end tasks. The standalone tasks cover register-transfer level (RTL) design, gate-level netlist construction, placement, clock tree synthesis, detailed routing and repair of design-rule violations. End-to-end tasks span specification to layout. The MetaEDA Score measures delivery and resource use against fixed references. Tools written by GPT-6.3 Astra and DeepSeek-V4.1-Flash-1214 delivered accepted layouts for 15 and seven circuits, respectively. GPT and DeepSeek both delivered RV32IM layouts despite failing to route a fixed implementation of the same specification. Neither used its exported RTL to select gates. On all five circuits with paired commercial results for both agents, commercial tools used less cell area when they started from GPT's gate-level netlist than when they synthesized its RTL. These results show that AI agents can develop circuit-specific EDA tools and jointly optimize circuits and their implementation tools to explore design alternatives beyond conventional design flows. Detailed benchmark results and design files are available at https://metaeda-bench.com/.

## 내 메모
