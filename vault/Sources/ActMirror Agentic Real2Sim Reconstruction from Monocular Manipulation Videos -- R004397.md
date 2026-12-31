---
type: research-source
item_id: 4397
title: "ActMirror: Agentic Real2Sim Reconstruction from Monocular Manipulation Videos"
source: "arxiv"
published: "2026-12-30T09:07:21Z"
first_seen: "2027-01-01"
review_status: "pending"
canonical_key: "arxiv:2612.48047"
url: "https://arxiv.org/abs/2612.48047v1"
generated_by: codex-research-db
aliases:
  - "ActMirror: Agentic Real2Sim Reconstruction from Monocular Manipulation Videos"
topics:
  - "self-evolving-harness"
---

# ActMirror: Agentic Real2Sim Reconstruction from Monocular Manipulation Videos

[원문 열기](https://arxiv.org/abs/2612.48047v1)

## 연결

- 주제: [[vault/Topics/Self-evolving harness]]
- 최초 수집: [[vault/Daily/2027-01-01|2027-01-01]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`QS2PW4R9`)
- 발행일: 2026-12-30T09:07:21Z
- 저자: Tianyu Xiong, Yi Lu, Qiu Shen, Xun Cao
- 식별자: `arxiv:2612.48047`

## 요약·초록

Reconstructing interactive 3D workspaces and object motion from monocular videos of human manipulation offers a scalable Real2Sim bridge for robot learning. Yet hands often occlude the surfaces they grasp, and the objects and constraints that matter vary across tasks. We present ActMirror, an open-ended agent harness for recovering editable scenes and synchronized hand--object motion. ActMirror pairs a specialized hand estimator with a multimodal coding agent that designs a reconstruction procedure for each video and revises geometry, solvers, or tests in response to visual and geometric feedback. Reliable hand estimates guide scene fitting, and grasp geometry in turn helps resolve wrist depth. Objects fitted jointly retain independently editable geometry and trajectories. On ten HOT3D clips, ActMirror reduces mean camera-space hand joint error from 21.38 mm for FAH-L to 18.27 mm. All 20 target objects pass independent edit checks. In MuJoCo, the recovered trajectories support dual-arm coordination and policy learning across layouts. We further combine an object's geometry and motion from separate videos to train a robot to perform the demonstrated task with a different grasp.

## 내 메모
