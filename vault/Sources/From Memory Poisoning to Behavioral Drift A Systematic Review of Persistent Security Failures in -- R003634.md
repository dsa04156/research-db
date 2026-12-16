---
type: research-source
item_id: 3634
title: "From Memory Poisoning to Behavioral Drift: A Systematic Review of Persistent Security Failures in LLM-Based Agents"
source: "openalex"
published: "2026-12-15"
first_seen: "2026-12-16"
review_status: "pending"
canonical_key: "doi:10.5281/zenodo.25203959"
url: "https://doi.org/10.5281/zenodo.25203959"
generated_by: codex-research-db
aliases:
  - "From Memory Poisoning to Behavioral Drift: A Systematic Review of Persistent Security Failures in LLM-Based Agents"
topics:
  - "ai-agents"
---

# From Memory Poisoning to Behavioral Drift: A Systematic Review of Persistent Security Failures in LLM-Based Agents

[원문 열기](https://doi.org/10.5281/zenodo.25203959)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-16|2026-12-16]]
- 수집 채널: `openalex`
- 검토 상태: `pending`
- Zotero: created (`6GSQF8IP`)
- 발행일: 2026-12-15
- 저자: Gavini Yashwanth, Nguyen Tu Linh Vu, Duc Dung Vu, Thi Tam Dan Luong
- 식별자: `doi:10.5281/zenodo.25203959`

## 요약·초록

LLM-based agents now keep memory across turns, sessions and users, and that memory has become a lasting attack surface. This systematic review examines how agent memory is poisoned, how poisoning changes behavior, how its effects persist, and how well current defenses work. Following PRISMA 2020, we searched arXiv, Semantic Scholar, IEEE Xplore, ScienceDirect and SpringerLink for work published from January 2022 to November 2026 with 11 queries, which returned 16,536 records (8,350 unique keyword matches, most of them off-topic). Rule-assisted screening with manual review forwarded 1,668 records; of the 254 whose main subject is a persistent-failure mode, 210 full texts were assessed and 191 studies included, and backward and forward citation searching added 16, for 207 included studies. The 116 studies synthesized in depth are a 100-study reference set, chosen from the 191 with a published scoring rule, quality-assessed and mapped to four research questions, plus the 16 citation-searching studies; the other 91 were coded descriptively to check for selection bias. Poisoning no longer needs write access: ordinary queries, content the agent reads, or the agent's own memory consolidation are enough, with over 95% injection success from queries alone and 90% attack success from five texts among millions. Effects reach answers, tool use and long-run goals while clean-task accuracy stays high, and no study reports a poisoning effect fading on its own. Defenses that preserve provenance through consolidation or gate what memory can authorize report near-zero attack success, whereas content-based filters are often bypassed and few defenses have been tested against adaptive attackers. Because 68 of the 100 reference studies are preprints, several findings await replication. We identify gaps in adaptive evaluation, shared lifecycle metrics, long-horizon measurement and multi-agent defenses. Files: the article (PDF), Supplementary Data Sheet 1 (Excel workbook with the screening database, PRISMA counts, quality assessment, research-question mapping and citation-searching records) and the dated search and screening log. Use of AI assistance is disclosed in the article.

## 내 메모
