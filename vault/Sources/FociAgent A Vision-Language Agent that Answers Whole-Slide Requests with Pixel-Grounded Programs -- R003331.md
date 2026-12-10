---
type: research-source
item_id: 3331
title: "FociAgent: A Vision-Language Agent that Answers Whole-Slide Requests with Pixel-Grounded Programs"
source: "arxiv"
published: "2026-12-09T07:15:47Z"
first_seen: "2026-12-11"
review_status: "pending"
canonical_key: "arxiv:2612.14475"
url: "https://arxiv.org/abs/2612.14475v1"
generated_by: codex-research-db
aliases:
  - "FociAgent: A Vision-Language Agent that Answers Whole-Slide Requests with Pixel-Grounded Programs"
topics:
  - "self-evolving-harness"
---

# FociAgent: A Vision-Language Agent that Answers Whole-Slide Requests with Pixel-Grounded Programs

[원문 열기](https://arxiv.org/abs/2612.14475v1)

## 연결

- 주제: [[vault/Topics/Self-evolving harness]]
- 최초 수집: [[vault/Daily/2026-12-11|2026-12-11]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`RZ9DVDGN`)
- 발행일: 2026-12-09T07:15:47Z
- 저자: Runxuan Tang, Ruiyang Yan, Zeyu Liu, Tianyi Zhang, Xiangyu Zhao
- 식별자: `arxiv:2612.14475`

## 요약·초록

In whole-slide image analysis, users often need to locate, measure and analyse target regions according to a natural-language request, and to obtain the pixel-level evidence behind each answer. In an image of billions of pixels, however, a target region can be only a few hundred micrometres across: vision-language models struggle to localise and measure such regions, while segmentation models cannot respond flexibly to a request. We therefore propose a paradigm for whole-slide visual reasoning that turns a natural-language request into an executable program and runs it on verified pixel-level evidence. Our agent, FociAgent, consists of a vision-language planner and an agent harness, a runtime whose components can be swapped. The planner interprets the request and writes the program; the harness calls vision tools to find candidate regions, inspects the most informative ones first by value of information, makes the segmentation more reliable through evidence verification and decision optimisation, and finally executes the program to return the answer together with its segmentation mask. To evaluate this paradigm, we introduce NodeGround, a whole-slide question-answering benchmark built from pixel-level annotations that scores both the answer and its visual evidence. On NodeGround, FociAgent outperforms existing vision-language models and an agent that uses the same vision tools, and it improves the performance of different segmentation models. It further generalises to unseen phrasings and request types and, with the planner kept frozen, transfers to other organs by adapting its vision tools.

## 내 메모
