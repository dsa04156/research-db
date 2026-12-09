---
type: research-source
item_id: 3168
title: "RSI4S-Bench: Benchmarking Recursive Self-Improvement for Science"
source: "arxiv"
published: "2026-12-07T10:28:59Z"
first_seen: "2026-12-09"
review_status: "pending"
canonical_key: "arxiv:2612.10785"
url: "https://arxiv.org/abs/2612.10785v1"
generated_by: codex-research-db
aliases:
  - "RSI4S-Bench: Benchmarking Recursive Self-Improvement for Science"
topics:
  - "self-evolving-harness"
  - "ai-agents"
---

# RSI4S-Bench: Benchmarking Recursive Self-Improvement for Science

[원문 열기](https://arxiv.org/abs/2612.10785v1)

## 연결

- 주제: [[vault/Topics/Self-evolving harness]], [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-09|2026-12-09]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`NQT5RKK2`)
- 발행일: 2026-12-07T10:28:59Z
- 저자: Munan Ning, Yuwei Niu, Hao Li, Jiayu Yao, Kunpeng Ning, Meng Cao, Yuyang Liu, Yonghong Tian, Li Yuan
- 식별자: `arxiv:2612.10785`

## 요약·초록

Long-horizon scientific research requires AI agents that collect data, run experiments, and refine their methods. Recursive self-improvement (RSI) extends this capability from improving scientific solutions to improving the programs that produce them, including the self-improver itself. However, how well current models can do this in science remains unclear: existing benchmarks either fix the agent design or study RSI in machine learning and robotics. We introduce RSI4S-Bench, a benchmark for evaluating RSI across 48 research projects in five scientific domains. Agents start with limited data, request more labels or experiments along the way, and revise their research programs under a shared budget. We evaluate three levels, with a Meta Agent as the self-improver: improving the research program under a fixed Meta Agent (L3), letting the Meta Agent modify itself (L4), and transferring evolved agents to new tasks (L5). Across seven LLMs (three proprietary and four open-weight), frontier proprietary models lead overall: Gemini-4-Argon tops L3 and L4 (86% L3 win share versus at most 52% for open-weight models), while Qwen4-Max leads in medicine and at L5. Trajectory analysis shows that Gemini-4-Argon acquires labels in stages and builds new scientific representations, whereas Deepseek-4.1-Flash keeps refining its current method. Yet no model reliably improves how it does research: self-modification (L4) brings no net gain over L3 for strong or weak models, and transfer (L5) improves only 22 of 42 downstream comparisons, one of six for Gemini-4-Argon. Performing research well and improving how one performs research are thus distinct capabilities, and RSI4S-Bench measures both. Code and benchmark are available at https://github.com/PKU-YuanGroup/RSI4S.

## 내 메모
