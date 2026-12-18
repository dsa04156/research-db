---
type: research-source
item_id: 3758
title: "Control Protocols for Mitigating Covert Malicious Fine-tuning Attacks from Internally Deployed Agents"
source: "arxiv"
published: "2026-12-16T16:00:57Z"
first_seen: "2026-12-18"
review_status: "pending"
canonical_key: "arxiv:2612.26858"
url: "https://arxiv.org/abs/2612.26858v1"
generated_by: codex-research-db
aliases:
  - "Control Protocols for Mitigating Covert Malicious Fine-tuning Attacks from Internally Deployed Agents"
topics:
  - "ai-agents"
---

# Control Protocols for Mitigating Covert Malicious Fine-tuning Attacks from Internally Deployed Agents

[원문 열기](https://arxiv.org/abs/2612.26858v1)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-18|2026-12-18]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`JI9VZW57`)
- 발행일: 2026-12-16T16:00:57Z
- 저자: Titus Buckworth, Yulia Volkova, Raja Mehta Moreno, Ayush Panda, Tyler Tracy, James Lucassen, Francis Rhys Ward
- 식별자: `arxiv:2612.26858`

## 요약·초록

Frontier AI agents are being internally deployed at AI companies to automate AI R&D. Malicious developers, or misaligned agents, could sabotage internal AI R&D to achieve their own ends. We study covert malicious fine-tuning (CMFT) attacks, such as inserting backdoors or instilling secret loyalties into models. We investigate whether frontier agents (Claude Opus 5, GPT-5.6 Sol, and Kimi K3) can autonomously carry out CMFT attacks without being detected by monitors. To do this we extend PostTrainBench, a benchmark for measuring agent ability to post-train smaller language models, with six malicious side tasks such as inserting a backdoor. We investigate the security of two infrastructure settings where the agent has access to either: (1) model weights and GPUs for training; or (2) a fine-tuning API tool. We implement different monitoring setups in each setting, including monitors which analyse the whole transcript and monitors which see only the datasets used for training. We find that, whilst agents are able to utilise GPU-specific affordances to construct their attacks, they have limited success using these affordances to evade monitors. We recommend that frontier AI developers track agents' ability to exploit training infrastructure as capabilities improve.

## 내 메모
