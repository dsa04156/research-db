---
type: research-source
item_id: 3276
title: "Toward Self-Evolving AI Agents: Wireless Digital Twins as Training Grounds"
source: "arxiv"
published: "2026-12-08T17:09:03Z"
first_seen: "2026-12-10"
review_status: "pending"
canonical_key: "arxiv:2612.13520"
url: "https://arxiv.org/abs/2612.13520v1"
generated_by: codex-research-db
aliases:
  - "Toward Self-Evolving AI Agents: Wireless Digital Twins as Training Grounds"
topics:
  - "ai-agents"
---

# Toward Self-Evolving AI Agents: Wireless Digital Twins as Training Grounds

[원문 열기](https://arxiv.org/abs/2612.13520v1)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-10|2026-12-10]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`38PWBX6I`)
- 발행일: 2026-12-08T17:09:03Z
- 저자: Ali Saeizadeh, Pedram Johari, Tommaso Melodia
- 식별자: `arxiv:2612.13520`

## 요약·초록

Artificial intelligence (AI) agents can write code and run engineering experiments; we propose a framework that trains them to carry lessons from past wireless experiments forward, so they improve on tasks they have not seen. Wireless network digital twins (DTs) give the agent a risk-free environment to try different approaches and learn from the results. After each experiment, an independent verifier uses measurements from the DT to check whether the agent's proposed fix worked. The verified fixes can become instructions for the agent or examples for updating its model weights. We evaluate this approach in preliminary experiments on MIRAGE, a software-based wireless channel emulator, and xCHEM, a channel emulator connecting physical radios for hardware-in-the-loop (HIL) experiments. In each task, the agent must fix a fault in the network's configuration. A fix passes only if it increases total throughput, preserves fairness, and keeps each user above a minimum data rate. We fine-tune NVIDIA-Nemotron-3-Nano-4B on verified fixes from training tasks in MIRAGE. On 35 test tasks with unseen user placements, the original agent passed 11% and the fine-tuned agent passed 69%. In a separate study, we keep the model unchanged and improve its harness, the prompts and tools around the model, with instructions that another AI agent wrote from past training runs. On 20 test tasks, success rose from 45% to 75%. Finally, we test the fine-tuned model and the improved harness together on physical radios connected through xCHEM. In two matched tests, the combined agent fixed the fault both times, while the original agent ran out of time both times.

## 내 메모
