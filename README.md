# 이상원 · Sangwon Lee

Python으로 문서와 영상에서 필요한 정보를 추출하고, 그 결과를 에이전트와 API로 연결합니다. 국민대학교 AI빅데이터융합경영학과에서 공부하며 인공지능을 부전공합니다.

## 대표 프로젝트

| 프로젝트 | 구현 및 결과 |
| --- | --- |
| **[모아 · macOS 파일 정리 에이전트](https://github.com/molba2see/KCC_agent)** | 팀장으로 규칙·OCR·로컬 LLM을 결합한 분류 흐름을 설계했습니다. LoRA와 개인화 효과를 분리해 평가했고, 파일 66건에서 규칙 기반 66.7% → 규칙·LoRA 결합 77.3%를 기록했습니다. [시연](https://molba2see.github.io/KCC_agent/) · [실험 PR](https://github.com/molba2see/KCC_agent/pull/25) |
| **[금융공시 AI Agent](https://github.com/leesangwon393/Disclosure-agent)** | 70개 기업의 DART 공시 4,204건에서 표와 본문을 구조화했습니다. 수치 조회와 문서 검색을 결합한 FastAPI를 구현해 네이버클라우드에 배포했습니다. [API 명세](https://github.com/leesangwon393/Disclosure-agent/blob/main/API_%EB%AA%85%EC%84%B8%EC%84%9C.md) |
| **[CVPR 2026 ACCIDENT Challenge](https://github.com/leesangwon393/ACCIDENT-CVPR)** | VLM의 교통사고 시점·위치·유형 추정 오류를 분석하고 Optical Flow 기반 보정을 실험했습니다. 대회 결과는 108팀 중 Public 10위, Private 13위입니다. [보정 실험 코드](https://github.com/leesangwon393/ACCIDENT-CVPR/tree/main/Experiment/Qwen3.5_3stage_zeroshot/opticalflow) |
| **[KoMaP AI Competition 2026](https://github.com/leesangwon393/KoMaP-AI-COMPETITION-2026)** | 알루미늄 합금 현미경 영상 분할에 원본 해상도 패치와 세 모델의 확률 앙상블을 적용한 팀 프로젝트입니다. 검증 이미지 20장에서 초기 팀 베이스라인 대비 mIoU 78.50% → 81.02%를 기록했습니다. [실험 결과](https://github.com/leesangwon393/KoMaP-AI-COMPETITION-2026/blob/main/docs/EXPERIMENT_RESULTS_KO.md) |

[Personal Portfolio Report](https://github.com/leesangwon393/Personal-Portfolio-Report#preview)에서 Flask로 구현한 투자 포트폴리오 대시보드와 리포트 화면을 볼 수 있습니다.

## 연구 및 수상

- **국민대학교 인공지능 연구실(MILab)** · 학부연구생으로 VLM 기반 CCTV 사고 분석과 추론 결과 평가를 수행했습니다.
- **서울대학교 영상신호처리 연구실** · 연구보조 인턴으로 반도체 범프 X-ray·CT 영상 전처리와 불량 유형 분류를 수행했습니다.
- **제1회 AI Agent 미니 캡스톤 대회 동상** · 모아 팀, 국민대학교 중앙동아리 KCC (2026.11.08).

**기술** · Python, SQL, FastAPI, Flask, PyTorch, OpenCV, RAG, LoRA  
**자격** · SQLD, ADsP, AWS Certified Cloud Practitioner
