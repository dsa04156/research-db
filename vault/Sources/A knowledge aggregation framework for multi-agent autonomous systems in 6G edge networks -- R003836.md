---
type: research-source
item_id: 3836
title: "A knowledge aggregation framework for multi-agent autonomous systems in 6G edge networks"
source: "openalex"
published: "2026-12-17"
first_seen: "2026-12-19"
review_status: "pending"
canonical_key: "doi:10.5525/gla.thesis.86438"
url: "https://theses.gla.ac.uk/86438/1/2026NawazPhD.pdf"
generated_by: codex-research-db
aliases:
  - "A knowledge aggregation framework for multi-agent autonomous systems in 6G edge networks"
topics:
  - "ai-agents"
---

# A knowledge aggregation framework for multi-agent autonomous systems in 6G edge networks

[원문 열기](https://theses.gla.ac.uk/86438/1/2026NawazPhD.pdf)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-19|2026-12-19]]
- 수집 채널: `openalex`
- 검토 상태: `pending`
- Zotero: created (`HTZ3KFWI`)
- 발행일: 2026-12-17
- 저자: Muhammad Waqas Nawaz
- 식별자: `doi:10.5525/gla.thesis.86438`

## 요약·초록

Autonomous systems are increasingly deployed in distributed, heterogeneous, and dynamic environments, where the ability to acquire, share, and reuse knowledge across agents is fundamental to scalable autonomy. However, prevailing learning paradigms remain constrained by communication overhead, non-identically distributed data, centralized coordination, and sensitivity to environmental variation. Consequently, knowledge learned in one setting may not remain relevant when transferred to new agents or operating conditions. These limitations indicate that knowledge aggregation remains incompletely formulated, particularly in how shared knowledge is represented, structured, coordinated, and transferred under realistic system constraints. This thesis develops a system-level perspective on knowledge aggregation as a multi-stage transformation process that converts distributed observations into increasingly reusable and transferable intelligence. The research progresses from communication-efficient model reuse, through heterogeneity-aware structuring and decentralized collaborative learning, to causal knowledge transfer across previously unseen environments. Four complementary frameworks are developed. First, K-DUMBS demonstrates that a collaboratively trained global model can be treated as a reusable knowledge object and transferred to a previously unseen node for one-shot inference, thereby reducing repeated communication and retraining. Second, FeMTC addresses non-IID and time-varying client behaviour using temporal hierarchical clustering. Rather than forcing heterogeneous clients into a single global model, FeMTC constructs cluster-specific knowledge representations according to temporal similarity, improving model relevance and convergence. Third, DECKS extends knowledge aggregation to decentralized multi-UAV edge environments. UAVs operate as sensing, learning, aggregation, and dissemination agents, while collaborative learning is jointly considered with coverage, communication, latency, and energy constraints. Finally, CASK introduces edge-assisted causal knowledge aggregation to distinguish invariant causal mechanisms from environment-specific associations. Structural causal models, selection diagrams, intervention-based reasoning, and time-based occupancy normalisation are combined to support knowledge transport across heterogeneous robots and changing environments. In this thesis, generalisation is characterised as the ability of aggregated knowledge to remain reusable across new clients, heterogeneous data distributions, decentralized deployment conditions, and previously unseen environments. The experimental results provide quantitative evidence for this progression. K-DUMBS retained 95.47% CNN accuracy under one-shot IID inference compared with 97.17% using conventional training. FeMTC achieved up to approximately 15% improvement over conventional federated learning in the evaluated heterogeneous scenarios while maintaining comparable communication latency. DECKS improved autonomous-vehicle learning performance by approximately 15% and reduced energy consumption by approximately 70% for sensor-limited vehicles relative to the evaluated centralized configuration. CASK achieved up to 20% higher navigation success at low speed, 40% at high speed, 50% lower trajectory deviation, and 45% fewer re-planning steps. Taken together, these results demonstrate that knowledge aggregation cannot be reduced to parameter exchange alone. Instead, effective multi-agent autonomy requires knowledge to become progressively more structured as system complexity increases. K-DUMBS establishes reusable model knowledge; FeMTC introduces heterogeneity-aware structure; DECKS extends aggregation to decentralized and resource-constrained environments; and CASK introduces causal structure to improve transferability under environmental change. This progression provides a unified framework for understanding how distributed experience can evolve from local observations into reusable, coordinated, and causally transportable intelligence. A remaining challenge is the transfer of knowledge across agents with substantially different embodiments, including differences in morphology, sensing, and control. Addressing this limitation will require representations that separate task-relevant structure from embodiment-specific realization so that transferred knowledge remains both valid and executable. Overall, this thesis establishes knowledge aggregation as a system-level process in which communication efficiency, statistical heterogeneity, decentralization, resource constraints, and causal validity must be considered jointly. The proposed frameworks demonstrate that scalable and reliable autonomy depends not only on sharing knowledge efficiently, but also on ensuring that the shared knowledge remains relevant, transferable, and actionable under changing real-world conditions.

## 내 메모
