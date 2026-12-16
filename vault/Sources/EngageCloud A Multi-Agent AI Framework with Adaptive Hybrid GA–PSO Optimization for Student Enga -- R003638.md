---
type: research-source
item_id: 3638
title: "EngageCloud: A Multi-Agent AI Framework with Adaptive Hybrid GA–PSO Optimization for Student Engagement Detection on Cloud-Based Educational Platforms"
source: "openalex"
published: "2026-12-14"
first_seen: "2026-12-16"
review_status: "pending"
canonical_key: "doi:10.21203/rs.3.rs-12066021/v1"
url: "https://doi.org/10.21203/rs.3.rs-12066021/v1"
generated_by: codex-research-db
aliases:
  - "EngageCloud: A Multi-Agent AI Framework with Adaptive Hybrid GA–PSO Optimization for Student Engagement Detection on Cloud-Based Educational Platforms"
topics:
  - "ai-agents"
---

# EngageCloud: A Multi-Agent AI Framework with Adaptive Hybrid GA–PSO Optimization for Student Engagement Detection on Cloud-Based Educational Platforms

[원문 열기](https://doi.org/10.21203/rs.3.rs-12066021/v1)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-16|2026-12-16]]
- 수집 채널: `openalex`
- 검토 상태: `pending`
- Zotero: created (`S5KXW476`)
- 발행일: 2026-12-14
- 저자: Meiling Li, Zhang Wei, He Wenjing, Yuhang Liu, Peng Siyu
- 식별자: `doi:10.21203/rs.3.rs-12066021/v1`

## 요약·초록

Cloud-based educational platforms generate massive learning traces, yet most institutions still detect disengaged students too late for effective intervention. This paper presents EngageCloud, a multi-agent AI framework for student engagement detection on cloud-based educational platforms, and AHGP (Adaptive Hybrid GA–PSO), a metaheuristic that jointly performs wrapper-based feature selection and classifier hyper-parameter tuning through opposition-based initialization, diversity-driven adaptive parameter control, gbest-guided recombination, and Lévy-flight stagnation escape. Six cooperating agents realize the pipeline as message-oriented microservices. On the Open University Learning Analytics Dataset (OULAD; 32,593 student–module records, 10.66 million VLE interactions), the framework detects low-engagement students on 26,593 records never seen by the feature search with F1 = 0.9442 using all 55 engineered features and F1 = 0.9411 using an eight-feature AHGP consensus set. Separating Fail from Pass alone is markedly harder (F1 = 0.8648), so the headline score largely reflects how easily withdrawals are detected. Across ten seeds under an equal evaluation budget, AHGP ranks fourth of seven metaheuristics by mean fitness (0.9347 ± 0.0015); no pairwise Wilcoxon difference survives Holm correction, and ablations show that its four mechanisms do not improve on a plain GA–PSO hybrid on this benchmark. With matched hyper-parameter tuning, wrapper search (held-out balanced accuracy 0.9301) performs on par with χ² and mutual-information filters (0.9251 and 0.9324). Using only activity and submissions up to each week, detection reaches F1 = 0.7349 at course week 4. These results show that a metaheuristically optimized multi-agent pipeline can deliver accurate, interpretable, and early engagement detection for cloud-based e-learning.

## 내 메모
