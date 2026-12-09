---
type: research-source
item_id: 3261
title: "USC AIHub: Design and Empirical Characterization of Shared Generative AI Infrastructure for Higher Education"
source: "kurate"
published: "2026-12-03T17:39:34Z"
first_seen: "2026-12-09"
review_status: "pending"
canonical_key: "arxiv:2612.06141"
url: "http://arxiv.org/abs/2612.06141v1"
generated_by: codex-research-db
aliases:
  - "USC AIHub: Design and Empirical Characterization of Shared Generative AI Infrastructure for Higher Education"
topics:
  - "cloud-infrastructure"
---

# USC AIHub: Design and Empirical Characterization of Shared Generative AI Infrastructure for Higher Education

[원문 열기](http://arxiv.org/abs/2612.06141v1)

## 연결

- 주제: [[vault/Topics/Cloud infrastructure]]
- 최초 수집: [[vault/Daily/2026-12-09|2026-12-09]]
- 수집 채널: `kurate`
- 검토 상태: `pending`
- Zotero: created (`K4VU3IBE`)
- 발행일: 2026-12-03T17:39:34Z
- 저자: Nathan Elger, Jun Zhou, Ben Torkian, Adam Frederiksen, Myk Milligan, Bob Doran, David Reddy, Beth Woods
- 식별자: `arxiv:2612.06141`

## 요약·초록

Universities face growing demand for generative AI while managing constraints in GPU capacity, service governance, and model integration. We present USC AIHub, a university-hosted generative AI service integrating Open WebUI, LiteLLM, Ollama, and vLLM on a server equipped with four NVIDIA H100 GPUs. We characterize the platform through four representative workload families: academic question answering, agentic programming, retrieval-augmented generation (RAG), and multimodal image understanding, complemented by a concurrent inference benchmark. On 1,500 MMLU requests across five models, Nemotron achieves 92.7\% end-to-end task success, while GPT-OSS-20B achieves 91.3% with a median latency of 0.62 seconds. Direct GPT-OSS-20B generation passes 92.1% of HumanEval tasks, outperforming the evaluated Codex configurations while requiring substantially less runtime and fewer reported tokens in the first Codex run. RAG improves task success from 93.9% to 99.0% on knowledge-covered SciQ questions and from 14.6% to 53.1% on recent institutional-document questions under provisional AI-assisted grading. Both evaluated multimodal models correctly answer all 360 controlled synthetic visual questions and appropriately abstain when visual evidence is unavailable and abstention is permitted. A local vLLM benchmark demonstrates a 16.8-fold increase in output-token throughput across concurrency limits of 1--64, accompanied by increased first-token latency. This backend-only test excludes gateway overhead. These results characterize the capabilities and limitations of shared university AI infrastructure and highlight workload-dependent trade-offs among correctness, response coverage, retrieval effectiveness, and inference efficiency. The study provides an empirical foundation for institutional AI service deployment and future capacity planning.

## 내 메모
