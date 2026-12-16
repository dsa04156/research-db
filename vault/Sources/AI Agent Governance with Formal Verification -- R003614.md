---
type: research-source
item_id: 3614
title: "AI Agent Governance with Formal Verification"
source: "arxiv"
published: "2026-12-12T11:43:30Z"
first_seen: "2026-12-16"
review_status: "pending"
canonical_key: "arxiv:2612.19882"
url: "https://arxiv.org/abs/2612.19882v1"
generated_by: codex-research-db
aliases:
  - "AI Agent Governance with Formal Verification"
topics:
  - "ai-agents"
  - "self-evolving-harness"
---

# AI Agent Governance with Formal Verification

[원문 열기](https://arxiv.org/abs/2612.19882v1)

## 연결

- 주제: [[vault/Topics/AI agents]], [[vault/Topics/Self-evolving harness]]
- 최초 수집: [[vault/Daily/2026-12-16|2026-12-16]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`9GS85XHS`)
- 발행일: 2026-12-12T11:43:30Z
- 저자: Jie-Jing Shao, Xiao-Wen Yang, Tao Han, Lan-Zhe Guo, Haiyan Yin
- 식별자: `arxiv:2612.19882`

## 요약·초록

Institutions deploying AI agents built on large language models (LLMs) need assurance that their rules are followed. Current agent governance is typically model-centric: alignment training and prompt engineering reduce violations but cannot rule them out under hallucination, prompt injection, or jailbreaks. We argue that formal verification can serve as the foundation of agent governance. The model's behavior cannot be proved, but the agent harness around it is deterministic software whose decisions can be verified for every possible input; with the rules enforced there, compliance can be proved rather than merely measured. We instantiate this view with TAP (Trustworthy Agentic Plugin), a runtime enforcement framework that holds enterprise agents to their institution's Standard Operating Procedures (SOPs). The institution states its SOPs as a formal contract in Lean. A coding agent develops a guard with a machine-checked proof that it allows exactly the compliant tool calls, then translates it into a harness plugin validated by differential testing. The plugin checks every tool call before execution, so any run it admits provably complies with the SOP, regardless of which model drives the agent. Mounted in DeepSeek-Harness, TAP reaches 100% constraint satisfaction on 680 held-out tasks across the seven SOPBench domains, and raises average compliant task completion in all three trials from 56.2% to 85.2% on DeepSeek-V4.1-Flash and from 56.5% to 80.4% on Qwen4-35B-A3B. We therefore call for laws and regulations that agents can be proved to follow, with official formal versions published by the authorities that enact them. Proofs against such laws then become machine-checkable certificates of legal compliance that regulators, customers, and auditors can check for themselves. Keywords: AI Agent Governance, AI Safety, LLM Agents, DeepSeek-Harness, Formal Verification

## 내 메모
