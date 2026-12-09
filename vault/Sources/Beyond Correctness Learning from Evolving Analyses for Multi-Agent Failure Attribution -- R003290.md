---
type: research-source
item_id: 3290
title: "Beyond Correctness: Learning from Evolving Analyses for Multi-Agent Failure Attribution"
source: "arxiv"
published: "2026-12-08T05:41:07Z"
first_seen: "2026-12-10"
review_status: "pending"
canonical_key: "arxiv:2612.12514"
url: "https://arxiv.org/abs/2612.12514v1"
generated_by: codex-research-db
aliases:
  - "Beyond Correctness: Learning from Evolving Analyses for Multi-Agent Failure Attribution"
topics:
  - "ai-agents"
---

# Beyond Correctness: Learning from Evolving Analyses for Multi-Agent Failure Attribution

[원문 열기](https://arxiv.org/abs/2612.12514v1)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-10|2026-12-10]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`S6JQBIJW`)
- 발행일: 2026-12-08T05:41:07Z
- 저자: Hongan Li, Guoqing Xia, Lipeng Ma, Bin Liang, Sihang Jiang, Yanghua Xiao, Bo Xu
- 식별자: `arxiv:2612.12514`

## 요약·초록

In multi-agent systems using large language models (LLMs), errors can propagate between agents, making the responsible agent and decisive error step harder to identify. Existing approaches include direct LLM analysis and agentic investigation. Direct analysis may overlook execution context, while agentic investigation needs failure-specific knowledge to select and interpret evidence. To meet this need, experiential learning can derive guidance from past investigations. However, applying it to failure attribution poses two challenges---assessing whether attribution reasoning is sound and identifying how evidence resolves earlier responsibility questions. We propose LEAF (Learning from Evolving Analyses of Failures), which learns reusable attribution guidance from how responsibility judgments and their supporting reasoning evolve through evidence-based review. LEAF compares initial and reviewed analyses to derive experience even when attribution is unchanged. It checks this experience against source cases before generalizing it for new investigations. With two LLMs on TraceElephant and Who&When, LEAF achieves the highest exact step-level and joint attribution accuracy among compared methods, exceeding the experience-learning baseline by 1.54-7.27 pp on both metrics. In an ablation, LEAF achieves higher joint accuracy by comparing analyses than by learning from reviewed analyses alone.

## 내 메모
