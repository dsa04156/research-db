---
type: research-source
item_id: 4094
title: "ProcEvo: Self-Evolving Multi-Agent Orchestration via Process-Guided Attribution"
source: "arxiv"
published: "2026-12-22T03:47:21Z"
first_seen: "2026-12-24"
review_status: "pending"
canonical_key: "arxiv:2612.36225"
url: "https://arxiv.org/abs/2612.36225v1"
generated_by: codex-research-db
aliases:
  - "ProcEvo: Self-Evolving Multi-Agent Orchestration via Process-Guided Attribution"
topics:
  - "ai-agents"
---

# ProcEvo: Self-Evolving Multi-Agent Orchestration via Process-Guided Attribution

[원문 열기](https://arxiv.org/abs/2612.36225v1)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-24|2026-12-24]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`GEQPJ9NG`)
- 발행일: 2026-12-22T03:47:21Z
- 저자: Mingyu Li, Zhi Zheng, Hongzuo Shi, Xiaoguang Wu, Hui Xiong
- 식별자: `arxiv:2612.36225`

## 요약·초록

LLM-based multi-agent systems increasingly rely on learnable orchestration to coordinate specialized agents for complex tasks. Self-evolving orchestration further seeks to improve the orchestration policy from accumulated execution experience, making effective credit assignment over past trajectories critical. However, a single task- or trajectory-level outcome cannot distinguish the heterogeneous effects of individual agent transitions: the same execution may contain useful, redundant, and harmful transitions. Inspecting local state changes provides finer-grained information, but a state change alone does not reveal whether a transition constitutes meaningful progress, since repetition or unsupported reasoning may also alter the execution state. Therefore, we propose ProcEvo, a framework for self-evolving multi-agent orchestration that performs transition-level process attribution. ProcEvo first compares the task states before and after each agent invocation to estimate its local effect. It then uses an external LLM to extract evidence for a checklist instantiated with the task, applying relevance, consistency, support, and advancement to assess the evidence. The resulting process evidence is converted into transition-level process credit and combined with terminal supervision to optimize the learnable orchestrator. Across evaluated subsets of MMLU-Pro, GSM-Hard, and GPQA Main, ProcEvo achieves an average accuracy of 72.76%, compared with 67.47% for the highest-averaging competing baseline. Component ablations and process-level analyses further highlight the distinct roles of progress estimation by comparing task states and checklist verification. Our code is available at https://github.com/LI-MAX72/ProcEvo.

## 내 메모
