---
type: research-source
item_id: 3344
title: "EchoPed-Agent: A Traceable Multi-Agent Framework for Pediatric Echocardiography Diagnosis"
source: "arxiv"
published: "2026-12-09T13:06:29Z"
first_seen: "2026-12-11"
review_status: "pending"
canonical_key: "arxiv:2612.14933"
url: "https://arxiv.org/abs/2612.14933v1"
generated_by: codex-research-db
aliases:
  - "EchoPed-Agent: A Traceable Multi-Agent Framework for Pediatric Echocardiography Diagnosis"
topics:
  - "ai-agents"
---

# EchoPed-Agent: A Traceable Multi-Agent Framework for Pediatric Echocardiography Diagnosis

[원문 열기](https://arxiv.org/abs/2612.14933v1)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-11|2026-12-11]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`K3U69BBJ`)
- 발행일: 2026-12-09T13:06:29Z
- 저자: Bo Xu, Quanhao Zhu, Rui Lin, Boling Zhu, Jiuyan Sun, Xinyu Wang, Hongfei Lin, Feng Xia
- 식별자: `arxiv:2612.14933`

## 요약·초록

Pediatric cardiovascular diseases drive high childhood mortality, which can be significantly mitigated through early echocardiography screening, with Left Ventricular Ejection Fraction (LVEF) as the key indicator. However, due to the vast differences in data characteristics and diagnostic pipeline between pediatric and adult echocardiography, existing mainly adult-specific methods cannot be directly transferred. Current end-to-end deep learning regression and vision-language foundation models function as an opaque "black box". They suffer from the "regression to the mean" phenomenon, limiting their sensitivity to severe systolic dysfunction and reducing clinical traceability. To address these challenges, we propose EchoPed-Agent, a traceable multi-agent framework tailored for pediatric echocardiography. EchoPed-Agent constructs an automated diagnostic pipeline driven by Large Language Models. It utilizes a domain-adapted Segment Anything Model 3 to extract high-precision left ventricular masks from dual-view (A4C and PSAX) videos. The system then rigorously applies the clinical gold-standard $5/6$ Area-Length method for LVEF calculation, complemented by a data-driven linear calibration to correct systematic 2D imaging biases. Finally, specialized AI agents collaboratively analyze the quantitative data and cardiac cycle curves to generate an evidence-based diagnostic report. Evaluated on the EchoNet-Pediatric dataset, EchoPed-Agent achieves state-of-the-art performance. By seamlessly integrating precise physical computation with multi-agent reasoning, this framework overcomes the regression to the mean trap, ensuring both robust diagnostic accuracy and clinical traceability.

## 내 메모
