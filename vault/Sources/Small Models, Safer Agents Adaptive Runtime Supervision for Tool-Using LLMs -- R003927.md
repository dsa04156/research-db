---
type: research-source
item_id: 3927
title: "Small Models, Safer Agents: Adaptive Runtime Supervision for Tool-Using LLMs"
source: "arxiv"
published: "2026-12-18T07:17:49Z"
first_seen: "2026-12-22"
review_status: "pending"
canonical_key: "arxiv:2612.30197"
url: "https://arxiv.org/abs/2612.30197v1"
generated_by: codex-research-db
aliases:
  - "Small Models, Safer Agents: Adaptive Runtime Supervision for Tool-Using LLMs"
topics:
  - "ai-agents"
---

# Small Models, Safer Agents: Adaptive Runtime Supervision for Tool-Using LLMs

[원문 열기](https://arxiv.org/abs/2612.30197v1)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-22|2026-12-22]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`XW4M94HI`)
- 발행일: 2026-12-18T07:17:49Z
- 저자: Zhengyang Shan, Yanjun Lin, Shuo Liu, Hechuan Guo, Yue Zhang, Qin Hu, Minghui Xu
- 식별자: `arxiv:2612.30197`

## 요약·초록

Autonomous AI agents execute multistep tasks by dynamically writing code, calling APIs, and accessing sensitive data, meaning the same action can be benign in one context yet violate policy in another. Static controls cannot judge semantic intent or multistep drift, model alignment remains vulnerable to adversarial inputs, and step-by-step human review breaks automation. We present **Argus**, a framework-agnostic runtime control plane that decouples capability from control by pairing a large task agent with a small supervisor model inside a deterministic rule layer. Host runtimes emit typed plan, action, and result events, which Argus inspects across three gates with history tracking to catch multistep drift. Events matching an operator-approved allowlist clear immediately on a fast path; others take a slow path where the supervisor evaluates semantic risk before deterministic checks against hard-block categories and risk thresholds resolve each event to Allow, Reject, or Escalate. Adaptive policy injection lets operators validate recurring safe patterns via conflict checks and offline replay before promoting them to the fast path. Across coding, workflow, and data runtimes, Argus lowers violation rates below 1%. Ablations show each gate provides distinct coverage, while continuous history raises multistep drift capture from 10.5% to 89.5%. Adaptive updates cut slow-path traffic by 35.86% with zero hard-block leakage. On real agent benchmark data, fine-tuning lifts a 1B supervisor's balanced accuracy from 30.09% to 74.22% and cuts its false allow rate from 87.91% to 5.58%.

## 내 메모
