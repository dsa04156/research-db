---
type: research-source
item_id: 4133
title: "RSIBench: Can AI Agents Improve Their Own Harnesses?"
source: "arxiv"
published: "2026-12-24T18:59:37Z"
first_seen: "2026-12-28"
review_status: "pending"
canonical_key: "arxiv:2612.41450"
url: "https://arxiv.org/abs/2612.41450v1"
generated_by: codex-research-db
aliases:
  - "RSIBench: Can AI Agents Improve Their Own Harnesses?"
topics:
  - "ai-agents"
  - "self-evolving-harness"
---

# RSIBench: Can AI Agents Improve Their Own Harnesses?

[원문 열기](https://arxiv.org/abs/2612.41450v1)

## 연결

- 주제: [[vault/Topics/AI agents]], [[vault/Topics/Self-evolving harness]]
- 최초 수집: [[vault/Daily/2026-12-28|2026-12-28]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`W653C7TW`)
- 발행일: 2026-12-24T18:59:37Z
- 저자: Yuxuan Zhang, Haoxiang Cao, Weicheng Gu, Weichu Xie, Hao Zhang, Yiwen Xie, Zhishang Xiang, Junwen Miao, Dingjie Song, Zining Huang, Liya Zhu, Jiarong Liang, Cong Wei, Rui-Jie Zhu, Ruoxi Ning, Haohang Huang, Xuan Lu, Wenlong Deng, Jingzhe Ding, Yifu Luo, Zehao Jin, Zelin Zhao, Hao Yu, Shukai Liu, Siwei Wu, Zhiheng Lyu, Jiajun Shi, Yu Wang, Yueyang Wang, Yuxuan Wu, Jingyuan Zhang, Han Zhou, Penghui Du, Xingwei Qu, Haodong Duan, Ziyang Wu, Cheng Luo, Jun Feng, Yuyu Zhang, Mohan Zhang, Xiaoyu Shen, Yaxin Du, Chengyi Yang, Zhiling Yan, Yuwen Li, Haotian Luo, Xian Wu, Jiajun Wu, Shaoyong Li, Yipeng Zhu, Zhengkang Guo, Tuney Zheng, Jian Yang, Yuhao Wu, Chenghua Lin, Ge Zhang, Dongfu Jiang, Ping Nie, Rui Meng, Wenhu Chen, Shen Yan, Kelsey R. Allen
- 식별자: `arxiv:2612.41450`

## 요약·초록

Recursive self-improvement (RSI) rests on a simple loop: an AI system improves itself, and each updated version repeats the process. As agent harnesses increasingly shape how language models use context, tools, and feedback, evolving those harnesses offers a plausible near-term way to realize this loop. But can today's agents improve their own harnesses? Do these gains generalize to unseen tasks? Which harness changes help? To answer these questions, we introduce RSIBench, a benchmark that tests whether agents can improve their own harnesses. At each round, an agent uses task trajectories to revise its open-source Pi harness, while the model weights remain fixed. If a harness revision improves performance on training tasks, it replaces the current harness. The agent then uses the revised harness to solve tasks and propose the next revision. Unlike most prior work, we evaluate the final harness on held-out tasks. We evaluate seven models on 100 tasks across Terminal, Environment Learning, Software Engineering, and Science. We define RSI lift as the final harness's held-out score minus the initial harness's held-out score. Claude Opus 5 achieves an RSI lift of +8.33 percentage points (pp) across all held-out tasks. However, for GPT-5.5, the overall gain is small (+0.55 pp) and uneven: it improves on Science training tasks but loses 8.33 pp on held-out tasks, and cross-domain transfer varies across source-target pairs, underscoring the importance of evaluating RSI on held-out tasks. Overall, RSIBench provides an empirical testbed for a concrete step toward RSI: whether a model can revise its own harness under an inherited loop and generalize those gains to unseen tasks. Code and data are available on the project page: https://rsigym.org/

## 내 메모
