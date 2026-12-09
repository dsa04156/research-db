---
type: research-source
item_id: 3286
title: "LatentShield: Composable Latent Multi-Agent Systems with Decision-Boundary Monitoring"
source: "arxiv"
published: "2026-12-08T07:59:05Z"
first_seen: "2026-12-10"
review_status: "pending"
canonical_key: "arxiv:2612.12681"
url: "https://arxiv.org/abs/2612.12681v1"
generated_by: codex-research-db
aliases:
  - "LatentShield: Composable Latent Multi-Agent Systems with Decision-Boundary Monitoring"
topics:
  - "ai-agents"
---

# LatentShield: Composable Latent Multi-Agent Systems with Decision-Boundary Monitoring

[원문 열기](https://arxiv.org/abs/2612.12681v1)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-10|2026-12-10]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`P22CS9ZF`)
- 발행일: 2026-12-08T07:59:05Z
- 저자: Baicheng Chen, Anirudh Satheesh, Lingzhi Yuan, Drew Gjerstad, Andrew Mendez, Ami Britti Antoni Gnanaraj, Mingyu Kang, Benjamin Leinwand, Andrew Adams Schoen, Furong Huang
- 식별자: `arxiv:2612.12681`

## 요약·초록

Latent communication lets language-model agents exchange continuous representations directly, but removes the textual handoffs inspected by conventional text-based monitors. We introduce LatentShield, which combines a two-scale communication architecture with safety monitoring at decision boundaries. Rather than propagate latent states through an entire agent graph, we partition the workflow into Multi-Agent Decision Units (MDUs): agents communicate in latent space within each MDU, while only token-space messages cross MDU boundaries. Each MDU ends at a designated decision node. Immediately before that node generates the unit's token output, LatentShield reads the contributor latent trajectory and predicts the risk of harmful compliance. A trainable readout applies learned-query attention to pool the variable-length trajectory and uses an MLP aligner to map the pooled representation into the hidden space of a frozen Llama Guard, without decoding the intermediate communication to text. If the risk score exceeds a validation-selected threshold, LatentShield adds a safety instruction before generation. Across the five backbones, LatentShield achieves the lowest mean failure rate among the evaluated latent-monitoring methods while retaining competitive benign utility overall. On Qwen3-4B, it reduces mean failure rate by 36.2% relative to unguarded LatentMAS. A monitor trained on one MDU structure also transfers without retraining to the evaluated unseen MDU sizes and communication graphs. We further evaluate adaptive prompt-injection attacks and agentic workflows. Together, these results support decision-boundary monitoring as a practical safety interface for latent multi-agent systems.

## 내 메모
