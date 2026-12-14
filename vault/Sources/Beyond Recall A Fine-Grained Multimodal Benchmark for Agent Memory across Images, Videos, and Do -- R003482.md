---
type: research-source
item_id: 3482
title: "Beyond Recall: A Fine-Grained Multimodal Benchmark for Agent Memory across Images, Videos, and Documents"
source: "arxiv"
published: "2026-12-11T07:56:48Z"
first_seen: "2026-12-15"
review_status: "pending"
canonical_key: "arxiv:2612.18117"
url: "https://arxiv.org/abs/2612.18117v1"
generated_by: codex-research-db
aliases:
  - "Beyond Recall: A Fine-Grained Multimodal Benchmark for Agent Memory across Images, Videos, and Documents"
topics:
  - "ai-agents"
---

# Beyond Recall: A Fine-Grained Multimodal Benchmark for Agent Memory across Images, Videos, and Documents

[원문 열기](https://arxiv.org/abs/2612.18117v1)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-15|2026-12-15]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`S594AFXM`)
- 발행일: 2026-12-11T07:56:48Z
- 저자: Chenyu Wang, Junkai Chen, Zhongkai Xue, Zhetao Guo, Shu Wu
- 식별자: `arxiv:2612.18117`

## 요약·초록

Existing agent-memory benchmarks test factual recall from text, while multimodal benchmarks place visual evidence in a single turn or short context. They rarely distribute multimodal evidence across sessions occurring at different times, and their broad task categories make it difficult to evaluate specific memory abilities. We introduce Beyond Recall, a fine-grained benchmark for long-term agent memory containing 1,865 unique images, 85 multi-page PDF documents, and 314 videos. We organize the benchmark into 11 tasks across three dimensions: retrieval, reasoning, and management. Its questions require task-relevant multimodal evidence, reducing the chance of answering them from text alone. We construct the benchmark through a human-in-the-loop pipeline. Human experts create evidence, distractors, questions, and answers from real-world multimodal materials, while language models summarize topics and adapt context from open-source datasets into multi-session conversations. Human reviewers then check the resulting examples for evidence grounding, consistency, ambiguity, and answer leakage. Beyond Recall contains 1,163 long-term conversation trajectories, 1,269 question-answer pairs, and 23,775 timestamped sessions. We evaluate agent-memory frameworks, retrieval-augmented pipelines, and full-context baselines under a unified protocol. Performance varies greatly across memory abilities, and no single method performs best on all tasks. Across the evaluated retrieval and memory systems, complete evidence access averages 70.0%, yet average answer accuracy on these cases is only 40.7%. Together with our error analysis, this gap shows that current systems still struggle to use multimodal evidence effectively and combine information across sessions.

## 내 메모
