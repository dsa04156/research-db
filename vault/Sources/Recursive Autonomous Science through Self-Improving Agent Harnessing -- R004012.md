---
type: research-source
item_id: 4012
title: "Recursive Autonomous Science through Self-Improving Agent Harnessing"
source: "arxiv"
published: "2026-12-20T23:39:19Z"
first_seen: "2026-12-23"
review_status: "pending"
canonical_key: "arxiv:2612.33746"
url: "https://arxiv.org/abs/2612.33746v1"
generated_by: codex-research-db
aliases:
  - "Recursive Autonomous Science through Self-Improving Agent Harnessing"
topics:
  - "self-evolving-harness"
---

# Recursive Autonomous Science through Self-Improving Agent Harnessing

[원문 열기](https://arxiv.org/abs/2612.33746v1)

## 연결

- 주제: [[vault/Topics/Self-evolving harness]]
- 최초 수집: [[vault/Daily/2026-12-23|2026-12-23]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`3IMS6DX3`)
- 발행일: 2026-12-20T23:39:19Z
- 저자: Yibo Wen, Maojiang Su, Jiale Chen, Ali ElSheikh, Weimin Wu, Chenwei Wu, Mohit Bansal, Han Liu
- 식별자: `arxiv:2612.33746`

## 요약·초록

Autonomous scientific discovery depends not only on language models but also on the harnesses of prompts, skills, and code that guide experimental design and predictive modeling. These harnesses are mostly hand-engineered. Recent methods evolve harnesses automatically, but only on software and reasoning tasks with cheap, reliable feedback, not on costly, noisy experimental campaigns. We introduce Recursive Autonomous Science (RAS), in which agents improve their own harnesses through closed-loop experimentation. Each campaign is graded on discovery (what the agent measures) and learning (how well its model predicts), and each step edits the planning or modeling part of the harness for the weaker stage. RAS screens edits by replay, simulation, or new runs, keeping an edit only when separate runs confirm its gain. Harness-owned modeling code lets RAS compare predictive models on identical measurements, and an answer guard keeps memorized designs out, so RAS learns procedures rather than answers. On Autonomous Science Bench, RAS raises the resolution rate of GPT-5.6 Luna from 19% to 67% and of Sonnet 5.5 from 19% to 86%, versus 33% and 64% for a flat control with equal steps that edits only the base harness. Luna matches Opus 5.5, and Sonnet 5.5 exceeds Opus 5.5 and GPT-6 Astra, at about one-thirtieth of the frontier agents' cost per run. On an unseen biology campaign, evolved procedures lift both executors from zero to two of six passing runs without further recursion. These results establish a path toward scientific agents that improve through the very process of discovery. Code and evolved harnesses are available at https://ras.open-ssi.org.

## 내 메모
