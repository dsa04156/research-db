---
type: research-source
item_id: 3264
title: "CoEvoDAgger: A Self-Improving Agentic DAgger Framework for Robot Manipulation"
source: "arxiv"
published: "2026-12-08T16:33:14Z"
first_seen: "2026-12-10"
review_status: "pending"
canonical_key: "arxiv:2612.13474"
url: "https://arxiv.org/abs/2612.13474v1"
generated_by: codex-research-db
aliases:
  - "CoEvoDAgger: A Self-Improving Agentic DAgger Framework for Robot Manipulation"
topics:
  - "self-evolving-harness"
---

# CoEvoDAgger: A Self-Improving Agentic DAgger Framework for Robot Manipulation

[원문 열기](https://arxiv.org/abs/2612.13474v1)

## 연결

- 주제: [[vault/Topics/Self-evolving harness]]
- 최초 수집: [[vault/Daily/2026-12-10|2026-12-10]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`MFB5XNP6`)
- 발행일: 2026-12-08T16:33:14Z
- 저자: Hangtian Hu, Zhekai Wang, Hongcheng Wang, Yan Shen, Shutian Zheng, Jiafeng Xu, Xiaoqi Li, Nuowei Han, Shui Jie, Ruihai Wu, Hao Dong
- 식별자: `arxiv:2612.13474`

## 요약·초록

Pretrained vision-language-action (VLA) policies often fail to recover once compounding errors push them into out-of-distribution states. DAgger addresses this distribution shift through expert interventions, but online human takeover is hard to scale. Replacing humans with agentic teachers in simulation raises two challenges. Unlike a human expert, an imperfect teacher makes mistakes during recovery and struggles to adapt across failures with static knowledge. Meanwhile, when the teacher takes over the rest of the episode, its programmatic trajectories diverge from the student's pretrained distribution, and fine-tuning on them degrades prior skills. We introduce CoEvoDAgger, an agentic DAgger framework that addresses both challenges in a single loop, co-evolving the teacher and a standalone student without online human supervision. Because recovery involves trial and error, CoEvoDAgger builds a reversible exploration tree where the teacher tries repairs, fails, and backtracks. Contrasting successful and failed branches from the same simulator snapshot turns these errors into reusable skills and code. To minimize intervention and distribution mismatch, the same tree alternates takeover with reversible handback, returning control to the student once a local failure is fixed and stepping in again only at new failures. Successfully recovered trajectories then update the student through agentic, retention-aware fine-tuning. On RoboCasa365, continual teacher evolution achieves higher correction success on transfer tasks at lower API cost than a static teacher, and the standalone pi0.5 student improves out-of-distribution success on eight target tasks while preserving retention-task performance. In real-world drawer and bowl-stacking tasks trained through digital twins, the CoEvoDAgger policy improves end-to-end drawer success and grasp success over a co-trained policy without DAgger.

## 내 메모
