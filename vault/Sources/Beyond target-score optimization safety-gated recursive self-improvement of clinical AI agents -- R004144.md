---
type: research-source
item_id: 4144
title: "Beyond target-score optimization: safety-gated recursive self-improvement of clinical AI agents"
source: "arxiv"
published: "2026-12-24T17:27:04Z"
first_seen: "2026-12-28"
review_status: "pending"
canonical_key: "arxiv:2612.41292"
url: "https://arxiv.org/abs/2612.41292v1"
generated_by: codex-research-db
aliases:
  - "Beyond target-score optimization: safety-gated recursive self-improvement of clinical AI agents"
topics:
  - "self-evolving-harness"
  - "ai-agents"
---

# Beyond target-score optimization: safety-gated recursive self-improvement of clinical AI agents

[원문 열기](https://arxiv.org/abs/2612.41292v1)

## 연결

- 주제: [[vault/Topics/Self-evolving harness]], [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-28|2026-12-28]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`UJSRVKED`)
- 발행일: 2026-12-24T17:27:04Z
- 저자: Suyang Xi, Songtao Hu, Shansong Wang, Mojtaba Safari, Mingzhe Hu, Qiyi Xie, Chenxi Yang, Luke del Balzo, Zhaolin Chen, Xiaofeng Yang
- 식별자: `arxiv:2612.41292`

## 요약·초록

Recursive self-improvement lets artificial intelligence agents rewrite their own programs and the procedures that generate those rewrites. In clinical decision-making, however, an edit that corrects one decision can break others, and a rising target score cannot reveal whether the editing procedure has improved or patches have merely accumulated. Here we present ClinEvolve, in which a sandboxed meta-agent repairs executable clinical decision programs from observed failures and rewrites its own repair program, accepting each change only if it passes prespecified safety gates on held-out patients. Across 2,400 patients with acute abdominal conditions, ClinEvolve reduced treatment-guideline errors from 32.6% to 23.3%, with the proportion of patients given newly incorrect decisions (10.1%) close to the rerun variability of an unchanged agent (9.7%). Removing the safety gates and version archive yielded larger target gains but nearly doubled this proportion. After every evolved task program was deleted, the self-modified repairer still reduced treatment-guideline errors in a fresh agent by 10.5 percentage points, compared with 7.3 for the original repairer, and retained its advantage on a different model backbone. A repairer that improved itself using feedback from 64 patients also outperformed the original on diseases withheld from evolution. Lineage-guided search, which selects versions by their descendants' gains rather than their own scores, outperformed greedy search, and both repairers improved task success in an independent electronic health record environment. Clinical self-improvement should therefore be judged by what each edit breaks and whether the editing process itself improves, not by target-score gains alone.

## 내 메모
