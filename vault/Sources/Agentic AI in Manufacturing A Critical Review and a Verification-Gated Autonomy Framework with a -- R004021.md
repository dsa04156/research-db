---
type: research-source
item_id: 4021
title: "Agentic AI in Manufacturing: A Critical Review and a Verification-Gated Autonomy Framework with a Reliability, Safety and Cost Simulation"
source: "openalex"
published: "2026-12-21"
first_seen: "2026-12-23"
review_status: "pending"
canonical_key: "doi:10.21203/rs.3.rs-12126050/v1"
url: "https://doi.org/10.21203/rs.3.rs-12126050/v1"
generated_by: codex-research-db
aliases:
  - "Agentic AI in Manufacturing: A Critical Review and a Verification-Gated Autonomy Framework with a Reliability, Safety and Cost Simulation"
topics:
  - "ai-agents"
---

# Agentic AI in Manufacturing: A Critical Review and a Verification-Gated Autonomy Framework with a Reliability, Safety and Cost Simulation

[원문 열기](https://doi.org/10.21203/rs.3.rs-12126050/v1)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-23|2026-12-23]]
- 수집 채널: `openalex`
- 검토 상태: `pending`
- Zotero: created (`WH9KRDSK`)
- 발행일: 2026-12-21
- 저자: Arjun Kalath
- 식별자: `doi:10.21203/rs.3.rs-12126050/v1`

## 요약·초록

Language-model agents that plan, call tools and act on their surroundings are increasingly proposed for scheduling, process planning, PLC programming and shop-floor control, yet the evidence that would justify giving them authority in production has not been examined closely. This paper reviews that evidence critically. The review rests on 143 sources: a core corpus of 60 works on agentic AI and a supporting corpus of 83 works on digital twins, data assimilation, uncertainty quantification and change detection. The search protocol, eligibility rules and evidence-coding scheme are reported in full. Of the 19 manufacturing studies in the core corpus, 5 are reviews or conceptual frameworks, 9 are simulation or benchmark studies and 5 are laboratory testbeds; none reports an industrial production deployment. Four weaknesses recur: dependence on simulation, comparison with weak baselines, success reported as a single mean rather than as repeatability, and safety handled at the level of the prompt. To make the critique quantitative, the paper proposes Verification-Gated Autonomy (VGA), a framework that pairs six architectures (A0 to A5) with the assurance layers each requires and supplies closed-form expressions for completion, safe halt, unsafe action, pass^k and expected cost. The closed forms agree with an event-level Monte Carlo simulation to within 0.0008 (400,000 episodes per architecture). At a 12-step horizon an ungated multi-agent design completes 36.0% of episodes and acts unsafely in 64.0%; a critic gate with deterministic tools (A4) raises completion to 69.1% and lowers unsafe action to 9.8%, and human review of residual risk (A5) gives 92.2% and 6.1%. Under the assumed losses only two designs ever minimise expected cost: A5 when an unsafe action is cheap, and the scripted workflow A0 once an unsafe action costs more than roughly $750 (24 steps) to $4,217 (4 steps). Token price has no meaningful effect on the ranking. The paper then links the critic's detection probability, treated as a constant in the model, to calibrated uncertainty, conformal prediction and sequential change detection, and argues that the validity horizon of the supporting digital twin limits how long a gate can be trusted. The numerical results are conditional on the model and its assumed parameters and do not validate any deployed agent. A reporting checklist and a research agenda close the paper.

## 내 메모
