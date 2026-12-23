---
type: research-source
item_id: 4046
title: "Intelligent resource allocation framework for IoT networks in edge computing environments"
source: "openalex"
published: "2026-12-21"
first_seen: "2026-12-23"
review_status: "pending"
canonical_key: "doi:10.3389/frai.2026.1993376"
url: "https://doi.org/10.3389/frai.2026.1993376"
generated_by: codex-research-db
aliases:
  - "Intelligent resource allocation framework for IoT networks in edge computing environments"
topics:
  - "edge-computing"
---

# Intelligent resource allocation framework for IoT networks in edge computing environments

[원문 열기](https://doi.org/10.3389/frai.2026.1993376)

## 연결

- 주제: [[vault/Topics/Edge computing]]
- 최초 수집: [[vault/Daily/2026-12-23|2026-12-23]]
- 수집 채널: `openalex`
- 검토 상태: `pending`
- Zotero: created (`6FWU4EVS`)
- 발행일: 2026-12-21
- 저자: Aman Anand, Nitin Jain, Vinayak Gupta, Prashant Upadhyay, Saurav Tripathi
- 식별자: `doi:10.3389/frai.2026.1993376`

## 요약·초록

Introduction The growing deployment of large-scale Internet of Things (IoT) networks and edge computing has intensified the need for effective task allocation and resource management under heterogeneous computational and communication constraints. Although metaheuristic optimisation is widely employed for this purpose, its effectiveness relative to simpler scheduling strategies requires rigorous empirical assessment. Methods This study formulates a multi-objective task-to-server allocation problem for IoT-enabled edge networks, integrating normalised cumulative workload latency, edge energy consumption, cumulative packet processing, and load-distribution efficiency into a scalarised objective. A capacity-repair mechanism enforces CPU, memory, and bandwidth constraints while enabling cloud fallback. African Buffalo Optimisation (ABORA) is evaluated against Quantum-inspired Particle Swarm Optimisation with service placement (QPSO-SP), modified Harris Hawks Optimisation (MHHO), canonical African Buffalo Optimisation (ABO), and four non-metaheuristic reference schedulers. The evaluation comprises 30 independent paired runs, with statistical significance assessed using Holm-adjusted pairwise comparisons. The ABORA update mechanism is also analysed theoretically to examine its exploration behaviour. Results ABORA exhibits statistically significant disadvantages relative to QPSO-SP and MHHO in mean per-task latency (1.3% higher against both), deadline-miss rate (4.6% and 6.0% higher), edge energy consumption per allocation instance (1.8% and 1.7% higher), and load-distribution efficiency (1.4% and 1.6% lower), respectively (p < 0.05 after Holm adjustment). Although ABORA reduces wall-clock execution time by 11.0% and 33.0%, respectively, it records only three wins, twelve losses, and five ties across 20 pairwise metric comparisons. It also underperforms canonical ABO in latency and simulated network lifetime. More notably, a one-pass greedy scheduler achieves 23.0% lower mean per-task latency, approximately halves the deadline-miss rate, extends simulated network lifetime by 28.7%, and processes 33.2% more packets while requiring approximately 685 times less computation. The theoretical analysis further establishes that equal learning rates in the ABORA position-update rule cancel the personal-best terms, reducing the update to deterministic contraction towards the global best without an independent exploratory component. Discussion and conclusion The findings indicate that, for the investigated allocation problem and experimental scale, ABORA does not provide a competitive advantage over established optimisation methods or simple greedy scheduling. Its limited improvement over random allocation with capacity repair suggests that feasibility enforcement and evaluation design contribute more substantially to observed performance than population-based search. These results highlight the importance of including computationally inexpensive non-metaheuristic baselines, repeated independent evaluations, and statistical significance testing when assessing metaheuristic resource-allocation methods. The complete implementation, run-level logs, and analysis scripts are publicly released to support reproducibility.

## 내 메모
