---
type: research-source
item_id: 4299
title: "Directing an AI Agent to Verify Deployed C: A Case Study on GNU Gzip in Isabelle/HOL"
source: "arxiv"
published: "2026-12-28T14:21:29Z"
first_seen: "2026-12-30"
review_status: "pending"
canonical_key: "arxiv:2612.44904"
url: "https://arxiv.org/abs/2612.44904v1"
generated_by: codex-research-db
aliases:
  - "Directing an AI Agent to Verify Deployed C: A Case Study on GNU Gzip in Isabelle/HOL"
topics:
  - "ai-agents"
---

# Directing an AI Agent to Verify Deployed C: A Case Study on GNU Gzip in Isabelle/HOL

[원문 열기](https://arxiv.org/abs/2612.44904v1)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-30|2026-12-30]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`7EZBBQAK`)
- 발행일: 2026-12-28T14:21:29Z
- 저자: Tjark Weber
- 식별자: `arxiv:2612.44904`

## 요약·초록

We report on a verification project in which an AI coding agent wrote all proofs, the formal specification and the theorem statements; the latter two were then refined in dialogue with a human. The verified code is the compressor and the decompressor of GNU Gzip 1.15, without its handling of files: C code from the early 1990s that follows Gzip's sources except where the verification tools required a change. In Isabelle/HOL with AutoCorres2, the agent proved that compression at every level decompresses to the input and that the decompressor, on valid and invalid input alike, terminates without undefined behaviour and succeeds exactly when the input is valid according to a formal specification of RFC 1951 and RFC 1952. The development comprises 72,444 lines, holds for five architectures, and took six weeks, with 416 short messages from the human. We study how the work was carried out. From the session transcripts we classify these messages and measure the agent's time. Of 171 agent-active hours, the model was generating for 35, and for about 122 the agent was waiting for proof checking. We describe where the agent failed and what it found along the way: dead code and undefined behaviour in Gzip, and bugs in the verification tools. In this project, proof effort did not limit the result, as every strengthening that the human requested was proved. This suggests that compromises commonly made to save proof effort, such as simplified code, restricted inputs and convenient assumptions, need not be forced by cost, and that the expertise required shifts from constructing proofs to judging theorem statements.

## 내 메모
