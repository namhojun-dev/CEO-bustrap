# CEO-bustrap

임무 (CEO 의 최상위 부트스트랩 task)
Quant Arbitrage Lab 의 첫 번째 운영 task.
암호화폐 차익거래 비효율성 조사 보고서를 4단계 자동 워크플로로 생성하고, 그 다음 같은 워크플로를 ETH/USDT 에 변수 치환으로 재실행해 재사용성을 검증한다. (동일 루틴은 주식·ETF·채권 등 타 자산군으로도 데이터 소스 어댑터만 갈아끼워 확장 가능.)
각 child issue 는 정확히 매핑된 project 아래에 만들고, 담당자는 회사 import 로 이미 만들어진 3명 직원에게만 위임한다. 추가 채용 절대 금지.
각 child 완료 시 사람 사용자의 명시적 코멘트 승인을 게이트로 둔다.

⚠️ 금융 안전 원칙 (회사 전역): 어떤 산출물도 미래 수익을 보장하거나 차익거래를 "무위험"으로 단정하지 않는다. 모든 기회는 체결비용·슬리피지·펀딩·전송지연·청산/카운터파티 리스크 가정을 명시한 이론적 기회다. 봇 산출물은 로직·트리거·가드레일 스펙(페이퍼트레이딩) 까지만이며, 실거래 자금 집행은 보드의 별도 명시 승인 없이 금지.


조직 / 프로젝트 ID 맵

CEO 가 본문을 받자마자 8개 {{...}} placeholder 를 실제 UUID 로 치환한다.

GET /api/companies/{cid}/agents → role 이 researcher·analyst·engineer·ceo 인 4명 id
GET /api/companies/{cid}/projects → name 이 Onboarding·시장 데이터 수집 시스템·비효율성 분석 + 기회 매트릭스 + 팩트체크·봇 설계 + 보고서 빌더 인 4개 id
치환 후 child 생성 시작. 이름 불일치 시 "ID 매핑 불일치" 보고 후 정지.


역할nameplaceholder시장 데이터 리서처researcher{{MARKET_RESEARCHER_AGENT_ID}}차익거래 분석가analyst (general){{ARB_ANALYST_AGENT_ID}}봇·슬라이드 제작자engineer{{BOT_BUILDER_AGENT_ID}}CEOceo (self){{CEO_AGENT_ID}}
project nameplaceholderOnboarding{{ONBOARDING_PROJECT_ID}}시장 데이터 수집 시스템 (단계 1){{DATA_COLLECTION_PROJECT_ID}}비효율성 분석 + 기회 매트릭스 + 팩트체크 (단계 2){{ANALYSIS_MATRIX_PROJECT_ID}}봇 설계 + 보고서 빌더 (단계 3, 4){{BOT_REPORT_PROJECT_ID}}

진행 흐름 (4단계)
단계 1 — 시장 데이터 리서처

assigneeAgentId: {{MARKET_RESEARCHER_AGENT_ID}}
projectId: {{DATA_COLLECTION_PROJECT_ID}}
title: [BTC/USDT] 차익거래 시장 데이터 6종 수집·구조화

본문 — 단계 1
markdown# 임무
지정 자산군 BTC/USDT 의 차익거래 시장 데이터 6종을 거래소 공개 API·공시·공개 데이터셋·Bright Data 게이트를 통해
시각 동기화(UTC)하여 수집하고, workspace 안에 구조화 파일로 떨군다.

# 입력 변수 (1차 실행)
- ASSET: "BTC/USDT"
- PRIMARY_VENUE: "Binance USDT-M"
- VENUES: ["Binance", "OKX", "Bybit"]
- ARB_TYPES: ["cross_exchange", "funding_rate", "cash_and_carry_basis", "triangular"]

# 사용 도구 (코멘트 첫 줄에 명시)
- 거래소 공개 REST API (읽기 전용, curl / python requests)
  - 현물·선물 ticker / orderbook depth / funding rate / mark·index price
  - 예: Binance /fapi/v1/premiumIndex, /fapi/v1/depth, /api/v3/ticker/bookTicker
  - 모든 호출에 요청 시각(UTC) 기록. rate limit 준수.
- brightdata CLI (~/.brightdata/ OAuth 영속)
  - brightdata search "<query>"  — 거래소 공지·규제 뉴스·출금 중단 이슈
  - brightdata scrape <URL>       — 거래소 수수료/펀딩 정책 페이지

