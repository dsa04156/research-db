---
type: research-source
item_id: 3278
title: "AI4Sci-Bench: End-To-End Science Tasks for AI Agents"
source: "arxiv"
published: "2026-12-08T16:58:42Z"
first_seen: "2026-12-10"
review_status: "pending"
canonical_key: "arxiv:2612.13502"
url: "https://arxiv.org/abs/2612.13502v1"
generated_by: codex-research-db
aliases:
  - "AI4Sci-Bench: End-To-End Science Tasks for AI Agents"
topics:
  - "ai-agents"
---

# AI4Sci-Bench: End-To-End Science Tasks for AI Agents

[원문 열기](https://arxiv.org/abs/2612.13502v1)

## 연결

- 주제: [[vault/Topics/AI agents]]
- 최초 수집: [[vault/Daily/2026-12-10|2026-12-10]]
- 수집 채널: `arxiv`
- 검토 상태: `pending`
- Zotero: created (`99HMDFIT`)
- 발행일: 2026-12-08T16:58:42Z
- 저자: Guangze Luo, Weijun Luo, Ying Wang, Rui Duan, Zhi Yu, Liangbo Liang, Jikai Liu, Chen Yang, Xiaodong An, Almir Aljović, Benyuan Liu, Yilin Zhao, Zeru Zhu, Yidong Zhou, Xingjian Hu, Linke Li, Qiayi Zha, Xinyu Wang, Haodong Tian, Mikael Toye, Bethany Barnwell, Yung-Ying Chen, Jingyun Yang, Nicholas Zahn, Xiaokai Zhu, Hang Ren, Darius Peteleaza, Arpad Gellert, Tyler Williams, Grant McNamara, Jing Tang, Haozhe Wang, Xi Ling, Xiuquan Zhou, Ji Liu, Lav Varshney, Min Yun, Audrey Sederberg, Elizabeth Cherry, Flavio Fenton, Bo Yuan, Na Li, Huan Zhao, Ying Liu, Tu Trinh, Razvan Dumitru, Jimmy Feng, Corey Hu, Minglai Yang, Renxiong Wang, Yuan, Xue, Mohamed Elfeki
- 식별자: `arxiv:2612.13502`

## 요약·초록

We introduce AI4Sci-Bench, a benchmark of 100 end-to-end analysis tasks built with scientists and principal investigators from more than 10 universities, institutes, and national laboratories. Each task is an analysis the contributing group performs in its own research. The tasks span domains in life sciences, chemistry and materials, clinical and population health, physics, mathematics, and neuroscience. We chose fields with a large volume of computational research whose results can be verified against ground truth. The agent receives the group's inputs (raw instrument files, public data or a simulator), domain-specific software and a time limit, and chooses its own method. A verifier reruns the agent's code and compares the outputs with sealed references, using expert-validated outcome checks. Every task with a known answer has a reference solution that reaches it from the same inputs and tools. Of seven frontier models, the best passes 24.3% of single attempts, and 31 tasks are passed by none. The models mostly process the raw data and run the scientific software correctly. They fail at scientific reasoning, the chain of decisions that turns processed data into a correct result, which is the core skill the benchmark measures. In two cases agents produced results the contributing experts did not have. One corrected the experts' own reference. It found a magnetic ground state for a uranium nitride lower in energy than the one the reference used, and we replaced the reference after reproducing it. Another reproduced 4 of 6 target patterns in a human heart-cell model, in one unattended 8-hour run, on a problem that the lab which posed it has not solved. We release the tasks, verifier outputs and review records, and invite the scientific community to contribute tasks from their own fields.

## 내 메모
