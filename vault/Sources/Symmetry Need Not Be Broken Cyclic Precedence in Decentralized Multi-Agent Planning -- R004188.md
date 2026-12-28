---
type: research-source
item_id: 4188
title: "Symmetry Need Not Be Broken: Cyclic Precedence in Decentralized Multi-Agent Planning"
source: "kurate"
published: "2026-12-23T10:17:09Z"
first_seen: "2026-12-28"
review_status: "pending"
canonical_key: "arxiv:2612.38773"
url: "http://arxiv.org/abs/2612.38773v1"
generated_by: codex-research-db
aliases:
  - "Symmetry Need Not Be Broken: Cyclic Precedence in Decentralized Multi-Agent Planning"
topics:
  - "ai-agents"
---

# Symmetry Need Not Be Broken: Cyclic Precedence in Decentralized Multi-Agent Planning

[원문 열기](http://arxiv.org/abs/2612.38773v1)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-28|2026-12-28]]
- 수집 채널: `kurate`
- 검토 상태: `pending`
- Zotero: created (`7E4GF892`)
- 발행일: 2026-12-23T10:17:09Z
- 저자: Zhihao Lin, Anh-Tu Nguyen, Hui Zhang, Yoshinobu Kawahara
- 식별자: `arxiv:2612.38773`

## 요약·초록

Symmetric conflicts at unsignalized intersections are usually resolved by breaking the symmetry, through priorities, queues or reasoning depths. We show that this need comes from representing coordination as an order of the agents. No order of the agents can be symmetric, but a precedence deciding who passes first at each conflict point can: when agents of one symmetry orbit conflict, every symmetric precedence is cyclic, like a roundabout without an island. The per-point first-come-first-served precedence is such a cycle, stays the same near symmetry, and is delay-optimal in the precedence model of the standard two-lane intersection. A decentralized level-$k$ planner with one level for all vehicles keeps the symmetry, and its safety-anchored level-0 predicts this cycle. Eight vehicles from an exactly symmetric start cross without collision, communication or tie-breaking, and thirty-two, all in the intersection at once, keep the symmetry. Imposing an order costs 45--91\% more delay. In continuous traffic through seven real junctions and in closed loop with CARLA, with each vehicle playing only its nearest neighbors, the planner runs in real time at a cost independent of the traffic, completes every run without collision or lock, and clears more vehicles than SUMO's junction rules.

## 내 메모
