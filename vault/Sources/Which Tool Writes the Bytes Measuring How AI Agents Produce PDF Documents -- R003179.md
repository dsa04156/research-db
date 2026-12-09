---
type: research-source
item_id: 3179
title: "Which Tool Writes the Bytes? Measuring How AI Agents Produce PDF Documents"
source: "arxiv"
published: "2026-12-07T00:19:42Z"
first_seen: "2026-12-09"
review_status: "pending"
canonical_key: "arxiv:2612.10139"
url: "https://arxiv.org/abs/2612.10139v1"
generated_by: codex-research-db
aliases:
  - "Which Tool Writes the Bytes? Measuring How AI Agents Produce PDF Documents"
topics:
  - "ai-agents"
---

# Which Tool Writes the Bytes? Measuring How AI Agents Produce PDF Documents

[원문 열기](https://arxiv.org/abs/2612.10139v1)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-09|2026-12-09]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`RD6FQ9N9`)
- 발행일: 2026-12-07T00:19:42Z
- 저자: Xingyu Shen, Ankit Raj, Huaiyu Guo, Tommy Duong, Dennis Ng, Simiao Ren
- 식별자: `arxiv:2612.10139`

## 요약·초록

Byte-level forensics of an AI agent's PDF sees mostly its writer (library, tool or code), not the model. We ran nine models as coding agents in five sandbox images, asking for whole documents, filled templates and new or edited versions of public issuer samples. We read the writer from the bytes of 5,026 PDFs from 6,580 English agent calls. The sandbox bounds the writer: with no PDF library or registry, the three Claude models and GPT-6 Astra wrote raw PDF syntax for every whole document they delivered; in the four images with ReportLab, ReportLab wrote 81.0% (719/888) of their whole documents from non-persona prompts. In those images, the model explained more of the writer family than the image (exploratory). Asked to edit a sample, GPT-6 Astra, Kimi K3.1 Pro and MiniMax-M3 mostly changed the issuer's file; the others mostly redrew it, refused or failed; refusal ranged by model (and its CLI) from none to every call. A post hoc, in-sample writer-only check would flag ReportLab in 65.8% of financial whole documents from all five images (most framed as test or made-up data), 30.9% of new or edited samples (none that kept the file) and none of 92,024 genuine files in two in-house convenience sets, though our classifier names no writer for 87.5% of them. Checking all writers the agents used would flag 98.1% of whole documents (in-sample) but also 4.76% of genuine files (11.1% of 6,011 bank statements and pay stubs), or 0.742% without Ghostscript, which wrote 3 agent files. Generators rerunning the same four models' writers in the same images make, on compared fingerprint fields, only values the models' files show; of 387 freely chosen values, 138 appear at equivalent rates within a wide 10-point margin, 8 differ and 241 are too sparse to tell (independence assumed). Each ReportLab image ships one version by design, suggesting writer-reading detectors should track what agent sandboxes ship.

## 내 메모