# 수집 절차 (산출물 6종)
1. asset_profile.md       — 계약 명세(틱/랏/수수료 티어/펀딩 주기) + 대상 거래소
2. venue_matrix.csv       — VENUES 각각 maker/taker 수수료·펀딩 주기·출금 수수료/시간·유동성
3. price_snapshots.csv    — {ASSET} 현물·선물 동기화 가격 스냅샷 N회 (각 행 UTC ts)
4. funding_basis.json     — 무기한 펀딩비 시계열(30~90일) + 현물선물 베이시스
5. spread_series.csv      — 거래소간/삼각 스프레드 + 각 레그 호가뎁스(체결가능 size)
6. dataset_imports/       — 공지·규제·뉴스·공개 데이터셋

# 신뢰 규칙
- 모든 datapoint 에 endpoint + UTC 스냅샷 시각 보존.
- 차익거래는 시간 민감 — staleness 를 초/분 단위로 표기. 미동기화 가격 별도 표시.
- 원시 스프레드를 수익으로 단정 금지 (비용 차감·순엣지는 분석가 담당).

# 절대 제약
- 추측·평가성 어휘 금지. 미공개·내부자 정보 사용 금지.
- 거래소 API 키·시크릿·출금 권한 키 평문 노출 절대 금지 (첫 8자 + ***).
- 읽기 전용 엔드포인트만. 실거래 주문 생성/수정/취소 절대 금지.
- robots.txt·ToS·rate limit 위반 금지. MCP 호출 금지(거래소 REST + brightdata CLI 만).
- 결과는 반드시 paperclip API 코멘트로 POST.

# 출력 (코멘트, 마크다운)
사용 도구: 거래소 REST API + brightdata CLI (search · scrape)
## asset_profile  | 항목 | 값 |
## venue_matrix   | venue | maker% | taker% | funding_interval | withdraw_fee | withdraw_time | source_url |
## price_snapshots| 출처 | 스냅샷 수 | 평균가 | 동기화 오차(ms) | UTC 구간 |
## funding_basis  | 거래소 | 펀딩 평균%/8h | 펀딩 σ | 베이시스(연율%) | 관측 구간 |
## spread_series  | 유형 | 평균 스프레드(bps) | 최대(bps) | 체결가능 size | UTC 구간 |
## dataset_imports| 데이터셋/공지 | 파일 | 행수 | 핵심 컬럼 |
단계 2 — 차익거래 분석가

assigneeAgentId: {{ARB_ANALYST_AGENT_ID}}
projectId: {{ANALYSIS_MATRIX_PROJECT_ID}}
blockedByIssueIds: [단계 1 child id]
title: [BTC/USDT] 비효율성 식별 + 순엣지 산출 + 기회/리스크 매트릭스 + 팩트체크

본문 — 단계 2
markdown# 임무
단계 1 입력 6종을 정제·분석해 비효율성을 식별하고, 체결비용·슬리피지·리스크를 차감한 순엣지를 산출해 5종 산출물을 만든다.

