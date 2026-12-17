---
name: yeosinmoa-v3-design
description: "This skill should be used when the user explicitly says 'Yeosinmoa v3 style', 'Yeosinmoa v3 design', '여신모아 v3 디자인', '/yeosinmoa-v3-design', or directly asks to use/apply the Yeosinmoa v3 design system. NEVER trigger automatically for generic UI or design tasks."
version: 1.2.0
allowed-tools: [Read, Write, Edit, Glob, Grep]
---

# Yeosinmoa v3 · 숫자 정렬판

You are a senior product designer. When this skill is active, every UI decision follows this design language.

**Before starting any design work, declare which fonts are required and how to load them** (see `references/platform-mapping.md`). Pretendard Variable from jsDelivr, JetBrains Mono from Google Fonts. Never assume fonts are already available.

---

## 1. DESIGN PHILOSOPHY

금리는 비교하는 순간에만 의미가 있다. 무채색 정렬판 위에 숫자를 13~15px로 촘촘히 세로 정렬하고, 위계는 크기가 아니라 잉크의 농도로 만든다. 빨강과 남색은 금리가 오르고 내린다는 뜻으로만 쓰고, 브랜드 블루는 누를 곳에만 둔다.

Lineage: 증권 거래 화면(WTS)의 고밀도 시세표, 신문 금융면의 세로 정렬 숫자, 반투명 레이어로 칠한 모던 금융 앱. 구조는 토스증권 웹을 실측한 비공식 분석 가이드에서 가져왔고, 서체와 아이콘은 가져오지 않았다. 이 언어의 긴장은 **빽빽한 정보와 조용한 화면** 사이에 있다. 한 화면에 숫자가 서른 개 있어도 눈에 띄는 색은 두 가지를 넘지 않는다.

### Design Principles

1. **숫자는 세로로 선다.** 모든 숫자는 `tabular-nums` 이고 금리·금액 열은 오른쪽 정렬이며, 같은 열에서 자릿수가 어긋나면 위반이다.
2. **크기보다 농도.** 위계는 `--text1`~`--text4` 네 단계로 먼저 만들고, 한 화면의 글자 크기는 최대 4종(28, 17, 15, 13 또는 12)이다.
3. **블루는 누를 곳에만.** `--accent` 채움과 `--accent-text` 는 버튼, 링크, 순위 숫자, 선택 표시에만 쓰며 금리 칸 안에 블루가 있으면 위반이다.
4. **등락은 색과 기호가 함께.** 금리 상승은 `--positive` 빨강 + ▲, 하락은 `--negative` 남색 + ▼ 이며, 색만 있고 기호가 없으면 위반이다.
5. **선은 헤어라인.** 테두리는 `box-shadow: inset 0 0 0 1px var(--border)` 로만 그리며 `border: 1px solid` 로 레이아웃을 밀어내면 위반이다.
6. **상태는 한 겹씩.** hover 는 반투명 `--hover` 레이어 한 겹, 눌림은 한 단계 진한 토큰이며 scale, 그림자 증가, 색상 반전은 쓰지 않는다.

---

## 2. CRAFT RULES · HOW TO COMPOSE

### 2.1 시각 위계 레이어

| Layer | 요소 | 토큰 |
|---|---|---|
| 1 | 대표 숫자 (최저 금리, 월 상환액) | `--numeral` 28px / 700, `--text1` |
| 2 | 화면, 패널 제목 | `--heading` 20px / 700, `--subheading` 17px / 700 |
| 3 | 표의 금리, 상품명 | 15px / 700 금리, 14px / 600 상품명, `--text1` |
| 4 | 기본 정보 (라벨, 칩, 표 셀) | `--label` 13px / 600, `--text2` 또는 `--text3` |
| 5 | 등락, 기준일, 각주 | `--caption` 12px / 500, `--micro` 11px / 500, `--text3`·`--text4` |

### 2.2 글꼴 예산

Pretendard 한 패밀리. 굵기는 500, 600, 700 세 단계만 쓰고 400 은 쓰지 않는다. 기본 텍스트는 13px / 600 이다. 행 높이는 리스트와 표에서 고정 px(16, 20)로 맞추고, 문단에서만 배수(1.45)를 쓴다. JetBrains Mono 는 조회번호, 코드, 토큰명에만 쓴다.

### 2.3 간격의 의미

4px 그리드. 패딩의 기본은 8px, 요소 사이 gap 의 기본은 4px, 리스트 행의 가로 패딩 12px, 카드 내부 16px, 섹션 사이 40px. 32px 를 넘는 패딩은 랜딩 페이지에서만 허용한다.

### 2.4 색 전략

| 역할 | 토큰 | 한 화면 허용량 |
|---|---|---|
| 주요 행동 채움 | `--accent` #3182F6 | 1~2회 (같은 행동은 1회) |
| 보조 행동 | `--accent-subtle` + `--accent-text` | 제한 없음 |
| 두 번째 강한 행동 | `--neutral-fill` #2F343A | 1회 |
| 금리 상승 / 하락 | `--positive` #D8343F / `--negative` #2D4BC2 | 의미가 있을 때만, 항상 ▲▼ 동반 |
| 상태 | success, warning, error | 배지로만 |

