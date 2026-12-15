# Yeosinmoa v3 · Tokens

모든 값은 `design-model.yaml` 에서 온다. 라이트 단일 모드.

## 0. PRIMITIVES

### Color Ramps

| Ramp | 0 / 50 | 100 | 200 | 300 | 400 | 500 | 600 | 700 | 800 | 900 |
|---|---|---|---|---|---|---|---|---|---|---|
| neutral (쿨 그레이) | #FFFFFF / #F6F7F8 | #EFF1F3 | #E3E6EA | #CDD2D8 | #A9B0B8 | #848B94 | #646B74 | #474D55 | #2F343A | #1B1E22 |
| brand (블루) | #EEF5FF | #DCEBFF | #BCD8FE | #8FBDFC | #5C9DF9 | **#3182F6** | #1F6FE5 | #1B5BC4 | #1A4A9C | #163A75 |

| Ramp | 50 | 500 | 700 | 의미 |
|---|---|---|---|---|
| red | #FFF0F1 | #D8343F | #B0242E | positive (금리 상승), error |
| indigo | #EEF1FC | #2D4BC2 | #22398F | negative (금리 하락) |
| green | #E8F6EF | #1E9E63 | #157A4B | success (승인) |
| orange | #FFF3E0 | #E57A00 | #9A5200 | warning (심사 중, 유의) |

### Opacity Primitives (잉크 반투명)

| Token | Value | Use |
|---|---|---|
| ink_02 | rgba(27,30,34,0.02) | 아주 약한 바탕 |
| ink_05 | rgba(27,30,34,0.05) | hover, fill-weak, 표 구분선 |
| ink_08 | rgba(27,30,34,0.08) | 헤어라인 테두리, pressed |
| ink_12 | rgba(27,30,34,0.12) | 0.5px 선택 외곽선 |
| ink_20 | rgba(27,30,34,0.20) | 아웃라인 버튼, 체크박스 |
| blue_08 / blue_16 | rgba(49,130,246,0.09 / 0.16) | fill-brand-weak / weakHover |

### Spacing Primitives

`0, 2, 4, 8, 12, 16, 24, 32, 40, 64, 96` (4px 그리드)

### Radii Primitives

`4, 6, 8, 12, 16, 999`

---

## 1. TYPOGRAPHY

### Font Stack

| Role | Family | Fallback |
|---|---|---|
| Display / Body | Pretendard Variable | Pretendard, -apple-system, "Apple SD Gothic Neo", sans-serif |
| Mono | JetBrains Mono | ui-monospace, Consolas, monospace |

Pretendard 를 고른 이유: 한글과 숫자의 굵기 균형이 좋고 13px / 600 에서도 획이 뭉개지지 않으며 tabular-nums 를 지원한다. 참고 가이드의 전용 서체(Toss Product Sans)를 대신한다.

### Mono Font Rules

- `mono_for_code: true` 조회번호, 코드, 토큰명
- `mono_for_metrics: false` 금리, 금액, 날짜는 Pretendard + `tabular-nums`

### Type Scale

| Token | Size | Line Height | Letter Spacing | Weight | Use |
|---|---|---|---|---|---|
| `--numeral` | 28px | 1.3 | -0.02em | 700 | 최저 금리, 월 상환액 |
| `--display` | 32px | 1.3 | -0.02em | 700 | 화면 대제목, 랜딩은 clamp 확대 |
| `--heading` | 20px | 1.45 | -0.01em | 700 | 패널, 섹션 제목 |
| `--subheading` | 17px | 1.45 | -0.01em | 700 | 카드 제목, 탭 |
| `--body` | 15px | 1.45 | -0.005em | 500 | 설명 문단, 표의 금리(700) |
| `--body-sm` | 14px | 20px | 0 | 600 | 버튼, 상품명 |
| `--label` | 13px | 20px | 0 | 600 | 기본 텍스트, 표 셀, 칩 |
| `--caption` | 12px | 16px | 0 | 500 | 등락, 기준일 |
| `--micro` | 11px | 16px | 0 | 500 | 지연 표시, 각주 |

### Typographic Rules

- body 에 `font-variant-numeric: tabular-nums` 전역 지정.
- 굵기는 500, 600, 700 만. 400 은 쓰지 않는다.
- 리스트와 표는 고정 행간(16, 20px), 문단만 1.45.
- 한 화면 글자 크기 최대 4종.
- 표기: 금리 `4.29%`, 등락 `▲0.12%p` / `▼0.20%p`, 금액 `3,000만원`, `89만 2,300원`.

