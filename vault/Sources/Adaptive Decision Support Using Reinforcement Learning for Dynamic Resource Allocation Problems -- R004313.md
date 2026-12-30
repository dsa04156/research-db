---
type: research-source
item_id: 4313
title: "Adaptive Decision Support Using Reinforcement Learning for Dynamic Resource Allocation Problems"
source: "openalex"
published: "2026-12-30"
first_seen: "2026-12-30"
review_status: "pending"
canonical_key: "doi:10.58346/jowua.2026.i4.501"
url: "https://doi.org/10.58346/jowua.2026.i4.501"
generated_by: codex-research-db
aliases:
  - "Adaptive Decision Support Using Reinforcement Learning for Dynamic Resource Allocation Problems"
topics:
  - "kubernetes"
---

# Adaptive Decision Support Using Reinforcement Learning for Dynamic Resource Allocation Problems

[원문 열기](https://doi.org/10.58346/jowua.2026.i4.501)

## 연결

- 주제: [[vault/Topics/Kubernetes]]
- 최초 수집: [[vault/Daily/2026-12-30|2026-12-30]]
- 수집 채널: `openalex`
- 검토 상태: `pending`
- Zotero: created (`2ICGV3IN`)
- 발행일: 2026-12-30
- 저자: Vrushali Ganesh Raut, Pranav G. Charkha, Devendra L. Bhuyar, Avinash Dhavan, Ratna Nitin Patil, Neeta Karhadkar, Bhuvaneshwari Jolad
- 식별자: `doi:10.58346/jowua.2026.i4.501`

## 요약·초록

Dynamic resource allocation in cloud-edge clusters and critical-care operations has to cope with non-stationary arrival bursts, strict service-level agreement (SLA) constraints and demanding transparency requirements. Static heuristics fail to anticipate multi-step congestion, and existing deep reinforcement learning (DRL) schedulers, which assume stationary transitions and depend on rigid fixed penalties, produce opaque actions that are hard for operators to supervise. The paper introduces ADAPT-CS, an adaptive decision support framework that treats dynamic resource allocation as a Non-Stationary Constrained Markov Decision Process. Four coupled components make up the framework: an online ADWIN-CUSUM statistical drift monitor, which triggers learning-rate pulses and recency-biased replay when regime shifts occur; a Proportional-Integral-Derivative (PID) Lagrangian primal-dual actor-critic that regulates cumulative SLA violations; an exact O(KlogK) Euclidean simplex-box safety projection with a twin-critic uncertainty fallback; and a sub-millisecond local feature attribution layer that produces auditable operator decision cards. Across ten independent random seeds on two trace-calibrated benchmarks and against seven static, heuristic, myopic and DRL baselines, ADAPT-CS obtained the highest cumulative reward in both a cloud-edge cluster suite (521.55 6.54 against 376.99 to 516.85) and a critical-care dispatch suite (644.83 6.40 against 535.65 to 641.68), while SLA violation rates fell to 11.92% and 0.88% respectively. Ablation of individual components showed that drift monitoring and PID dual control account for SLA reductions of 5.01 and 1.57 percentage points. Real-time allocation inference took 0.37 to 0.45 ms per step, and attribution overhead was 1.04 to 1.26 ms within a memory footprint of 0.039 MB.

## 내 메모
