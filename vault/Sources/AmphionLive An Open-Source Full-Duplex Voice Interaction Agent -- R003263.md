---
type: research-source
item_id: 3263
title: "AmphionLive: An Open-Source Full-Duplex Voice Interaction Agent"
source: "arxiv"
published: "2026-12-08T18:56:50Z"
first_seen: "2026-12-10"
review_status: "pending"
canonical_key: "arxiv:2612.13684"
url: "https://arxiv.org/abs/2612.13684v1"
generated_by: codex-research-db
aliases:
  - "AmphionLive: An Open-Source Full-Duplex Voice Interaction Agent"
topics:
  - "self-evolving-harness"
---

# AmphionLive: An Open-Source Full-Duplex Voice Interaction Agent

[원문 열기](https://arxiv.org/abs/2612.13684v1)

## 연결

- 주제: [[vault/Topics/Self-evolving harness]]
- 최초 수집: [[vault/Daily/2026-12-10|2026-12-10]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`I9SRVRSP`)
- 발행일: 2026-12-08T18:56:50Z
- 저자: Jiaqi Li, Yutong Bian, Yanglin Zhang, Zihao Wang, Wancheng Niu, Luoyuan Zhang, Junjie Ma, Yingda Shen, Yuxiang Wang, Zhizheng Wu
- 식별자: `arxiv:2612.13684`

## 요약·초록

We introduce AmphionLive, an open-source full-duplex voice interaction agent, releasing the data, models, and a live agent harness. Following the interaction model paradigm, AmphionLive pairs a fast, always-on spoken frontend with an asynchronous backend LLM agent, handling direct conversation and tool calls while letting users hear progress, interrupt, or steer ongoing tasks. Our data and models handle interleaved speech and typed or pasted text, including code, exact identifiers, and mid-call corrections. EmiliaDuplex provides 55.8k generated hours of multilingual two-channel dialogue. To our knowledge, it is the first public corpus for interaction models with asynchronous delegation. Our AmphionLive-1.0 suite (1.7B, 4B, and 9B) adapts public text LLMs via lightweight single-node LoRA training into a Thinker-Talker frontend that makes turn-taking and barge-in decisions every 80 ms, letting speaking, tool calling, and listening run concurrently in real time. Across Full-Duplex-Bench v1.0, v1.5, and v3, $τ$-Voice, VoiceBench, and OpenAudioBench, AmphionLive-1.0-9B delivers low latency with natural turn-taking and leads evaluated open full-duplex models on tool use. We open-source the dataset, models, and the AmphionLive agent harness, which integrates directly into DeepSeek Harness, Pi, Claude Code, and Codex CLI. The release is at https://github.com/AmphionTeam/AmphionLive and the live demo page is at https://amphionlive.github.io

## 내 메모
