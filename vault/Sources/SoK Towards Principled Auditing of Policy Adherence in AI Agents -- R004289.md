---
type: research-source
item_id: 4289
title: "SoK: Towards Principled Auditing of Policy Adherence in AI Agents"
source: "openalex"
published: "2026-12-27"
first_seen: "2026-12-30"
review_status: "pending"
canonical_key: "doi:10.83249/fk8g-bt44"
url: "https://doi.org/10.83249/fk8g-bt44"
generated_by: codex-research-db
aliases:
  - "SoK: Towards Principled Auditing of Policy Adherence in AI Agents"
topics:
  - "ai-agents"
---

# SoK: Towards Principled Auditing of Policy Adherence in AI Agents

[원문 열기](https://doi.org/10.83249/fk8g-bt44)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-30|2026-12-30]]
- 수집 채널: `openalex`
- 검토 상태: `pending`
- Zotero: created (`T9DQZAS5`)
- 발행일: 2026-12-27
- 저자: Abhijith Sharma, Nils Lukas, Salem Lahlou
- 식별자: `doi:10.83249/fk8g-bt44`

## 요약·초록

As language model agents become more autonomous, what evidence can operators use before deployment to assess whether an agent will follow the policies that govern its actions? These policy rules vary across applications and deployments, so general-purpose benchmarks may leave important requirements untested. Even a deployment-specific audit must account for (i) ambiguity in natural-language rules, (ii) violations in tool calls that a final response can conceal, (iii) errors in evaluator judgments, and (iv) changes in behavior when agents recognize an audit. We systematize approaches to pre-deployment policy adherence auditing by modeling an agent as a stochastic language model and a harness that mediates its actions. We classify rules according to whether they (i) can be enforced by the harness, (ii) can be monitored during execution, or (iii) require judgment. An audit can (i) find a violation, (ii) measure its frequency, (iii) bound its probability, or (iv) establish that it is prevented. We identify (i) specification, (ii) exploration, (iii) oracle, and (iv) inference gaps that limit the evidence for these claims. The three complementary audit routes are (i) verifying the harness, (ii) testing the agent, and (iii) validating safeguards. We show what each route can establish and under what assumptions operators can combine the evidence to bound residual risk before deployment. Finally, we identify thirteen open research problems in policy adherence auditing.

## 내 메모
