---
type: research-source
item_id: 4014
title: "From Failures to Evolution: Behavioral Rubrics for Self-Evolving Agent Harnesses"
source: "arxiv"
published: "2026-12-20T09:15:14Z"
first_seen: "2026-12-23"
review_status: "pending"
canonical_key: "arxiv:2612.33053"
url: "https://arxiv.org/abs/2612.33053v1"
generated_by: codex-research-db
aliases:
  - "From Failures to Evolution: Behavioral Rubrics for Self-Evolving Agent Harnesses"
topics:
  - "self-evolving-harness"
---

# From Failures to Evolution: Behavioral Rubrics for Self-Evolving Agent Harnesses

[원문 열기](https://arxiv.org/abs/2612.33053v1)

## 연결

- 주제: [[vault/Topics/Self-evolving harness]]
- 최초 수집: [[vault/Daily/2026-12-23|2026-12-23]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`D3UBE7M6`)
- 발행일: 2026-12-20T09:15:14Z
- 저자: Ruishan Fang, Xin Ye, Huaisheng Zhu, Bowen Ding, Jingang Wang, Zhengyu Chen, Tao Lin
- 식별자: `arxiv:2612.33053`

## 요약·초록

Large language model (LLM) agents increasingly rely on external agent harnesses that manage context, tools, and execution strategies beyond the underlying model. Automated harness evolution offers a practical path toward recursive self-improvement (RSI) for self-evolving agents, continually enhancing agent capabilities without updating model parameters. Although existing approaches leverage execution evidence and structured feedback to iteratively modify agent systems, they typically lack an intermediate behavioral specification that separates what the agent should do from how the harness realizes it. Such a specification should capture desired behaviors, applicable contexts, and boundary constraints while remaining independent of specific harness implementations. We propose rubric-guided harness evolution (RHE), which introduces behavioral rubrics as an implementation-agnostic interface between execution evidence and harness modifications. By decoupling behavioral objectives from concrete harness realizations across prompts, memory, tools, and middleware, a single rubric can guide diverse implementations of the same behavioral requirement. A hierarchical experience memory further preserves the provenance among execution evidence, behavioral rubrics, and historical realizations, enabling continual reuse across evolution iterations. We evaluate RHE on SWE-bench Verified and AppWorld across three backbone models, where it consistently outperforms existing harness-evolution and experience-based self-improvement methods. Cross-environment transfer experiments further show that behavioral rubrics discovered on SWE-bench Verified transfer effectively to AppWorld, demonstrating that behavioral rubrics enable generalizable harness evolution for self-evolving agents beyond trajectory-specific optimization.

## 내 메모
