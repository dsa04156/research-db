---
type: research-source
item_id: 4399
title: "SAGA: Self-Improving Agents with Guarantees under Adversarial Validation"
source: "arxiv"
published: "2026-12-30T00:21:04Z"
first_seen: "2027-01-01"
review_status: "pending"
canonical_key: "arxiv:2612.47508"
url: "https://arxiv.org/abs/2612.47508v1"
generated_by: codex-research-db
aliases:
  - "SAGA: Self-Improving Agents with Guarantees under Adversarial Validation"
topics:
  - "self-evolving-harness"
---

# SAGA: Self-Improving Agents with Guarantees under Adversarial Validation

[원문 열기](https://arxiv.org/abs/2612.47508v1)

## 연결

- 주제: [[vault/Topics/Self-evolving harness]]
- 최초 수집: [[vault/Daily/2027-01-01|2027-01-01]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`242MG2HJ`)
- 발행일: 2026-12-30T00:21:04Z
- 저자: Jihun Hamm, Akshay Mehra, Yunbei Zhang
- 식별자: `arxiv:2612.47508`

## 요약·초록

Self-improving agents can reduce their loss by removing safeguards that a fixed test suite never exercises. We study adversarial validation, in which an attacker searches for a failing test for each proposed agent. We call an agent safe if, on every test, it incurs no more violations than the trusted initial agent, or founder. We present SAGA, a self-improvement loop with adversarial validation, audit and rollback, with provable guarantees. SAGA checks each improving proposal against stored failures and a fresh attack. It also audits the deployed agent and rolls back to an earlier agent when it detects a failure. With a perfect attacker, every deployed agent is safe. With sufficient test storage, an optimal proposer reaches a certified optimum, and a local proposer reaches a certified local optimum. If each call to the attacker detects an unsafe agent with probability at least q > 0, we bound the expected number of rounds that end with an unsafe agent. In synthetic experiments, an unsafe agent was deployed in 0.3% of rounds with SAGA and in 24.8%-80.8% with selected ablations. On 43 programming tasks, the share was 5.6%-13.9% with SAGA and 27.9% with a fixed suite. In prompt-injection experiments with one attack call per proposal, audit and rollback reduced the share from 63.7% to 2.6%.

## 내 메모
