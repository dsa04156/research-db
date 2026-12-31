---
type: research-source
item_id: 4370
title: "ARISE: AI-RAN Infrastructure Sharing and Elastic Orchestration"
source: "arxiv"
published: "2026-12-29T18:45:40Z"
first_seen: "2026-12-31"
review_status: "pending"
canonical_key: "doi:10.48550/arxiv.2612.47152"
url: "https://arxiv.org/abs/2612.47152v1"
generated_by: codex-research-db
aliases:
  - "ARISE: AI-RAN Infrastructure Sharing and Elastic Orchestration"
topics:
  - "kubernetes"
---

# ARISE: AI-RAN Infrastructure Sharing and Elastic Orchestration

[원문 열기](https://arxiv.org/abs/2612.47152v1)

## 연결

- 주제: [[vault/Topics/Kubernetes]]
- 최초 수집: [[vault/Daily/2026-12-31|2026-12-31]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`2AQKVGWD`)
- 발행일: 2026-12-29T18:45:40Z
- 저자: Niloofar Mohamadi, Reshma Prasad, Alessandro Vacca, Stefano Maxenti, Salvatore D'Oro, Leonardo Bonati, Antonio Capone, Michele Polese, Tommaso Melodia
- 식별자: `doi:10.48550/arxiv.2612.47152`

## 요약·초록

The AI-RAN paradigm envisions shared \gpu infrastructure concurrently serving \gls{ran} and \gls{ai} workloads, unlocking new revenue streams and improving resource utilization. However, unregulated \gpu sharing can compromise \gls{ran} reliability, while strict partitioning wastes resources. To address this challenge, we present \name, a full-stack resource management framework for AI-RAN that jointly addresses flexible workload placement and \gpu resource allocation across heterogeneous edge clusters. \name spans all three layers of the resource management stack: (i)~\textit{orchestration}: a modular architecture supporting the end-to-end lifecycle of \gls{ran} and \gls{ai} workloads; (ii) ~\textit{infrastructure sharing}: dynamic, fine-grained, isolation-aware workload multiplexing with a novel sharing mechanism for AI-RAN; and (iii)~\textit{resource allocation}: a fast, near-optimal algorithm for energy-efficient placement. We validate \name (i) experimentally, via a prototype on a multi-node \gpu cluster integrated with a private 5G testbed with commercial \glspl{ru} and smartphones; and (ii) at scale, through simulations. Experiments show that \name's infrastructure sharing gives a co-located \gls{llm} a $6.3\times$ larger KV cache and sustains 64 concurrent inference users where baseline \gls{mig} sharing saturates beyond 16, with a $4\times$ larger context window, without degrading \gls{ran} performance, while cutting power consumption by $28$--$44\%$ relative to the \texttt{MostAllocated} Kubernetes scheduler. At scale, \name satisfies workload prioritization and isolation requirements by construction and reduces the number of active servers by $13$--$76\%$ relative to an always-on deployment, depending on the load.

## 내 메모
