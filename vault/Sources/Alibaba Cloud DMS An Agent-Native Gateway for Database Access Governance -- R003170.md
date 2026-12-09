---
type: research-source
item_id: 3170
title: "Alibaba Cloud DMS: An Agent-Native Gateway for Database Access Governance"
source: "arxiv"
published: "2026-12-07T09:51:34Z"
first_seen: "2026-12-09"
review_status: "pending"
canonical_key: "arxiv:2612.10717"
url: "https://arxiv.org/abs/2612.10717v1"
generated_by: codex-research-db
aliases:
  - "Alibaba Cloud DMS: An Agent-Native Gateway for Database Access Governance"
topics:
  - "ai-agents"
---

# Alibaba Cloud DMS: An Agent-Native Gateway for Database Access Governance

[원문 열기](https://arxiv.org/abs/2612.10717v1)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-09|2026-12-09]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`2X6DBEG4`)
- 발행일: 2026-12-07T09:51:34Z
- 저자: Jiajun Zhu, Tianzhen Wang, Bin Wu, Yin Li, Yanbei Pang, Yuling Cai, Xueqiang Wu, Longjiu Chen, Fangyuan Zhou, Wenchao Zhou, Xinjun Yang
- 식별자: `arxiv:2612.10717`

## 요약·초록

AI agents increasingly query and modify enterprise databases, requiring access governance across context retrieval, SQL verification, and execution. Existing tools enforce permissions or block unsafe requests, but rarely guide an agent's next step, recheck policies after confirmation or approval, or report runtime restrictions in a structured form. We present an extension to Alibaba Cloud Data Management Service (DMS) that governs database access across four stages: agent authentication, safe generation, the SQL verification cycle, and safe execution. DMS authenticates the agent, resolves the permissions of the user bound to the request, and exposes only authorized schema metadata, business knowledge from DataWiki, and applicable policy hints for SQL generation. For each SQL operation, DMS checks syntax, execution plans, permissions, and governance rules. It returns one of four actions: Allow permits execution, Ask requests agent confirmation, Approve routes the operation to a designated approver, and Deny rejects it. Structured Governance Signals identify triggered rules and recommended actions so the agent can confirm intent, await approval, request privileges, or revise and resubmit SQL. DMS rechecks permissions and rules after confirmation or approval. During execution, it enforces resource limits, masks sensitive results, and reports these changes through Governance Signals. DMS governs more than 12,000 registered agents within Alibaba Group. Across 3,000 production records and 3,000 controlled test statements, it classifies immediate execution eligibility with 99.62% accuracy, versus 95.28% for ProxySQL, the strongest baseline. DataWiki reduces mean discovery calls by 52.4%, and read-only throughput reaches 92.87% of direct MySQL at 128 threads.

## 내 메모
