---
type: research-source
item_id: 4155
title: "Security of Mobile AI Agents: Threat Models, Attack Scenarios, and Defense-in-Depth"
source: "arxiv"
published: "2026-12-24T09:16:18Z"
first_seen: "2026-12-28"
review_status: "pending"
canonical_key: "arxiv:2612.40648"
url: "https://arxiv.org/abs/2612.40648v1"
generated_by: codex-research-db
aliases:
  - "Security of Mobile AI Agents: Threat Models, Attack Scenarios, and Defense-in-Depth"
topics:
  - "ai-agents"
---

# Security of Mobile AI Agents: Threat Models, Attack Scenarios, and Defense-in-Depth

[원문 열기](https://arxiv.org/abs/2612.40648v1)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-28|2026-12-28]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`8H4A8BHZ`)
- 발행일: 2026-12-24T09:16:18Z
- 저자: Li Shi, Shipei Qu, Xuangan Xiao, Chen Lu
- 식별자: `arxiv:2612.40648`

## 요약·초록

System-level AI agents shipped on mainstream smartphones in 2026. These agents read the screen, inspect notifications, access the clipboard, and inject touch and text input across apps. Unlike standalone chatbots, they wire probabilistic language and vision-language models directly to privileged OS actuators on devices that hold personal messages, authentication codes, and financial accounts. We evaluate mainstream commercial deployments, including Huawei Celia (Xiaoyi), Doubao Phone Assistant, Step Amoo, Apple Siri AI, Google Gemini Screen Automation and other mainstream products, through reverse engineering and device testing. Prompt injection is only one piece of a wider systems problem. Exposed local components, unauthenticated inter-process communication (IPC), plaintext shadow logs, UI race windows (GUI-TOCTOU), and broken multi-tenant cloud isolation all create practical attack paths. When an attacker hijacks the natural-language control loop, the agent executes privileged cross-app actions on their behalf (Remote AI Execution, or RAIE) instead of chaining multiple bugs to achieve code exploit. We abstract a reference architecture with four trust boundaries (B1-B4) and five security objectives (T1-T5), organize seven attack scenarios from our evaluations, prior studies, and architectural analysis, and distill seven engineering defenses spanning least-privilege authorization, randomized provenance delimiters, hardware isolation, and anonymous cloud metering.

## 내 메모
