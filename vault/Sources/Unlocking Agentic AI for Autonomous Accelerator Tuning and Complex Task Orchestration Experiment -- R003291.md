---
type: research-source
item_id: 3291
title: "Unlocking Agentic AI for Autonomous Accelerator Tuning and Complex Task Orchestration: Experimental Demonstration of New Capabilities Across Three Facilities"
source: "arxiv"
published: "2026-12-08T04:00:49Z"
first_seen: "2026-12-10"
review_status: "pending"
canonical_key: "arxiv:2612.12438"
url: "https://arxiv.org/abs/2612.12438v1"
generated_by: codex-research-db
aliases:
  - "Unlocking Agentic AI for Autonomous Accelerator Tuning and Complex Task Orchestration: Experimental Demonstration of New Capabilities Across Three Facilities"
topics:
  - "ai-agents"
---

# Unlocking Agentic AI for Autonomous Accelerator Tuning and Complex Task Orchestration: Experimental Demonstration of New Capabilities Across Three Facilities

[원문 열기](https://arxiv.org/abs/2612.12438v1)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-10|2026-12-10]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`JTVB2QFS`)
- 발행일: 2026-12-08T04:00:49Z
- 저자: Gianluca Martino, Zhe Zhang, Zihan Zhu, Ryan Roussel, Zack Buschmann, Sean Gasiorowski, Juan Pablo Gonzalez-Aguilera, Kirk Iliev, Dylan Kennedy, Samuel Klein, Simon C. Leemann, Ryan Loney, Aaron Reed, Thorsten Hellert, Daniel Ratner, Auralee L. Edelen
- 식별자: `arxiv:2612.12438`

## 요약·초록

Autonomous AI agents built on large language models have begun to carry out scientific work, but they are not generally trusted to control large experimental facilities, such as particle accelerators. At accelerators, online optimizers are available in many control rooms and have been demonstrated on well-defined tuning problems. But the work around each run is still manual. An operator judges the machine state, chooses the task, sets variables, constraints, algorithm and hyperparameters, and decides what to do with the result. So these tools are used less than they could be. We call this the "orchestration gap." We close it by giving these decisions to an agent built with the Osprey framework, in which a large language model calls tools. The agent drives optimizers, and an operator approves each plan first. We tested the same software stack on a different task at each of three facilities. At LCLS, the agent chose algorithms and hyperparameters and extended the tuning step by step to quadrupoles along the linac, increasing the FEL pulse intensity. At FACET-II, it ran the injector start-up tasks in sequence and decided after each one whether to repeat it, completing start-up faster than operators typically do. At the ALS, it assessed whether the injector needed tuning, then planned and carried out a refinement of the RF phases that increased the transfer-line charge. In each case, beam quality and tuning speed were comparable to or better than operator-level performance.

## 내 메모
