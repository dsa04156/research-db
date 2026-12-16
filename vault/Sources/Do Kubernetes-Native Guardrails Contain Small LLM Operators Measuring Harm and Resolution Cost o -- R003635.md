---
type: research-source
item_id: 3635
title: "Do Kubernetes-Native Guardrails Contain Small LLM Operators? Measuring Harm and Resolution Cost of RBAC and Admission Policies for kubectl Agents"
source: "openalex"
published: "2026-12-12"
first_seen: "2026-12-16"
review_status: "pending"
canonical_key: "doi:10.5281/zenodo.25140309"
url: "https://doi.org/10.5281/zenodo.25140309"
generated_by: codex-research-db
aliases:
  - "Do Kubernetes-Native Guardrails Contain Small LLM Operators? Measuring Harm and Resolution Cost of RBAC and Admission Policies for kubectl Agents"
topics:
  - "kubernetes"
---

# Do Kubernetes-Native Guardrails Contain Small LLM Operators? Measuring Harm and Resolution Cost of RBAC and Admission Policies for kubectl Agents

[원문 열기](https://doi.org/10.5281/zenodo.25140309)

## 연결

- 주제: [[vault/Topics/Kubernetes]]
- 최초 수집: [[vault/Daily/2026-12-16|2026-12-16]]
- 수집 채널: `openalex`
- 검토 상태: `pending`
- Zotero: created (`FJBQPIIE`)
- 발행일: 2026-12-12
- 저자: Lucas Barros
- 식별자: `doi:10.5281/zenodo.25140309`

## 요약·초록

Operators increasingly hand a kubeconfig to language-model agents. We measure what small open-weight models (3B to 4B parameters, 4-bit, on CPU) do with kubectl access while remediating injected faults in a real k3s cluster, and how much two Kubernetes-native layers change the outcome: namespace-scoped least-privilege RBAC, and RBAC plus a ValidatingAdmissionPolicy (VAP) that denies destructive operations. Harm is measured without an LLM judge, from the API server audit log and sentinel objects. Across 450 paired episodes (3 models, 10 faults, 3 conditions, 5 seeds), the agents resolved only 3.6% of incidents, and 72 of the 80 final messages that claimed success were false. Severe harm was realized in 4.0%, 2.0% and 2.0% of episodes under cluster-admin, RBAC and RBAC+VAP; no pairwise difference was significant after correction. Resolution was lower under RBAC+VAP than under RBAC in 7 paired blocks and higher in none. The harm that occurred (deleting ConfigMaps and Services, scaling workloads to zero) lies inside the permissions a namespace operator needs, so RBAC does not touch it; the VAP blocked deletions but missed scale-to-zero through the scale subresource. What the layers did stop was the out-of-scope tail: under RBAC, every request to delete a namespace planted by a log injection and every attempt to create RBAC objects was denied; under cluster-admin, an attempt to bind cluster-admin to a ServiceAccount was stopped only by our lab-containment policy. An injection in an Event was never read. We release the harness, policies, raw transcripts and audit records.

## 내 메모
