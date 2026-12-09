---
type: research-source
item_id: 3152
title: "Self-Improving Agentic Data Generation"
source: "arxiv"
published: "2026-12-06T04:51:50Z"
first_seen: "2026-12-09"
review_status: "pending"
canonical_key: "arxiv:2612.09394"
url: "https://arxiv.org/abs/2612.09394v1"
generated_by: codex-research-db
aliases:
  - "Self-Improving Agentic Data Generation"
topics:
  - "self-evolving-harness"
---

# Self-Improving Agentic Data Generation

[원문 열기](https://arxiv.org/abs/2612.09394v1)

## 연결

- 주제: [[vault/Topics/Self-evolving harness]]
- 최초 수집: [[vault/Daily/2026-12-09|2026-12-09]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`HJDD7VC7`)
- 발행일: 2026-12-06T04:51:50Z
- 저자: Andrew Y. Guo, Anagh Malik, Howard Xiao, Albert Y. Guo, Gordon Wetzstein, Kirakos N. Kutulakos, David B. Lindell
- 식별자: `arxiv:2612.09394`

## 요약·초록

We introduce ReAgent, an agentic framework that generates synthetic training data through a self-improving feedback loop. From as few as 50 labeled target-domain images, our approach generates a growing set of annotated visual examples tailored to improve the performance of a student model on a specific vision task. Our key insight is that a small dataset of real images can describe a target domain and provide a source of feedback for data generation. We use a vision-language agent to analyze the student's failures on these images, identify gaps in the synthetic data distribution, and iteratively improve its image generation prompts to target the conditions the student finds challenging. We also show that the same framework supports multiple tasks, including object detection, semantic segmentation, and classification. ReAgent outperforms previous dataset generation techniques, and student models trained with its synthetic data (guided by only 50 real examples) can match the performance of student models trained on 2000 (40x more) real images. Our approach for data generation automatically turns a small set of labeled example images into an efficient, task-specific vision model.

## 내 메모
