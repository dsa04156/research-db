---
type: research-source
item_id: 3411
title: "From Solving Data Tasks to Learning a Data Space: Benchmarking Learning Capabilities of Data Agents"
source: "arxiv"
published: "2026-12-10T14:50:23Z"
first_seen: "2026-12-14"
review_status: "pending"
canonical_key: "arxiv:2612.16865"
url: "https://arxiv.org/abs/2612.16865v1"
generated_by: codex-research-db
aliases:
  - "From Solving Data Tasks to Learning a Data Space: Benchmarking Learning Capabilities of Data Agents"
topics:
  - "self-evolving-harness"
---

# From Solving Data Tasks to Learning a Data Space: Benchmarking Learning Capabilities of Data Agents

[원문 열기](https://arxiv.org/abs/2612.16865v1)

## 연결

- 주제: [[vault/Topics/Self-evolving harness]]
- 최초 수집: [[vault/Daily/2026-12-14|2026-12-14]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`58K3FR38`)
- 발행일: 2026-12-10T14:50:23Z
- 저자: Ziting Wang, Mengying Xu, Zheng Wang, Yunyang Liu, Zuhao Yang, Yanyu Chen, Rui Lin, Xinghan Ren, Yichu Chen, Chengyi Zhang, Zhongyi Liu, Zili Wang, Keming Wu, Chuanjie Gong, Xiaoying Tan, Luning Wang, Cong Wang, Ran Bai, Zhenghai Zhang, Wei Liu, Yang Ren, Xun Xue, Gao Cong
- 식별자: `arxiv:2612.16865`

## 요약·초록

Data agents are increasingly deployed in enterprise analytical platforms, where they serve sustained workloads of queries over the data space. These workloads often contain queries that share procedures, depend on domain knowledge specific to the data space, and are affected by changes in it. Without learning capabilities, data agents may repeat costly exploration for each query, miss knowledge they have already found, and produce wrong answers from outdated experience. Existing data agent benchmarks evaluate each query independently and do not measure the learning capabilities of data agents. In this work, we introduce FDABench2, a benchmark that evaluates the learning capabilities of data agents through: (1) 15 real-world enterprise-level data spaces and 742 queries organized into 84 workloads that cover three complementary learning scenarios: procedural reuse, data space understanding, and data space changes; (2) a feedback-aware agentic construction framework, in which real enterprise feedback guides agents to build data spaces from public data and to verify by execution that each query needs this domain knowledge; (3) a controlled evaluation protocol that evaluates the learning capabilities of data agents under different experience conditions and reveals how much they gain from experience and at what cost; (4) extensive experiments across thirteen frontier LLMs, six agent harnesses, and four memory mechanisms. Our results show that reusing procedures cuts tool calls by 81% and cost by 60% on FDABench2-Full. Compared with unrelated experience from the same data space, experience that contains this domain knowledge raises accuracy by 15-28 points for twelve of thirteen models on FDABench2-Lite. Data space changes remain challenging. Few data agents answer correctly before and after a change, and most failures come from applying knowledge where it does not hold.

## 내 메모
