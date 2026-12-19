---
type: research-source
item_id: 3819
title: "Lossless but Meaningless: A Diagnostic for Latent Communication in Multi-Agent LLMs"
source: "arxiv"
published: "2026-12-17T14:29:36Z"
first_seen: "2026-12-19"
review_status: "pending"
canonical_key: "arxiv:2612.28783"
url: "https://arxiv.org/abs/2612.28783v1"
generated_by: codex-research-db
aliases:
  - "Lossless but Meaningless: A Diagnostic for Latent Communication in Multi-Agent LLMs"
topics:
  - "ai-agents"
---

# Lossless but Meaningless: A Diagnostic for Latent Communication in Multi-Agent LLMs

[원문 열기](https://arxiv.org/abs/2612.28783v1)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-19|2026-12-19]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`ZB8IIP9M`)
- 발행일: 2026-12-17T14:29:36Z
- 저자: Qinglin Zeng, Jusheng Zhang, Luozhang Xu, Jiangqi Huang, Ningyuan Liu, Jin Jiang, Wenhao Wang, Keze Wang
- 식별자: `arxiv:2612.28783`

## 요약·초록

A growing line of work lets large language model (LLM) agents communicate through latent signals such as KV-caches, hidden states, embeddings, or fused caches, rather than text, reporting large speedups and accuracy gains over text-based multi-agent systems (MAS) and single agents. The case rests on a "lossless" intuition: passing continuous state preserves information that text serialization discards, so it should escape the information bottleneck of language. We ask whether, under matched configurations, latent communication actually buys accuracy. We answer with a reusable diagnostic, Latent Channel Utility (LCU), which reads three probes (causal ablation, decodability, and attention utilization) through a $\mathcal{V}$-usable-information lens, together with a short principle that makes the intuition precise: Shannon-losslessness does not imply usable information. Across four channel types, two model families, and seven tasks, LCU reveals two regimes. Training-free channels are inert: ablating or shuffling them leaves accuracy unchanged, their contents decode to question-independent placeholders, and the receiver barely attends to them, so latent collaboration reduces to an expensive single agent. The only channel that carries decodable information is a trained one, and even it is fragile: within a single model pair its effect flips sign across tasks, it never beats simply using the stronger model, and its apparent gains vanish once the baseline is allowed a chain of thought. A single predictive law explains both regimes: latent communication helps only when the channel is trained to be decodable in the receiver's space and the donor supplies the information the receiver lacks. Lossless transmission of activations is not transmission of meaning.

## 내 메모
