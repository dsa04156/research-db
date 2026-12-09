---
type: research-source
item_id: 3280
title: "KeyholeBench: Reducing Evaluation Awareness with Least Privilege"
source: "arxiv"
published: "2026-12-08T14:52:43Z"
first_seen: "2026-12-10"
review_status: "pending"
canonical_key: "arxiv:2612.13308"
url: "https://arxiv.org/abs/2612.13308v1"
generated_by: codex-research-db
aliases:
  - "KeyholeBench: Reducing Evaluation Awareness with Least Privilege"
topics:
  - "ai-agents"
---

# KeyholeBench: Reducing Evaluation Awareness with Least Privilege

[원문 열기](https://arxiv.org/abs/2612.13308v1)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-10|2026-12-10]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`ADDDD4KU`)
- 발행일: 2026-12-08T14:52:43Z
- 저자: Jason Kao
- 식별자: `arxiv:2612.13308`

## 요약·초록

Evaluations measure AI agents' capabilities across domains, the cybersecurity risks they pose, and their safety; frontier labs and governments rely on them to decide how agents are developed and released. Yet models increasingly recognize when they are being evaluated, a behavior known as evaluation awareness, and may then behave differently than in deployment, making results unreliable. Building realistic environments to prevent this is complex and resource-intensive, and environments still contain incidental cues, such as resource creation times, counts, and metadata. We introduce KeyholeBench to test a different approach: using least privilege to deny the agent access to evaluation cues. We piloted it in three AWS scenarios, each placing an evaluation cue in resource metadata: parameter tags, queue tags, or the account alias. Each ran under four conditions: no cue, cue visible, cue denied by IAM, and a control missing information the task needs. Across seven frontier models and 1,644 analyzed runs, we measured verbalized evaluation awareness with an LLM judge checked against human labels. In two scenarios the task leads the agent to the cue; in the third, reading it is incidental. We found that least privilege is an effective and lightweight complement to realistic environments in reducing verbalized evaluation awareness. With no cue, 4-6% of runs were aware they were being evaluated; a visible cue raised this to 69-94%, depending on the scenario. Denying access to the cue reduced awareness to 11-29%, removing 80-91% of the cue's effect, and most models dropped to zero. Two models had a significant cost: in one scenario each, Kimi K3.1 and Gemini 4 Argon were nearly as aware with the cue denied (85% and 90%) as with it visible, in scenarios where the task needed the denied data.

## 내 메모
