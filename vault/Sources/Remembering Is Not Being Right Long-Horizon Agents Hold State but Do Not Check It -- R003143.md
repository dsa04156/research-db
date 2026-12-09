---
type: research-source
item_id: 3143
title: "Remembering Is Not Being Right: Long-Horizon Agents Hold State but Do Not Check It"
source: "arxiv"
published: "2026-12-07T13:16:19Z"
first_seen: "2026-12-09"
review_status: "pending"
canonical_key: "arxiv:2612.11030"
url: "https://arxiv.org/abs/2612.11030v1"
generated_by: codex-research-db
aliases:
  - "Remembering Is Not Being Right: Long-Horizon Agents Hold State but Do Not Check It"
topics:
  - "ai-agents"
  - "self-evolving-harness"
---

# Remembering Is Not Being Right: Long-Horizon Agents Hold State but Do Not Check It

[원문 열기](https://arxiv.org/abs/2612.11030v1)

## 연결

- 주제: [[vault/Topics/AI agents]], [[vault/Topics/Self-evolving harness]]
- 최초 수집: [[vault/Daily/2026-12-09|2026-12-09]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`SRPGCSEZ`)
- 발행일: 2026-12-07T13:16:19Z
- 저자: Haoyu Wang, Zhiyu Yang, Zhen Wang, Hanqing Wang, Kaichen Huang, Shuo Wang, Bo An
- 식별자: `arxiv:2612.11030`

## 요약·초록

Language agents are now given work that runs far longer than one context window. Such work depends on state, what has been received, decided and promised so far, and agent systems hold it by compacting the context and by letting the agent write files. Whether held state stays correct is hard to study: in existing long-horizon benchmarks a failure may come from a hard step or from wrong state, and worlds that react to the agent leave no matched runs to compare. We present Vendor Onboarding, a scalable, controllable testbed in which every step is easy on its own, the amount of state is set by parameters, and a fixed stream of events gives every action a reference. Evaluating four frontier models in four agent harnesses, we find two failure patterns: one model misses required actions as its context grows, and the others act on wrong values, some from records and programs they wrote themselves. Controlled interventions show that compaction ends the first pattern but leaves the second, and that an agent follows its own record even after the record is silently edited. These results indicate that harnesses should check the state an agent holds against its source, not only preserve it.

## 내 메모
