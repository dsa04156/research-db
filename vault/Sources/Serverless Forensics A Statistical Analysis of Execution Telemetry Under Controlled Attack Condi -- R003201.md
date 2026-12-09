---
type: research-source
item_id: 3201
title: "Serverless Forensics: A Statistical Analysis of Execution Telemetry Under Controlled Attack Conditions"
source: "openalex"
published: "2026-12-04"
first_seen: "2026-12-09"
review_status: "pending"
canonical_key: "doi:10.21203/rs.3.rs-11079091/v1"
url: "https://doi.org/10.21203/rs.3.rs-11079091/v1"
generated_by: codex-research-db
aliases:
  - "Serverless Forensics: A Statistical Analysis of Execution Telemetry Under Controlled Attack Conditions"
topics:
  - "cloud-infrastructure"
---

# Serverless Forensics: A Statistical Analysis of Execution Telemetry Under Controlled Attack Conditions

[원문 열기](https://doi.org/10.21203/rs.3.rs-11079091/v1)

## 연결

- 주제: [[vault/Topics/Cloud infrastructure]]
- 최초 수집: [[vault/Daily/2026-12-09|2026-12-09]]
- 수집 채널: `openalex`
- 검토 상태: `pending`
- Zotero: created (`W85FDA82`)
- 발행일: 2026-12-04
- 저자: Joe Mansour, Bharanidharan Shanmugam, Kheng Cher Yeo
- 식별자: `doi:10.21203/rs.3.rs-11079091/v1`

## 요약·초록

Serverless computing enables organizations to benefit from immense elasticity and operational compactness, allowing developers to focus entirely on application logic without the burden of maintaining traditional Information Technology (IT) infrastructure. However, the ephemeral, event-driven nature of Function-as-a-Service (FaaS) environments fundamentally disrupts established digital forensic methodologies: the absence of persistent host access, dynamic resource allocation, and inter-service dependencies create evidentiary gaps that traditional cloud forensic frameworks are not equipped to address. This research replicates four prominent serverless attack scenarios drawn from the Open Worldwide Application Security Project (OWASP) Top 10 within a controlled AWS-based testbed, evaluating their forensic visibility, evidentiary impact, and detectable runtime signatures. Significant structural differences were identified between forensic investigations in serverless versus traditional cloud environments, particularly regarding evidence ephemerality and inter-service dependency tracing. Within the controlled testbed, execution duration telemetry captured via AWS CloudWatch was found to carry a statistically detectable adversarial signal across all four tested attack scenarios, with compromised environments exhibiting mean execution durations 1.4 to 1.6 times greater than non-compromised baselines. These findings demonstrate that runtime telemetry can serve as a low-overhead, interpretable, and statistically robust source of evidence for identifying compromise in ephemeral FaaS environments, offering an evidentiary trail aligned with forensic transparency requirements. The observed results reflect controlled single-tenant conditions and require validation under production multi-tenant environments with per-function baseline calibration before operational deployment.

## 내 메모
