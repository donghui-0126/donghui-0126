# Donghui Lim · 임동휘

**Crypto Quant Researcher & HFT Systems Engineer** · Seoul, Korea

알파 리서치부터 전략 개발, 주문 집행, 실거래 운영까지 직접 만들고 돌립니다.
2026년 하반기에는 순수 Rust로 만든 트레이딩 시스템 위에서 **코인원 현물 전략(마켓메이킹 중심)을 개발·운영하며 누적 거래대금 약 500억 원**을 거래했습니다.

🔗 [github.com/donghui-0126](https://github.com/donghui-0126) &nbsp;·&nbsp; 📫 lukedonghui@gmail.com

## At a Glance

| | |
|---|---|
| **실거래** | 코인원 KRW 현물 누적 거래대금 **약 500억 원** · 체결 약 29만 건 |
| **시스템** | 순수 Rust 트레이딩 시스템 — 60 crates · 18개 거래소·브로커 시세 어댑터 · 2,500+ commits |
| **지연** | 시세 수신 → 주문 p99 **3.5–9.5 ms → 0.4–1.2 ms** (실시간 시세, 모의 주문 측정) |
| **범위** | 시세 수집 → 피처 → 모델 → 전략 → 주문·체결 → 리스크 관리 → 모니터링 |

## Recent Work — 2026.07 ~ 현재

### 코인원 마켓메이킹 전략 개발·운영
- BTC·ETH 원화 현물 **양방향 메이커 전략**을 설계하고 Rust로 구현, 모의 거래를 거쳐 실거래까지 운영
- 공정가 모델 기반 호가, 재고 한도, 취소·재주문 규칙을 직접 설계하고 실거래 결과로 반복 개선
- 원시 틱 수집 → 모델 학습 → 시뮬레이션 → 배포용 번들까지 **한 명령 파이프라인**으로 연결
- 포트폴리오 6개를 병행 운용 — 포트폴리오마다 API 키·한도·예산·일 손실 한도를 분리

### 실거래 시스템 안정화
- **체결 정합성** — 취소 통지가 체결보다 먼저 오거나 누적 체결량이 어긋나는 경우를 실거래에서 찾아, 개별 체결 합산과 거래소 재조회로 확정하도록 수정
- **장부 대조** — 주문·잔고·포지션을 거래소와 계속 대조하고, 손익은 거래소 체결 기록으로 재구성
- **리스크 가드** — 주문 금액·재고·일 손실 한도, 거절 폭주 억제, 비상 정지와 청산 절차
- **장애 대응** — 재시작 시 보유분 인계, 프로세스 자동 복구, 시세 지연·유실 감지

### 저지연·운영 구조 재설계
- 전략마다 따로 돌던 프로세스를 **단일 호스트 + 전략별 스레드** 구조로 통합하고, 전략은 Rust DLL로 무중단 배포
- 시세 수집·피처 계산을 한 프로세스로 모으고 공유 메모리로 전달 — 심볼당 **203개 피처**를 한 번만 계산해 공유
- 몰림 구간의 스레드 경합, 중복 계산, 핫패스 디스크 쓰기를 제거해 꼬리 지연 단축
- 대기열 위치·주문 지연을 반영한 체결 시뮬레이터를 개발해 모의 거래를 실거래 조건에 가깝게 구성

## What I Do

- **Alpha Research** — 고빈도 시그널 발굴, 공정가 모델링, walk-forward 검증
- **Market Making** — 호가·재고·취소 로직 설계, 실거래 운영
- **Execution Systems** — 거래소 연동, 주문 상태 관리, 저지연 파이프라인
- **Simulation** — 이벤트 기반 백테스트, 원시 틱 리플레이, 실시간 모의 거래

## Tech Stack

**Core** Rust (execution · strategy) · Julia (research) · Python (ML · tooling)<br>
**Data** Polars · Parquet · Arrow · 자체 바이너리 틱 포맷<br>
**Infra** tokio · axum · shared memory · UDP multicast · Claude Code

## Featured Projects

| Project | Description | Stack |
|---------|-------------|-------|
| **amuredo-OMS-v2** | 순수 Rust 트레이딩 시스템. 시세 수집부터 전략 실행, 주문, 리스크 관리까지 통합. 엔진 벤치마크 tick-to-trade **p50 4.23µs** (네트워크·모델 추론 제외) | `Rust` `Private` |
| **VirtualExchange** | 포워드 테스트용 가상 거래소. 호가 대기열 위치를 추적해 내 앞 물량이 빠진 만큼만 체결하고, 주문·시세 지연을 주입해 실거래 조건을 재현 | `Rust` `Julia` `Private` |
| **amuredo-alphafactor** | 크립토 선물 알파 리서치 플랫폼. 641개 심볼 × 22.7만 개 5분봉, 거래량 바 엔진(약 3배 고속화), 6-window walk-forward 검증. Claude와 대화하며 실험을 설계·실행·해석 | `Julia` `Python` `Private` |
| [StoryQuant](https://github.com/donghui-0126/StoryQuant) | 뉴스 기반 한국 주식 인텔리전스 앱. LLM으로 헤드라인을 분류해 **노이즈 70–90%를 걸러내고**, RAG로 가격 변동의 원인을 추적. 검색 8–10초 → 약 2초 · [live ↗](https://donghui-0126.github.io/StoryQuant/) | `Python` `JS` `LLM` |
| [HeuristiX](https://github.com/donghui-0126/heuristiX-v2) | 공급망 교란 상황의 동적 생산 스케줄링(FJSSP)에서 LLM으로 디스패칭 규칙을 진화시키는 연구 플랫폼. 관련 논문 5편 정리·구현, 6-mode RAG ablation, Rust 시뮬레이터. **2026 캡스톤 경진대회 본선** · [live ↗](https://heuristix.onrender.com) | `Python` `Rust` `LLM` |
| [amure-do](https://github.com/donghui-0126/amure-do) / [amure-db](https://github.com/donghui-0126/amure-db) | Rust graph-RAG 지식 엔진 — 임베딩+그래프 3-layer 검색, 도메인 불문 가설 기반 연구 엔진으로 일반화 | `Rust` |

## Awards

| Year | Competition | Result |
|------|------------|--------|
| 2026 | 경희대학교 캡스톤 디자인 경진대회 (HeuristiX) | **본선 진출 (상위 5팀)** |
| 2025 | Jane Street - Real-Time Market Data Forecasting (Kaggle) | Bronze Medal |
| 2024 | BDA X ASCEND - Bitcoin Volatility Prediction | 우수상 |
| 2023 | WorldQuant Alphaton Korea | 3rd Place |
| 2023 | FSI Data Challenge - EV Customer Prediction | 우수상 |

## Education

- **경희대학교 산업경영공학과** (Kyung Hee University, Industrial & Management Systems Engineering) — 학사 졸업

## Research & Experience

**Publication**
- Hyeong-jin Son, **Lim Donghui**, & Young-woo Han. (2023). *Reinforcement learning portfolio optimization based on portfolio theory.* 한국정보처리학회 학술대회논문집, 30(2), 961-962.

**Experience**
- KHU AIMS LABS - Undergraduate Researcher (2024) : Combinatorial Optimization with RL (TSP, VRP)
- 모두의 연구소 PISTAR LAB (2024) : Algorithm Trading with AI
- KHUDA 3-4기 Financial Track (2023) : 경희대 데이터분석/AI 동아리
- 금융공학 학회 UFEA 36기

## More

<details>
<summary><b>The Journey</b> — 데이터 분석에서 실거래까지 (2022–2026)</summary>

데이터 분석으로 출발해 **강화학습에서 트레이딩에 빠진** 뒤, 매 단계마다 한계에 부딪히고 그걸 풀려고 다음 도구로 옮겨간 궤적입니다.
예측 → 의사결정 → 실행, Python → Julia → Rust.

**2022–2023 · AI · 데이터 분석**
- 🔴 **문제** — 데이터에서 어떻게 *의미 있는 패턴*을 뽑아낼까?
- 🟢 **해결** — 머신러닝·통계·EDA로 데이터 분석에 입문. 여러 도메인 데이터를 다루며 기초 체력을 쌓음.
- `machine-learning` · `mini-project` · `ML/DL 기초`

**2023–2024 · 강화학습 — 트레이딩에 빠지다**
- 🔴 **문제** — 분석에만 머물면 의미가 없다. 결국 *시장에서 사고팔며 행동*해야 한다 — 단발 예측으론 부족.
- 🟢 **해결** — 여기서부터 트레이딩에 본격적으로 빠짐. 매매를 *순차 의사결정 문제*로 보고 RL로 접근 — 커스텀 차트 환경·스캘핑 에이전트, 연구실에서 조합최적화 RL(TSP·VRP).
- `Reinforce-Learning` · `crypto-scalping-RL` · `Gym-Trading-Env` · `KHU AIMS LAB`

**2024 · 마켓 마이크로구조 · HFT**
- 🔴 **문제** — RL 백테스트가 실제 *체결·호가창 동역학*을 무시 → 시뮬과 실거래의 괴리.
- 🟢 **해결** — 오더북을 직접 모델링. LOB 딥러닝, online estimation, 고빈도 리서치. Jane Street(Kaggle Bronze 🥉).
- 🟣 **+Rust 입문** — 이 무렵 『The Rust Programming Language』를 소유권·스마트 포인터까지 완독. 훗날 OMS Rust 재작성의 씨앗.
- `lob-deep-learning` · `deepOBs` · `online_estimation` · `ML-HFT` · `Hello-RUST-World`

**2025 · Julia 알파 리서치**
- 🔴 **문제** — Python은 연구는 빠르지만 *대규모 백테스트·실시간 연산이 느리다.*
- 🟢 **해결** — Julia로 알파 리서치·백테스트 파이프라인 구축. `@view`·`@inbounds`·pre-alloc로 GC 최소화, 패키지 한계는 `ccall` DLL로 우회, 멀티스레딩 병렬화.
- `amuredo-EDA` · `amuredo-alphago` · `amuredo-StrategyStore`

**2025 · Julia OMS — 온몸 비틀기 최적화**
- 🔴 **문제** — 리서치를 실거래로. GC가 있는 Julia로 *마이크로초 핫패스*를 버틸 수 있나?
- 🟢 **해결** — Julia로 OMS를 직접 구현하고 성능을 극한까지 짜냄:
  - 핫패스 전용 자료구조 직접 설계 — `DoubleBuffer` · `IdxSet`(dirty index) · `EfficientDict` · 링버퍼 · hot-connection 풀
  - Channel로 피처 생산↔소비를 분리하고 단일 상태는 `Atomic`으로 관리해 lock 경합 최소화
  - `@view` zero-copy 슬라이싱 · `@inbounds` 경계검사 제거
  - pre-allocation + in-place(`!`) 버퍼 재사용으로 **heap allocation 극한 감소**
  - type stability 확보(`@code_warntype`), 핫루프 박싱·동적 디스패치 제거
  - `Threads.@threads`·`@spawn` 병렬 연산 파이프라인
  - Julia 패키지·성능 한계는 `ccall` **Rust DLL**로 우회 (하이브리드)
- `Julia OMS · ccall FFI · Rust DLL hotpath`

**2026 상반기 · 순수 Rust OMS** 🦀
- 🔴 **문제** — FFI 경계 오버헤드와 Julia *GC 압박*이 레이턴시·안정성의 병목.
- 🟢 **해결** — OMS 전면을 순수 Rust로 마이그레이션. zero-alloc 상태머신과 멀티 거래소 통합 → **tick-to-trade p50 4.23µs** (엔진 벤치마크, 네트워크·모델 추론 제외).

**2026 하반기 · 실거래 마켓메이킹**
- 🔴 **문제** — 빠른 엔진만으로는 부족하다. 실거래에서는 *체결 유실, 장부 불일치, 꼬리 지연*이 손익을 좌우한다.
- 🟢 **해결** — 단일 호스트 구조로 재설계하고 체결 대조·리스크 가드를 강화. 코인원에서 **누적 약 500억 원** 거래.

</details>

<details>
<summary><b>Engineering Notes</b> — 2026년 상반기까지의 설계·트러블슈팅 기록</summary>

`amuredo-OMS`(Julia+Rust)와 `amuredo-OMS-v2`(순수 Rust)를 만들며 부딪힌 실전 엔지니어링 고민과 해결의 기록 — 데이터 수집부터 실거래 정합성까지.
*(알파·시그널 내용은 제외, 시스템 설계와 트러블슈팅만)*

**01 · 데이터 수집** — `data-save` parquet archival
- 🔴 **문제** — 멀티 거래소 원시 틱을 손실 없이 보관하면서, *수집 부하 자체가 데이터를 오염시키지 않게* 하려면?
- 🟢 **해결** — **3,349 심볼 × 12 거래소**를 시간단위 Parquet 파티션(`<거래소>/<심볼>/<YYYYMMDD_HH>`)으로 아카이빙, watchdog 싱글톤으로 단일 인스턴스 강제. 60k msg/sec 고부하에서 OS NIC batching이 **RX→consumer lag p99를 1,140ms**까지 밀어 1Hz 스냅샷이 stale해지는 "silent contamination"을 측정으로 발견 → 프로세스당 **≤50k msg/sec ≈ 800심볼** 안전선으로 분할.

**02 · 피더 & 피처 스토어** — feeder · FeatureStore
- 🔴 **문제** — 초당 수만 메시지를 받아 *수십~수백 피처를 GC·락 없이* 실시간 계산하려면?
- 🟢 **해결** — 피더(WS producer) → MatchingEngine → Channel 경쟁 소비. 오브젝트 풀(`get_from_pool!`/`release_to_pool!`)·`StaticRingBuffer`로 **heap 할당 0**. FeatureStore는 3계층(Online/Offline/Cross)이고 피처가 다른 피처를 구독하는 의존성 DAG 구조라 선언만으로 새 피처를 추가, `ColumnStore` row-major f64 **zero-copy**, EMA 윈도우(갭 시 0 감쇠), **HeartBeat**가 1초 끊긴 피드 감지. → **online 99 features**(Brief 22 · Tick 21 · OrderFlow 56), FeatureStoreSession×4·FeedSession×4 병렬.

**03 · 모델 레이어** — PricingSession · DoubleBuffer
- 🔴 **문제** — 한 전략이 *수십~99개 피처를 읽고 여러 모델을 µs 단위로 추론*해야 한다. 전략이 피처를 직접 계산하면 sim↔live 정합성이 깨진다.
- 🟢 **해결** — PricingSession이 `DoubleBuffer`(dirty-index만 복사, lock-free)로 피처를 공급. 전략은 피처 계산 **금지** — `ctx.feature()`·`ctx.model()`·`ctx.feature_for(uid,name)` 읽기 전용 API만. 한 전략에 **여러 모델**(`HashMap<String,Model>`): RidgeOLS(static ~1µs) + OnlineRidge(매초 refit `β=(X'X+λI)⁻¹X'y`, rolling IC). → 실측 **5모델 feed→order p50 5.8µs · 10모델 7–11µs**.

**04 · 주문 제출** — order channel · state machine
- 🔴 **문제** — 전략 결정 → 거래소 REST까지, *핫패스에서 할당 없이* 주문 수명을 안전하게 관리하려면?
- 🟢 **해결** — 주문은 order Channel(Strategy→OMS)로 흘러 REST 워커가 제출. **상태머신**(`PlaceCreated→PlaceInFlight→Placed→Partial/Filled`, `CancelInFlight→Canceled`, `MaybeMissed`) — 정의되지 않은 전이는 identity로 **중복 이벤트를 흡수**. local↔exchange ID 양방향 매핑, **zero-alloc 오브젝트 풀**(v1 사전할당 50만 개).

**05 · 주문 경합** — contention · validation
- 🔴 **문제** — 취소가 *체결과 동시에* 날아오거나, 아직 ack 안 된 주문을 취소하거나, 같은 가격에 두 번 주문하면?
- 🟢 **해결** — 배치 전 **8가지 검증**(`validation.rs`): cancel-while-canceling, **SMP(자가체결 방지)**, duplicate-price, cancel-not-live, min qty/notional, NaN guard. `canceling_local_id_set`·`CancelInFlight`로 진행 중 취소를 추적하고, **stale-cancel sweep**가 30s+ 멈춘 취소를 강제 종료해 지갑 예약금 잠김을 해제. throttle·cancel-replace 케이던스(250ms·1Hz·10Hz).

**06 · 웹소켓 유저스트림** — out-of-order · gap · dedup
- 🔴 **문제** — 거래소 WS가 *체결을 ACK보다 먼저* 보내거나, 이벤트를 빠뜨리거나(gap), 같은 체결을 두 번 보내면?
- 🟢 **해결** —
  - **순서 역전** — `pending_ws_buffer`(64)가 early-fill을 버퍼링했다가 REST 매핑이 생기면 순서대로 replay
  - **누락** — `MissedFillDetector`가 체결틱이 내 호가를 관통하면 grace **2000ms** 대기 후 REST로 실체 확인
  - **끊김** — listen-key `keep_alive_loop` + 2–5s 백오프 auto-reconnect
  - **중복** — `processed_trade_id_set` trade_id dedup + 상태머신 중복 흡수

**07 · 백테스트 → 포워드 → 실거래 정합성** ⭐ — backtest · sim · live parity
- 🔴 **문제** — smoked 백테스트에서 좋던 전략이 *가상거래소 포워드 → 실거래*로 갈수록 무너진다. 어디서 새는지 어떻게 잡나?
- 🟢 **해결** — 3단계가 **같은 전략 바이너리**를 실행(backtest=MockExchange / forward=SimExchange 라이브 피드 / live). 시간 주입(`ctx.now_ms()`)으로 결정론 보장, fill 모델 사다리 EndOfQueue→QueueBased. 정합성은 **same-window 규칙** + yhat 분포 parity(`σ ratio∈[0.85,1.15]`, same-second `ρ≥0.85`) + `feat_hash` byte 일치로 검증.
- 🟣 **결과** — Rust↔Julia 예측 **Pearson 1.000000**(max diff 7e-9) 달성. 백테스트 +18.8bp인데 같은 구간 실거래 −29¢(~5bp 낙관 갭, 큐 포지션 미모델링)를 정직하게 기록 → "Sim PnL 숫자 자체는 믿지 말고 same-window로만 비교", 배포 전 **8단계 체크리스트** 통과 규약.

</details>

<details>
<summary><b>Quant Research</b> — 상반기까지의 분석·검증 주제</summary>

데이터 분석 → 1초 백테스트 → 가상 거래소 포워드 테스트 → 실거래로 이어지는 검증 흐름을 만들었습니다.

- **Market Microstructure** — 오더북 큐 마이크로구조 리서치, cross-symbol·cross-exchange 시그널
- **ML / 통계** — BTC·SOL 공정가 모델링, SHAP 모델 해석, HAC 기반 유의성 검정, `IC · IR · hit ratio` 팩터 분석
- **팩터 리서치** — premium(basis·김프) · open interest · funding rate · momentum · volume · VWAP
- **Forward Test** — BTC 급락 반등 매매, WLD pair-reversion, 모델 기반 MM(SOL·DOGE), 크로스섹셔널 롱숏 4종
- **검증** — sim↔forward parity 감사, fee sweep, walk-forward, calibration
- **실거래** — 빗썸 수수료 0bp 기간 누적 거래대금 10억 원 이상

</details>

<details>
<summary><b>Archive</b> — ML·HFT 리서치, 사이드 프로젝트</summary>

예전에 적극적으로 파고든 AI/ML · HFT 리서치 프로젝트들 — 지금의 작업으로 이어진 토대.

[ML-HFT](https://github.com/donghui-0126/ML-HFT) · [deepOBs](https://github.com/donghui-0126/deepOBs) · [lob-world-models](https://github.com/donghui-0126/lob-world-models) · [lob-deep-learning](https://github.com/donghui-0126/lob-deep-learning) · [online_estimation](https://github.com/donghui-0126/online_estimation) · [JaneStreetKaggle](https://github.com/donghui-0126/JaneStreetKaggle) (Kaggle Bronze 🥉) · [ML for Factor Investing](https://github.com/donghui-0126/Machine-Learning-for-Factor-Investing) · [crypto-scalping-RL](https://github.com/donghui-0126/crypto-scalping-RL-Agent)

**Side Projects (2026)**
- [better-than-tomorrow](https://github.com/donghui-0126/better-than-tomorrow) — 대화 기록에서 일일 개발 블로그를 생성하는 Claude Code 플러그인
- [drawing-run](https://github.com/donghui-0126/drawing-run) — 실제 도로망 위에 도형을 그리는 GPS 아트 러닝 경로 PoC

**2022-2024 Projects**
- Causal Inference: Factor of Happiness [(2024)](https://github.com/donghui-0126/Causal-Inference-Factor-of-Happiness)
- Sentiment Analysis by BERT [(2023)](https://github.com/donghui-0126/mini-project/tree/main/khuda)
- Virtual Trading Based on TA [(2023)](https://github.com/donghui-0126/team1_fin_portfolio-ta/tree/main)
- Predict Resell Price of Shoes [(2023)](https://github.com/donghui-0126/mini-project/tree/main/shoes-project)
- Dacon: Lettuce Growth Forecast AI [(2022)](https://github.com/donghui-0126/machine-learning/tree/main/dacon)
- What is important Stats in NBA? [(2022)](https://github.com/donghui-0126/mini-project)

**Code Archive:** [Algorithm](https://github.com/donghui-0126/baekjoon-algorithm) | [ML/DL](https://github.com/donghui-0126/machine-learning) | [RL](https://github.com/donghui-0126/Reinforce-Learning) | [Data Structure](https://github.com/donghui-0126/Data-structure) | [Rust](https://github.com/donghui-0126/Hello-RUST-World)

</details>