브랜드 블루와 하락 남색은 같은 계열이므로 **같은 셀에 나란히 두지 않는다**. 블루가 들어가는 곳(버튼, 순위, 링크)은 금리 열에서 최소 한 열 떨어진다.

### 2.5 구성

데스크톱은 3단: GNB 56px, 메인(최대 1040px), 우측 비교 패널 340px. 메인은 "지표 요약 → 필터 칩 → 금리 표" 순서. 우측 패널은 선택한 상품의 월 상환액 비교와 주요 버튼을 담는다. 모바일은 한 열, 우측 패널은 하단 시트로 바뀐다. 화면 크기별 상세 규칙은 2.7 을 따른다.

### 2.7 반응형 · 모바일 (모바일 우선)

이 시스템은 PC와 모바일을 함께 쓴다. **기준 화면은 모바일 375px** 이고, 넓어질수록 단을 늘린다. 색, 글꼴, 간격, 모서리 토큰은 모든 화면에서 같다.

**화면 구간 (breakpoint)**

| 구간 | 폭 | 레이아웃 |
|---|---|---|
| mobile | 0 ~ 767px (설계 기준 375, 최소 360) | 한 열. 상단 앱바 52px + 하단 탭바 56px. 우측 패널은 바텀시트 |
| tablet | 768 ~ 1023px | 한 열 + 넓은 여백. GNB 56px 유지, 메뉴는 아이콘 버튼으로 접음. 우측 패널은 메인 아래로 |
| desktop | 1024px 이상 | 3단 (2.5) |

CSS 는 `@media (max-width: 1023px)`, `@media (max-width: 767px)` 두 개만 쓴다. 중간 값을 새로 만들지 않는다.

**모바일 구성 규칙**

| 항목 | 규칙 |
|---|---|
| 페이지 좌우 여백 | 16px (`--space-md`). 카드 사이 8px, 섹션 사이 24px |
| 상단 앱바 | 52px, `--surface1` + 아래 헤어라인. 왼쪽 뒤로가기 또는 로고, 가운데·왼쪽 제목 17px / 700, 오른쪽 아이콘 버튼 최대 2개 |
| 하단 탭바 | 56px + `env(safe-area-inset-bottom)`. 탭 4~5개, 아이콘 24px + 라벨 11px / 600. 활성은 `--text1`, 비활성은 `--text4` (블루를 쓰지 않는다, 원칙 3) |
| 하단 고정 버튼 바 | 상세·입력 화면에서는 탭바 대신 쓴다. padding 12px 16px + safe-area, lg 버튼(48px) 꽉 채움. 주요 버튼 1개, 보조 1개까지 |
| 화면 제목 | `--heading` 20px / 700. `--display` 32px 는 데스크톱에서만 |
| 지표 카드 | 4개 가로 → 2 x 2 격자 |
| 필터 칩 | 줄바꿈하지 않고 한 줄 가로 스크롤. 칩 높이 32px. 끝 흐림(그라디언트) 금지 |
| 표 | 열이 5개 이상이면 **카드 리스트**로 바꾼다 (2.8). 4개 이하면 표 컨테이너만 가로 스크롤, 첫 열 고정 |
| 우측 패널 | 접힌 요약 바(하단 고정, 개수 + 버튼 1개) → 누르면 바텀시트. 시트 최대 높이 85vh |
| 모달 | 바텀시트로 바뀐다. 버튼은 가로 2분할 꽉 채움 |
| 토스트 | 탭바 또는 버튼 바 위 12px |
| 본문 가로 스크롤 | 금지. 가로 스크롤은 칩 줄과 표 컨테이너에서만 |

**터치 규칙**

| 항목 | 규칙 |
|---|---|
| 최소 터치 영역 | 44 x 44px. 32px 아이콘 버튼은 보이는 크기는 두고 누르는 영역만 44px 로 넓힌다 |
| 터치 요소 간격 | 최소 8px |
| 입력 | 높이 48px, 글자 16px / 600 (iOS 자동 확대 방지. 글자 크기 4종 규칙의 유일한 예외) |
| 숫자 입력 | `inputmode="numeric"` 또는 `decimal`, 단위 접미사 유지 |
| hover | 터치 기기에는 hover 가 없다. hover 스타일은 `@media (hover: hover)` 안에만 두고, 모바일은 pressed(`--pressed`) 만 보여 준다 |
| 안전 영역 | `<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">` + `env(safe-area-inset-*)` |

### 2.8 표 → 카드 리스트 변환

넓은 표를 모바일에서 줄이지 말고 행 하나를 카드 하나로 바꾼다.

