---
type: research-source
item_id: 4310
title: "COGNIFORGE: A Verified Multi-Agent XR Platform for Audit-Traceable Robot Teleoperation, Digital-Twin Arm Control and Incident-Based Safety Training"
source: "openalex"
published: "2026-12-31"
first_seen: "2026-12-30"
review_status: "pending"
canonical_key: "doi:10.22214/ijraset.2026.86274"
url: "https://doi.org/10.22214/ijraset.2026.86274"
generated_by: codex-research-db
aliases:
  - "COGNIFORGE: A Verified Multi-Agent XR Platform for Audit-Traceable Robot Teleoperation, Digital-Twin Arm Control and Incident-Based Safety Training"
topics:
  - "ai-agents"
---

# COGNIFORGE: A Verified Multi-Agent XR Platform for Audit-Traceable Robot Teleoperation, Digital-Twin Arm Control and Incident-Based Safety Training

[원문 열기](https://doi.org/10.22214/ijraset.2026.86274)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-30|2026-12-30]]
- 수집 채널: `openalex`
- 검토 상태: `pending`
- Zotero: created (`FZWHNIHT`)
- 발행일: 2026-12-31
- 저자: Aditya Sharma, Shraddha Vayachal, Sana Shaikh, Anamika Ahuja, Ramya T
- 식별자: `doi:10.22214/ijraset.2026.86274`

## 요약·초록

Robot programming by demonstration promises to remove the programming-language barrier between domain experts and industrial manipulators, but existing systems either require specialized physical instrumentation or reduce the human demonstrator to a single, unbranching hypothesis about intent; separately, the operators who work beside industrial robots still learn the procedures that keep them safe largely from classroom material rather than practice. This paper presents COGNIFORGE, an extended-reality (XR) platform that addresses both. Its core is a nine-node cooperative agent pipeline combining reactive safety reflexes, Belief-Desire-Intention (BDI) planning, contingency-game-style multi-hypothesis motion planning resolved through a Damped Least Squares inverse-kinematics solver, and a dual-path collision validator, with every agent decision recorded in a hash-chained, tamper-evident audit ledger. A systematic verification process found and fixed ten defects in the original WebXR implementation, and an automated benchmark harness replaces the proposal's never-collected human-subject figures with reproducible measurements: 100% task completion across 50 noisy trials, trajectory fidelity of 0.976- 0.983, and server-side finalize latency of at most 63 ms. Verification on physical phones then showed that WebXR's immersive-ar session cannot run inside an embedded Android WebView, and the mobile experience was rebuilt twice: first as a native ARCore application, and finally in Unity with AR Foundation, which adds anchored placement on detected surfaces and five operatortraining scenarios reconstructed from documented robot incidents (Ford 1979, Kawasaki 1981, Volkswagen 2015, Ventra Ionia 2015 and Goseong 2023), each scored against the procedure that would have prevented it. The same application drives a physical five-servo desktop arm built on a Raspberry Pi Pico W: the phone joins the arm's own Wi-Fi network, jogs each joint with holdto-move commands guarded by a 350 ms dead-man timeout and a latched emergency stop, and overlays a digital twin registered to the real arm by a printed marker mat or, without the mat, by manual placement on a detected surface. A Meta Quest virtualreality application is built from the same Unity project by switching the Android XR loader from ARCore to OpenXR at build time. Training and arm control were validated on physical Android phones and the physical arm; the Quest build was verified in a simulated headset and by inspecting the packaged application, but has not yet been run on a headset.

## 내 메모
