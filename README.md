# living-check

이사·입주 집 계약 3종 10초 진단. 집 크기·이사 날짜·렌탈 상태·인터넷 약정 네 가지만 고르면 **이사 견적 + 정수기·가전 렌탈 위약금 + 인터넷 할인반환금**을 한 화면에서 계산해 보여주는 정적 웹앱입니다.

- https://holyyomi.github.io/living-check/
- 외부 리소스 없이 단일 `index.html`로 동작합니다. (다크모드·390px 대응)
- 제휴는 **쿠팡 파트너스 상품 링크만** 둡니다. 링크가 보이는 "이사 끝나면 그날 바로 쓰는 살림템" 블록 위·아래에 공식 대가성 문구(`이 포스팅은 쿠팡 파트너스 활동의 일환으로, 이에 따른 일정액의 수수료를 제공받습니다.`)를 고정합니다. 신용 점검 화면(`?focus=credit`)은 제휴 링크가 없어 문구를 넣지 않습니다.

## 쿠팡 파트너스 링크 (2026-12-12)

`index.html` 안의 `COUPANG` 객체만 고치면 됩니다. `items` 배열의 `url`·`price`·`note`·`why`를 바꾸면 카드에 그대로 반영됩니다. 링크는 파트너스 → 링크 생성 → 상품 링크에서 상품을 고르고 **rocket 필터**를 켠 뒤 발급한 `https://link.coupang.com/a/...` 단축 URL입니다.

```js
var COUPANG = {
  disclosure: "이 포스팅은 쿠팡 파트너스 활동의 일환으로, ...",
  updated: "2026년 12월 12일",            // 가격 기준일
  items: [ { key:"mold", tag:"곰팡이·줄눈", name:"스웰데이 곰팡이제거제 고농축 젤타입", spec:"250ml × 3개",
             why:"...", chips:["로켓배송","바르는 젤"], price:"14,850원", note:"상품평 227 · 3개 기준",
             url:"https://link.coupang.com/a/jp9M6GEfeK" }, /* wind · drain · scrub */ ]
};
```

- 상품 선정 기준(2026-12-12 20:00 전면 교체): **1~3만 원대 저관여 로켓배송 실수요템**. 고민 없이 결제되는 값이어야 하고, 파트너스 링크 생성 화면에서 **rocket 필터 + 로켓배송 배지**를 확인한 상품만 넣습니다. 같은 날 오전까지 넣었던 15~50만 원대 생활가전(로봇청소기 38만·스팀청소기 22만·음식물처리기 27.5만·가열식 가습기 28만)은 전부 폐기했습니다.
- 문풍지는 1~2만 원대 로켓 상품이 없어 로켓 + 쿠팡 PB(코멧) 10개 11,650원으로 넣었습니다.
- 수수료율은 카테고리·상품별로 쿠팡이 정하고 파트너스 화면에 표시되지 않으므로 페이지에 요율을 쓰지 않습니다.

## 테마 세트 · 골드박스 · 링크 허브 (2026-12-14)

파트너스 계정 `AF2753763`에서 **공식 골드박스 간편링크**와 **검색 위젯**을 발급받아 적용했습니다.

| 자산 | 값 | 비고 |
| --- | --- | --- |
| 골드박스 간편링크 | `https://link.coupang.com/a/jsSY4jBEv6` | 간편 링크 → `coupang.com/np/goldbox` → 302 `lptag=AF2753763`, `pageType=GOLDBOX` |
| 검색 | `https://link.coupang.com/re/AFFSRP?pageKey={검색어}&lptag=AF2753763` | 공식 위젯이 실제로 여는 URL. 위젯 iframe(Logo01 `crS9P2`·Favicon01 `crS986`)은 DPR 2~3 모바일에서 내부 레이아웃이 반토막나 잘려 보여서 네이티브 `<form method="get">`로 대체 |
| 세트 B 욕실·냄새 4종 | 78,750원 | `SETS.B` (index.html) — 배수구트랩·곰팡이젤·매직클리너·욕실화 |
| 세트 C 입주청소 5종 | 95,210원 | `SETS.C` — 매직클리너·밀대걸레·주방세제·액상세제·곰팡이젤 |
| 세트 A 한파·결로 5종 | 104,670원 | `winter-check` (문풍지·뽁뽁이·암막커튼·제습제·곰팡이젤) |
| 세트 D 수납·정리 5종 | 91,920원 | `move-in-kit.html` D 탭 (옷걸이·건조대·멀티탭·현관매트·변기커버) |

