---
type: research-source
item_id: 3511
title: "A multi-agent retrieval-augmented generation framework for context-aware anomaly explanation and self-healing in 6G industrial IoT fog networks"
source: "openalex"
published: "2026-12-13"
first_seen: "2026-12-15"
review_status: "pending"
canonical_key: "doi:10.1007/s43926-026-00587-1"
url: "https://doi.org/10.1007/s43926-026-00587-1"
generated_by: codex-research-db
aliases:
  - "A multi-agent retrieval-augmented generation framework for context-aware anomaly explanation and self-healing in 6G industrial IoT fog networks"
topics:
  - "ai-agents"
---

# A multi-agent retrieval-augmented generation framework for context-aware anomaly explanation and self-healing in 6G industrial IoT fog networks

[원문 열기](https://doi.org/10.1007/s43926-026-00587-1)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-15|2026-12-15]]
- 수집 채널: `openalex`
- 검토 상태: `pending`
- Zotero: created (`8JD7U5BM`)
- 발행일: 2026-12-13
- 저자: Tahani Alsubait
- 식별자: `doi:10.1007/s43926-026-00587-1`

## 요약·초록

With the advent of 6G-enabled Industrial Internet of Things (IIoT), there is an increasing complexity in fog networks, which would make fixed rule-based fault response pipelines unable to take quick corrective actions. Current problems include the semantic gap between raw telemetry data and usable root cause analysis information, the lack of collective decision-making capability between distributed fog devices, and the critical latency requirements of resource-limited fog devices. To overcome these challenges, we introduce AgentRAG-Sense, a novel multi-agent Retrieval-Augmented Generation (RAG) system to support autonomous anomaly explanation and self-healing in fog environments of 6G-IIoT systems. The framework consists of four specialized agents, which communicate with each other through a clearly defined protocol: Fault Detector, Context Retriever, Explanation Generator and Self-Healing Orchestrator. A quantized edge LLM (Phi-3-mini with INT4 quantization) is paired with a compressed knowledge base of historical fault patterns, which are indexed using Facebook AI Similarity Search (FAISS), to allow for fast and context-aware retrieval and human-readable root-cause analysis with explanation generation in 54 ms (full detection-to-dispatch path: 91 ms for single-slice events). The Self-Healing Orchestrator converts the LLM-generated playbooks into software-defined networking and network function virtualization (SDN/NFV) API calls, automatically contain faults by reconfiguring network slices and issuing isolation and rerouting commands; restore_slice actions (categories 9–14) are dispatched automatically in simulation and await operator confirmation in production deployments. We benchmark AgentRAG-Sense on three datasets—SWaT, BATADAL and WADI IIoT—using a Network Simulator 3 (NS-3) based 6G network simulation. It has an anomaly-explanation accuracy of 97.4% according to domain experts, surpasses six baselines by up to 10.8% points in F1 score, and cuts down the time to remediation from 14.3 min to 34 s. The findings show that multi-agent LLM-augmented intelligence is viable and highly effective for self-healing in resource-limited fog nodes, paving the way towards an autonomous management approach for 6G-IIoT networks on a scalable basis.

## 내 메모
