---
type: research-source
item_id: 3273
title: "Forth-and-Back: Experiential Learning for Self-Evolving Agents through Back-Propagated Failure Attribution"
source: "openalex"
published: "2026-12-08"
first_seen: "2026-12-10"
review_status: "pending"
canonical_key: "arxiv:2612.12383"
url: "https://arxiv.org/abs/2612.12383"
generated_by: codex-research-db
aliases:
  - "Forth-and-Back: Experiential Learning for Self-Evolving Agents through Back-Propagated Failure Attribution"
topics:
  - "self-evolving-harness"
---

# Forth-and-Back: Experiential Learning for Self-Evolving Agents through Back-Propagated Failure Attribution

[원문 열기](https://arxiv.org/abs/2612.12383)

## 연결

- 주제: [[vault/Topics/Self-evolving harness]]
- 최초 수집: [[vault/Daily/2026-12-10|2026-12-10]]
- 수집 채널: `openalex`
- 검토 상태: `pending`
- Zotero: created (`4RIKIPV7`)
- 발행일: 2026-12-08
- 저자: Jiaxi Li, Huaqin Zhao, Zhisheng Qi, Haowen Xu, Bing He, Zhongzhi Li, Ninghao Liu, Yu Wang, Lu Jin
- 식별자: `arxiv:2612.12383`

## 요약·초록

Self-evolving large language model (LLM) agents can improve across tasks by reusing lessons from past executions. Successful trajectories reveal reusable behaviors, while failures expose weaknesses in skills and action choices. However, existing approaches primarily distill successful trajectories or analyze failures holistically, without tracing errors to their root causes or examining how they propagate across execution steps, which limits targeted skill refinement and obtaining fine-grained failure experience. To address these limitations, we propose Forth-and-Back, an experiential learning framework for self-evolving agents. Forth-and-Back induces reusable skills from successful trajectories and traces failures backward through execution steps to identify their root causes. Then it uses these attributions to repair defective skills and distill failure experiences that guide future skill invocations and primitive actions. Over the strongest baselines, Forth-and-Back gains up to 10.3 percentage points in task success on WebArena-verified and 12.0 and 7.9 points in task and scenario completion on AppWorld. Backward stepwise tracing also leads to higher downstream success rates. The code is available at https://github.com/plusnli/Forth-and-Back.

## 내 메모
