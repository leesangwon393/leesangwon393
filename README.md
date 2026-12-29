![Sangwon Lee — AI agents, data pipelines, and computer vision](./assets/profile-banner.svg)

안녕하세요, **이상원**입니다. Python으로 반복 업무를 자동화하고, 문서와 영상에서 필요한 정보를 추출하는 AI 도구를 개발합니다. 국민대학교에서 AI빅데이터융합경영학과 인공지능을 공부하고 있습니다.

*I build AI agents, data pipelines, and computer vision systems in Python.*

## 대표 프로젝트

| 프로젝트 | 구현 내용 | 결과 |
| :--- | :--- | :--- |
| **[모아 · MOA](https://github.com/molba2see/KCC_agent)** | macOS에서 스크린샷과 다운로드 파일을 분류하는 온디바이스 에이전트. 팀장으로 규칙·OCR·로컬 LLM 파이프라인을 설계하고 LoRA 효과를 검증했습니다. | **도구 호출 수락률 76.9% → 99.3%** · AI Agent 미니 캡스톤 동상 · [실험 PR](https://github.com/molba2see/KCC_agent/pull/25) |
| **[금융공시 AI Agent](https://github.com/leesangwon393/Disclosure-agent)** | DART 공시의 표와 본문을 구조화해 수치 조회와 문서 검색을 결합했습니다. FastAPI로 질의응답 API를 구현하고 네이버클라우드에 배포했습니다. | **70개 기업 공시 4,204건** 구조화 |
| **[CVPR 2026 ACCIDENT Challenge](https://github.com/leesangwon393/ACCIDENT-CVPR)** | CCTV 영상에서 사고 시점·위치·유형을 추정합니다. VLM 예측 오류를 분석하고 Optical Flow 기반 선택적 보정을 적용했습니다. | **108팀 중 Public 10위 · Private 13위** |
| **[KoMaP AI Competition 2026](https://github.com/leesangwon393/KoMaP-AI-COMPETITION-2026)** | 알루미늄 합금의 미세조직 영상 분할. 448×448 슬라이딩 윈도우, TTA, 세 모델의 확률 앙상블을 적용했습니다. | **검증 mIoU 80.39% → 81.02%** · 팀 프로젝트 |
| **[Personal Portfolio Report](https://github.com/leesangwon393/Personal-Portfolio-Report)** | 보유 종목을 입력하면 가격·뉴스·재무 지표를 수집하고, 위험 지표와 종목별 리포트를 보여주는 Flask 대시보드입니다. | [실행 방법과 화면](https://github.com/leesangwon393/Personal-Portfolio-Report#preview) |

<details>
<summary><strong>모아 시연 · 아이폰 캡처에서 Mac 폴더 분류까지</strong></summary>

[![아이폰 스크린샷을 읽고 이름을 붙인 뒤 폴더에 정리하는 모아 시연](https://raw.githubusercontent.com/leesangwon393/KCC_agent/main/file-lifecycle-agent/docs/figures/demo1_iphone_capture.png)](https://github.com/leesangwon393/KCC_agent#시연)

</details>

<details>
<summary><strong>금융 대시보드 시연 · 종목별 위험과 뉴스</strong></summary>

[![보유 종목과 위험 지표를 보여주는 Personal Portfolio Report 대시보드](https://github.com/user-attachments/assets/35510939-a17d-48a6-b2a6-065427e5c1c2)](https://github.com/leesangwon393/Personal-Portfolio-Report#preview)

</details>

## 기술과 도구

- **API·데이터** · Python, SQL, FastAPI, Flask, SQLite
- **AI 에이전트·검색** · OCR, LLM Tool Calling, LoRA, RAG, BM25, BGE-M3
- **컴퓨터 비전** · PyTorch, OpenCV, VLM, Optical Flow, Semantic Segmentation
- **협업·배포** · Git, GitHub, Notion, Naver Cloud

## 연구 및 자격

- **국민대학교 MILab 학부연구생** · VLM 기반 CCTV 사고 분석, 추론 결과 평가 및 오류 분석
- **서울대학교 영상신호처리 연구실 연구보조 인턴** · 반도체 범프 X-ray·CT 데이터 전처리 및 불량 유형 분류
- **자격** · SQLD · ADsP · AWS Certified Cloud Practitioner
