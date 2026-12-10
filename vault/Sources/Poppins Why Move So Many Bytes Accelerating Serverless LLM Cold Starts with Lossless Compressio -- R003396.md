---
type: research-source
item_id: 3396
title: "Poppins: Why Move So Many Bytes? Accelerating Serverless LLM Cold Starts with Lossless Compressio"
source: "kurate"
published: "2026-12-09T15:04:18Z"
first_seen: "2026-12-11"
review_status: "pending"
canonical_key: "arxiv:2612.15109"
url: "http://arxiv.org/abs/2612.15109v1"
generated_by: codex-research-db
aliases:
  - "Poppins: Why Move So Many Bytes? Accelerating Serverless LLM Cold Starts with Lossless Compressio"
topics:
  - "cloud-infrastructure"
---

# Poppins: Why Move So Many Bytes? Accelerating Serverless LLM Cold Starts with Lossless Compressio

[원문 열기](http://arxiv.org/abs/2612.15109v1)

## 연결

- 주제: [[vault/Topics/Cloud infrastructure]]
- 최초 수집: [[vault/Daily/2026-12-11|2026-12-11]]
- 수집 채널: `kurate`
- 검토 상태: `pending`
- Zotero: created (`CS7ZE9MZ`)
- 발행일: 2026-12-09T15:04:18Z
- 저자: Tiancheng Hu, Zijing Xu, Yilong Luo, Jin Qin, Shijiao Yu, Junhao Hu, Yuzheng Wang, Xiangyun Deng
- 식별자: `arxiv:2612.15109`

## 요약·초록

Serverless LLM serving has become a popular, cost-efficient cloud paradigm in recent years. However, growing model sizes make cold starts increasingly slow due to a prolonged weight-loading phase capped by physical I/O bandwidths. We observe that LLM weights achieve substantial size reduction under modern lossless compression, while high-throughput GPU decompression turns fewer transferred bytes directly into faster weight loading. Based on this insight, we present Poppins, the first serverless LLM serving system built around lossless compression. To adapt lossless compression to multiple loading tiers, Poppins introduces a page-aligned split-plane checkpoint format and multi-tier loading pipeline that keep checkpoints compressed across storage, host memory, and RDMA paths and reconstruct native weights in HBM, accelerating cold starts by 1.59x on average over serverless baselines (up to 42.7x over vLLM). At the cluster scale, Poppins further co-designs a fast model switcher for rapid model switching with a comprehensive model loading scheduler that selects the optimal target GPUs and loading path for instance deployment. Under production traces, Poppins improves SLO attainment by up to 5.05x and cluster throughput by up to 3.79x over state-of-the-art serverless LLM systems.

## 내 메모
