---
type: research-source
item_id: 3618
title: "Procedural VFX Generation with AI Agents"
source: "arxiv"
published: "2026-12-14T17:39:20Z"
first_seen: "2026-12-16"
review_status: "pending"
canonical_key: "arxiv:2612.22765"
url: "https://arxiv.org/abs/2612.22765v1"
generated_by: codex-research-db
aliases:
  - "Procedural VFX Generation with AI Agents"
topics:
  - "ai-agents"
---

# Procedural VFX Generation with AI Agents

[원문 열기](https://arxiv.org/abs/2612.22765v1)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-16|2026-12-16]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`UPQFESDN`)
- 발행일: 2026-12-14T17:39:20Z
- 저자: Yuekun Dai, Weifeng Chen, Yijun Li, Xinyu Gong, Dong Liu, Shangchen Zhou, Chen Change Loy
- 식별자: `arxiv:2612.22765`

## 요약·초록

Professional visual effects (VFX) are authored as layered, procedural projects whose components, parameters, and timelines remain editable. Existing generative approaches instead synthesize flattened videos, limiting fine-grained control, reuse, and integration into authoring workflows. We introduce VFXGen, an agentic framework that generates editable 2D and 3D VFX directly as executable Adobe After Effects projects. VFXGen exposes projects through a structured JSON representation and decomposes generation into two stages: a Planner converts a text prompt and reference image into a compositional plan, and an Executor realizes the plan as operations and parameters that reconstruct a valid project. With the same base model, this structured-file interface reduces token consumption by about 90% and project complexity by 70 to 84% compared with GUI- or MCP-based interaction. Since high-quality artist-authored After Effects projects are scarce, we further introduce a hybrid training strategy that learns temporal and spatial structure from Unreal Engine assets, VFX composition from online tutorials, and executable operations and parameters from After Effects projects. We also establish, to our knowledge, the first benchmark for procedural VFX generation, comprising 120 film-compositing and 80 game-style cases, each pairing a text prompt with a reference image. After fine-tuning, VFXGen achieves the highest video-quality score among the compared agents and a 47.8% top-1 user preference, matching or surpassing strong general-purpose coding agents while retaining full editability. These results establish structured project generation as a practical alternative to flattened VFX synthesis.

## 내 메모
