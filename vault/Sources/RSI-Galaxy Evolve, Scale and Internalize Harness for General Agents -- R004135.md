---
type: research-source
item_id: 4135
title: "RSI-Galaxy: Evolve, Scale and Internalize Harness for General Agents"
source: "arxiv"
published: "2026-12-24T18:21:59Z"
first_seen: "2026-12-28"
review_status: "pending"
canonical_key: "arxiv:2612.41368"
url: "https://arxiv.org/abs/2612.41368v1"
generated_by: codex-research-db
aliases:
  - "RSI-Galaxy: Evolve, Scale and Internalize Harness for General Agents"
topics:
  - "self-evolving-harness"
---

# RSI-Galaxy: Evolve, Scale and Internalize Harness for General Agents

[원문 열기](https://arxiv.org/abs/2612.41368v1)

## 연결

- 주제: [[vault/Topics/Self-evolving harness]]
- 최초 수집: [[vault/Daily/2026-12-28|2026-12-28]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`5NFM5UN8`)
- 발행일: 2026-12-24T18:21:59Z
- 저자: Yingxin Li, Mingqiao Liu, Kaiyu Jiang, Yiyang Fan, Muxi Diao, Lele Yang, Chunyang Li, Xikai Liu, Xiaohui Chen, Bin Wen, Tingting Gao
- 식별자: `arxiv:2612.41368`

## 요약·초록

Reliable execution of long-horizon LLM agents in complex tool-use environments depends decisively on the surrounding agent harness - the scaffold governing prompts, planning, tools, memory, and context engineering. We address this in RSI-Galaxy (Evolve, Scale and Internalize Harness for General Agents), a recursive self-improvement framework unifying three coupled stages. First, Evolve pins invariant mechanics in a plug-and-play Fixed Main Loop and optimizes five selectively activated modules - Prompt, Plan, Tool, Memory, and Compact - per task via a bounded Generate $\to$ Analyze $\to$ Evolve loop. Second, Scale aggregates 1,000+ open-source Model Context Protocol (MCP) services into the verifiable RSI-Task Galaxy (10,000+ tasks) and grows a combinatorially diverse RSI-Harness Galaxy. Third, Internalize performs train-time harness distillation, converting diverse, high-efficiency passing traces - including hard cases unreachable by static retries - into one general agent via supervised fine-tuning. At test time on DeepSeek-V4.1-Flash-1017, plug-and-play evolution atop ReAct lifts AutomationBench (+6.33 pp), MCPMark Verified (+5.51 pp), and SkillsBench (+4.79 pp), and reproduces gains on Codex (avg. +4.48 pp), concentrated on non-Easy tasks. At collection scale, bounded evolution lifts training-pool coverage from 52.4% at $h_0$ to 79.5% (+27.1 pp across $h_1$--$h_5$, vs. 47.8% for static harness pass@4; 65.4% on 0/4 hard cases), cutting median turns 1.67$\times$ (40 $\to$ 24) and SFT length (155.9k $\to$ 126.6k). Internalized into Qwen3.6-27B, task-by-harness scaling beats Static Pass@4 across all three benchmarks - MCPMark 79.53 (vs. 73.23), AutomationBench 52.33 (vs. 47.17), and SkillsBench 62.92 (vs. 49.26; avg. 64.93 vs. 56.55) - under native harnesses.

## 내 메모
