# 💳 PG비교소 (PG Compare)

온라인 쇼핑몰·소상공인이 **PG(결제대행) 수수료를 실제로 비교**해 보는 무료 계산기 모음.
연매출 구간과 월 카드매출만 넣으면 PG사별 월·연간 예상 수수료가 나옵니다.

**라이브 데모 → https://pg-compare.salesfather.workers.dev**

---

## 만든 이유

PG 계약은 견적서에 숫자가 많고, 영세·중소 우대수수료가 적용되는지에 따라
실제 부담이 크게 달라집니다. "어디가 싼가"보다 먼저 알아야 하는 건
**내 매출 구간에서 내가 내는 요율이 얼마인가**입니다.

PG비교소는 요율표를 읽는 대신 숫자 몇 개를 넣어 결과를 바로 보게 만들었습니다.
계약 전에 확인해야 할 불공정 조항도 체크리스트로 점검할 수 있습니다.

## 무엇이 들어 있나

### 비교 계산기

| 도구 | 내용 | 페이지 |
|---|---|---|
| PG 수수료 통합 비교 | KG이니시스·헥토파이낸셜·토스페이먼츠·NHN KCP·나이스페이·카카오페이 6개사 월·연간 예상 수수료 (VAT 별도/포함) | [`index.html`](index.html) |
| PG사별 상세 계산 | 사별 요율 구조·가입비·정산 조건 반영 | [`kg-inicis.html`](kg-inicis.html) · [`nhn-kcp.html`](nhn-kcp.html) · [`nicepay.html`](nicepay.html) · [`toss-payments.html`](toss-payments.html) |
| 간편결제 비교 | 네이버페이·카카오페이·토스페이·페이코 | [`simple-pay.html`](simple-pay.html) |
| 결제수단별 비교 | 가상계좌·계좌이체·휴대폰결제, 객단가별 유리한 수단 | [`virtual-account.html`](virtual-account.html) |
| VAN vs PG | 카드단말기(VAN)와 온라인 PG 수수료 비교 | [`pg-vs-van.html`](pg-vs-van.html) |
| 우대수수료 소급 환급 | 신규 사업자가 돌려받을 수 있는 금액 계산 | [`refund-guide.html`](refund-guide.html) |

### 계약 점검

- **악덕 PG·불공정 계약 판별기** — 10개 항목 위험도 진단 ([`bad-pg-checklist.html`](bad-pg-checklist.html))
  위약금·독점 조항·정산 주기·해지 조건처럼 나중에 문제가 되는 항목을 계약 전에 확인합니다.

### 사이트 페이지

소개([`about.html`](about.html)) · 문의([`contact.html`](contact.html)) ·
개인정보처리방침([`privacy.html`](privacy.html)) · 이용약관([`terms.html`](terms.html))

## 기술 스택

- **정적 HTML 14쪽** — 빌드 도구 없이 파일을 열면 동작합니다.
- **Tailwind CSS** (CDN) + **Pretendard** 웹폰트
- 계산은 **전부 브라우저 JavaScript**. 입력값 전송·수집 없음.
- `robots.txt` · `sitemap.xml` · 페이지별 메타태그 포함
- 배포: **Cloudflare Workers** 정적 자산

## 로컬에서 보기

```bash
python3 -m http.server 8000
# 브라우저에서 http://localhost:8000
```

## 폴더 구조

```
pg-compare/
├── index.html              # PG 6개사 통합 수수료 비교
├── kg-inicis.html          # KG이니시스
├── nhn-kcp.html            # NHN KCP
├── nicepay.html            # 나이스페이
├── toss-payments.html      # 토스페이먼츠
├── simple-pay.html         # 간편결제 4종
├── virtual-account.html    # 가상계좌·계좌이체·휴대폰결제
├── pg-vs-van.html          # VAN vs PG
├── refund-guide.html       # 우대수수료 소급 환급
├── bad-pg-checklist.html   # 악덕 PG 판별 체크리스트
├── about.html · contact.html · privacy.html · terms.html
├── robots.txt · sitemap.xml
└── google9deef13336af8697.html   # Google Search Console 소유 확인 파일
```

## 참고

- 요율은 공개된 PG사 요율표를 바탕으로 정리한 **추정치**입니다. 실제 계약 요율은
  협상·업종·거래액에 따라 달라지므로 계약 전 PG사에 직접 확인하세요.
- 특정 PG사를 추천하거나 광고비를 받고 노출하지 않습니다.
- 계산 결과는 참고용이며 계약 판단의 근거 자료로만 쓰세요.

## 문의

- 만든 사람: 정성섭 (SalesFather) — KT 소상공인 컨설턴트
- 메일: salesfather@naver.com
- 라이브: https://pg-compare.salesfather.workers.dev

---

## English summary

**PG Compare** is a free Korean-language tool for small online merchants to
compare payment-gateway (PG) fees. Enter your annual revenue bracket and monthly
card sales, and it estimates monthly and yearly fees across six PG providers
(KG Inicis, Hecto Financial, Toss Payments, NHN KCP, NICEPAY, Kakao Pay), plus
per-provider detail pages, simple-pay and payment-method comparisons, VAN vs PG,
and a small-business fee refund calculator. A 10-point checklist helps spot
unfair PG contract terms before signing.

Static HTML + Tailwind CSS (CDN) + vanilla JavaScript, no backend, no data
collection. Deployed on Cloudflare Workers.

**Live demo → https://pg-compare.salesfather.workers.dev**
