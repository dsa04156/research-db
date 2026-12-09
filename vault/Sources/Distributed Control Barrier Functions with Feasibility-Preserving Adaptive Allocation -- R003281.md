---
type: research-source
item_id: 3281
title: "Distributed Control Barrier Functions with Feasibility-Preserving Adaptive Allocation"
source: "arxiv"
published: "2026-12-08T13:53:18Z"
first_seen: "2026-12-10"
review_status: "pending"
canonical_key: "arxiv:2612.13203"
url: "https://arxiv.org/abs/2612.13203v1"
generated_by: codex-research-db
aliases:
  - "Distributed Control Barrier Functions with Feasibility-Preserving Adaptive Allocation"
topics:
  - "ai-agents"
---

# Distributed Control Barrier Functions with Feasibility-Preserving Adaptive Allocation

[원문 열기](https://arxiv.org/abs/2612.13203v1)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-10|2026-12-10]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`BX7KH9DW`)
- 발행일: 2026-12-08T13:53:18Z
- 저자: Ming Li, Nicola De Carli, Dimos V. Dimarogonas
- 식별자: `arxiv:2612.13203`

## 요약·초록

Distributed implementations of control barrier function (CBF)-based quadratic programs (QPs) for multi-agent systems allocate each coupling constraint among the agents involved. Every agent then enforces its own share through a local QP. Recent methods negotiate this allocation online to converge to the centralized optimum. However, they assume that every local QP is feasible for every allocation, which is not guaranteed even when the centralized QP is feasible. In this paper, we propose a feasibility-preserving distributed allocation approach to address this issue. Specifically, we quantify local feasibility through a feasibility margin computed by each agent via a local convex program, and incorporate these margins into the negotiation through a logarithmic barrier. We show that, for a frozen state, when initialized at a strictly feasible allocation, the resulting flow keeps every local QP strictly feasible and converges to within a tunable gap of the centralized optimum. Moreover, along closed-loop trajectories, the continuous-time flow preserves strict feasibility, and hence safety at all times, for every positive gain under uniform strict feasibility of the centralized QP. Finally, the effectiveness of the approach is demonstrated through a multi-robot reach-avoid task with pairwise and collective constraints.

## 내 메모
