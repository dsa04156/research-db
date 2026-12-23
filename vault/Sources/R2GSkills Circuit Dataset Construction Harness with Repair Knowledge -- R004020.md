---
type: research-source
item_id: 4020
title: "R2GSkills: Circuit Dataset Construction Harness with Repair Knowledge"
source: "arxiv"
published: "2026-12-19T14:03:43Z"
first_seen: "2026-12-23"
review_status: "pending"
canonical_key: "arxiv:2612.32188"
url: "https://arxiv.org/abs/2612.32188v1"
generated_by: codex-research-db
aliases:
  - "R2GSkills: Circuit Dataset Construction Harness with Repair Knowledge"
topics:
  - "self-evolving-harness"
---

# R2GSkills: Circuit Dataset Construction Harness with Repair Knowledge

[원문 열기](https://arxiv.org/abs/2612.32188v1)

## 연결

- 주제: [[vault/Topics/Self-evolving harness]]
- 최초 수집: [[vault/Daily/2026-12-23|2026-12-23]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`BXAHXABU`)
- 발행일: 2026-12-19T14:03:43Z
- 저자: Shan Shen, Ao Yang, Zewei Zhou, Yue Yuan, Yule Sheng, Ruichao He, Danyang Zhang, Daying Sun
- 식별자: `arxiv:2612.32188`

## 요약·초록

Learning from circuit layouts requires diverse datasets that preserve spatial geometry and circuit connectivity. Existing datasets and EDA agents address complementary stages, but corpus expansion still requires repeated source qualification, physical repair, and representation verification. We present R2GSkills, an extensible agent harness that automatically acquires open-source RTL and converts qualified designs into verified image and graph datasets. The Repair Knowledge Base (RKB) lets users apply validated recipes to new designs and contribute fixes for newly encountered failures. Reusable converters generate images and graphs at multiple physical-design stages. Independent validators compare these outputs with raw EDA artifacts to catch errors that tensor shapes alone cannot reveal. Compared with LLM-only repair using the same model and EDA tools, the harness raises repair success on 1,198 eligible baseline failures from 47.8% to 82.0% with DeepSeek and from 77.9% to 88.7% with GPT. Mean API cost per case falls from \$0.178 to \$0.045 with DeepSeek and from \$0.229 to \$0.088 with GPT. On all 120 test designs, R2GSkills passes every image and graph check. None of the converters developed with GPT or DeepSeek passes the full set of image checks or the full set of graph checks on any test design. We have released the dataset, which currently contains 6,010 physical implementations of 1,795 RTL designs across four platforms: ASAP7, Nangate45, SKY130HD, GF180. The same acquisition and conversion procedures can extend the dataset to any open-source designs.

## 내 메모
