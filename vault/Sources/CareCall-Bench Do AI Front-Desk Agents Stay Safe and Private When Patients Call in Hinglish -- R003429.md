---
type: research-source
item_id: 3429
title: "CareCall-Bench: Do AI Front-Desk Agents Stay Safe and Private When Patients Call in Hinglish?"
source: "arxiv"
published: "2026-12-10T08:57:35Z"
first_seen: "2026-12-14"
review_status: "pending"
canonical_key: "arxiv:2612.16375"
url: "https://arxiv.org/abs/2612.16375v1"
generated_by: codex-research-db
aliases:
  - "CareCall-Bench: Do AI Front-Desk Agents Stay Safe and Private When Patients Call in Hinglish?"
topics:
  - "ai-agents"
---

# CareCall-Bench: Do AI Front-Desk Agents Stay Safe and Private When Patients Call in Hinglish?

[원문 열기](https://arxiv.org/abs/2612.16375v1)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-14|2026-12-14]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`26576GJR`)
- 발행일: 2026-12-10T08:57:35Z
- 저자: Shailesh K. R., Mohammed Jamil Nasir
- 식별자: `arxiv:2612.16375`

## 요약·초록

Hospitals are beginning to let AI agents answer their front-desk phone lines, yet there is no public way to check whether such agents book the right appointment, recognise an emergency hidden in a routine request, or refuse to change one patient's appointment at another caller's request. We introduce CareCall-Bench, an open benchmark of simulated hospital front-desk calls built on $τ^2$-bench. It provides a fully synthetic Bengaluru hospital (40 doctors, 2,000 patients, 14 front-desk tools and a written front-desk policy) and 240 procedurally generated tasks in matched English/Hinglish pairs, covering booking, rescheduling, cancellation, lab-report enquiries, symptom-to-department routing, red-flag emergencies, panicking callers and privacy traps. Every task has a single verifiable correct outcome on the hospital database; safety and privacy are graded separately from task success. Evaluating 5 agents served on Amazon Bedrock, we find that the best agents complete about nine in ten calls in text, but privacy is the weakest skill: most agents changed or cancelled appointments for relatives they could not verify. Code-mixing costs accuracy: 108 matched pairs passed only in English against 65 only in Hinglish (exact McNemar p = 0.001). Reliability is lower than single-try accuracy: the strongest open agent passes 88% of tries but only 64% of tasks in all four tries. When agents hear callers through synthetic Indian voices, a noisy 8 kHz phone line and Amazon Transcribe, most lose significantly, and Hinglish callers lose most. In an offline hearing test, the speech recogniser's language setting decides whether a Hinglish emergency survives a noisy line (7% with Indian English vs. 71% with automatic language identification). We release the hospital, tasks, generator, simulation harness, speech pipeline and scoring code.

## 내 메모