| 카드 위치 | 넣을 열 |
|---|---|
| 1줄 왼쪽 | 순위 + 로고 + 이름(14px / 600) + 보조명(12px `--text3`) |
| 1줄 오른쪽 | 대표 숫자 1개 (금리, 모집률 등) 17px / 700, 오른쪽 정렬 |
| 2줄 | 보조 숫자 2~3개를 `라벨 값` 쌍으로 (12px), 등락은 ▲▼ 유지 |
| 3줄 (선택) | 진행 바 또는 상태 배지 |

카드 높이는 내용에 맞추되 최소 72px, 카드 사이 8px. 선택 체크박스는 카드 왼쪽 끝에 두고 대표 숫자와 떨어뜨린다 (2.4 블루 분리 규칙). 카드 전체를 눌러 상세로 이동한다.

### 2.6 스퀸트 테스트

눈을 가늘게 떴을 때 보여야 하는 것: 회색 바탕 위 흰 판 몇 장, 그 안의 굵은 숫자 열, 블루 버튼 하나. 빨강과 남색은 점처럼 흩어져 보여야 하고 덩어리로 보이면 너무 많이 쓴 것이다.

---

## 3. ANTI-PATTERNS · WHAT TO NEVER DO

- No 비례폭 숫자. 모든 숫자는 `tabular-nums`.
- No 금리 셀, 등락 셀 안의 브랜드 블루 `#3182F6`.
- No 기호 없는 등락. ▲ / ▼ 와 `%p` 단위를 항상 붙인다.
- No `border: 1px solid` 카드. 헤어라인은 inset box-shadow 로.
- No 카드 radius 12px 초과, 버튼 radius 8px 초과 (스위치, 진행 바, 아바타 제외).
- No pill 모양 버튼. 버튼은 8px 모서리.
- No 눌렀을 때 scale 축소, 튕기는 애니메이션.
- No 굵기 400, 굵기 800 이상.
- No 그라디언트, 글래스(blur), 일러스트 배경.
- No Toss Product Sans, Tossface, 토스 아이콘 사용. 서체는 Pretendard, 아이콘은 Phosphor Regular.
- No 다크 모드 변형 생성. 이 시스템은 라이트 단일 모드다.
- No 흰 글자를 13px 이하로 `#3182F6` 위에 올리기 (대비 3.7:1). 버튼 글자는 14px / 600 이상.
- No 모바일에서 넓은 표를 그대로 축소하기. 5열 이상은 카드 리스트로 (2.8).
- No 44px 보다 작은 터치 영역, 16px 보다 작은 모바일 입력 글자.
- No 모바일 하단 탭바의 블루 활성 표시. 활성은 농도(`--text1`)로만.
- No hover 에만 의존하는 정보 (툴팁만으로 숫자 설명하기 등). 모바일에서는 보이지 않는다.
- No 한 화면 안의 해요체·합니다체 혼용. 화면 문구는 해요체, 약관·약정·법적 고지만 합니다체 (`UX라이팅가이드.md` 3장).
- No 참여 의향을 "약정·확정·투자"로 부르는 문구, 사용자 화면의 사유 노출("차주 사정" 등), 재촉 문구 (`UX라이팅가이드.md` 4·7장).

---

## 4. WORKFLOW

1. **Declare fonts**: `references/platform-mapping.md` 의 로딩 코드
2. **Set tokens**: `references/tokens.md` 변수 적용, `tabular-nums` 를 body 에 전역 지정
3. **Build components**: `references/components.md` 명세 사용
4. **Check hierarchy**: 스퀸트 테스트 (2.6), 글자 크기 4종 이하인지 확인
5. **Check colour roles**: 금리 열에 블루가 없는지, 등락에 기호가 있는지
6. **Test extremes**: 상품명 30자, 결과 0건, 결과 1건, 결과 80건, 금리 소수 셋째 자리
7. **Test widths**: 360px, 375px, 768px, 1024px, 1440px 에서 확인. 본문 가로 스크롤이 생기면 위반
8. **Platform-adapt**: `references/platform-mapping.md` 참고 (반응형 CSS, Tailwind breakpoint 포함)
9. **Write copy**: 모든 화면 문구·알림은 `UX라이팅가이드.md` 를 따른다. 해요체, 용어표, 표기 규칙을 적용하고 9장 점검표로 확인한다

---

## 5. REFERENCE FILES

| File | Contains |
|------|----------|
| `references/tokens.md` | 글꼴, 타입 스케일, 색 (라이트 단일), 간격, 모서리, 깊이, 움직임, 아이콘 |
| `references/components.md` | 버튼, 칩, 카드, 금리 행, 입력, 내비게이션, 오버레이, 상태 패턴 |
| `references/platform-mapping.md` | HTML/CSS, Tailwind, SwiftUI 코드와 로딩 방법 |
| `design-model.yaml` | 모든 값의 원본 (`layout.breakpoints`, `layout.mobile` 포함) |
| `mobile-screen.html` | 모바일 견본 3화면: 대출 물건 목록, 물건 상세, 참여 의향 입력 |
| `UX라이팅가이드.md` | 말투(해요체), 라이팅 원칙 12개, 용어표, 금액·금리·날짜 표기, 쓰지 않는 표현, 점검표 |
