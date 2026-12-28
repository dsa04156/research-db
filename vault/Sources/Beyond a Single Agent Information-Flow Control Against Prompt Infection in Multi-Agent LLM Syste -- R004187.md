---
type: research-source
item_id: 4187
title: "Beyond a Single Agent: Information-Flow Control Against Prompt Infection in Multi-Agent LLM Systems"
source: "kurate"
published: "2026-12-22T21:24:51Z"
first_seen: "2026-12-28"
review_status: "pending"
canonical_key: "arxiv:2612.37946"
url: "http://arxiv.org/abs/2612.37946v1"
generated_by: codex-research-db
aliases:
  - "Beyond a Single Agent: Information-Flow Control Against Prompt Infection in Multi-Agent LLM Systems"
topics:
  - "ai-agents"
---

# Beyond a Single Agent: Information-Flow Control Against Prompt Infection in Multi-Agent LLM Systems

[원문 열기](http://arxiv.org/abs/2612.37946v1)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-28|2026-12-28]]
- 수집 채널: `kurate`
- 검토 상태: `pending`
- Zotero: created (`9MUWR3XA`)
- 발행일: 2026-12-22T21:24:51Z
- 저자: Marlena Flüh, Tolga Erdönmez, Johannes Lohmöller, Soo-Yon Kim, Sandra Geisler, Daniel Truhn, Klaus Wehrle, Jan Pennekamp
- 식별자: `arxiv:2612.37946`

## 요약·초록

In LLM-based multi-agent systems, the well-studied problem of prompt injection escalates since a single injected payload can propagate through routine inter-agent messages. This phenomenon is known as prompt infection. By exploiting inter-agent trust, prompt infection can lead to data exfiltration and unauthorized actions. So far, architecture-level defenses, such as FIDES and CaMeL, are limited to enforcing information-flow control (IFC) within one agent. We show that such single-agent IFC breaks down in multi-agent systems. FIDES blocks an attack within a single agent, but the same attack succeeds across two agents because the data loses its untrusted label as it passes between them. Treating all inter-agent messages as untrusted, in contrast, blocks the attack at the expense of severely limiting legitimate agent collaboration. We resolve this dilemma with MASIF, which extends IFC from single-agent to multi-agent settings through (i) a global variable store that lets agents exchange untrusted content as opaque references, (ii) global taint tracking with attribute-based access control, and (iii) trust-differentiated communication, where trusted agents forward references and untrusted agents interact only through a schema-enforcing boundary. Together, these mechanisms prevent free-form attacker-controlled text from reaching the privileged context of any trusted agent, independent of the model. To evaluate defenses against prompt infection, we introduce Massette. This new benchmark transforms AgentDojo to support multi-agent settings with three suites, including a clinical decision-support suite and injection tasks that propagate across up to four agent boundaries. Across three open-weight models, MASIF reduces the attack-success rate to at most 0.6%, and to zero with an additional per-tool argument rule.

## 내 메모
