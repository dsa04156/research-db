---
type: research-source
item_id: 3454
title: "FuxiElastic: Elastic Resource Management for Large-Scale Multi-Tenant Serverless Computing in Alibaba Cloud"
source: "kurate"
published: "2026-12-10T14:12:31Z"
first_seen: "2026-12-14"
review_status: "pending"
canonical_key: "arxiv:2612.16813"
url: "http://arxiv.org/abs/2612.16813v1"
generated_by: codex-research-db
aliases:
  - "FuxiElastic: Elastic Resource Management for Large-Scale Multi-Tenant Serverless Computing in Alibaba Cloud"
topics:
  - "cloud-infrastructure"
---

# FuxiElastic: Elastic Resource Management for Large-Scale Multi-Tenant Serverless Computing in Alibaba Cloud

[원문 열기](http://arxiv.org/abs/2612.16813v1)

## 연결

- 주제: [[vault/Topics/Cloud infrastructure]]
- 최초 수집: [[vault/Daily/2026-12-14|2026-12-14]]
- 수집 채널: `kurate`
- 검토 상태: `pending`
- Zotero: created (`FXUUXAMK`)
- 발행일: 2026-12-10T14:12:31Z
- 저자: Yuhao Lin, Xianyang Zhao, Jiawei Shen, Zhi Li, Mingyan Shao, Xiduo Tian, Junqing Xiao, Pengyang Hou
- 식별자: `arxiv:2612.16813`

## 요약·초록

Serverless computing has become a major cloud service due to its good usability and high flexibility. However, our long-term operational experience with Alibaba Cloud MaxCompute shows that managing resources for serverless clusters is challenging due to dynamic user workloads, high scaling overheads, and unexpected failures that violate SLAs. To tackle these challenges, we design and implement FuxiElastic, a resource scheduling service for production serverless platforms that integrates adaptive quota management, efficient resource scaling, and proactive SLA guarantees. Specifically, for multi-tenant quota management, FuxiElastic employs a red-black tree based max-min fairness algorithm to allocate resources quickly and fairly, providing adaptive maximum quota recommendations and automatic quota adjustment for users. To enable efficient scaling, FuxiElastic introduces an adaptive scaling mechanism on Elastic Compute Service (ECS), combining image-based fast scaling, minimum lifetime control, and request smoothing to improve responsiveness, enhance resource utilization, and support elastic distributed data processing. FuxiElastic defines quota satisfaction based SLAs and enables SLA-aware overselling to improve cluster utilization, while providing dynamic real-time resource compensation during cluster failures to maintain SLA compliance. Extensive experimental results show that FuxiElastic improves cluster resource utilization and user request fulfillment, reduces costs, provides fast elastic scaling, and meets the expected completion time upon failures.

## 내 메모
