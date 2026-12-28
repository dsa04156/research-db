---
type: research-source
item_id: 4137
title: "The Harness: One Agent Harness for Anything that Acts"
source: "arxiv"
published: "2026-12-23T18:52:51Z"
first_seen: "2026-12-28"
review_status: "pending"
canonical_key: "arxiv:2612.39739"
url: "https://arxiv.org/abs/2612.39739v1"
generated_by: codex-research-db
aliases:
  - "The Harness: One Agent Harness for Anything that Acts"
topics:
  - "self-evolving-harness"
---

# The Harness: One Agent Harness for Anything that Acts

[원문 열기](https://arxiv.org/abs/2612.39739v1)

## 연결

- 주제: [[vault/Topics/Self-evolving harness]]
- 최초 수집: [[vault/Daily/2026-12-28|2026-12-28]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`6WMZZAH4`)
- 발행일: 2026-12-23T18:52:51Z
- 저자: Sihan Xu, Zilin Wang, Hui Shen, Zhengjie Xu, Weiyang Jin, Yuwei Niu, Ye Li, Jiechen Zhang, Yinpei Dai, Yunhao Luo, Wenhao Chai, Xuweiyi Chen, Ziwei Liu, Stella X. Yu
- 식별자: `arxiv:2612.39739`

## 요약·초록

Agents that act from pixels, whether they move a robot arm or operate desktop applications, are usually built around one model in one role: a trained action model maps observations to actions, or a foundation model is asked for every action. Trained models are skilled and fast but narrow; foundation models are general but slow, costly, and unsafe when every action waits on them. We present The Harness, an open platform in which one harness turns a foundation model into a policy for any embodiment. Every decision is ordered code, then learned policy, then language model: the model writes programs that perceive, act, and check their own results; programs call learned action models as bounded skills; agent-written guards react at every step without querying the model; and a fixed shield checks every command. Models, skills, tools, embodiments, and benchmarks enter through configuration. In its Max setting, The Harness reaches 72.12 Score (64.58% SR) across all 34 non-Open RoboDojo tasks in four dimensions using compiled skill programs with SAM 3 perception and joint control, and achieves 59.4% success on OSWorld (+13.0 pp over 46.4% for the GUI policy alone). In Minecraft, starting from an empty inventory on an unseen seed with zero game commands, The Harness defeats the Ender Dragon in a single run in 46 min 02 s with zero deaths, with its reflex tree responding in 0.001 s median against 2.25 s for a median model reply.

## 내 메모
