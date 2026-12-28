---
type: research-source
item_id: 4134
title: "Cross-Carrier Composition Attacks: A Novel Attack Surface in Pluggable LLM Agent Harnesses"
source: "arxiv"
published: "2026-12-24T18:37:23Z"
first_seen: "2026-12-28"
review_status: "pending"
canonical_key: "arxiv:2612.41397"
url: "https://arxiv.org/abs/2612.41397v1"
generated_by: codex-research-db
aliases:
  - "Cross-Carrier Composition Attacks: A Novel Attack Surface in Pluggable LLM Agent Harnesses"
topics:
  - "self-evolving-harness"
---

# Cross-Carrier Composition Attacks: A Novel Attack Surface in Pluggable LLM Agent Harnesses

[원문 열기](https://arxiv.org/abs/2612.41397v1)

## 연결

- 주제: [[vault/Topics/Self-evolving harness]]
- 최초 수집: [[vault/Daily/2026-12-28|2026-12-28]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`WMHNPBXF`)
- 발행일: 2026-12-24T18:37:23Z
- 저자: Muchan Deng, Xiaoyu Zhang, Shuai Wang, Chao Shen
- 식별자: `arxiv:2612.41397`

## 요약·초록

A pluggable LLM agent harness extends its capabilities with third-party components from different carriers, namely skills, memory, and MCP tools. Prior work has proposed defenses for such components, but most apply to a single carrier. In this paper, we reveal cross-carrier composition attacks, a new class of threats in which two modified components from different carriers each pass their own security review and cause no violation individually, yet violate a security boundary when used together in a single task. To study this attack surface systematically, we specify the threat model and build CrossCraft, an automated red-teaming framework. CrossCraft decomposes a target violation into complementary parts and embeds them in existing components from two different carriers. It further maintains a generation memory that accumulates validation feedback to guide later attempts. Across all three carrier pairings, the attacks constructed by CrossCraft succeed in 50.8% of the runs on a held-out model, both components of every pair evade the state-of-the-art detectors for their carriers, and the completion rate of the modified components on their original tasks drops by only 2.8% in absolute terms. We therefore call on the community to recognize this emerging attack surface and develop defenses against harmful interactions across carriers.

## 내 메모