- `move-in-kit.html`은 4개 존(현관·창문 / 욕실·배수구 / 주방·청소 / 전기·수납, 15종 293,450원)을 **A~D 테마 탭 19칸(중복 포함 16종)**으로 재구성했습니다. `?set=A~D` 또는 `#set-a~d`로 해당 세트가 바로 열리고, 합계·체크 상태는 세트별로 따로 계산됩니다. 세트는 서로 겹치므로(곰팡이젤·매직클리너 등) 페이지에 그 사실을 적어 두었습니다.
- `links.html`(신규)은 인스타그램·스레드 프로필용 링크 허브입니다. 맨 위에 공식 대가성 문구, A~D 세트 → `move-in-kit.html?set=`, 계산기 4종, 「살림값」 최근 글 3편을 담고 맨 아래에 같은 문구를 다시 둡니다.
- GA4 이벤트 추가: `set_view`(세트 노출) · `goldbox_click` · `coupang_search` · `kit_set_view` · `kit_toggle`. 기존 `cta_click`·`data-partner`는 그대로입니다. `data-ev` 속성이 붙은 요소는 그 이름으로 이벤트를 보냅니다.

## 상담·견적 링크 (`PARTNERS`)

2026-12-12부터 `move`·`clean`은 `on:false`입니다(디비디비딥·숨고 제거). `url`이 비어 있거나 `on:false`이면 깨진 링크 대신 '상담 전 확인 체크리스트'가 열립니다.

```js
var PARTNERS = {
  move:  {on:false, url:""},
  clean: {on:false, url:""},
  rental:{on:false, url:"", name:""},
  net:   {on:false, url:"", name:""}
};
```

**2026-12-12 링크프라이스 전면 제외**: 링크프라이스 금융 4종(올크레딧·NICE지키미 `newtip.net` 링크, 사이트 코드 `A100711630`)과 `data-partner="linkprice"` 계측을 전부 제거했습니다. **같은 날 디비디비딥·숨고(아정당) 등 비쿠팡 제휴도 제거**했고, 남은 외부 제휴 링크는 쿠팡 파트너스 4건뿐입니다. `?focus=credit`은 링크 없는 순수 점검 안내로 유지합니다.

## GA4 계측 (측정 ID `G-S65TFCQT4G`)

- 속성 `HolyTem Insight`(564786185) / 스트림 `holyyomi 웹앱 (living-check · winter-check)`(16526867642).
- `?src=` 또는 `?utm_source=`로 들어오면 `sessionStorage.cta_src`에 저장해 세션 동안 유지하고, `direct`가 기본값입니다.
- CTA 클릭은 `cta_click` 이벤트로 전송합니다: `src`, `intent`, `app`, `focus`, `cta_text`.
- intent 값: `cp_robot`·`cp_steam`·`cp_food`·`cp_humid`(쿠팡) · `checklist_move`·`checklist_clean`·`checklist_rental`·`checklist_net`·`checklist_credit`·`checklist_src`·`share` · (`PARTNERS`에 url을 채우면 `move_quote`·`clean_quote`·`rental_consult`·`net_consult`).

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

`?focus=credit`은 이사 4문항과 별도인 2문항(신용점수 확인 시점 → 대출·카드 계획) 흐름으로 들어가고, 결과에 신용점수 무료 열람 카드와 금감원·KCB 공시 근거가 나옵니다. 머리말·태그·제목도 신용 점검으로 바뀝니다. 이사 진단 결과 하단에는 같은 점검 안내가 '생활비' 블록으로 들어갑니다. 2026-12-12 링크프라이스 제외 이후 이 화면과 블록에는 외부 제휴 링크가 없고 확인 체크리스트만 열립니다.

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


## 2026-12-19 · 1탭 직링크·첫 화면 CTA·subId 추적

- **가격 표기 제거(12/19 사용자 원칙)**: 제휴 상품 카드·세트·`links.html`에서 원 단위 가격과 '최저가·1등·역대최저' 표현을 모두 뺐습니다. 가격·할인은 쿠팡 상품 페이지에서 확인하도록 안내 문구만 남겼습니다.
- **`links.html`**: 상단에 "이번 주 핵심 살림템 3" 직접 쿠팡 링크 카드(`?subId=hub-a/b/c`)를 추가하고, 세트 4행 링크에 `&src=links`를 붙였습니다. 들어온 `?src=`(인스타·스레드 등)는 내부 앱 링크로 그대로 전달합니다.
- **`living-check` 결과**: 결과 첫 화면에 1순위 추천 카드(`data-intent="top_pick"`)와 고정 하단 CTA바(`data-intent="sticky_1"`)를 배치했습니다. `cpBlock`을 `sumCard` 바로 뒤로, `kwBlock`을 `acts` 위로 옮겼습니다.
- **`move-in-kit.html`**: 모든 쿠팡 링크에 `?subId=kit`, 골드박스 `?subId=goldbox-kit`, 검색폼 hidden `subId=search-kit`을 붙였습니다. 가격·합계 표시를 빼고 체크한 개수만 보여줍니다.
- **subId**: `living-check` 상품 링크 `?subId=lc` · 골드박스 `?subId=goldbox-lc` · 검색 `subId=search-lc`.
- **GA4**: `cta_click`에 `partner`·`sub_id`를 싣고, `data-ev`가 붙은 요소는 `cta_click`을 함께 보내지 않습니다(중복 발화 제거). 쿠팡 링크 클릭은 전용 `coupang_click`(`partner`·`sub_id`·`src`·`intent`)으로도 보냅니다. 검색폼은 submit에서 `coupang_search` + `coupang_click`을 보냅니다.

