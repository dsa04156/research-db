---
type: research-source
item_id: 4353
title: "REDKNOT-MLA: Cross-Prefix Deep-State Reuse for Multi-Agent Systems on DeepSeek-V4.1-Flash"
source: "arxiv"
published: "2026-12-29T15:20:04Z"
first_seen: "2026-12-31"
review_status: "pending"
canonical_key: "arxiv:2612.46785"
url: "https://arxiv.org/abs/2612.46785v1"
generated_by: codex-research-db
aliases:
  - "REDKNOT-MLA: Cross-Prefix Deep-State Reuse for Multi-Agent Systems on DeepSeek-V4.1-Flash"
topics:
  - "ai-agents"
---

# REDKNOT-MLA: Cross-Prefix Deep-State Reuse for Multi-Agent Systems on DeepSeek-V4.1-Flash

[원문 열기](https://arxiv.org/abs/2612.46785v1)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-31|2026-12-31]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`4C5IBJ7B`)
- 발행일: 2026-12-29T15:20:04Z
- 저자: Yang Liu, Junhao Hu, Hongyan Chen, Huayi Jin, Canhui Chen, Guanjie Chen, Ruozhou He, Chenchen Hong, Tiancheng Hu, Nianqi Li, Anmin Liu, Yifei Liu, Yilong Luo, Mingxiao Ma, Bing Tian, Boyu Wang, Yuzheng Wang, Zhiyong Wang, Biao Zhang, Zhaokai Luo, Tao Xie
- 식별자: `arxiv:2612.46785`

## 요약·초록

Multi-agent LLM workflows-spanning autonomous software engineering (OpenCode, Claude Code, Pi Agent, ChatDev), repository localization (RepoQA), multi-hop reasoning (AutoGen, Society-of-Mind), deep web research (GPT-Researcher), and collaborative evaluation (ChatEval, CAMEL)-execute as directed acyclic graphs (DAGs) of specialized subagents that repeatedly consume identical source files, tool outputs, and retrieved documents behind distinct role prompts. Conventional exact-prefix caching misses this cross-prefix sharing (44%-69% of uncached prefill tokens overall; 54%-87% along the DAG critical path), driving per-task inference costs on frontier commercial APIs to $0.88-$5.12 per coding task. We present REDKNOT-MLA, a non-invasive cross-prefix deep-state reuse runtime for DeepSeek-V4.1-Flash built atop DeepInfer and deployed on 8x Huawei Ascend 950DT NPU clusters to achieve ultra-low multi-agent inference cost without sacrificing accuracy.

## 내 메모
