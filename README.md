# 임동휘 (Donghui Lim)

퀀트 리서처 / 트레이딩 시스템 개발자 · 서울

lukedonghui@gmail.com · [github.com/donghui-0126](https://github.com/donghui-0126)

암호화폐 고빈도 전략을 연구하고, 전략을 돌리는 트레이딩 시스템을 Rust로 개발합니다. 2026년 하반기에는 코인원 현물에서 마켓메이킹 위주로 전략을 운영했고, 누적 거래대금은 약 500억 원입니다.

## 주요 작업 (2026.07 ~ 현재)

### 코인원 전략 개발 및 운영

- BTC, ETH 원화 현물 마켓메이킹 전략 개발. 모의 거래로 확인한 뒤 실거래로 전환
- 누적 거래대금 약 500억 원, 체결 약 29만 건
- 공정가 모델, 재고 한도, 취소 및 재주문 규칙을 실거래 결과를 보면서 수정
- 틱 데이터 수집부터 모델 학습, 시뮬레이션, 배포까지 스크립트 하나로 처리
- 포트폴리오 6개를 나눠 운용하고 한도와 손실 제한을 각각 적용

### 실거래 시스템 안정화

- 취소 통지가 체결보다 먼저 오거나 누적 체결량이 맞지 않는 문제를 찾아, 개별 체결 합산과 거래소 재조회로 처리
- 주문, 잔고, 포지션을 거래소와 주기적으로 대조하고 손익은 거래소 체결 기록 기준으로 계산
- 주문 금액, 재고, 일 손실 한도와 비상 정지, 청산 기능 구현
- 재시작할 때 기존 보유분을 이어받도록 하고, 시세 지연과 유실 감지 추가

### 시스템 구조 개선

- 전략마다 따로 띄우던 프로세스를 하나로 합치고, 전략은 재시작 없이 교체할 수 있도록 Rust DLL로 분리
- 시세 수집과 피처 계산을 한 프로세스에서 처리하고 공유 메모리로 전달 (심볼당 피처 203개)
- 시세 수신부터 주문까지 p99 지연을 3.5–9.5ms에서 0.4–1.2ms로 단축 (실시간 시세, 모의 주문 기준)
- 호가 대기열과 주문 지연을 반영한 체결 시뮬레이터 개발

## 프로젝트

| 프로젝트 | 내용 | 기술 |
|---|---|---|
| amuredo-OMS-v2 (비공개) | 시세 수집, 피처 계산, 전략 실행, 주문, 리스크 관리를 포함한 트레이딩 시스템. 거래소·브로커 18곳의 시세 연동. 내부 처리 지연 p50 4.23µs (벤치마크, 네트워크와 모델 추론 제외) | Rust |
| VirtualExchange (비공개) | 포워드 테스트용 가상 거래소. 호가 대기열 위치와 주문 지연을 반영해 체결 처리 | Rust, Julia |
| amuredo-alphafactor (비공개) | 암호화폐 선물 알파 리서치 도구. 641개 심볼의 5분봉 데이터로 팩터 분석과 walk-forward 검증 | Julia, Python |
| [HeuristiX](https://github.com/donghui-0126/heuristiX-v2) | 생산 스케줄링(FJSSP) 규칙을 LLM으로 탐색하는 연구 프로젝트. 캡스톤 경진대회 본선 진출 ([데모](https://heuristix.onrender.com)) | Python, Rust |
| [StoryQuant](https://github.com/donghui-0126/StoryQuant) | 한국 주식 뉴스를 분류해 가격 변동과 연결해 보여주는 웹 앱 ([데모](https://donghui-0126.github.io/StoryQuant/)) | Python, JavaScript |

## 경력 및 활동

- 빗썸 수수료 무료 기간 실거래, 누적 거래대금 10억 원 이상
- 경희대학교 AIMS LAB 학부연구생 (2024): 강화학습 기반 조합최적화 (TSP, VRP)
- 모두의연구소 PISTAR LAB (2024): AI 알고리즘 트레이딩
- KHUDA 3–4기 금융 트랙 (2023): 경희대 데이터분석/AI 동아리
- 금융공학 학회 UFEA 36기

## 수상

| 연도 | 대회 | 결과 |
|---|---|---|
| 2026 | 경희대학교 캡스톤 디자인 경진대회 | 본선 진출 (상위 5팀) |
| 2025 | Jane Street Real-Time Market Data Forecasting (Kaggle) | 동메달 |
| 2024 | BDA X ASCEND 비트코인 변동성 예측 | 우수상 |
| 2023 | WorldQuant Alphathon Korea | 3위 |
| 2023 | FSI Data Challenge 전기차 고객 예측 | 우수상 |

## 논문

Hyeong-jin Son, Lim Donghui, Young-woo Han (2023). Reinforcement learning portfolio optimization based on portfolio theory. 한국정보처리학회 학술대회논문집, 30(2), 961–962.

## 학력

경희대학교 산업경영공학과 학사 졸업

## 기술

Rust, Julia, Python, Polars, Parquet, Arrow, tokio
