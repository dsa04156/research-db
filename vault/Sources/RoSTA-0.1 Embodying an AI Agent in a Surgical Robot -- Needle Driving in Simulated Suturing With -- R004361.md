---
type: research-source
item_id: 4361
title: "RoSTA-0.1: Embodying an AI Agent in a Surgical Robot -- Needle Driving in Simulated Suturing Without Task Training"
source: "arxiv"
published: "2026-12-29T09:09:51Z"
first_seen: "2026-12-31"
review_status: "pending"
canonical_key: "arxiv:2612.46256"
url: "https://arxiv.org/abs/2612.46256v1"
generated_by: codex-research-db
aliases:
  - "RoSTA-0.1: Embodying an AI Agent in a Surgical Robot -- Needle Driving in Simulated Suturing Without Task Training"
topics:
  - "ai-agents"
---

# RoSTA-0.1: Embodying an AI Agent in a Surgical Robot -- Needle Driving in Simulated Suturing Without Task Training

[원문 열기](https://arxiv.org/abs/2612.46256v1)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-31|2026-12-31]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`J4XFUXNM`)
- 발행일: 2026-12-29T09:09:51Z
- 저자: Yechan Seo, Dongho Yee, Seong Jeong, Hyuk Choi, Kyu Eun Lee, Hyoun-Joong Kong
- 식별자: `arxiv:2612.46256`

## 요약·초록

Can a general-purpose AI agent, given a surgical robot as its body, take the role of the surgeon without being trained to suture? We gave a multimodal model with frozen weights the controls of a surgical console and command of both arms of a simulated surgical robot, and tested whether it can perform the central part of suturing by itself: a complete needle pass, from picking up the needle through both wound lips to extraction. The agent, RoSTA-0.1 (Robotic Surgical Task Agent), looks at stereo endoscope pictures, measures by pointing and writes its own trajectories as mathematics: the six-degree-of-freedom motion and jaw opening of both instruments as continuous functions of time. To pierce tissue, it turns the needle about the centre of the circle fitted to its own marks. The agent is not told where the needle or the tissue is and calls no trained skill. It receives written instructions with rules from development and a worked example in numbers; safety checks can refuse a motion. The simulator, with two da Vinci Research Kit arms, was built from endoscope video and instrument-sensor recordings of human suturing on a phantom. During development, lessons from failures were written into the instructions, tools and checks. Of four versions of this written experience run on the same three new scenes, the earliest completed all twelve steps on none and the two latest on all three, but only one of the twelve runs was clean. In the evaluation, with scenes, budget and scoring fixed beforehand, on 12 other new scenes, one attempt each, RoSTA-0.1 completed all twelve steps on 9 and a clean pass, without any safety violation, on 6 (50%; exact 95% interval 21--79%). The other runs exceeded limits on thread or steel contact, lost or misread the needle, or held it at too large an angle. The study covers one model and one rule-based simulator and does not show performance on a physical robot.

## 내 메모