---

## 2. COLOR SYSTEM (Semantic Tokens)

### Primary Mode (Light, 유일한 모드)

| Token | Value | Role |
|---|---|---|
| `--background` / `--bg` | #F6F7F8 | 화면 바탕 |
| `--surface1` | #FFFFFF | 카드, 패널, 표 |
| `--surface2` | #EFF1F3 | 표 머리, 우측 패널 바탕 |
| `--surface3` | #E3E6EA | 트랙, 비활성 채움 |
| `--border` | rgba(27,30,34,0.08) | 헤어라인 |
| `--border-visible` | rgba(27,30,34,0.20) | 아웃라인 버튼, 체크박스 |
| `--divider` | rgba(27,30,34,0.05) | 표 행 구분 |
| `--text1` | #1B1E22 | primary: 금리, 상품명 |
| `--text2` | #474D55 | secondary: 보조 본문 |
| `--text3` | #646B74 | tertiary: 라벨, 비선택 칩 |
| `--text4` | #848B94 | quaternary: 비활성, 보조 캡션 |
| `--accent` | #3182F6 | fill-brand-default |
| `--accent-hover` | #1F6FE5 | fill-brand-hover |
| `--accent-pressed` | #1B5BC4 | fill-brand-pressed |
| `--accent-text` | #1B5BC4 | 링크, 순위 숫자 (흰 바탕 6.4:1) |
| `--accent-subtle` | rgba(49,130,246,0.09) | fill-brand-weak |
| `--accent-subtle-hover` | rgba(49,130,246,0.16) | fill-brand-weakHover |
| `--on-accent` | #FFFFFF | 블루 위 글자 (3.7:1, 14px/600 이상) |
| `--fill-weak` | rgba(27,30,34,0.05) | 선택 칩, 세그먼트 트랙 |
| `--hover` / `--pressed` | rgba(27,30,34,0.05 / 0.08) | ghost 상호작용 |
| `--neutral-fill` | #2F343A | 검정 버튼 |
| `--inverse` / `--on-inverse` | #1B1E22 / #FFFFFF | 툴팁, 토스트 |
| `--positive` / `--positive-weak` | #D8343F / #FFF0F1 | 금리 상승 |
| `--negative` / `--negative-weak` | #2D4BC2 / #EEF1FC | 금리 하락 |

### Secondary Mode

없음. 다크 모드는 사용자 결정으로 제외했다. 토큰 이름은 용도·역할·상태 체계를 유지하므로 나중에 다크 값을 같은 이름에 넣으면 된다.

### Accent & Status Tints

| Status | fg (글자) | base | bg |
|---|---|---|---|
| success | #157A4B | #1E9E63 | #E8F6EF |
| warning | #9A5200 | #E57A00 | #FFF3E0 |
| error | #B0242E | #D8343F | #FFF0F1 |

### Color Usage Rules

- 브랜드 블루와 하락색 충돌 해법: 하락색을 남색 #2D4BC2 로 옮기고, 등락에는 항상 ▲▼ 기호를 붙이며, 블루는 금리 열 밖(버튼, 순위, 링크, 선택)에만 둔다.
- 빨강·남색은 "좋다 / 나쁘다" 가 아니라 "오름 / 내림" 이다. 대출에서 금리 하락이 좋은 소식이어도 색은 남색이다.
- 상태색은 배지에서만 면으로 쓴다.

---

## 3. SPACING

### Scale (4px base)

| Token | Value | Use |
|---|---|---|
| `--space-2xs` | 2px | 숫자와 단위, 텍스트 내부 |
| `--space-xs` | 4px | 기본 gap, 칩 사이 |
| `--space-sm` | 8px | 기본 패딩, 칩 가로 패딩 |
| `--space-ms` | 12px | 리스트 행 가로 패딩, 버튼 가로 |
| `--space-md` | 16px | 카드 내부, 섹션 내부 |
| `--space-lg` | 24px | 패널 내부, 카드 묶음 사이 |
| `--space-xl` | 32px | 페이지 좌우 여백 |
| `--space-2xl` | 40px | 섹션 사이 |
| `--space-3xl` | 64px | 랜딩 섹션 |
| `--space-4xl` | 96px | 랜딩 히어로 |

### Responsive (2026-12-15 추가)

| 구간 | 폭 | 페이지 여백 | 섹션 사이 |
|---|---|---|---|
| mobile | 0 ~ 767px (기준 375) | 16px | 24px |
| tablet | 768 ~ 1023px | 24px | 32px |
| desktop | 1024px 이상 | 32px | 40px |

