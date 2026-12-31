---
type: research-source
item_id: 4403
title: "FidOpt: A frictionless research exchange for biomedical imaging"
source: "arxiv"
published: "2026-12-30T16:56:35Z"
first_seen: "2027-01-01"
review_status: "pending"
canonical_key: "arxiv:2612.48856"
url: "https://arxiv.org/abs/2612.48856v1"
generated_by: codex-research-db
aliases:
  - "FidOpt: A frictionless research exchange for biomedical imaging"
topics:
  - "ai-agents"
---

# FidOpt: A frictionless research exchange for biomedical imaging

[원문 열기](https://arxiv.org/abs/2612.48856v1)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2027-01-01|2027-01-01]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`UQFQMDQN`)
- 발행일: 2026-12-30T16:56:35Z
- 저자: Valentin Boussot, Matthew McCormick
- 식별자: `arxiv:2612.48856`

## 요약·초록

To compare a new method with the state of the art in biomedical image analysis, researchers gather datasets, write a unique preprocessing pipeline, pick splits, reimplement metrics and generate baselines. Every paper does this again, and a little differently: of the 111 papers on image registration and synthesis at MICCAI 2024 and 2025, we found only eight that use even one dataset with the same split as another paper on the same task. Results produce more doubt than trust. Progress built from previous results is severely impaired. While code and data are now commonly shared, reproducibility is elusive in practice. Recent developments in empirical machine learning owe their pace to the opposite, which Donoho calls a frictionless research exchange: shared data, code that re-executes, and challenges with a public leaderboard. We present FidOpt, an AI agent-enabled dynamic benchmark built to be that exchange for biomedical image analysis. FidOpt puts the three practices in one place: a corpus built once from public datasets, every method is an application at a pinned version that anyone can run again, and challenges that do not close, with one scorer and public leaderboards. It takes the whole evaluation off a researcher's hands, or an agent's, and keeps scoring the same for everyone. An exchange that a field optimizes against has to be trusted: AI systems learn a task as easily as it can be verified, the verifier's law, and a measure made a target is exploited wherever it is wrong, Goodhart's law. FidOpt therefore holds ten rules, under which trust rests on execution, not on secrecy, and the measure can be improved as well as the methods. At release it holds 355 public datasets with 6,786 test cases, and 74 methods and published variants. This paper sets out the vision and the rules. Website: https://fidopt.io

## 내 메모
