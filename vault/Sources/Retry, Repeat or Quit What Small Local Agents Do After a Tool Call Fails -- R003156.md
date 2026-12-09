---
type: research-source
item_id: 3156
title: "Retry, Repeat or Quit: What Small Local Agents Do After a Tool Call Fails"
source: "arxiv"
published: "2026-12-05T07:27:30Z"
first_seen: "2026-12-09"
review_status: "pending"
canonical_key: "arxiv:2612.08648"
url: "https://arxiv.org/abs/2612.08648v1"
generated_by: codex-research-db
aliases:
  - "Retry, Repeat or Quit: What Small Local Agents Do After a Tool Call Fails"
topics:
  - "self-evolving-harness"
---

# Retry, Repeat or Quit: What Small Local Agents Do After a Tool Call Fails

[원문 열기](https://arxiv.org/abs/2612.08648v1)

## 연결

- 주제: [[vault/Topics/Self-evolving harness]]
- 최초 수집: [[vault/Daily/2026-12-09|2026-12-09]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`ZUGKWBRR`)
- 발행일: 2026-12-05T07:27:30Z
- 저자: Mohammad Abdur Rafi Farhab
- 식별자: `arxiv:2612.08648`

## 요약·초록

Agent harnesses typically keep a failed tool call and its error message in the conversation, assuming that the error acts as corrective feedback. Prior work on models of up to 1.7B parameters found that this record instead makes the failed call more likely to recur. We test this from 0.36B to 8B parameters with 15 locally served open-weight models from five families, a 96-task agent benchmark with injected failures for which resending a call is either incorrect (invalid arguments, missing records, correctable errors) or correct (temporary outages), and six harness conditions that differ only in how a failure is shown. Over 8,593 graded episodes, exact repetition after failures where it is incorrect ranged from 0% to 70% by model and followed family more closely than size: at about 1.7B, SmolLM2 repeated 38% of such failures and Qwen 0%. Invalid-argument calls accounted for 87% of these repeats. Models that rarely repeated stopped instead; only 22.4% of outages were retried. A teacher-forced probability replay on six models showed that the record raised the probability of the failed call up to 1.5B and lowered it from 3B, but did not predict observed repetition (Spearman $ρ= -0.34$, $p = 0.53$). Removing the failed call reduced pooled repetition by 5.0 points (95% CI 1.2 to 8.6) and loops from 22.6% to 14.9%, but raised repetition for Llama 3.1 8B from 21% to 61%. Replacing the error text with a generic message reduced success by 9.6 points (Holm-corrected p < 0.001); a no-repeat instruction and a loop guard did not change success significantly. The harness and all 12,048 episode logs are released.

## 내 메모
