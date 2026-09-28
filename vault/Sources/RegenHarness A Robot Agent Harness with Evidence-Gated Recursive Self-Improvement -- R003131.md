---
type: research-source
item_id: 3131
title: "RegenHarness: A Robot Agent Harness with Evidence-Gated Recursive Self-Improvement"
source: "kurate"
published: "2026-09-23T09:29:04Z"
first_seen: "2026-09-28"
review_status: "pending"
canonical_key: "arxiv:2609.27612"
url: "http://arxiv.org/abs/2609.27612v1"
generated_by: codex-research-db
aliases:
  - "RegenHarness: A Robot Agent Harness with Evidence-Gated Recursive Self-Improvement"
topics:
  - "self-evolving-harness"
---

# RegenHarness: A Robot Agent Harness with Evidence-Gated Recursive Self-Improvement

[원문 열기](http://arxiv.org/abs/2609.27612v1)

## 연결

- 주제: [[vault/Topics/Self-evolving harness]]
- 최초 수집: [[vault/Daily/2026-09-28|2026-09-28]]
- 수집 채널: `kurate`
- 검토 상태: `pending`
- Zotero: created (`ACVP8S2D`)
- 발행일: 2026-09-23T09:29:04Z
- 저자: Kailin Wang, Haoxiang Jie, Yaoyuan Yan, Zhiyou Heng, Zhaosong Li
- 식별자: `arxiv:2609.27612`

## 요약·초록

Long-horizon robot execution requires a clear distinction between a model's proposal, a controller's termination, and verified task completion. We present RegenHarness, an evidence-gated robot-agent harness connecting task planning to heterogeneous robot skills. Its execution architecture couples a model loop for context-conditioned proposals with an agent loop for dispatch, observation, verification, commitment, and bounded recovery. Four role-isolated contexts separate planning, supervision, verification, and recovery inputs. Versioned memory distinguishes observed facts from accepted task progress, while an identity- and version-bound commit gate controls updates to trusted task state. The runtime combines duplicate-dispatch control, resource leases, and recovery budgets under explicit backend contracts, and checks the original user goal before reporting completion. To our knowledge, we are the first to introduce an evidence-gated recursive self-improvement (RSI) protocol for embodied robotic agents. Across missions, execution records motivate candidate changes to context rules, task templates, routing, and recovery policies; fixed regression checks and release authorization govern their acceptance; versioned rollout and rollback preserve configuration traceability. This RSI protocol revises the harness configuration without online model-weight updates or permission to weaken the commit gate. A real quadruped deployment documents voice-triggered warehouse navigation, panoramic inspection, visual analysis, message delivery, return, and spoken reporting through linked audio, images, trajectories, and receipts. A separate circuit demonstrates why completion depends on execution history rather than endpoint proximity alone. Together, the cases demonstrate integrated perception, physical execution, communication, and history-dependent completion in real-world robot tasks.

## 내 메모


