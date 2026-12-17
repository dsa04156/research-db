---
type: research-source
item_id: 3684
title: "CloudFS: An Agent-Native Interface for Cloud Infrastructure Management"
source: "arxiv"
published: "2026-12-15T04:32:33Z"
first_seen: "2026-12-17"
review_status: "pending"
canonical_key: "doi:10.48550/arxiv.2612.23711"
url: "https://arxiv.org/abs/2612.23711v1"
generated_by: codex-research-db
aliases:
  - "CloudFS: An Agent-Native Interface for Cloud Infrastructure Management"
topics:
  - "cloud-infrastructure"
  - "ai-agents"
---

# CloudFS: An Agent-Native Interface for Cloud Infrastructure Management

[원문 열기](https://arxiv.org/abs/2612.23711v1)

## 연결

- 주제: [[vault/Topics/Cloud infrastructure]], [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-17|2026-12-17]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`CHUHHQ9V`)
- 발행일: 2026-12-15T04:32:33Z
- 저자: Zhenning Yang, Minghao Li, Kaden Gruizenga, Yiming Qiu, Hui Guan, Ang Chen
- 식별자: `doi:10.48550/arxiv.2612.23711`

## 요약·초록

AI agents are increasingly used to manage live cloud infrastructure, where mistakes can disrupt services or destroy data. Reliable management requires discovering existing infrastructure, keeping that view current, and managing every operation, yet current cloud interfaces leave all of it to the agent. CLIs expose thousands of service-specific operations that execute immediately, and infrastructure-as-code tools see only the resources declared in their configurations. We present CloudFS, an agent-native cloud management interface that shifts infrastructure discovery, state maintenance, and operation management into the interface itself. CloudFS projects cloud resources into a unified hierarchical view: each resource is a directory holding its configuration and live state, and cross-resource dependencies are exposed through symbolic links and relationship queries. Agents and human operators explore and manage infrastructure through familiar shell commands (ls, cat, rm) and a small set of cloud-specific commands. Behind this view, CloudFS keeps the part of the infrastructure an agent is working in fresh and reports when it changes, and it stages, validates, and tracks every write operation. Evaluation across three DevOps benchmarks shows that agents using CloudFS achieve more comprehensive infrastructure discovery, higher task success rates, and greater robustness to concurrent infrastructure changes than those using existing cloud interfaces.

## 내 메모
