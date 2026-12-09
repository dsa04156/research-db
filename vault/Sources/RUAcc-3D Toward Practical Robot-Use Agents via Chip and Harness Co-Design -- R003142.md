---
type: research-source
item_id: 3142
title: "RUAcc-3D: Toward Practical Robot-Use Agents via Chip and Harness Co-Design"
source: "arxiv"
published: "2026-12-07T13:50:16Z"
first_seen: "2026-12-09"
review_status: "pending"
canonical_key: "arxiv:2612.11103"
url: "https://arxiv.org/abs/2612.11103v1"
generated_by: codex-research-db
aliases:
  - "RUAcc-3D: Toward Practical Robot-Use Agents via Chip and Harness Co-Design"
topics:
  - "self-evolving-harness"
---

# RUAcc-3D: Toward Practical Robot-Use Agents via Chip and Harness Co-Design

[원문 열기](https://arxiv.org/abs/2612.11103v1)

## 연결

- 주제: [[vault/Topics/Self-evolving harness]]
- 최초 수집: [[vault/Daily/2026-12-09|2026-12-09]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`GNJE2CIC`)
- 발행일: 2026-12-07T13:50:16Z
- 저자: Dongzhan Zhou, Xinchi Zhou, Ming Yang, Gang Wu, Wanli Ouyang, Weinan Zhang
- 식별자: `arxiv:2612.11103`

## 요약·초록

Robot-use agents (RUAs) built on large language models solve diverse manipulation tasks without task-specific training, but remain too slow for practical deployment: a single episode often takes tens of minutes, with roughly 80% of total time spent in single-stream token decoding. Optimizing the agent harness alone cannot deliver deployable speed without dedicated low-latency serving. We therefore co-design both the accelerator and the agent harness around this memory-bandwidth bottleneck. On the chip side, we design RUAcc-3D, a realizable 3D-stacked accelerator placing DRAM directly above 128 cores (64 TB/s), paired with co-designed kernels that sustain over 96% of 3D DRAM bandwidth in decode and up to 67.8% whole-chip Tensor MFU in prefill; in architectural simulation, it decodes one stream at about 3,300 tokens per second across contexts up to 640K tokens and retains 85% of its decode speed at one third of its compute-clock frequency. Because decode still dominates on RUAcc-3D, we pair it with a general, stateless tool layer that computes geometry from public observations, refuses unsafe or unreachable actions before execution, and stabilizes low-level motion inside the executor. Evaluated on open-weight DeepSeek-V4.1-Flash, the tool layer raises RoboDojo leaderboard success rate from 11.1% to 29.4% while cutting decode tokens per success by 65%. Combined with RUAcc-3D, inference time per successful task drops on RoboDojo from about 160 minutes on the official API to about 8 minutes on RUAcc-3D and under 3 minutes with the tool layer (56.4x total speedup), and on LIBERO-Pro from about 11 minutes to under half a minute (22.2x total speedup).

## 내 메모
