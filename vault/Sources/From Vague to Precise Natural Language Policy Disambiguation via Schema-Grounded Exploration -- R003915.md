---
type: research-source
item_id: 3915
title: "From Vague to Precise: Natural Language Policy Disambiguation via Schema-Grounded Exploration"
source: "arxiv"
published: "2026-12-18T18:04:46Z"
first_seen: "2026-12-22"
review_status: "pending"
canonical_key: "arxiv:2612.31243"
url: "https://arxiv.org/abs/2612.31243v1"
generated_by: codex-research-db
aliases:
  - "From Vague to Precise: Natural Language Policy Disambiguation via Schema-Grounded Exploration"
topics:
  - "ai-agents"
---

# From Vague to Precise: Natural Language Policy Disambiguation via Schema-Grounded Exploration

[원문 열기](https://arxiv.org/abs/2612.31243v1)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-22|2026-12-22]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`W76TZXI6`)
- 발행일: 2026-12-18T18:04:46Z
- 저자: Wanyu Du, Sandesh Swamy, Min Bai
- 식별자: `arxiv:2612.31243`

## 요약·초록

Natural language (NL) policy authoring systems translate NL policies into domain-specific languages (DSLs) for automated enforcement, providing an important safety layer for AI agents. However, NL policy statements are often ambiguous: in ''Deny large refunds'' the action to take is clear, but what counts as 'large' is left open. It admits multiple valid interpretations, such as ''amount > $10,000'' or ''amount > max_daily_amount'', each yielding a different enforcement outcome. Most systems either commit to a single translation and risk misalignment with user intent, or reject the input without actionable feedback. We present a two-stage disambiguation system that detects ambiguous policies and generates schema-grounded candidates to guide users toward their intended interpretation. For evaluation, we introduce an ambiguity taxonomy and a schema-grounded data generation framework that synthesizes a benchmark of 2K policies. We compare our system against two baselines that mirror how current systems behave: best-guess translation and direct rejection. Empirical experiments show that best-guess translation silently mistranslates 44.3% of ambiguous statements, while direct rejection is safe but declines nearly all of them. Our system holds mistranslation to 12.1% and recovers the intended interpretation for 84.3% of ambiguous statements, giving the highest net task utility (0.74, versus 0.53 for best-guess translation and 0.56 for direct rejection).

## 내 메모
