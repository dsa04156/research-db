---
type: research-source
item_id: 3916
title: "Paper2ALE: Synthesizing Verifiable Long-Horizon Agents' Last Exam-Style Tasks from Research Papers"
source: "arxiv"
published: "2026-12-18T17:23:03Z"
first_seen: "2026-12-22"
review_status: "pending"
canonical_key: "arxiv:2612.31191"
url: "https://arxiv.org/abs/2612.31191v1"
generated_by: codex-research-db
aliases:
  - "Paper2ALE: Synthesizing Verifiable Long-Horizon Agents' Last Exam-Style Tasks from Research Papers"
topics:
  - "ai-agents"
---

# Paper2ALE: Synthesizing Verifiable Long-Horizon Agents' Last Exam-Style Tasks from Research Papers

[원문 열기](https://arxiv.org/abs/2612.31191v1)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-22|2026-12-22]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`26XGPZUC`)
- 발행일: 2026-12-18T17:23:03Z
- 저자: Ruihua Luo, Yuan Guo, Jiaxuan Li, Yilong Chen, Jiani Wu, Jie Xu
- 식별자: `arxiv:2612.31191`

## 요약·초록

Agents' Last Exam (ALE) evaluates AI agents on realistic, expert-level workflows with verifiable outcomes, but its reliance on experts for task construction limits scalability. We propose Paper2ALE, an AI agent system that automatically generates verifiable, long-horizon scientific tasks from research papers, code, and data. Paper2ALE adopts a multi-step, multi-shot approach to reproduce experiments, using execution logs to diagnose failures and verified intermediate results to repair and retry failed steps. It then constructs task-specific verifiers that assess numerical accuracy and protocol compliance based on reproduction evidence. Across 24 workflows from nine papers in numerical methods and optimization, 18 Paper2ALE tasks pass expert review directly (compared with 13 for independent best-of-three synthesis), with four additional tasks passing after minor edits. With one rollout per task, the best of five frontier agent systems passes only 10 of the 22 tasks, revealing three key scientific failure modes, namely protocol violations, upstream error propagation, and inconsistencies between reasoning and execution.

## 내 메모
