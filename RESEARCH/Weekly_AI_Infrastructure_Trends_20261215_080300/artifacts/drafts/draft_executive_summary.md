# 이번 주 확인된 AI 인프라 변화

> 전략 선택은 모델에 맡겨도, 비용·권한·출시 성숙도 확인은 밖에서 해야 한다. 아래는 문서 내용의 교차 확인이지 독립 성능 재현이 아니다.

- Freehand 공식 README는 내장 샌드박스와 명령 승인 장치가 없다고 명시한다. [src_001] [Freehand README](https://github.com/microsoft/FreeHand) (Microsoft Research and coauthors, n.d.; accessed 2026-12-15) · [src_002] [Mainstream harnesses have grown heavy](https://thenewstack.io/microsoft-freehand-agent-harness/) (The New Stack, 2026-12-14)
- Agent Tokenomics는 모델 호출 전 할당량 검사와 비용 관측을 묶은 참조 구현이다. [src_003] [Introducing Agent Tokenomics Framework](https://aws.amazon.com/blogs/opensource/introducing-agent-tokenomics-framework-govern-and-optimize-agentic-ai-costs-on-amazon-bedrock-agentcore/) (Dhammika Sriyananda, Rajdeep Banerjee, Ray Strickland / AWS, 2026-12-07) · [src_004] [AWS Open-Sources Tokenomics Framework to Control AI Agent Costs](https://www.infoq.com/news/2026/12/aws-tokenomics-agent/) (Daniel Dominguez / InfoQ, 2026-12-14)
- Kinference README는 일부 정책 기능을 개발 중으로 표시하고 운영 성숙도를 alpha로 한정한다. [src_005] [Kinference README](https://github.com/Kinference-AI/kinference) (Buoyant / Kinference maintainers, n.d.; accessed 2026-12-15) · [src_006] [Kinference Adds Policy-Driven Inference Control to Kubernetes](https://www.infoq.com/news/2026/12/kinference-kubernetes/) (Matt Saunders / InfoQ, 2026-12-14)
- Google은 12월 14일 한국을 포함한 네 나라에서 개인용 Gemini Agent 배포를 발표했다. [src_007] [Meet the new Gemini agent, built to stay steps ahead](https://blog.google/innovation-and-ai/products/gemini-app/new-gemini-agent/) (Josh Woodward / Google, 2026-12-14) · [src_008] [Gemini agent in the Gemini app is a new continuous chat](https://9to5google.com/2026/12/14/gemini-app-agent/) (Abner Li / 9to5Google, 2026-12-14)
- HashiCorp의 HCP Terraform 침해와 임시 서비스 중단은 공식 공지와 별도 보도로 확인된다. [src_009] [HCSEC-2026-64, updated December 14](https://discuss.hashicorp.com/t/hcsec-2026-64-security-update-regarding-hashicorp-ci-systems/78844) (James Warren / HashiCorp, 2026-12-14) · [src_010] [HashiCorp confirms Terraform cloud breach, suspends services](https://www.bleepingcomputer.com/news/security/hashicorp-confirms-terraform-cloud-breach-suspends-services/) (Lawrence Abrams / BleepingComputer, 2026-12-09)

## Confidence

공개 문서와 발표 사실은 High. 다른 환경으로 옮긴 비용·성능·안전 효과는 결론 내리지 않는다. 도메인이 달라도 같은 연구 수치를 인용한 보도는 실험의 독립 재현으로 세지 않는다.

## Unresolved

미확정 항목은 [분리 부록](../artifacts/unresolved_annex.md)에 보관한다. 본문 확정 결론에서 제외했다.

## Refuted

반박 항목도 같은 부록에 명시했다. 발표 표현보다 현재 코드 문서의 기능 상태를 우선한다.
