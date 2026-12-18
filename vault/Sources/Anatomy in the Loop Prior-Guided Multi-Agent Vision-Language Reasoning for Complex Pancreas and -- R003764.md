---
type: research-source
item_id: 3764
title: "Anatomy in the Loop: Prior-Guided Multi-Agent Vision-Language Reasoning for Complex Pancreas and Incidental Cyst Assessment on MRI"
source: "arxiv"
published: "2026-12-16T10:08:07Z"
first_seen: "2026-12-18"
review_status: "pending"
canonical_key: "arxiv:2612.26279"
url: "https://arxiv.org/abs/2612.26279v1"
generated_by: codex-research-db
aliases:
  - "Anatomy in the Loop: Prior-Guided Multi-Agent Vision-Language Reasoning for Complex Pancreas and Incidental Cyst Assessment on MRI"
topics:
  - "ai-agents"
---

# Anatomy in the Loop: Prior-Guided Multi-Agent Vision-Language Reasoning for Complex Pancreas and Incidental Cyst Assessment on MRI

[원문 열기](https://arxiv.org/abs/2612.26279v1)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-18|2026-12-18]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`EW6WUGVD`)
- 발행일: 2026-12-16T10:08:07Z
- 저자: Hanyi Zhang, Zsófia Somogyiné Nagy, Weilu Chai, Johannes Haubold, Christoph M. Friedrich, Börge Schmidt, Fabian Bamberg, Christopher L. Schlett, Marco Reisert, Anna Köttgen, Thoralf Niendorf, Tobias Pischon, Michael Leitzmann, Henry Völzke, Mark Oliver Wielpütz, Andreas Teufel, Thomas Keil, Lilian Krist, Rafael Mikolajczyk, Miriam Klauß, Hans-Ulrich Kauczor, Philipp Mayer, Bettina K. Budai
- 식별자: `arxiv:2612.26279`

## 요약·초록

Pancreatic cancer is one of the most lethal malignancies and is usually diagnosed at an advanced stage. Pancreatic cystic lesions (PCLs), some of which can progress to pancreatic cancer, and changes of the ductal system are important imaging indicators for early diagnosis. Although MRI is free of ionizing radiation and offers superior soft-tissue contrast, most existing studies rely on CT. Moreover, a comprehensive assessment requires evaluating PCLs together with the main pancreatic duct (MPD) and the common bile duct (CBD), yet no existing work on MRI assesses all three jointly. We develop PanAgent, a prior-guided multi-agent system for pancreatic anatomy analysis on MRI. First, we train an anatomy-aware deep learning framework on a large population-based cohort to segment the pancreas, PCLs, MPD and CBD. Second, we leverage anatomical priors to guide a vision-language model (VLM) in refining the segmentation. Finally, we integrate these components into a multi-agent framework with a clinical knowledge base, which takes a radiologist's free-text query and returns an image-based assessment. To evaluate the system, we construct a visual question-answering (VQA) benchmark for common pancreatic findings. The system accurately segments all four structures, and VLM-guided refinement increases the PCL detection precision from 0.61 to 0.72. On the VQA benchmark, PanAgent achieves a mean balanced accuracy of 0.75, compared with at most 0.56 for nine open-weight VLM baselines. The agents reason in a radiologist-like manner, planning measurements, verifying evidence on the image and applying guideline criteria, so that each answer is grounded in quantitative measurements, evidence images and cited clinical criteria.

## 내 메모
