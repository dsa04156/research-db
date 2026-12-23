---
type: research-source
item_id: 4038
title: "RealQ-Bench: Evaluating AI Agents on Core Tasks for Autonomous Quantum Laboratories"
source: "arxiv"
published: "2026-12-21T05:55:52Z"
first_seen: "2026-12-23"
review_status: "pending"
canonical_key: "arxiv:2612.34082"
url: "https://arxiv.org/abs/2612.34082v1"
generated_by: codex-research-db
aliases:
  - "RealQ-Bench: Evaluating AI Agents on Core Tasks for Autonomous Quantum Laboratories"
topics:
  - "ai-agents"
---

# RealQ-Bench: Evaluating AI Agents on Core Tasks for Autonomous Quantum Laboratories

[원문 열기](https://arxiv.org/abs/2612.34082v1)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-23|2026-12-23]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`89BCIRIQ`)
- 발행일: 2026-12-21T05:55:52Z
- 저자: Xuanhe Zhou, Tianjie Hu, Xusheng Xu, Xiaoxiao Hu, Yukai Wu, Ding Wang, Buke Hu, Hongxu Liu, Jianqiao Deng, Hongtao Xue, Runqing Zhang, Zhixin Cui, Mingyu Gao, Nuozhou Fang, Shixuan Zhu, Jiaxin Tian, Fan Wu, Hongbin Liu, Zhenghao Fang, Gui-Lu Long
- 식별자: `arxiv:2612.34082`

## 요약·초록

To run quantum experiments autonomously, AI agents must design circuits, adapt them to hardware constraints, and use noisy measurements to decide what to test next. Existing benchmarks rarely assess whether agents that excel at circuit design can also infer physical parameters from experimental data. We introduce RealQ-Bench, a benchmark of 20 quantum laboratory workflows spanning eight task families. The 7 simulation and 13 hardware-oriented workflows range from mapping circuits onto a grid of qubits to estimating excitation energies from spectra. Each task specifies what the agent can observe and which resources it can use. Executable verifiers check solutions against mathematical constraints and physical tolerances. We evaluate 14 model-harness configurations across 308 scored runs. The mean overall score across configurations is 0.3109. GPT-6.3 Astra with Codex leads overall (0.5869) and earns full credit on all four compilation tasks (yet ranks 13th on pulse calibration from archived scans). On the three inference tasks, even the best configuration averages only 0.2393.

## 내 메모
