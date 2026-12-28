---
type: research-source
item_id: 4077
title: "NoteStradamus: Notes to Predict Closed LLM Behavior"
source: "arxiv"
published: "2026-12-22T06:33:19Z"
first_seen: "2026-12-24"
review_status: "pending"
canonical_key: "arxiv:2612.36386"
url: "https://arxiv.org/abs/2612.36386v1"
generated_by: codex-research-db
aliases:
  - "NoteStradamus: Notes to Predict Closed LLM Behavior"
topics:
  - "self-evolving-harness"
---

# NoteStradamus: Notes to Predict Closed LLM Behavior

[원문 열기](https://arxiv.org/abs/2612.36386v1)

## 연결

- 주제: [[vault/Topics/Self-evolving harness]]
- 최초 수집: [[vault/Daily/2026-12-24|2026-12-24]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`KBUSSQSU`)
- 발행일: 2026-12-22T06:33:19Z
- 저자: Anish Kiran Kulkarni, Andy Hsu, Ravikumar Balakrishnan, Prashanth Arun
- 식별자: `arxiv:2612.36386`

## 요약·초록

Language models are often deployed through APIs that do not expose model weights or activations. To decide where to rely on these models, users need to know which inputs tend to lead to errors. We study behavior notes: from labeled examples of a target model's answers, a language model writes a single explanation per subject domain that describes the kinds of questions the target gets wrong. A plausible-sounding note may still fail to help prediction, so we test whether a note helps a predictor model identify the target's errors on new questions from that domain, measured by MCC, Cohen's kappa and F1. We then propose an agent harness in which the writer iteratively refines its note based on how much its drafts improve prediction on held-out examples. On 17 test domains from MMLU and MMLU-Pro, single-pass and agent notes from GPT-5.5 improve prediction for all eight targets we study in kappa and F1, compared with a baseline given the target's error rate and a baseline given the target's answers to similar questions. Prompt optimization changes mean kappa from 0.179 to 0.181. The agent's notes reach 0.209. Finally, we show that a note's improvement over the error-rate baseline can be used as a reward to train a smaller open-weight writing agent with GRPO. Training Gemma 4 31B raises kappa on the training target by 0.013 on average over the three training targets, with no detectable loss on other targets.

## 내 메모
