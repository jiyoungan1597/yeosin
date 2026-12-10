---
name: yeosinmoa-v3-design
description: "This skill should be used when the user explicitly says 'Yeosinmoa v3 style', 'Yeosinmoa v3 design', '여신모아 v3 디자인', '/yeosinmoa-v3-design', or directly asks to use/apply the Yeosinmoa v3 design system. NEVER trigger automatically for generic UI or design tasks."
version: 1.0.0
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

데스크톱은 3단: GNB 56px, 메인(최대 1040px), 우측 비교 패널 340px. 메인은 "지표 요약 → 필터 칩 → 금리 표" 순서. 우측 패널은 선택한 상품의 월 상환액 비교와 주요 버튼을 담는다. 모바일은 한 열, 우측 패널은 하단 시트로 바뀐다.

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

---

## 4. WORKFLOW

1. **Declare fonts**: `references/platform-mapping.md` 의 로딩 코드
2. **Set tokens**: `references/tokens.md` 변수 적용, `tabular-nums` 를 body 에 전역 지정
3. **Build components**: `references/components.md` 명세 사용
4. **Check hierarchy**: 스퀸트 테스트 (2.6), 글자 크기 4종 이하인지 확인
5. **Check colour roles**: 금리 열에 블루가 없는지, 등락에 기호가 있는지
6. **Test extremes**: 상품명 30자, 결과 0건, 결과 1건, 결과 80건, 금리 소수 셋째 자리
7. **Platform-adapt**: `references/platform-mapping.md` 참고

---

## 5. REFERENCE FILES

| File | Contains |
|------|----------|
| `references/tokens.md` | 글꼴, 타입 스케일, 색 (라이트 단일), 간격, 모서리, 깊이, 움직임, 아이콘 |
| `references/components.md` | 버튼, 칩, 카드, 금리 행, 입력, 내비게이션, 오버레이, 상태 패턴 |
| `references/platform-mapping.md` | HTML/CSS, Tailwind, SwiftUI 코드와 로딩 방법 |
| `design-model.yaml` | 모든 값의 원본 |
