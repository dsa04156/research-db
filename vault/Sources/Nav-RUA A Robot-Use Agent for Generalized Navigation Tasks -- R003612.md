---
type: research-source
item_id: 3612
title: "Nav-RUA: A Robot-Use Agent for Generalized Navigation Tasks"
source: "arxiv"
published: "2026-12-13T07:10:34Z"
first_seen: "2026-12-16"
review_status: "pending"
canonical_key: "arxiv:2612.20497"
url: "https://arxiv.org/abs/2612.20497v1"
generated_by: codex-research-db
aliases:
  - "Nav-RUA: A Robot-Use Agent for Generalized Navigation Tasks"
topics:
  - "self-evolving-harness"
---

# Nav-RUA: A Robot-Use Agent for Generalized Navigation Tasks

[원문 열기](https://arxiv.org/abs/2612.20497v1)

## 연결

- 주제: [[vault/Topics/Self-evolving harness]]
- 최초 수집: [[vault/Daily/2026-12-16|2026-12-16]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`NIMQQ9BW`)
- 발행일: 2026-12-13T07:10:34Z
- 저자: Lei Zhang
- 식별자: `arxiv:2612.20497`

## 요약·초록

A practical indoor service robot must handle diverse, sequential requests -- mapping an unfamiliar home, recalling a previously observed object, searching for a new target from scratch, or following natural-language route instructions -- without retraining per task or discarding spatial knowledge between sessions. We present Nav-RUA, a training-free Robot-Use Agent harness that unifies all four navigation behaviors on a single frozen vision-language model (DeepSeek-V4.1-Flash) over a shared Model Context Protocol (MCP) tool server and a reloadable, per-scene Persistent Scene Atlas. Unlike isolated single-task pipelines, Nav-RUA treats spatial memory as cross-task knowledge constructed in two parallel layers inside one canonical-frame SQLite database: a metric-topological layer (log-odds occupancy grid and Generalized Voronoi Diagram frontiers) and a semantic keyframe layer (4D spatially hashed RGB-D keyframes asynchronously annotated with rooms and points of interest by a non-blocking FIFO VLM worker). Evaluated zero-shot with cleared maps per episode, the exact same harness reaches 63.0% SR / 40.2 SPL (3.84 m geodesic NE) on R2R-CE OpenNav-100 and 58.0% SR / 24.8 SPL on 100 MP3D ObjectNav episodes under our custom subset protocol. In a separate sequential ObjectNav run, the agent queried a retained scene atlas in all 89 episodes with a pre-existing map and inspected stored RGB keyframes in 81 of them. We further report offline action-budget sensitivity, exact outcome diagnostics, and a balanced visual failure audit distinguishing genuine agent errors from potential benchmark mismatches.

## 내 메모
