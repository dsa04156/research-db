---
type: research-source
item_id: 4283
title: "CRANE: Training-Free Robot Manipulation with a VLM Agent, One Wrist Camera, and One Demonstration per Object"
source: "arxiv"
published: "2026-12-26T17:27:25Z"
first_seen: "2026-12-30"
review_status: "pending"
canonical_key: "arxiv:2612.42946"
url: "https://arxiv.org/abs/2612.42946v1"
generated_by: codex-research-db
aliases:
  - "CRANE: Training-Free Robot Manipulation with a VLM Agent, One Wrist Camera, and One Demonstration per Object"
topics:
  - "self-evolving-harness"
---

# CRANE: Training-Free Robot Manipulation with a VLM Agent, One Wrist Camera, and One Demonstration per Object

[원문 열기](https://arxiv.org/abs/2612.42946v1)

## 연결

- 주제: [[vault/Topics/Self-evolving harness]]
- 최초 수집: [[vault/Daily/2026-12-30|2026-12-30]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`ZEMVPPFU`)
- 발행일: 2026-12-26T17:27:25Z
- 저자: Sunny Raj, Sumit Kumar Jha
- 식별자: `arxiv:2612.42946`

## 요약·초록

Vision-language-action (VLA) models can perform many manipulation tasks from text prompts, but they need large demonstration datasets and fine-tuning for each robot and setting. They are often brittle when the robot, camera placement or scene changes. We present CRANE, a training-free alternative, in which an off-the-shelf vision-language model (VLM) controls a low-cost robot arm through an agent harness. The harness hides joint-level control behind a small set of high-level functions. The VLM plans the task, guides the gripper by visual feedback, and checks progress. Deterministic code handles inverse kinematics, safe motion, and replay of demonstrated object interactions. CRANE needs only a single wrist-mounted camera, with no external cameras, depth sensor, or camera calibration. It needs only one demonstration per object, and it takes all of its safety limits from a short hand-guided recording of the robot's workspace. Because nothing is learned for a specific scene, the system can be moved to a new location or transferred to another robot without retraining. We evaluate CRANE on tasks from the VLA-REPLICA benchmark on the SO-101 arm, following its protocol, and compare against published results for fine-tuned VLAs. Over the benchmark's ten tasks, CRANE succeeds in 120 of 150 trials (0.80), compared with 0.53 for the best fine-tuned VLA, and it scores highest on nine of the ten. The same code, prompts and model run on a second SO-101 arm with a different wrist camera, and succeed there in 27 of 35 trials on seven shared tasks, against 82 of 105 on the first arm. Moved to a kitchen counter without repeating any of its setup, the second arm succeeds in 41 of 50 trials (0.82), against 65 of 80 (0.81) at its first site. Our code and setup instructions are available at https://github.com/sunnyraj10411/CRANE

## 내 메모
