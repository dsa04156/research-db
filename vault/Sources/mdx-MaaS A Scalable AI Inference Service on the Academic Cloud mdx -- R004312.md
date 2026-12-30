---
type: research-source
item_id: 4312
title: "mdx-MaaS: A Scalable AI Inference Service on the Academic Cloud mdx"
source: "arxiv"
published: "2026-12-28T03:28:46Z"
first_seen: "2026-12-30"
review_status: "pending"
canonical_key: "doi:10.48550/arxiv.2612.44181"
url: "https://arxiv.org/abs/2612.44181v1"
generated_by: codex-research-db
aliases:
  - "mdx-MaaS: A Scalable AI Inference Service on the Academic Cloud mdx"
topics:
  - "kubernetes"
---

# mdx-MaaS: A Scalable AI Inference Service on the Academic Cloud mdx

[원문 열기](https://arxiv.org/abs/2612.44181v1)

## 연결

- 주제: [[vault/Topics/Kubernetes]]
- 최초 수집: [[vault/Daily/2026-12-30|2026-12-30]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`QXDW7IJ8`)
- 발행일: 2026-12-28T03:28:46Z
- 저자: Toyotaro Suzumura, Atsushi Fukuda, Yuta Kanzawa, Hiroki Kanezashi, Emi Kawamura
- 식별자: `doi:10.48550/arxiv.2612.44181`

## 요약·초록

Universities and national computing centers increasingly run their own large language model (LLM) inference services so that research data stays on premises and open, locally developed models are available to every researcher. We present mdx-MaaS, a model-as-a-service platform for open-weight models, built on mdx, a virtualized academic IaaS cloud jointly operated by universities and research institutes in Japan. mdx-MaaS runs vLLM and llama.cpp on Kubernetes with Knative scale-to-zero and a VM tier driven by the cloud's REST API, offers OpenAI- and Anthropic-compatible APIs, a batch tier, and a chat interface with login through the GakuNin academic identity federation, enforces per-key concurrency limits, and joins per-request logs with vLLM OpenTelemetry spans and per-GPU counters. We describe the design, its evolution from a public beta in January 2026 to a production service with a catalog of open-weight chat, reasoning, vision-language, OCR, and embedding models, and a 13-week production window (2.11 M requests, 5.9 B tokens, 32 users). We find that (i) traffic is predominantly programmatic, with scripts issuing 70-96% of requests and research support and programming as the most common tasks; (ii) long requests are dominated by decode and, beyond 120 s, by queueing and cold starts; and (iii) KV-cache pressure and preemption concentrated in a single model operated near the memory limit. Capacity tests of a dense 33B and a mixture-of-experts 32B-A3B model of the same family show a 3x difference in sustainable concurrency per GPU pair, which shaped the serving policy. We distill lessons for operators of academic inference services.

## 내 메모
