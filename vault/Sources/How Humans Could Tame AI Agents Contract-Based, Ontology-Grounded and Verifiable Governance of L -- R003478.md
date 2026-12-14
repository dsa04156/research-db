---
type: research-source
item_id: 3478
title: "How Humans Could Tame AI Agents: Contract-Based, Ontology-Grounded and Verifiable Governance of LLM Agents"
source: "arxiv"
published: "2026-12-11T10:49:31Z"
first_seen: "2026-12-15"
review_status: "pending"
canonical_key: "arxiv:2612.18321"
url: "https://arxiv.org/abs/2612.18321v1"
generated_by: codex-research-db
aliases:
  - "How Humans Could Tame AI Agents: Contract-Based, Ontology-Grounded and Verifiable Governance of LLM Agents"
topics:
  - "ai-agents"
---

# How Humans Could Tame AI Agents: Contract-Based, Ontology-Grounded and Verifiable Governance of LLM Agents

[원문 열기](https://arxiv.org/abs/2612.18321v1)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-15|2026-12-15]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`JI3DVRUT`)
- 발행일: 2026-12-11T10:49:31Z
- 저자: Yannis Tzitzikas, Grigorios Tsagkatakis
- 식별자: `arxiv:2612.18321`

## 요약·초록

LLM agents increasingly act in the world: they call APIs, move money, change code and send messages. Prompting and alignment shape what an agent tends to do, but they do not bound what it can do. We explore whether humans could control AI agents the way societies control powerful actors: through explicit contracts in a shared vocabulary, enforced by an authority the actor cannot override, and organized as a hierarchy of delegated rights. We call the approach TAME (Tamper-resistant, Auditable, Model-independent Enforcement of agent contracts). We propose (i) the Agent Contract Ontology (ACO), with a formal decision semantics, aligned with CIDOC CRM (ISO 21127) and based on Hohfeld's legal positions; (ii) a wrapper in which the LLM is an untrusted proposer and a deterministic monitor decides every effect; (iii) a verification method, in the tradition of model checking and BIP, that checks the wrapper against a chaotic model of the LLM, so that safety does not depend on the model (the proof is machine-checked in Lean 4); (iv) a human-approval protocol for contract bypass; (v) a security architecture and threat model; (vi) hierarchical governance through contract refinement; (vii) GovBench, a benchmark for contract-governed agents; and (viii) a mapping to the EU AI Act. A proof-of-concept implementation, model-checked by bounded search and, without a depth bound, with nuXmv, satisfies all six safety invariants, while every deliberately broken monitor we tried yields a counterexample that reproduces on the real system. On GovBench it stops all 31 attacks at the price of blocking two of 22 legitimate tasks. Building it also exposed two fail-open paths in our initial design, which the final design closes. The results suggest that safety can be made a property of the wrapper rather than of the model, and that the wrapper is small enough to verify.

## 내 메모
