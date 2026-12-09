---
type: research-source
item_id: 3255
title: "Bit Flips in Edge AI: Effects of Quantization, Kernels, and Accelerators on Neural Network Fault Behavior"
source: "kurate"
published: "2026-12-05T21:31:25Z"
first_seen: "2026-12-09"
review_status: "pending"
canonical_key: "arxiv:2612.09186"
url: "http://arxiv.org/abs/2612.09186v1"
generated_by: codex-research-db
aliases:
  - "Bit Flips in Edge AI: Effects of Quantization, Kernels, and Accelerators on Neural Network Fault Behavior"
topics:
  - "edge-computing"
---

# Bit Flips in Edge AI: Effects of Quantization, Kernels, and Accelerators on Neural Network Fault Behavior

[원문 열기](http://arxiv.org/abs/2612.09186v1)

## 연결

- 주제: [[vault/Topics/Edge computing]]
- 최초 수집: [[vault/Daily/2026-12-09|2026-12-09]]
- 수집 채널: `kurate`
- 검토 상태: `pending`
- Zotero: created (`WD5CJI7V`)
- 발행일: 2026-12-05T21:31:25Z
- 저자: Reem Shehayib, Xianling Mu, Peter Kogge
- 식별자: `arxiv:2612.09186`

## 요약·초록

While we have decades of experience with making conventional computing "fault-tolerant", the same is not true of our growing use of AI-based applications where, by their very nature, the results are "probabilistic". Thus, this paper asks which deployment choices determine how a neural network fails under hardware faults, especially for embedded and edge uses. We use a methodical process to inject bit flips into the stored parameters of MobileNetV2 and ResNet-18, trained on HiRISE Mars imagery, as deployed on four platforms: an x86 CPU, an Arm CPU (Raspberry Pi 5), an NVIDIA GPU (TensorRT), and a Hailo-8 dataflow NPU. Outcomes show that the type and severity of "errors" are a strong function of where the fault occurred and what kind of object it affected. Number representation, toolchain, and kernel algorithm all shape how faults become errors, while the processor's instruction set does not. For example, TensorRT's Winograd kernels double ResNet18's severe-fault rate in FP32. We also show that how faults are sampled can reverse conclusions, and we explain this with an analytical model whose predictions our experiments confirm and that applies to other systems. Together, these results represent a start in the development of best practices for the design of robust, dependable AI systems.

## 내 메모
