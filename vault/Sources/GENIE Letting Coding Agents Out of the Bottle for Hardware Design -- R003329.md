---
type: research-source
item_id: 3329
title: "GENIE: Letting Coding Agents Out of the Bottle for Hardware Design"
source: "arxiv"
published: "2026-12-09T14:21:59Z"
first_seen: "2026-12-11"
review_status: "pending"
canonical_key: "arxiv:2612.15051"
url: "https://arxiv.org/abs/2612.15051v1"
generated_by: codex-research-db
aliases:
  - "GENIE: Letting Coding Agents Out of the Bottle for Hardware Design"
topics:
  - "self-evolving-harness"
---

# GENIE: Letting Coding Agents Out of the Bottle for Hardware Design

[원문 열기](https://arxiv.org/abs/2612.15051v1)

## 연결

- 주제: [[vault/Topics/Self-evolving harness]]
- 최초 수집: [[vault/Daily/2026-12-11|2026-12-11]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`TJQ8UXEJ`)
- 발행일: 2026-12-09T14:21:59Z
- 저자: Maximilian Jakob Heer, Andrei Girjoaba, Yongjun He, Luhao Liu, Benjamin Ramhorst, Gustavo Alonso, Jonas Dann
- 식별자: `arxiv:2612.15051`

## 요약·초록

FPGAs are used in datacenters, scale-up machines, as Smart-NICs and accelerators, and to prototype hardware designs. Yet, in spite of their widespread use, programming them requires deep hardware expertise and remains a difficult task. While LLM-based coding agents are increasingly automating the development of system software, hardware presents a far larger design space governed by strict multi-objective constraints requiring throughput, timing closure, resource fit, and host compatibility simultaneously. We hypothesize that shells and agents are complementary: the shell confines the design space to a small set of predefined interfaces, and the agent builds the application logic against them. To test this idea, we present GENIE, an agentic system that raises the level of abstraction from standardized hardware interfaces to plain-English application intent, turning behavioral descriptions into deployable accelerators. Built on the open-source Coyote v2 shell, GENIE pairs interactive specification disambiguation with a sandboxed design loop that uses shell-accurate simulation and data-rich performance feedback to iterate toward designs that are correct, fast, and compatible out of the box with existing software stacks. We evaluate GENIE on four typical datacenter tasks with open- and closed-weight models, vendor-native and open-source agent harnesses, and both RTL and HLS as implementation languages. Across 75 design sessions with Claude models, 91% delivered an accelerator that works correctly on the FPGA and 72% came within 10% of the throughput target, for at most a few tens of dollars per session. GENIE thus makes hardware specialization a routine design decision rather than a multi-year engineering effort.

## 내 메모
