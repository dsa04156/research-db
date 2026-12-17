---
type: research-source
item_id: 3670
title: "An LLM agent harness for plan-execution question answering in STEP-NC-based CNC machining"
source: "arxiv"
published: "2026-12-15T11:27:09Z"
first_seen: "2026-12-17"
review_status: "pending"
canonical_key: "arxiv:2612.24264"
url: "https://arxiv.org/abs/2612.24264v1"
generated_by: codex-research-db
aliases:
  - "An LLM agent harness for plan-execution question answering in STEP-NC-based CNC machining"
topics:
  - "self-evolving-harness"
---

# An LLM agent harness for plan-execution question answering in STEP-NC-based CNC machining

[원문 열기](https://arxiv.org/abs/2612.24264v1)

## 연결

- 주제: [[vault/Topics/Self-evolving harness]]
- 최초 수집: [[vault/Daily/2026-12-17|2026-12-17]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`BV52AH9S`)
- 발행일: 2026-12-15T11:27:09Z
- 저자: Mingkang Zhang, Wenlei Xiao, Songyuan Xue
- 식별자: `arxiv:2612.24264`

## 요약·초록

Conversational machine monitoring lets operators query the data of computer numerical control (CNC) machine tools in natural language. Current systems work on time-stamped execution data. Adding the machining plan would let operators also ask which workingstep is running, what was planned for it, and how execution compared with the plan. This paper presents a large language model (LLM) agent harness for plan-execution question answering in STEP-NC-based CNC machining. The harness is the program around the LLM. It processes and checks the data, while the model only interprets the question and writes the answer. The harness links the STEP-NC plan and the execution data through the workingstep. It gives the agent typed query tools that return evidence, reports data availability and checks the numbers in each answer. We evaluated it on 1245 automatically scored questions over 24 machining tasks from four production machine tools with different CNC systems. The harness answered 97.5% correctly, against 27.1% for a re-implemented CNC-Talks baseline. With the same execution data, it already reached 40.4%, mainly on abstention and out-of-scope questions. Accuracy on questions about workingsteps, the plan and plan deviations rose from at most 13% for the baseline to above 95%. Ablations show that unit normalisation in the semantic layer is essential. In stress tests, asking the model to revise unsupported numbers did not remove them. The gains hold across five LLMs from three vendors, which all exceed 92%. Thus, the harness connects conversational monitoring with the machining plan.

## 내 메모
