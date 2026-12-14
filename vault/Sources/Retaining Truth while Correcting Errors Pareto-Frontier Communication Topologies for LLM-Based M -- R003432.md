---
type: research-source
item_id: 3432
title: "Retaining Truth while Correcting Errors: Pareto-Frontier Communication Topologies for LLM-Based Multi-Agent Systems"
source: "arxiv"
published: "2026-12-10T06:10:08Z"
first_seen: "2026-12-14"
review_status: "pending"
canonical_key: "arxiv:2612.16188"
url: "https://arxiv.org/abs/2612.16188v1"
generated_by: codex-research-db
aliases:
  - "Retaining Truth while Correcting Errors: Pareto-Frontier Communication Topologies for LLM-Based Multi-Agent Systems"
topics:
  - "ai-agents"
---

# Retaining Truth while Correcting Errors: Pareto-Frontier Communication Topologies for LLM-Based Multi-Agent Systems

[원문 열기](https://arxiv.org/abs/2612.16188v1)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-14|2026-12-14]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`A6HTGCUM`)
- 발행일: 2026-12-10T06:10:08Z
- 저자: Qingquan Zhang, Biao Liu, Zheng Tan, Wenxing Lan, Zhongxiang Dai, Bo Yuan
- 식별자: `arxiv:2612.16188`

## 요약·초록

Large language model-based multi-agent systems (LLM-MAS) improve reasoning through structured exchanges of answers, critiques, and revisions, with communication topologies determining how information flows among agents. Final-answer accuracy remains the ultimate task objective, but it is a coarse signal for topology discovery: topologies with similar accuracy can differ in their tendencies to preserve correct upstream group decisions and recover from erroneous ones during inter-agent communication, revealing complementary strengths that accuracy alone obscures. To quantify these behaviors along LLM-MAS communication trajectories, we introduce two fine-grained process metrics: Truth Retention (TR) and Error Correction (EC). Bi-objective optimization over TR and EC yields an empirical Pareto-frontier set of communication directed acyclic graphs (DAGs) with distinct retention--correction profiles. We theoretically show that selecting from a complementary DAG set can yield higher final accuracy than any individual topology. We then introduce four paradigms for using these complementary topologies under increasing observation and computation budgets. Experiments on 12 datasets demonstrate state-of-the-art performance, with our best strategy improving overall accuracy by up to 36.4% over general baselines. These findings demonstrate the utility of TR and EC as fine-grained process signals for identifying complementary communication topologies, whose diversity can improve final-answer accuracy.

## 내 메모