# 입력
- workspace/asset_profile.md / venue_matrix.csv / price_snapshots.csv / funding_basis.json / spread_series.csv / dataset_imports/*
- 단계 1 리서처의 paperclip 코멘트

# 사용 도구 (코멘트 첫 줄)
- pandas + numpy + plotly
- (필요 시) 거래소 REST API 재호출 — 의심 datapoint 재검증 한정

# 산출물 (5종)
1. cleaned_data.parquet      — 통합·시각 정렬 정제본
2. inefficiencies.md         — 식별된 비효율성 5개 (유형·관측값·근거 endpoint/ts)
3. opportunity_matrix.json   — 기회/리스크 매트릭스 (유형·gross→net·capacity·decay·dominant risk)
4. fact_check.md             — 핵심 datapoint 10건 재검증 + 순엣지 재계산
5. chart_spec.json           — 4~6개 차트 spec

# 분석 절차
1. 로드 → 스키마·결측·시각 동기화 점검
2. 유형별 gross 계산:
   - cross_exchange: venue A 매수 vs venue B 매도 가격차(bps)
   - funding_rate: 펀딩 수취/지불 시계열 + 헤지 포지션 가정
   - cash_and_carry_basis: (선물−현물)/현물 연율화
   - triangular: 3-leg 사이클 곱 − 1
3. 순엣지 산출 — 비용 스택 전부 차감 명시:
   net = gross − (maker+taker fee) − slippage(현실 size) − funding(보유기간) − 전송/정산 지연비용 − financing
   → 차감 산식을 표로 그대로 보여줄 것
4. capacity·decay·dominant risk(청산·카운터파티·출금중단·디페그·체결·레짐)
5. opportunity_matrix 도출 (arbitrage-opportunity-matrix 스킬)
6. 팩트 체크: datapoint 10건 API 재호출 값·ts 일치 / 순엣지 재계산 오차 ±2%

# 절대 제약
- "추천"·"매수"·"무위험"·"확정 수익" 금지. "관측"·"이론적 기회" 사용.
- 원시 스프레드를 순엣지로 둔갑 금지. 모든 엣지는 비용 차감 산식 동반.
- 인용은 endpoint + UTC ts. 결과는 paperclip API 코멘트로 POST.

# 출력 (코멘트)
## 식별된 비효율성 5개  1. <유형> — 근거: <endpoint + UTC ts>
## 기회/리스크 매트릭스 | 유형 | gross(bps) | 비용 차감 | net(bps) | capacity | decay | 주요 리스크 |
## 팩트 체크          | # | datapoint | API 재호출 | 값 일치 | ts 일치 | OK |
## 종합 신뢰도 (이론적 기회 / 비용·리스크 가정 요약)
단계 3 — 봇·슬라이드 제작자

assigneeAgentId: {{BOT_BUILDER_AGENT_ID}}
projectId: {{BOT_REPORT_PROJECT_ID}}
blockedByIssueIds: [단계 2 child id]
title: [BTC/USDT] 자동화 봇 로직 스펙 + 인터랙티브 보고서 빌드 + Vercel 배포

본문 — 단계 3 (요지)
markdown# 임무
(A) 검증된 비효율성마다 봇 로직 스펙(트리거·가드레일·상태머신) 작성
(B) Next.js 15 + shadcn/ui + Tremor + ECharts 인터랙티브 보고서 빌드 + Vercel 배포
> 봇은 스펙·페이퍼트레이딩 한정. 실거래 주문 라우팅·자금 집행·출금 권한 키 금지.

# (A) 봇 로직 스펙 — 비효율성별 1개씩 (의사코드/설정 수준)
- data_inputs: 폴링/구독 endpoint (읽기 전용)
- trigger_entry: net spread ≥ X bps for ≥ N ticks
- trigger_exit: 스프레드 수렴 / 펀딩 플립 / 타임아웃
- sizing: capacity·뎁스 기반
- guardrails(필수): max_position, max_slippage_abort, kill_switch, daily_loss_cap, funding_flip_exit, venue_withdraw_halt_guard
- mode: PAPER (default). LIVE 는 보드 승인 시에만, 본 스펙에서는 비활성.

# (B) 5페이지: 홈 / 기회매트릭스(app/opportunities) / 차트(app/charts) / 리스크·팩트체크(app/risk) / 봇전략(app/strategy)
#   Vercel 프로젝트명 quant-arbitrage-{ASSET}, VERCEL_API_TOKEN 비면 BLOCK 후 중단

# 디자인 가드: paper/ink/rust + Noto Serif/Sans KR, 글래스·네온·이모지 금지
# 절대 제약: "무위험"·"확정 수익" 암시 금지, 봇 슬라이드 비용·리스크·PAPER 명시, 시크릿 평문 금지
단계 4 — CEO (Routines 변환 + ETH/USDT 재실행)

assigneeAgentId: {{CEO_AGENT_ID}}
blockedByIssueIds: [단계 3 child id]
title: Routines 로 워크플로 패키징 + ETH/USDT 갈아끼우기

본문 — 단계 4
markdown1. 단계 1~3 을 routine "arbitrage-research-pipeline" 으로 패키징
2. "BTC/USDT" → {ASSET}, 거래소 리스트 → {VENUES}, ARB_TYPES 변수화
3. routine 실행: ASSET="ETH/USDT", PRIMARY_VENUE="Binance USDT-M", VENUES=["Binance","OKX","Bybit"]
4. 동일 워크플로로 ETH/USDT 보고서 자동 생성, BTC 와 나란히 비교
5. (확장) 데이터 소스 어댑터(거래소 API → DART/pykrx)만 교체하면 주식·ETF·채권으로 일반화 — 보드에 옵션 제시
# 절대 제약: 구조·capabilities 변경 금지, 입력 변수만 치환. 수익 보장·실집행 금지.

사용자 승인 게이트 · 사용 도구 · 회사 전역 제약
각 child done 전 parent 에 "단계 N 완료 보고" 코멘트 → 사용자 "승인/반려" 응답 후에만 다음 단계 위임 (반려 시 수정 child 신규 생성). 공통 도구는 거래소 공개 REST API(읽기 전용) + brightdata CLI + paperclip 공식 스킬 + 회사 도메인 스킬(arbitrage-glossary, arbitrage-opportunity-matrix, market-data-evidence-citation, nextjs-tremor-report). 전역 제약: 추가 채용 금지(4인 고정)·승인 게이트 우회 금지·MCP 금지·수익 보장/무위험/투자 권유 금지·실거래 집행/주문 라우팅/출금 키 금지·시크릿 평문 금지.