## 2026-12-20 · links.html 응급 수복

- **죽은 버튼 복구**: 섹션 제목 옆 `<span>쿠팡 바로가기</span>`를 골드박스 간편링크 앵커(`https://link.coupang.com/a/jsSY4jBEv6?subId=hub-gold`, `target="_blank" rel="noopener sponsored"`, `data-ev="goldbox_click"`)로 교체.
- **최근 글 최신화**: 「살림값」 최근 글 3편을 21호(`strawberry-mold-storage-2026`)·20호(`deposit-405-after-tax-2026`)·19호(`card-tax-deduction-2026`) 라이브 URL로 교체(제목·날짜 포함).
- **하단 고정 CTA바**: 390px 첫 화면에서 바로 누를 수 있는 `.sticky-cta` 추가(성에방지커버 3면, `subId=hub-sticky`, `data-intent="sticky_1"`). 본문 하단 여백도 96px로 늘려 가림 해소.
- **브랜드 표기**: 헤더·제목·푸터를 `홀리픽샵 · 살림값` 기준으로 정리하고, 제휴 고지 아래에 `홀리픽샵(@holypickshop)이 운영하는 링크 모음 · 블로그 「살림값」 · 계산기·진단은 홀리템 모먼츠 이름으로 열립니다.` 안내 1줄 추가. 원 단위 가격·과장 표현 0건 유지.

## 2026-12-20 · 유입-상품 동기화 · 질문 화면 1탭 직링크

- **`links.html` 동기화**: 최상단 "이번 주 핵심 살림템 3"을 12/20 SNS·핀 소재로 교체 — 멀티탭(`jrpJhW5IOW?subId=hub-multi`), 옷걸이(`jrpXZl3nEW?subId=hub-hanger`), 손난로(`jpVmz4eO8y?subId=hub-heater`). 고정 CTA바도 1순위 멀티탭(`?subId=hub-sticky`)으로 맞췄습니다. 「살림값」 최근 글 3편은 22호 노인 일자리(`senior-job-2027-deadline`)·21호 딸기(`strawberry-mold-storage-2026`)·20호 정기예금(`deposit-405-after-tax-2026`).
- **`living-check` 질문 화면 1탭 직링크**: Q1~Q4 하단에 `.qpick` 카드(`COUPANG.items`의 mold·wind·drain·scrub, `data-intent="qpick_*"`, `data-partner="coupang"`, 공식 대가성 문구 포함)를 추가했습니다. 클릭 시 `cta_click` + `coupang_click`(sub_id=lc).
- **`move-in-kit.html` 첫 화면 직링크 3**: 히어로 아래 `.quick` 3버튼(멀티탭·옷걸이·제습제, `?subId=kit-quick`, `data-intent="quick_*"`).
- **검색 스니펫**: `index.html` description을 "4가지·무료·10초" 혜택형으로 다듬고 canonical·og:url 추가. `move-in-kit.html` 제목·description에 "16종" 명시, canonical·og:url 추가.

## 2026-12-21 · links.html 품번·검색창 허브 개편

