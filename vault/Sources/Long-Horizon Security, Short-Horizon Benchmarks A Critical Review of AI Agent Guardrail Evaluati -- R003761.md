---
type: research-source
item_id: 3761
title: "Long-Horizon Security, Short-Horizon Benchmarks: A Critical Review of AI Agent Guardrail Evaluation"
source: "arxiv"
published: "2026-12-16T13:06:34Z"
first_seen: "2026-12-18"
review_status: "pending"
canonical_key: "arxiv:2612.26529"
url: "https://arxiv.org/abs/2612.26529v1"
generated_by: codex-research-db
aliases:
  - "Long-Horizon Security, Short-Horizon Benchmarks: A Critical Review of AI Agent Guardrail Evaluation"
topics:
  - "ai-agents"
---

# Long-Horizon Security, Short-Horizon Benchmarks: A Critical Review of AI Agent Guardrail Evaluation

[원문 열기](https://arxiv.org/abs/2612.26529v1)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-18|2026-12-18]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`EWD8D8R2`)
- 발행일: 2026-12-16T13:06:34Z
- 저자: Vadim Liventsev, Arseny Kravchenko, Joey Orlando, Innokentii Konstantinov, Ildar Iskhakov, Matvey Kukuy
- 식별자: `arxiv:2612.26529`

## 요약·초록

Well over a hundred benchmarks now claim to evaluate safety, security, or guardrails for AI agents, yet system rankings across them show essentially no agreement (Kendall's $W=0.10$, $p=0.94$) and nearly every new defense paper still invents its own suite. We argue that these symptoms share a single structural root: agentic security is fundamentally contextual and long-horizon, whereas the evaluation ecosystem inherited a short-horizon, decontextualized snapshot paradigm from stateless NLP moderation. An agent's safety cannot be judged from an isolated tool call, surface trace, or brief interaction; it depends jointly on organizational context (authority, explicit policy, provenance, and tool semantics) and trajectory horizon (prior reads, committed prerequisites, post-intervention recovery, and cumulative human cost). Cataloguing 150 benchmarks across ten families and eight operational axes, we find that 0/150 occupy the deployment-evidence corner. We trace recurring evaluation failures to context blindness, horizon compression, and measurement confounding, explaining why guardrail developers build bespoke suites (41/150), and outline how to use existing suites today, a four-part reporting floor, and decoupled shared environments for deployment evidence.

## 내 메모
