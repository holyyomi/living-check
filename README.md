# living-check

이사·입주 집 계약 3종 10초 진단. 집 크기·이사 날짜·렌탈 상태·인터넷 약정 네 가지만 고르면 **이사 견적 + 정수기·가전 렌탈 위약금 + 인터넷 할인반환금**을 한 화면에서 계산해 보여주는 정적 웹앱입니다.

- https://holyyomi.github.io/living-check/
- 외부 리소스 없이 단일 `index.html`로 동작합니다. (다크모드·390px 대응)
- 결과 화면 최상단 첫 줄에 대가성 문구를 표기합니다.

## 제휴 링크 교체 (1분)

`index.html` 안의 `PARTNERS` 객체만 고치면 됩니다. `url`이 비어 있거나 `on:false`이면 깨진 링크 대신 '상담 전 확인 체크리스트'가 열립니다.

```js
var PARTNERS = {
  move:  {on:true,  url:"https://dbdbdeep.com/ma/link.php?lncd=S00276387CC06061568H"}, // 다이사
  clean: {on:true,  url:"https://app.ac/W3CQywJ03"},                                   // 숨고
  rental:{on:false, url:"", name:""},   // ← 링크프라이스 LGE.COM 등 렌탈 CPS 딥링크 발급 시 url+name+on:true
  net:   {on:false, url:"", name:""},   // ← 위와 동일 (가전·인터넷 딥링크)
  credit:{on:true,  url:"https://newtip.net/click.php?m=allcredit&a=A100711630&l=0000", name:"올크레딧 무료 신용점수 조회"},
  nice:  {on:true,  url:"https://newtip.net/click.php?m=mycredit1&a=A100711630&l=0000", name:"NICE지키미 무료 신용조회"}
};
```

`credit`·`nice`는 링크프라이스 금융 4종(2026-12-11 승인, 사이트 코드 **A100711630** = living-check). 올크레딧 24%·NICE지키미 21%, 둘 다 광고효과인정기간 20일입니다. `a=` 값은 링크가 실제로 노출되는 등록 사이트 코드와 맞춰야 하므로 이 사이트의 코드를 그대로 쓸니다.

**링크프라이스 전환 스위치(2026-12-11)**: `rental`·`net` 링크는 이미 `data-intent="rental_consult"`/`net_consult`, `data-partner="linkprice"`로 계측이 달려 있어, 딥링크가 승인되면 위 `url`·`name`만 채우고 `on:true`로 바꾸면 바로 전환이 잡힙니다. 현재는 링크프라이스 계정에 `LGE.COM` CPS 1.4% 외 가전·렌탈·인터넷 캠페인이 없어 `on:false`(체크리스트 노출) 상태입니다.

## GA4 계측 (측정 ID `G-S65TFCQT4G`)

- 속성 `HolyTem Insight`(564786185) / 스트림 `holyyomi 웹앱 (living-check · winter-check)`(16526867642).
- `?src=` 또는 `?utm_source=`로 들어오면 `sessionStorage.cta_src`에 저장해 세션 동안 유지하고, `direct`가 기본값입니다.
- CTA 클릭은 `cta_click` 이벤트로 전송합니다: `src`, `intent`, `app`, `focus`, `cta_text`.
- intent 값: `move_quote`·`clean_quote`·`rental_consult`·`net_consult`·`credit_check`·`credit_check_nice`·`checklist_move`·`checklist_clean`·`checklist_rental`·`checklist_net`·`checklist_credit`·`checklist_src`·`share`.

## 진입 분기 `?focus=` (2026-12-11)

핀터레스트·블로그에서 렌탈·약정·청소로 들어온 사람이 이사 평수 Q1에 막히지 않게 하는 링크입니다.

| 링크 | 시작 화면 | 채워 두는 값 |
| --- | --- | --- |
| `?focus=rental` | Q3 렌탈 질문 | 24평·날짜 미정·인터넷 확인 필요 |
| `?focus=internet` (별칭 `net`) | Q4 인터넷 질문 | 24평·날짜 미정·렌탈 확인 필요 |
| `?focus=cleaning` (별칭 `clean`) | Q1 평수 질문 → 바로 결과 | 날짜 미정·렌탈·인터넷 확인 필요 |
| `?focus=move` | 기존 4문항 | 없음 |
| `?focus=credit` (별칭 `신용`·`신용점수`·`대출`·`credit_check`) | 신용 점검 2문항 → 신용 결과 | 없음 (이사 진단과 별도 흐름) |

결과 화면 맨 위에 "○○부터 보시는 중입니다" 안내와 함께 무엇을 기준으로 계산했는지 적고, 해당 계약 카드를 맨 위에 배치합니다. `?src=`와 함께 쓸 수 있습니다(예: `?src=pinterest&focus=rental`).

`?focus=credit`은 이사 4문항과 별도인 2문항(신용점수 확인 시점 → 대출·카드 계획) 흐름으로 들어가고, 결과에 신용점수 무료 열람 카드와 올크레딧·NICE지키미 CTA가 나옵니다. 머리말·태그·제목도 신용 점검으로 바뀝니다. 이사 진단 결과 하단에는 같은 금융 CTA가 '생활비' 블록으로 들어갑니다.

## 수치 근거

- 이사 견적: 자리톡 공개 집계(포장이사 4,228건·입주청소 5,594건, 2026년 조회). 날짜 할증 20~30%, 사다리차 한쪽 12만~31만원은 업체·플랫폼 공개 요금표 교차 확인.
- 렌탈 위약금: 소비자분쟁해결기준(공정위 고시 제2025-14호, 2025.12.18 시행) 장기 물품대여서비스업 — 의무사용기간 1년 초과면 잔여월 임대료의 10%, 1년 이하면 30%와 임대료 총합 10% 중 적은 금액.
- 이전설치비: SK매직 2.8~5.6만(2026.1 공식), 코웨이 약 6만, LG전자 약 7.8만.
- 인터넷 할인반환금: 3사 약관 산식(KT 2023.9.8 이후 180일, SK 2023.9.27·LG 2023.11.1 이후 240일 기준)에 2026.11 요금표 예시를 적용.
- 출동비: 평일 인터넷 단독 KT 36,000원 / SK브로드밴드·LG 36,300원, 주말·야간 45,000원·45,375원.
- 사은품: 판매점 공개 지급표(2026.11) 인터넷 단독 9만~23만원, 인터넷+TV 25만~52만원.
- 신용점수 무료 열람: 금융감독원 '무료신용조회' 안내 — 신용평가사 두 곳(NICE·KCB)에서 각각 1년 3회, 4개월마다 1회 무료. 조회 사실은 2011년 10월부터 신용평가에 반영하지 않음. 실제 대출 실행·카드 발급은 신규 신용거래로 반영.
- 점수 반영 비중: KCB 개인신용평가체계 공시(일반대상) 상환이력 21%·부채수준 24%·신용거래기간 9%·신용거래형태 38%·비금융·마이데이터 8%, 조회기록 0%.

수치는 참고값이며 확정 청구액이 아닙니다. 페이지 하단 '계산 기준 보기'에 출처를 함께 표기합니다.
