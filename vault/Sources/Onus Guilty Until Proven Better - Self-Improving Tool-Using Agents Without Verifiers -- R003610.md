---
type: research-source
item_id: 3610
title: "Onus: Guilty Until Proven Better - Self-Improving Tool-Using Agents Without Verifiers"
source: "arxiv"
published: "2026-12-13T19:14:47Z"
first_seen: "2026-12-16"
review_status: "pending"
canonical_key: "arxiv:2612.21080"
url: "https://arxiv.org/abs/2612.21080v1"
generated_by: codex-research-db
aliases:
  - "Onus: Guilty Until Proven Better - Self-Improving Tool-Using Agents Without Verifiers"
topics:
  - "ai-agents"
  - "self-evolving-harness"
---

# Onus: Guilty Until Proven Better - Self-Improving Tool-Using Agents Without Verifiers

[원문 열기](https://arxiv.org/abs/2612.21080v1)

## 연결

- 주제: [[vault/Topics/AI agents]], [[vault/Topics/Self-evolving harness]]
- 최초 수집: [[vault/Daily/2026-12-16|2026-12-16]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`2H42Q7QC`)
- 발행일: 2026-12-13T19:14:47Z
- 저자: Yousef A. Radwan, Ahmad Yehia, Aly O. Abdelkareem, Abdelrahman Mohamed, Hesham Omran, Mohamed Elhoseiny, Abduallah Mohamed
- 식별자: `arxiv:2612.21080`

## 요약·초록

Tool-using LLM agents now do open-ended expert work that no trusted verifier can score, and teams using frontier models through an API cannot change the weights; they can change only the agent's package: its prompts, skills, tool grants, approval gates and code. Most self-improving agents keep a package change that scores best on a benchmark or that an LLM judge prefers, so they can keep changes that only look better: a lucky run, or an answer the judge happens to like. We propose Onus, a training-free method that treats every change as guilty until proven better. LLM judges from different vendors read the agent's runs and propose changes from failures that at least two of them agree on, but their findings never decide what is kept: a change stays only if its test flips from fail to pass and a pre-registered paired evaluation shows a statistically supported gain on the cases it targets while negative controls still pass. We study Onus on 126 paired evaluations of changes to the agents of an industrial chip-design platform, run while the method was being developed. On their recorded runs, keeping the best-scoring candidate accepts pure noise in 30% of single-candidate comparisons (58% for the best of eight); Onus accepts it in 0.07% (0.81%). Re-analysed under Onus's rule, the layout changes show a statistically supported gain of +34 points on the cases they target, and no suite shows a supported loss on controls. The rule confirms 1 of the 12 reported gains with raw data: 9 of them rest on fewer than six differing pairs, too few for an exact paired test at any effect size, which gives a concrete design rule for agent evaluations. We make no held-out claim.

## 내 메모
