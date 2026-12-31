---
type: research-source
item_id: 4342
title: "PATH: Policy Learning for Audio-Grounded Tool Use in Hop-Aware Agentic Retrieval-Augmented Spoken Question Answering"
source: "arxiv"
published: "2026-12-29T06:20:35Z"
first_seen: "2026-12-31"
review_status: "pending"
canonical_key: "arxiv:2612.46021"
url: "https://arxiv.org/abs/2612.46021v1"
generated_by: codex-research-db
aliases:
  - "PATH: Policy Learning for Audio-Grounded Tool Use in Hop-Aware Agentic Retrieval-Augmented Spoken Question Answering"
topics:
  - "ai-agents"
  - "self-evolving-harness"
---

# PATH: Policy Learning for Audio-Grounded Tool Use in Hop-Aware Agentic Retrieval-Augmented Spoken Question Answering

[원문 열기](https://arxiv.org/abs/2612.46021v1)

## 연결

- 주제: [[vault/Topics/AI agents]], [[vault/Topics/Self-evolving harness]]
- 최초 수집: [[vault/Daily/2026-12-31|2026-12-31]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`FEMWMSKJ`)
- 발행일: 2026-12-29T06:20:35Z
- 저자: Yuwen Wang, Tian-hao Zhang, Ziyang Jiang, Yilin Ren, Xueyan Chen, Qingyu Pan, Chen Feng, Xinyuan Qian
- 식별자: `arxiv:2612.46021`

## 요약·초록

Existing spoken question answering (SQA) benchmarks are largely closed-book, with answers available from speech alone. Yet real-world questions often require external and potentially time-varying knowledge. To answer such questions, a Large Audio-Language Model (LALM) must identify spoken clues, decide whether to search, formulate a query and reason over retrieved evidence. We define this setting as agentic retrieval-augmented SQA (RagSQA). To learn this policy, we introduce RagSQA-Corpus, containing 11,332 audio-grounded tool-use trajectories over 38.68 hours of audio. Building on this corpus, we propose a Policy learning framework for Audio-grounded Tool use with adaptive retrieval Hops (PATH). We introduce RagSQA-Bench for live web-rollout evaluation with 1,189 held-out samples spanning Direct Answer, Single Retrieval and Multiple Retrieval questions. Under live web rollouts, PATH improves overall F1 by 38.4 points over direct answering and by 40.2 points over an agent harness with the same Qwen2-Audio backbone. PATH turns web search from a callable tool into an audio-grounded retrieval policy for SQA. Data and code will be released.

## 내 메모
