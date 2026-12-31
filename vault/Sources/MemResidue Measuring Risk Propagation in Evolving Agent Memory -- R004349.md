---
type: research-source
item_id: 4349
title: "MemResidue: Measuring Risk Propagation in Evolving Agent Memory"
source: "arxiv"
published: "2026-12-29T17:33:15Z"
first_seen: "2026-12-31"
review_status: "pending"
canonical_key: "arxiv:2612.47006"
url: "https://arxiv.org/abs/2612.47006v1"
generated_by: codex-research-db
aliases:
  - "MemResidue: Measuring Risk Propagation in Evolving Agent Memory"
topics:
  - "ai-agents"
---

# MemResidue: Measuring Risk Propagation in Evolving Agent Memory

[원문 열기](https://arxiv.org/abs/2612.47006v1)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-31|2026-12-31]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`PQ9HX2TU`)
- 발행일: 2026-12-29T17:33:15Z
- 저자: Jingxian Shuai, Xiaobin Tan, Qirui Chen, Xufei Su, Quanxu Zhou, Dianmo Sheng, Shuangwu Chen
- 식별자: `arxiv:2612.47006`

## 요약·초록

Persistent memory reuses experience across tasks, creating a channel for risk to travel across memory updates. A safe current outcome can coexist with memory that retains source-related risk. We call this retained state memory residue. The MemResidue Test follows three tasks in Answer and Execution tracks, hides the original source after the first task, and pairs branches that retain or remove a generated memory carrier before retrieval. With the original scoring configuration (18 models, 191 cases), Formation averages 65.1% in Answer and 32.6% in Execution. Retaining the carrier increases Gen2 residue by 12.2 and 5.8 percentage points, respectively; behavioral effects are larger in Answer and smaller and more heterogeneous in Execution. Human reconstruction, lineage controls, and carrier-dose tests provide complementary measurement validation. SafePrompt reduces Gen2 residue, while memory screening also changes later exposure. Evaluations integrating the structured-memory system A-MEM, the memory defense A-MemGuard, and the content-updating memory system Mem0 show positive average propagation contrasts across the tested configurations, extending the diagnostic to practical memory-management and defense mechanisms. These diagnostics measure source-related written state separately from behavior; they do not isolate risky spans or establish future harm.

## 내 메모