- **첫 화면**: 브랜드 미션 장문(hero)과 안내 문단을 빼고, 상단에 확정형 대가성 고지 1줄 → 실시간 검색창(`#q`) → 빠른 검색(오늘의 품번 011·보풀·얼룩·멀티탭) 순으로 배치. 골드박스 간편링크(`?subId=hub-gold`)는 「쿠팡 추천템」 섹션 머리에 유지.
- **품번 체계 `001~011`(최신 역순)**: 스레드 소재와 같은 번호 — 011 마이비 얼룩제거제 330ml(`hub-stain`) · 010 한경희 보풀제거기 HAAN-FS3000(`hub-lint`) · 009 소싱 제로 신발 건조기(`hub-dryer`) · 008 번개표 멀티탭(`hub-multi`) · 007 코멧 옷걸이(`hub-hanger`) · 006 핫뜨하트 손난로(`hub-heater`) · 005 스카치브라이트 수세미 · 004 브레프 변기 세정제 · 003 크리넥스 키친타올 · 002 코멧 필터 샤워기 · 001 다우니 섬유유연제(`hub-005`~`hub-001`). 품번 001~005는 12/20 링크 풀 v2의 0핀 상품.
- **검색**: 입력 즉시 `data-no`(품번: `11`=`011`)·`data-cat`·`data-kw`·카드 문구로 필터링. 품번에 없는 숫자는 상품명·규격으로 이어 찾고, 일치 항목이 없으면 빈 상태 안내. 세트 A~D·계산기 4종·「살림값」 최신 글(23·22·21호)도 같은 검색에 걸립니다.
- **유지**: GA4 `cta_click`·`coupang_click`(sub_id·intent·src) 계측 코드와 `?src=` 전달 로직은 그대로. 고정 CTA바는 품번 011(`?subId=hub-sticky`, `data-intent="sticky_1"`). 원 단위 가격·과장 표현 0건.


## 2026-12-27 · year-end-check.html (연말 놓친 돈 30초 진단기 신규 서브페이지)

- **`year-end-check.html` 신규**: 5문항 원클릭 체크 → 놓칠 뻔한 세액·혜택 범위(고향사랑기부·연금저축·IRP·에너지바우처), 주택청약 소득공제 별도 표시, 마감 시각 순 체크리스트, 「살림값」 직링크 7편(38·39·10·36·15·8·37호), 결과 공유·복사.
- **호스팅**: 새 GitHub 저장소 생성 권한이 없어 `living-check` Pages의 서브페이지로 배포. 주소 `https://holyyomi.github.io/living-check/year-end-check.html`.
- **`links.html` 연결**: 「계산기 · 진단」 섹션 5종으로 늘리고 `year-end-check.html?src=links` 행 추가(`data-intent="hub_app_yearend"`, `data-item="app"`).
- **GA4**: 같은 측정 ID `G-S65TFCQT4G`, `__CTA_APP="year-end-check"`. `cta_click`(intent `ye_art_*`·`share`·`copy_result`·`ye_winter`·`ye_links`·`ye_blog`) + `quiz_start`·`quiz_answer`·`result_view`·`checklist_toggle`·`reset_click`.
- **제휴 없음**: 이 페이지 자체에는 쿠팡 링크 없음(하단 `links.html` 안내 문구만).

## 2026-12-28 · links.html 허브 개편 + 쿠팡 귀속 복구(채널 holypickhub)

- **쿠팡 채널 ID `holypickhub` 신설**(12/28 · 파트너스 → 마이페이지 → 채널 아이디 관리 · 8~20자 영숫자. `holyhub`는 7자로 형식 미달 → `holypickhub`로 등록) · 간편 링크 만들기에서 채널 `holypickhub` 선택 후 **정식 링크 18건 재발급**(품번 001~017 + 골드박스). `?subId=` 수동 부착·임의 subId(`hub-*`) 0건. 전 링크 `curl -sI`(HEAD만) 302 Location `lptag=AF2753763`·`subid=holypickhub`·`pageValue/itemId` 일치 확인.
- **계산기·진단 5종을 품번 목록 위(첫 화면)로**: `year-end-check.html`(연말 놓친 돈 30초 진단기)을 `.feat` 피처 카드(짙은 그린 + `12월 31일 마감` 배지 + `30초 진단 시작하기`)로 1순위 배치, 나머지 4종은 2~5번 행.
- **품번 001~017**: 이번 주 최근 발행분 — 017 크리넥스 빨아쓰는 위생행주 블루 72매 6개(핀 90호)·016 필립스 3000 시리즈 무선 전기 주전자 HD9318/00(핀 89호) 추가 · 「오늘의 품번」·하단 고정 CTA바 = 016 · 빠른 검색 주전자·행주·보풀.
- **「살림값」 최신 글 3편**: 31·32·33호 → **40호 배당 매수 마지막 날(12/28) · 39호 주택청약종합저축(12/27) · 38호 고향사랑기부제(12/27)**.
- 검증: 로컬 390/1440 가로 넘침 0(다크 모드 포함) · 라이브 HTTP 200 · `attachments/2026-12-28/p0-links-html-live.png`.

## 2026-12-29 · 「살림값」 최신 글 41호 추가

- **「살림값」 최신 글 3편**: 40·39·38호 → **41호 폭설 다음 날 아침 5분 점검(12/28) · 40호 배당 매수 마지막 날(12/28) · 39호 주택청약종합저축(12/27)**. 41호 `after-snow-home-checklist.html` · `data-intent="hub_post_after_snow"`.
- 쿠팡 링크·품번·계산기 섹션 변경 0건(내부 링크만 교체).
