---
type: research-source
item_id: 3257
title: "Armil: Verifiable Recursive Self-Improvement of AI Infrastructure"
source: "kurate"
published: "2026-12-07T17:48:31Z"
first_seen: "2026-12-09"
review_status: "pending"
canonical_key: "arxiv:2612.11567"
url: "http://arxiv.org/abs/2612.11567v1"
generated_by: codex-research-db
aliases:
  - "Armil: Verifiable Recursive Self-Improvement of AI Infrastructure"
topics:
  - "self-evolving-harness"
  - "cloud-infrastructure"
  - "kubernetes"
---

# Armil: Verifiable Recursive Self-Improvement of AI Infrastructure

[원문 열기](http://arxiv.org/abs/2612.11567v1)

## 연결

- 주제: [[vault/Topics/Self-evolving harness]], [[vault/Topics/Cloud infrastructure]], [[vault/Topics/Kubernetes]]
- 최초 수집: [[vault/Daily/2026-12-09|2026-12-09]]
- 수집 채널: `kurate`
- 검토 상태: `pending`
- Zotero: created (`2JDBSAWB`)
- 발행일: 2026-12-07T17:48:31Z
- 저자: Xingyu Yi, Chen Zhao, Yunshen Zhou, Xin Guo
- 식별자: `arxiv:2612.11567`

## 요약·초록

Large language models can now optimize the kernels and runtimes that execute them, enabling an optimizer to accelerate its own infrastructure across rounds. Yet when a model runs on and inherits its own modifications, gating promotions solely by aggregate metrics admits silent numerical errors that corrupt the baseline and lock out later repairs. We introduce Armil, a system for verifiable recursive self-improvement (VRSI). In Armil, a self-hosted optimizer improves its own execution stack and continues on each promoted version only after independent operator verification by Aritheia and promotion by Armil's automated controller. In serving, DeepSeek V4.1 Flash ran on and autonomously improved its own eight-GPU stack across 11 promoted versions while preserving a 1M-token context. Throughput rose 10.17x under adaptive trial lengths (75.40 to 766.51 correct answers per minute at concurrency 128), and replay time across 128 of the optimizer's own tasks fell by 88.5% (493.3 to 56.7 s, 8.70x). In training, Claude Fable 5.1 accelerated two of four TPU workloads by 1.61x to 1.64x while passing gradient and validation-loss checks. On VRSI-Bench, four controlled faulty candidates passed replay or output tolerances but failed Aritheia, while both accepted the valid fusion. Across three generations, replay screening promoted a faulty backward kernel and its compiled form, then rejected the correct repair at 0.96x speed, raising final validation loss by 9.1-9.5%, whereas Aritheia rejected the fault in generation 1 and matched baseline loss. Together, these results show that pairing closed-loop self-hosted optimization with independent verification and automated promotion enables an optimizer to safely compound its own execution speed across generations.

## 내 메모
