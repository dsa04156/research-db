---
type: research-source
item_id: 3185
title: "A Sovereign LLM Agent for Natural-Language Queries over a Wearable Analytics Platform"
source: "arxiv"
published: "2026-12-07T16:11:04Z"
first_seen: "2026-12-09"
review_status: "pending"
canonical_key: "doi:10.13140/rg.2.2.17710.34887"
url: "https://arxiv.org/abs/2612.11377v1"
generated_by: codex-research-db
aliases:
  - "A Sovereign LLM Agent for Natural-Language Queries over a Wearable Analytics Platform"
topics:
  - "kubernetes"
---

# A Sovereign LLM Agent for Natural-Language Queries over a Wearable Analytics Platform

[원문 열기](https://arxiv.org/abs/2612.11377v1)

## 연결

- 주제: [[vault/Topics/Kubernetes]]
- 최초 수집: [[vault/Daily/2026-12-09|2026-12-09]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`UUTD5JQ4`)
- 발행일: 2026-12-07T16:11:04Z
- 저자: Elias Grünewald, Louis Agha-Mir-Salim, Anna Brabeck, Stefanie Schreiter, Felix Balzer
- 식별자: `doi:10.13140/rg.2.2.17710.34887`

## 요약·초록

Consumer wearables produce continuous physiological time series, yet clinicians rarely consult them, since exploring the data requires dashboards or query languages outside the systems used at the point of care. We present an integration layer that makes wearable data queryable in natural language from within the clinical workflow. An open-source agent platform orchestrates a tool-calling large language model (LLM) that accesses a cloud-native wearable analytics platform exclusively through a narrow connector based on the Model Context Protocol, which exposes patient lookup and windowed time-series aggregation. Data sovereignty is ensured by running inference with open-weight models hosted either on the platform's Kubernetes cluster or on the institution's HPC infrastructure. Both environments are operated on-premises within the hospital, ensuring that no patient data leaves the institutional infrastructure. All components are open source. We describe the architecture, report on a functional end-to-end validation, and outline the integration with a patient data management system, to be evaluated in a registered clinical study in psychiatry.

## 내 메모
