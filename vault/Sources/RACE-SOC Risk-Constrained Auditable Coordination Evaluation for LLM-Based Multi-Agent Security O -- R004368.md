---
type: research-source
item_id: 4368
title: "RACE-SOC: Risk-Constrained Auditable Coordination Evaluation for LLM-Based Multi-Agent Security Operations"
source: "openalex"
published: "2027-01-01"
first_seen: "2026-12-31"
review_status: "pending"
canonical_key: "doi:10.32604/cmc.2026.088835"
url: "https://doi.org/10.32604/cmc.2026.088835"
generated_by: codex-research-db
aliases:
  - "RACE-SOC: Risk-Constrained Auditable Coordination Evaluation for LLM-Based Multi-Agent Security Operations"
topics:
  - "ai-agents"
---

# RACE-SOC: Risk-Constrained Auditable Coordination Evaluation for LLM-Based Multi-Agent Security Operations

[원문 열기](https://doi.org/10.32604/cmc.2026.088835)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-31|2026-12-31]]
- 수집 채널: `openalex`
- 검토 상태: `pending`
- Zotero: created (`GEFS5BQZ`)
- 발행일: 2027-01-01
- 저자: Yi Lv, Cheng Wang
- 식별자: `doi:10.32604/cmc.2026.088835`

## 요약·초록

Large language model (LLM) agents are now being used in security operations center (SOC) workflows to summarise security alerts, support triage, and suggest escalation or containment measures. Existing evaluations tend to focus on answer quality or benchmark accuracy, while the operational risks of multi-agent coordination are not clearly exposed. This gap is problematic in SOC triage because extra agents may produce unsupported claims, disagreement, false consensus, or unsafe operations even when the final answer seems reasonable. This paper proposes RACE-SOC, a Risk-constrained Auditable Coordination Evaluation protocol for LLM-based multi-agent SOC triage. RACE-SOC evaluates bundled role-conditioned configurations over fixed source groups by scoring the trade-off among triage utility, coordination risk, and token cost. The corrected deterministic scorer combines utility terms with a K-invariant primary risk score based on bounded unsafe-output incidence and unsupported-claim rate; coordination-only disagreement and false-consensus terms are reported separately. Across 45 model–dataset–seed cells, the corrected operational selections are K = 1/5/10 in 13/14/18 cells, including seven K = 5/K = 10 co-best cells resolved by a preregistered cost-first tie-break. Each sampling seed realizes n = 28 source groups (6/6/4/6/6 across the five datasets), giving 84 seed-indexed observations but only 54 distinct alert-set signatures with overlap; these are not statistically independent population samples. We instantiate the protocol on five public cybersecurity datasets and compare Qwen3.5-9B local inference, GLM-5.2, and DeepSeek-v4-pro. We also add a matched same-temperature repeated-inference control at K = 5 and K = 10 to separate repeated sampling from the role-conditioned pipeline. The control obtains a higher mean net score in five of six model–K strata, while the role-conditioned pipeline is higher for GLM-5.2 at K = 10. The direction of all six comparisons is retained after unique-signature weighting and after excluding plurality ties. These mixed results do not support a general benefit from role specialization under the tested design. Instead, they show why agent count, prompt view, aggregation, and risk must be audited together. The contribution of RACE-SOC is a reproducible evaluation instrument for exposing these configuration boundaries in SOC triage rather than assuming that more roles are inherently better.

## 내 메모
