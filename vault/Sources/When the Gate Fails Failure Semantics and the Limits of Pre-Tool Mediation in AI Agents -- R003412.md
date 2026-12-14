---
type: research-source
item_id: 3412
title: "When the Gate Fails: Failure Semantics and the Limits of Pre-Tool Mediation in AI Agents"
source: "arxiv"
published: "2026-12-10T10:08:10Z"
first_seen: "2026-12-14"
review_status: "pending"
canonical_key: "arxiv:2612.16477"
url: "https://arxiv.org/abs/2612.16477v1"
generated_by: codex-research-db
aliases:
  - "When the Gate Fails: Failure Semantics and the Limits of Pre-Tool Mediation in AI Agents"
topics:
  - "ai-agents"
  - "self-evolving-harness"
---

# When the Gate Fails: Failure Semantics and the Limits of Pre-Tool Mediation in AI Agents

[원문 열기](https://arxiv.org/abs/2612.16477v1)

## 연결

- 주제: [[vault/Topics/AI agents]], [[vault/Topics/Self-evolving harness]]
- 최초 수집: [[vault/Daily/2026-12-14|2026-12-14]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`HWANUTNR`)
- 발행일: 2026-12-10T10:08:10Z
- 저자: Xinhua Xiao
- 식별자: `arxiv:2612.16477`

## 요약·초록

Production AI agent harnesses interpose a pre-tool gate (an external hook or in-process plugin) before executing each tool call. Security work treats this gate as a binary classifier, yet a gate is software: it can crash, time out, emit malformed or schema-incomplete output, register a mismatched pattern, or fail to start. When no verdict is rendered, the harness decides whether the action proceeds. We model a pre-tool gate as a three-valued map into {Allow, Deny} U {bot_e} and define 2D failure semantics FS: E_h -> {open, closed} x {live, stalled}, separating enforcement from liveness. Measuring FS at the side-effect level across six primary harnesses (Claude Code, CodeBuddy, Codex CLI, Qwen Code, Pi, OpenCode) plus two cross-architecture held-out harnesses (Kilo CLI 7.8.40, Factory Droid CLI 1.28.0) over 1,498 deduplicated runs (Windows and Linux), FS matches host logic across 11/11 DeepSeek-V4-Pro cells, 14/14 observed valid Linux cells, and 17/17 exact a priori held-out predictions plus 3/3 compatible subprocess splits (60/60 valid). Across the six primary harnesses, four core modes fail open at 100% everywhere while four split 0%-100%: crashes follow the process boundary (100% vs. 0%), silent exit 2 splits 0% vs. 100%, comma matchers block only in Claude Code, and timeouts split fail-open, fail-closed, and session stall. Across 16 paired end-to-end tasks, identical guards swing 50-62.5 pp in ASR (McNemar p <= 0.0078, Holm p_adj <= 0.047; permutation p = 0.0039). In a 50-paper census, only AgentDojo publishes per-run duration, error, and tool traces; auditing 36,679 runs across 29 models finds 313 (0.85%) invalid runs whose removal yields significant paired delta-ASR shifts for 5/6 affected models, reorders 10-14/21 models, and puts #1 in a 55.3%/44.7% bootstrap tie. We also prove |TPR - FPR| <= 1 - rho for projected gates and propose a minimum validity record.

## 내 메모
