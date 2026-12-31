---
type: research-source
item_id: 4358
title: "MCP-TRIDENT: Finding MCP Server Vulnerabilities through Repository-Adaptive Query Synthesis"
source: "arxiv"
published: "2026-12-29T11:37:21Z"
first_seen: "2026-12-31"
review_status: "pending"
canonical_key: "arxiv:2612.46434"
url: "https://arxiv.org/abs/2612.46434v1"
generated_by: codex-research-db
aliases:
  - "MCP-TRIDENT: Finding MCP Server Vulnerabilities through Repository-Adaptive Query Synthesis"
topics:
  - "ai-agents"
---

# MCP-TRIDENT: Finding MCP Server Vulnerabilities through Repository-Adaptive Query Synthesis

[원문 열기](https://arxiv.org/abs/2612.46434v1)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-31|2026-12-31]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`9WFXATX2`)
- 발행일: 2026-12-29T11:37:21Z
- 저자: Shiwu Zhao, Yeting Li, Xingchen Chen, Ze Jin, Guoqiang Zheng, Yuheng Xie, Yuling Liu, Qixu Liu
- 식별자: `arxiv:2612.46434`

## 요약·초록

Model Context Protocol (MCP) connects AI agents to external systems, but vulnerabilities in otherwise trusted server code can expose sensitive operations to untrusted inputs. Detecting such flaws is challenging because inputs arrive through multiple MCP capabilities and server interfaces, while their paths to sensitive operations depend on each repository's implementation. We present MCP-TRIDENT, a repository-adaptive approach to detecting vulnerabilities in MCP servers. It identifies externally influenced inputs in MCP capabilities and server-facing interfaces, combines reusable CodeQL models with repository-specific query generation to recover candidate data flows, and assesses each flow against capability intent and security checks. We also construct MCP-RepoCVE, a benchmark of 129 disclosed CVEs organized into 114 vulnerable-patched version pairs. On this benchmark, MCP-TRIDENT achieves a best-observed recall of 91.47% and F1 score of 79.46%, while avoiding false positives on patched versions for up to 90 of the 129 CVEs. An ablation study shows that repository-adaptive query generation improves detection, and further analysis shows strong performance across diverse MCP entry points and code-flow complexities.

## 내 메모
