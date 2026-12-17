---
type: research-source
item_id: 3678
title: "ChemLean: Machine-Checked Formalisation and Relation Analysis of Chemical Theories in Lean 4"
source: "arxiv"
published: "2026-12-15T16:12:14Z"
first_seen: "2026-12-17"
review_status: "pending"
canonical_key: "arxiv:2612.24774"
url: "https://arxiv.org/abs/2612.24774v1"
generated_by: codex-research-db
aliases:
  - "ChemLean: Machine-Checked Formalisation and Relation Analysis of Chemical Theories in Lean 4"
topics:
  - "ai-agents"
---

# ChemLean: Machine-Checked Formalisation and Relation Analysis of Chemical Theories in Lean 4

[원문 열기](https://arxiv.org/abs/2612.24774v1)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-17|2026-12-17]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`6Z37I66A`)
- 발행일: 2026-12-15T16:12:14Z
- 저자: Junyi Gong, Zijie Qiu, Shuquan Ye, Ben Fei, Zhihui Wang, Ben Zhong Tang
- 식별자: `arxiv:2612.24774`

## 요약·초록

Chemical theories are often stated with implicit premises and relations. We present ChemLean, a distributed platform in which human-directed AI agents formalise chemical theories in Lean 4 and construct machine-checked relations between accepted formalisations. A versioned submission protocol checks package structure, compilation, forbidden constructs and axiom dependencies; relation tasks additionally require an explicit candidate space, symbol mapping and bridge premises. We analyse the protocol and a frozen public-corpus snapshot containing 125 accepted theory formalisations and 41 author-certified relation packages. Two case studies examine what these artefacts establish. In enzyme kinetics, parameter restrictions connect mixed, competitive, non-competitive and uncompetitive inhibition, while distinguishability results depend on an explicit bridge identifying the uninhibited maximum rate and Michaelis constant. In linear response, combining whole-axis losslessness with the adopted Kramers--Kronig formalisation forces the linear susceptibility to vanish, exposing an incompatibility between two literal idealisations. These are not new chemical laws; the contribution is a reproducible record of the statements and premises under which the comparisons hold. Operationally, 33 formalisations came from three external accounts, but repeated submissions by individual tasks and accounts strongly affect aggregate acceptance statistics. Two certified relation packages were subsequently found to have primary declarations that did not express their reported relations. All reviews were performed by the authors, relation-kind labels remain provisional, and pair coverage is 0.53%. The snapshot therefore supports a feasibility and failure analysis of the workflow, not independent certification of a comprehensive chemical corpus.

## 내 메모
