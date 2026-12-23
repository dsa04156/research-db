---
type: research-source
item_id: 4040
title: "ATRA:A Bayesian, Lifecycle-Aware Threat and Risk Assessment Framework for Agentic AI Systems"
source: "openalex"
published: "2026-12-21"
first_seen: "2026-12-23"
review_status: "pending"
canonical_key: "doi:10.21203/rs.3.rs-11892400/v1"
url: "https://doi.org/10.21203/rs.3.rs-11892400/v1"
generated_by: codex-research-db
aliases:
  - "ATRA:A Bayesian, Lifecycle-Aware Threat and Risk Assessment Framework for Agentic AI Systems"
topics:
  - "ai-agents"
---

# ATRA:A Bayesian, Lifecycle-Aware Threat and Risk Assessment Framework for Agentic AI Systems

[원문 열기](https://doi.org/10.21203/rs.3.rs-11892400/v1)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-23|2026-12-23]]
- 수집 채널: `openalex`
- 검토 상태: `pending`
- Zotero: created (`B9RQHBPC`)
- 발행일: 2026-12-21
- 저자: Rizwan Ahmed, Md Akbar Hossain, Farzana Zahid, Roopak Sinha, Mohiuddin Ahmed
- 식별자: `doi:10.21203/rs.3.rs-11892400/v1`

## 요약·초록

Agentic AI systems plan, invoke tools, retain memory and coordinate with other agents, exposing attack surfaces that existing threat-modelling methods cover only in part. Existing risk-scoring methods also rely on fixed expert inputs and cannot readily absorb security-test evidence. We present Agent Threat and Risk Assessment (ATRA) (Agentic Threat and Risk Assessment), which combines a nine-domain taxonomy of 55 agentic threat vectors, lifecycle mapping, and crosswalks to STRIDE, MAE-STRO, both OWASP Top 10 lists, and MITRE ATLAS with a Bayesian risk model. A CVSS-style exploitability index, calibrated to attack success rates, defines the prior exploitation probability and is updated conjugately using penetration-test outcomes. The impact model extends CIA with trustworthiness and autonomy, while an attempt-frequency extension yields horizon risk compatible with Factor Analysis of Information Risk (FAIR). We prove boundedness, monotonicity, portfolio independence and composition rules, and show that each risk tier corresponds to an exploitation-probability threshold, enabling exact tier probabilities and context-specific test budgets for release gates. Evaluation on 16,983 public AgentDojo prompt-injection trials across 27 agent configurations showed that the uncalibrated index substantially overstated per-attempt success (prior mean 0.955 versus an observed 19.1%). The calibrated posterior, adjusted for correlated trials, achieved 92.7% coverage on held-out outcomes with nominal 90% predictive intervals. Acrossthree classification studies coded blind by three LLM-based annotators, ATRA covered 93% of 57 MITRE ATLAS case studies, 90% of 40 AI Incident Database security incidents, and 99.7% of 294 agent-framework advisories, outperforming OWASP-based coverage and agreeing more closely with MITRE technique coding than STRIDE and MAESTRO. Risk rankings remained stable under parameter perturbation and monotone recoding, supporting robust practical deployment.

## 내 메모
