---
type: research-source
item_id: 3468
title: "EgoReal2Sim: Generating Physically Grounded Egocentric Interactions via Self-Improving Agentic Simulation"
source: "arxiv"
published: "2026-12-11T07:42:28Z"
first_seen: "2026-12-15"
review_status: "pending"
canonical_key: "arxiv:2612.18100"
url: "https://arxiv.org/abs/2612.18100v1"
generated_by: codex-research-db
aliases:
  - "EgoReal2Sim: Generating Physically Grounded Egocentric Interactions via Self-Improving Agentic Simulation"
topics:
  - "self-evolving-harness"
---

# EgoReal2Sim: Generating Physically Grounded Egocentric Interactions via Self-Improving Agentic Simulation

[원문 열기](https://arxiv.org/abs/2612.18100v1)

## 연결

- 주제: [[vault/Topics/Self-evolving harness]]
- 최초 수집: [[vault/Daily/2026-12-15|2026-12-15]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`6B57HABR`)
- 발행일: 2026-12-11T07:42:28Z
- 저자: Zhiyi Jiang, Yang-Yang Li, Lin Wang, Shijian Wang, Zhaolin Chen, Youyong Kong, Zongyuan Ge, Xuelian Cheng
- 식별자: `arxiv:2612.18100`

## 요약·초록

We present EgoReal2Sim, a physics-grounded agentic framework that generates egocentric hand--object interactions with force labels from real captures and text prompts. For captured interactions, the framework reconstructs them in simulation and modifies their motions to produce novel variations. For interactions without demonstrations, it generates new motions directly from text prompts. Both pathways share a self-improving loop in which physical and visual checks guide generation, successful solutions are retained as reusable experience, and recurring failures drive revisions to shared simulation tools. To provide force supervision for both captured and simulated interactions, our labelling pipeline combines object dynamics with contact and grip priors tailored to each data source to derive hand force labels at every mesh vertex. The labels satisfy Newton--Euler consistency on 98.4% of carried frames from an unseen subject and are validated against calibrated pressure measurements. The self-improving loop raises average generation success from 21.1% to 60.2%. Finally, compared with training on pressure-pad data alone, adding simulated supervision reduces total hand force estimation error on carried frames by 21.3%.

## 내 메모
