---
type: research-source
item_id: 4307
title: "QuantitativeFinance-Bench: Benchmarking AI Agents on Real-World Quantitative Finance Tasks"
source: "arxiv"
published: "2026-12-28T06:38:34Z"
first_seen: "2026-12-30"
review_status: "pending"
canonical_key: "arxiv:2612.44333"
url: "https://arxiv.org/abs/2612.44333v1"
generated_by: codex-research-db
aliases:
  - "QuantitativeFinance-Bench: Benchmarking AI Agents on Real-World Quantitative Finance Tasks"
topics:
  - "ai-agents"
---

# QuantitativeFinance-Bench: Benchmarking AI Agents on Real-World Quantitative Finance Tasks

[원문 열기](https://arxiv.org/abs/2612.44333v1)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-30|2026-12-30]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`JPCRRJM4`)
- 발행일: 2026-12-28T06:38:34Z
- 저자: Zeyu Cao, Jessica Zhao, Ke Bai, Zhikang Dong, Shaosai Huang, Xiangning Lin, Yizhuo He, Yunfei Zhang, Jingyi Jia, Pawel Polak, Raphael Douady, Boqin Yuan, Hanwen Xing, Julien Yu, Minxuan Hu, Xin Lan, Youting Wang, Ziheng Chen, Guanming Liu, Yang Zhao, Wentao Gao, Jacqueline J. Pang, Peixuan Liu, Rui Lu, Shenbo Xu, Mingjun Sun, Yinchen Wu, Xiangyi Li, Zhihao Ouyang
- 식별자: `arxiv:2612.44333`

## 요약·초록

Evaluating language models on quantitative finance tasks is challenging because such tasks require simultaneous mathematical rigor, domain expertise, and data engineering in a single executable artifact. We introduce QuantitativeFinance-Bench (QF-Bench), an execution-grounded benchmark for the computational core of professional quantitative finance. We have four main contributions. First, we curate 86 practitioner-authored tasks spanning derivatives pricing, fixed income, credit, risk management, factor research, backtesting, microstructure, and financial NLP. Each task is executed in a network-isolated Docker container with real financial data. Second, we introduce a hierarchical verification framework with more than 3,300 assertions across 86 tasks. These assertions encode domain-specific checks, including no-arbitrage bounds, put-call parity, and convergence diagnostics that are not captured by generic code-level tests. Third, we define Finance-Zero, a non-agentic baseline for difficulty calibration, and introduce automated error attribution for Computation, Convention, and Mislabeling errors. Fourth, we evaluate 38 Finance-Zero base-model configurations and 9 production CLI-agent configurations, finding that the best system achieves 61.7% pass@1 while the single-call baseline reaches 42.6%. A run passes only when all required deliverables and verifier checkpoints succeed.

## 내 메모
