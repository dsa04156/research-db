---
type: research-source
item_id: 3849
title: "MA-BPTT: Scaling Multi-Agent Reinforcement Learning with Differentiable World Models"
source: "kurate"
published: "2026-12-17T17:57:48Z"
first_seen: "2026-12-19"
review_status: "pending"
canonical_key: "arxiv:2612.29267"
url: "http://arxiv.org/abs/2612.29267v1"
generated_by: codex-research-db
aliases:
  - "MA-BPTT: Scaling Multi-Agent Reinforcement Learning with Differentiable World Models"
topics:
  - "ai-agents"
---

# MA-BPTT: Scaling Multi-Agent Reinforcement Learning with Differentiable World Models

[원문 열기](http://arxiv.org/abs/2612.29267v1)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-19|2026-12-19]]
- 수집 채널: `kurate`
- 검토 상태: `pending`
- Zotero: created (`NFDFWAQG`)
- 발행일: 2026-12-17T17:57:48Z
- 저자: Chuye Hong, Qiayuan Liao, Koushil Sreenath
- 식별자: `arxiv:2612.29267`

## 요약·초록

Model-free multi-agent reinforcement learning (MARL) methods, such as multi-agent proximal policy optimization (MAPPO), learn from simulator rollouts and estimate each agent's policy gradient from sampled returns. Multi-agent teams make both simulation and gradient estimation costly. Simulation slows down with more agents and with contact between them. Moreover, under team reward, each agent's gradient estimate drowns in its teammates' exploration noise. We present MA-BPTT, which learns a differentiable world model of one agent and composes copies of it into a model of the team. MA-BPTT then trains the team's policies by backpropagation through time (BPTT) through the model's autoregressive rollouts instead of through simulation. Imagination supplies data faster than simulation, and differentiation assigns credit: each agent receives the gradient of the team return with respect to its own action, free of its teammates' exploration noise at any team size. We apply MA-BPTT to three tasks for teams of humanoid robots: in Formation, 2,000 agents spell text from local views; in Counterflow, two groups of 30 agents pass each other in opposite directions through one narrow opening, in full-body contact; in Football, 13 defenders with separate policies divide the work by position without being told any roles. With the same team reward and less training time, MA-BPTT outperforms MAPPO on all three tasks: 93% vs. 1% of the text covered in Formation, 73% vs. 0% of test worlds with all 60 through within 45 s in Counterflow, and 2.68 vs. 8.19 m conceded per play in Football. In all three tasks, cooperation emerges from the team reward alone, suggesting that differentiable world models offer a new route to emergent cooperation in MARL.

## 내 메모