CSS 변수는 media query 안에서 쓸 수 없으므로 구간 값은 `@media (max-width: 767px)`, `@media (max-width: 1023px)` 로 직접 쓴다.

| Token | Value | Use |
|---|---|---|
| `--touch-min` | 44px | 최소 터치 영역 |
| `--appbar-h` | 52px | 모바일 상단 앱바 |
| `--tabbar-h` | 56px | 모바일 하단 탭바 (safe-area 별도) |
| `--input-h-mobile` | 48px | 모바일 입력 높이, 글자 16px |

---

## 4. BORDERS & RADII

### Radii Scale

| Token | Value | Use |
|---|---|---|
| `--radius-element` | 4px | 배지, 태그, 체크박스 |
| `--radius-chip` | 6px | 필터 칩, 세그먼트 항목 |
| `--radius-control` | 8px | 버튼, 입력, 메뉴 항목, 툴팁 |
| `--radius-component` | 12px | 카드, 표 컨테이너 |
| `--radius-container` | 16px | 패널, 모달, 바텀시트 |
| `--radius-pill` | 999px | 스위치, 진행 바 (버튼 아님) |

### Border Treatment

| 용도 | 값 |
|---|---|
| 카드, 입력 외곽 | `box-shadow: inset 0 0 0 1px var(--border)` |
| 선택 칩 | `inset 0 0 0 0.5px rgba(27,30,34,0.12)` |
| 아웃라인 버튼 | `inset 0 0 0 1px var(--border-visible)` |
| 표 행 | `border-bottom: 1px solid var(--divider)` (표 안에서만 허용) |

---

## 5. ELEVATION & SHADOWS

Flat + hairline. 카드는 그림자 없이 흰 면과 헤어라인으로 뜬다.

| Level | Value | Use |
|---|---|---|
| 0 | hairline only | 카드, 표, 입력 |
| `--shadow-1` | 0 1px 2px rgba(20,24,40,0.06) | 세그먼트 선택 항목, 고정 헤더 |
| `--shadow-2` | 0 4px 16px rgba(20,24,40,0.08), inset 0 0 0 1px rgba(27,30,34,0.06) | 드롭다운, 팝오버 |
| `--shadow-3` | 0 12px 32px rgba(20,24,40,0.14) | 모달, 토스트 |

---

## 6. MOTION & INTERACTION

### Personality

Mechanical. 정확하고 짧다. 튕김, 확대 축소 없음.

### Timing

| Token | Value | Use |
|---|---|---|
| `--ease` | cubic-bezier(0.2, 0, 0, 1) | 모든 전환 |
| `--dur-color` | 100ms | 글자색 |
| `--dur-fast` | 200ms | 배경, 외곽선 |
| `--dur-normal` | 240ms | 패널, 오버레이 |

### Interaction States

| State | 처리 |
|---|---|
| hover | 반투명 `--hover` 레이어 한 겹 (채움 버튼은 `--accent-hover`) |
| pressed | 한 단계 진한 토큰 (`--accent-pressed`, `--pressed`) |
| focus | 바깥 링 `0 0 0 3px rgba(49,130,246,0.09)` (blue 9%) + 안쪽 테두리. 입력류 1.5px, 버튼·아이콘 버튼·토글·스위치·탭·링크·카드 2px `--accent`. 링은 대비가 낮아 단독으로 쓰지 않는다 |
| disabled | `--surface3` 바탕 + `--text4` |
| transform | 없음 |

---

## 7. ICONOGRAPHY

### Observed style

참고 서비스는 자체 제작 채움형 아이콘(둥근 모서리, 단순 실루엣)을 쓰며 재배포할 수 없다. 여신모아 자체 아이콘은 아직 없다.

### Fallback kit

- Phosphor Regular, `https://unpkg.com/@phosphor-icons/web@2/src/regular/style.css`, class `ph ph-*`
- 라인(선형) 아이콘, 약 1.5px 선, 둥근 끝. v0.1(yeosinmoa-design)과 같은 킷과 굵기로 통일(사용자 결정). 참고 서비스의 채움형과는 다르다.

### Sizes

16px (표, 칩 안) · 20px (버튼, 입력) · 24px (GNB, 빈 상태)

### Color rule

아이콘은 `currentColor`. 기본 `--text3`, 활성 `--text1`, 행동 아이콘만 `--accent-text`.

### Don't

토스 아이콘, Tossface 이모지 사용 금지. 선형 아이콘과 섞지 않는다.
