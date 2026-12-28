---
type: research-source
item_id: 4084
title: "Learning What to Remember: Dedicated Memory Writers for Long-Term AI Agents"
source: "arxiv"
published: "2026-12-22T17:26:59Z"
first_seen: "2026-12-24"
review_status: "pending"
canonical_key: "arxiv:2612.37536"
url: "https://arxiv.org/abs/2612.37536v1"
generated_by: codex-research-db
aliases:
  - "Learning What to Remember: Dedicated Memory Writers for Long-Term AI Agents"
topics:
  - "ai-agents"
---

# Learning What to Remember: Dedicated Memory Writers for Long-Term AI Agents

[원문 열기](https://arxiv.org/abs/2612.37536v1)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-24|2026-12-24]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`CQND3IUZ`)
- 발행일: 2026-12-22T17:26:59Z
- 저자: Heng You, Jinyi Liu, Haoran Li, Yuanliang Zhu, Hao Wei, Xiaoyong Chen, Qiyu Wu, Dong Li, Yan Zheng, Jianye Hao
- 식별자: `arxiv:2612.37536`

## 요약·초록

Long-term memory systems depend on memory writers to extract and organize important information from interaction history, yet a general-purpose LLM guided by prompts alone struggles to simultaneously control information completeness, structural consistency, and output cost. We present MemoraX-Text-Writer-1.0 (MemoraX W1), a family of dedicated memory-writing models built on Qwen3.5-9B, together with the EvalFramework end-to-end evaluation framework and the MemoraX-MemBench private benchmark. Our models use a unified five-field protocol to produce structured, traceable memories. A content-driven multi-route data pipeline provides supervision for two-stage training. Supervised fine-tuning first produces an SFT model, followed by two sequential reinforcement learning phases that use the same reward formulation combining downstream answer quality with an output-length penalty. The first phase places greater emphasis on answer quality to obtain Quality Writer; the second continues from Quality Writer and places greater emphasis on output-length control to obtain Efficient Writer. On the three internal monitoring sets, the Efficient Writer reduces the total number of serialized memory tokens across valid outputs by 52.1% relative to Quality Writer, while mean offline QA decreases by 3.13 points. During evaluation, we hold the answer model and judge fixed, and assess performance on the private benchmark and eight public benchmarks. Across private and public evaluations, the highest score in each setting is achieved by a MemorySystem instance using either Quality Writer or Efficient Writer. Finally, offline experiments on quality-efficiency unification show that directional preference optimization followed by dual-teacher offline distillation enables a single dense model to switch between Quality and Efficient modes through a system prompt, providing a direction for future deployment.

## 내 메모
