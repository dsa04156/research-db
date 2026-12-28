---
type: research-source
item_id: 4189
title: "Fusing Zero-Shot Foundation Model Forecasts with Arrival Hazards for Serverless Keep-Alive Decisions"
source: "kurate"
published: "2026-12-24T06:20:52Z"
first_seen: "2026-12-28"
review_status: "pending"
canonical_key: "arxiv:2612.40401"
url: "http://arxiv.org/abs/2612.40401v1"
generated_by: codex-research-db
aliases:
  - "Fusing Zero-Shot Foundation Model Forecasts with Arrival Hazards for Serverless Keep-Alive Decisions"
topics:
  - "cloud-infrastructure"
---

# Fusing Zero-Shot Foundation Model Forecasts with Arrival Hazards for Serverless Keep-Alive Decisions

[원문 열기](http://arxiv.org/abs/2612.40401v1)

## 연결

- 주제: [[vault/Topics/Cloud infrastructure]]
- 최초 수집: [[vault/Daily/2026-12-28|2026-12-28]]
- 수집 채널: `kurate`
- 검토 상태: `pending`
- Zotero: created (`QMKAF2E7`)
- 발행일: 2026-12-24T06:20:52Z
- 저자: Ziyan Sui, Yunqing Ma, Chenhao Liu, Leyi Du, Tong Xia
- 식별자: `arxiv:2612.40401`

## 요약·초록

Serverless platforms mitigate cold starts by keeping idle applications in memory, which incurs memory costs. Pretrained time series foundation models could supply the forecasts behind keep-alive decisions without platform-specific training, yet their reported accuracy on cloud workloads is poor. We evaluate these models in terms of downstream decision cost rather than forecasting error. We derive the keep-alive rule that is optimal under a minute-level cost model, estimate invocation probabilities from predictive quantiles, and propose FM?Warm, which fuses an hourly zero-shot forecast with a minute-level arrival hazard estimated from each application's invocation history. The decision layer is calibrated on platform data and requires three globally fitted scalars per trace and one online bias per application. On 2,000 applications from Azure and 1,000 functions from Huawei, FM?Warm lowers the geometric-mean cost over eight cold-start weights by 47% and 64% relative to a tuned hybrid histogram, and by 17% on both traces relative to the hazard alone. It performs comparably to the same fusion with a gradient-boosted model trained on platform data. Among the eight forecasters compared, the Brier score of the invocation probability is strongly correlated with decision cost, whereas the mean absolute scaled error is not.

## 내 메모
