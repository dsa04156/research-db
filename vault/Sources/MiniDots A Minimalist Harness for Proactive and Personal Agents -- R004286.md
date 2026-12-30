---
type: research-source
item_id: 4286
title: "MiniDots: A Minimalist Harness for Proactive and Personal Agents"
source: "arxiv"
published: "2026-12-26T02:52:30Z"
first_seen: "2026-12-30"
review_status: "pending"
canonical_key: "arxiv:2612.42491"
url: "https://arxiv.org/abs/2612.42491v1"
generated_by: codex-research-db
aliases:
  - "MiniDots: A Minimalist Harness for Proactive and Personal Agents"
topics:
  - "self-evolving-harness"
---

# MiniDots: A Minimalist Harness for Proactive and Personal Agents

[원문 열기](https://arxiv.org/abs/2612.42491v1)

## 연결

- 주제: [[vault/Topics/Self-evolving harness]]
- 최초 수집: [[vault/Daily/2026-12-30|2026-12-30]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`79A3JVPU`)
- 발행일: 2026-12-26T02:52:30Z
- 저자: Fangzhou Xie, Ziyang Zhou, Kun Wang, Moayad Aloqaily, Safa Otoum, Yan Feng, Hongyan Hao, Zhigang Zeng
- 식별자: `arxiv:2612.42491`

## 요약·초록

Personal LLM agents operate in dynamic multi-session workflows where user preferences and needs evolve and agents must proactively address unstated requirements. Existing personal-agent harnesses stack complex modules, yet still conflate storing memory with knowing when it applies and relegate proactivity to external triggers. We introduce MiniDots, a minimalist personal-agent harness in which a central orchestrator coordinates four lightweight specialists -- Memory, Invoke, Skill, and Working -- over a unified personal workspace. By integrating persistent user knowledge, reusable skills, and proactive consultation into live execution, MiniDots forms a compact ground-execute-verify-retain loop. Instantiated with GLM-5.2, MiniDots outperforms frontier-model baselines and established agent harnesses such as Hermes, OpenClaw, and OneDayAgent across AgentIF-OneDay, $π$-Bench, and VitaBench 2.0, delivering substantial gains on proactive personal assistance -- +11.0 points on AgentIF-OneDay's Latent Instruction Inference, +5.8/+5.3 (proactivity/completeness) on $π$-Bench and +5.4 on VitaBench 2.0 over the strongest same-backbone baselines -- while lying on the performance-efficiency Pareto frontier. The code is available at https://github.com/123xfz/minidots.

## 내 메모
