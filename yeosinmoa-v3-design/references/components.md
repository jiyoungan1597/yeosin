# Yeosinmoa v3 · Components

source 표기: **reference** = 참고 가이드에서 구조를 가져와 자체 값으로 다시 정의, **derived** = 참고 자료에 없어 원칙에서 유도.

## 1. BUTTONS (reference)

### Variants

| Variant | Background | Text | Border | Use |
|---|---|---|---|---|
| Primary | `--accent` #3182F6 | `--on-accent` | none | 한도 조회, 신청 |
| Weak | `--accent-subtle` | `--accent-text` | none | 비교함 담기, 보조 행동 |
| Neutral | `--neutral-fill` #2F343A | `--on-inverse` | none | 블루와 같은 화면의 두 번째 강한 행동 |
| Outline | transparent | `--text1` | inset 1px `--border-visible` | 조건 바꾸기, 자세히 |
| Ghost | transparent | `--text2` | none | 표 안 행동, 더보기 |
| Danger | `--error-bg` | `--error-fg` | none | 신청 취소 |

### Specs

| Size | Height | Padding x | Font | Radius |
|---|---|---|---|---|
| sm | 32px | 12px | 14px / 600 | 8px |
| md | 40px | 16px | 14px / 600 | 8px |
| lg | 48px | 20px | 16px / 600 | 8px |

### States

| State | Primary | Weak | Outline / Ghost |
|---|---|---|---|
| hover | `--accent-hover` | `--accent-subtle-hover` | `--hover` 레이어 |
| pressed | `--accent-pressed` | blue 16% | `--pressed` 레이어 |
| focus | inset 2px `--accent` + `--focus-ring` | 같음 | 같음 |
| disabled | `--surface3` + `--text4` | 같음 | `--text4` |
| loading | 14px 스피너 + "조회 중" | | |

transition: `background 200ms, box-shadow 200ms, color 100ms`. scale 없음.

## 2. CARDS / SURFACES

### Standard Card (reference)
`--surface1`, `inset 0 0 0 1px var(--border)`, radius 12px, padding 16px. 그림자 없음.

### Summary Metric Card (derived)
라벨 13px / 600 `--text3`, 값 `--numeral` 28px / 700, 등락 12px / 500 `--positive` 또는 `--negative` + ▲▼.

### Panel (reference)
우측 비교 패널. `--surface1`, radius 16px, padding 24px, 폭 340px.

## 3. INPUTS (derived)

### Text Field
높이 40px, radius 8px, `--surface1`, `inset 0 0 0 1px var(--border-visible)`, 글자 14px / 600, placeholder `--text4` 500. 금액은 오른쪽 정렬 + 단위 접미사 `--text3`.

### Label
13px / 600 `--text2`, 입력과 간격 4px.

### States

| State | 처리 |
|---|---|
| hover | inset 1px `rgba(27,30,34,0.32)` |
| focus | inset 1.5px `--accent` + focus ring |
| error | inset 1.5px `--error`, 도움말 `--error-fg` |
| disabled | `--surface2`, `--text4` |

### Multiline
최소 96px, padding 10px 12px, 같은 상태 규칙.

## 4. LISTS / RATE ROWS (reference)

### Rate Row
높이 56px, 가로 패딩 12px. 열: 순위 24px(13px / 600 `--accent-text`) · 로고 32px 원 · 상품명 14px / 600 + 금융사 12px / 500 `--text3` · 금리 15px / 700 오른쪽 정렬 · 등락 12px / 500.

### Interaction States
hover 행 전체 `--hover`, 선택 `--accent-subtle` + 왼쪽 2px `--accent` inset. 금리 셀 글자색은 상태와 무관하게 `--text1`.

### Data Row (Label + Value)
라벨 13px / 600 `--text3` 왼쪽, 값 13px / 700 `--text1` 오른쪽, 행 높이 32px.

## 5. NAVIGATION

### GNB (reference)
높이 56px, `--surface1`, 아래 헤어라인. 로고 + 메뉴 15px / 700 (`--text3`, 활성 `--text1`) + 검색 입력 + 버튼.

### Tab States (reference)
탭 17px / 700, 비활성 `--text4`, 활성 `--text1` + 아래 2px `--text1` inset 선.

### Segmented (reference)
트랙 `--fill-weak`, padding 3px, radius 8px. 항목 28px, 13px / 600, radius 6px, 선택 `--surface1` + `--shadow-1`.

## 6. TAGS / CHIPS (reference)

높이 28px, padding 0 8px, radius 6px, 13px / 600, `--text3`, 배경 없음.

### Selected State
`--fill-weak` + inset 0.5px `rgba(27,30,34,0.12)`, `--text1`. 브랜드 칩은 `--fill-weak` + `--accent-text`.

### Status Variants
상태는 칩이 아니라 Badge(19) 를 쓴다.

## 7. OVERLAYS

### Modal / Dialog (derived)
폭 400px, `--surface1`, radius 16px, padding 24px, `--shadow-3`. 버튼은 오른쪽 정렬 md 2개.

### Bottom Sheet (derived)
모바일 우측 패널, 모달 대체. 위 radius 16px, 손잡이 36x4 `--surface3`, 최대 높이 85vh, padding 8px 16px 16px + `env(safe-area-inset-bottom)`, scrim `rgba(27,30,34,0.40)`. 버튼은 가로 2분할 꽉 채움(lg 48px). 열림 240ms `--ease`, 아래에서 위로 이동만(튕김 없음).

### Dropdown / Popover (reference)
`--surface1`, radius 12px, `--shadow-2`, padding 4px, 항목 36px 13px / 600 radius 8px, hover `--hover`.

## 8. STATE PATTERNS

### Empty State
아이콘 24px `--text4` + 15px / 600 `--text2` 한 줄 + Outline sm 버튼.

### Loading
표는 행 모양 스켈레톤 (`--surface2` 막대, radius 4px). 600ms 이상일 때만 표시.

### Error
Alert error 변형 + "다시 조회" Ghost 버튼.

### Disabled
`--text4`, 채움은 `--surface3`. opacity 로 흐리게 하지 않는다.

## 9. TOGGLE / SWITCH (derived)

### Specs
트랙 40x24 pill, off `--surface3`, on `--accent`. 썸 20px `--surface1`, `--shadow-1`.

### States
hover 트랙 한 단계 진하게, focus ring, disabled `--surface2`.

## 10. CHECKBOX (derived)

### Specs
20px, radius 4px, inset 1.5px `--border-visible`.

### Variants
checked / indeterminate: `--accent` 채움 + 흰 표시.

### States
hover inset `--text3`, focus ring, disabled `--surface2`.

## 11. RADIO (derived)

### Specs
20px 원, inset 1.5px `--border-visible`, 선택 inset 6px `--accent`.

### States
Checkbox 와 같음.

## 12. SLIDER / RANGE (derived)

### Specs
트랙 4px pill `--surface3`, 채움 `--accent`, 썸 18px `--surface1` + inset 1px `--border-visible` + `--shadow-1`, 값 표시 15px / 700.

### States
hover 썸 inset `--accent`, focus ring, disabled 채움 `--text4`.

## 13. SELECT / DROPDOWN TRIGGER (derived)

### Specs
Text Field 와 같은 외형 + 오른쪽 caret 16px `--text3`.

### States
열림 시 focus 와 같은 외곽 + Dropdown(7).

## 14. TEXTAREA

### States
Text Field 와 같음.

## 15. DATA TABLE (reference)

### Header Row
`--surface2`, 높이 36px, 12px / 600 `--text3`, 정렬 표시 caret.

### Body Row
높이 52px, 아래 1px `--divider`, 13px / 600, 숫자 열 오른쪽 정렬 tabular-nums.

### Row States
hover `--hover`, 선택 `--accent-subtle`.

## 16. TABS
5번 Tab States 참고.

### Specs
탭 사이 gap 16px, 높이 40px.

### States
비활성 `--text4` / hover `--text3` / 활성 `--text1` + 2px 선 / disabled `--text4` 50%.

## 17. BREADCRUMB (derived)

### Specs
13px / 600 `--text3`, 현재 `--text1`, 구분 caret 12px `--text4`.

## 18. AVATAR / LENDER LOGO (reference)

### Sizes
24 · 32 · 40px 원.

### Specs
`--surface2` + inset 1px `--border`, 이니셜 12px / 700 `--text2`.

### Status Dot Colors
success / warning / error 8px 점, 흰 2px 테두리.

## 19. BADGE / STATUS DOT (reference)

### Specs
높이 22px, padding 0 6px, radius 4px, 12px / 600.

### Semantic Variants

| Label | bg | fg |
|---|---|---|
| 조회 전 | `--fill-weak` | `--text3` |
| 승인 | `--success-bg` | `--success-fg` |
| 심사 중 | `--warning-bg` | `--warning-fg` |
| 거절 | `--error-bg` | `--error-fg` |
| 금리 인상 | `--positive-weak` | `--positive` |
| 금리 인하 | `--negative-weak` | `--negative` |
| 최저 | `--accent-subtle` | `--accent-text` |

### Status Dot (icon-only)
6px 원, 상태 base 색.

## 20. TOOLTIP (reference)

### Specs
`--inverse`, `--on-inverse` 13px / 500, padding 8px 12px, radius 8px, 꼬리 6px.

### Coach Mark
`--accent` 바탕, 흰 글자, radius 12px, 최대 폭 280px. 기능 안내 1회만.

## 21. ALERT / BANNER (derived)

### Specs
radius 12px, padding 12px 16px, 아이콘 20px, 제목 14px / 700, 본문 13px / 500.

### Semantic Variants
info `--fill-weak` + `--text1`, success/warning/error 는 `*-bg` + `*-fg`.

## 22. TOAST / NOTIFICATION (reference)

### Specs
`--inverse`, radius 12px, 높이 48px, 14px / 600, `--shadow-3`, 하단 중앙, 3초.

### Semantic Variants
왼쪽 아이콘만 상태색, 행동 링크는 `--accent` 계열 밝은 블루 #8FBDFC.

## 23. PROGRESS BAR (derived)

### Specs
높이 4px pill, 트랙 `--surface3`, 채움 `--accent`, round cap.

### Semantic Fill Colors
success / warning / error base 색.

## 24. SPINNER (derived)

### Specs
14 / 20 / 28px, 2px 선, 트랙 `--surface3`, 머리 `--accent`, 0.8s linear.

## 25. SKELETON (derived)

### Specs
`--surface2` 에서 `--surface1` 로 흐르는 1.2s 그라디언트, radius 4px.

### Common Shapes
금리 행: 원 32 + 막대 120x12 + 오른쪽 막대 48x14.

## 26. ACCORDION (derived)

### Specs
행 48px, 15px / 600, 오른쪽 caret 16px, 구분 `--divider`.

### States
hover `--hover`, 열림 caret 180도 200ms.

## 27. MOBILE APP BAR (derived)

### Specs
높이 52px, `--surface1`, 아래 `inset 0 -1px 0 var(--border)`. 왼쪽 뒤로가기(ph-caret-left) 또는 로고, 제목 17px / 700, 오른쪽 아이콘 버튼 최대 2개. 스크롤 시 상단 고정.

### Touch
아이콘 버튼은 보이는 32px, 누르는 영역 44px (`::before` 로 확장하거나 padding).

## 28. MOBILE TAB BAR (derived)

### Specs
높이 56px + `env(safe-area-inset-bottom)`, `--surface1`, 위 `inset 0 1px 0 var(--border)`, 하단 고정. 탭 4~5개 균등 폭. 아이콘 24px + 라벨 11px / 600, 아이콘과 라벨 간격 2px.

### States
| State | 처리 |
|---|---|
| 비활성 | `--text4` |
| 활성 | `--text1`, 아이콘은 같은 Phosphor Regular (채움형으로 바꾸지 않음) |
| pressed | 탭 영역 `--pressed` |
| 알림 | 아이콘 오른쪽 위 6px `--error` 점 |

블루 활성 표시 금지 (원칙 3).

## 29. BOTTOM CTA BAR (derived)

### Specs
상세·입력 화면의 하단 고정 버튼 바. `--surface1`, 위 헤어라인, padding 12px 16px + safe-area. Primary lg(48px) 꽉 채움. 보조 행동이 있으면 Outline 또는 Weak 를 왼쪽에 1:2 비율로.

### Rule
탭바와 동시에 보이지 않는다. 버튼 바가 있는 화면은 탭바를 숨긴다.

## 30. CARD ROW (모바일 표 대체, derived)

### Specs
`--surface1`, inset 1px `--border`, radius 12px, padding 14px 16px, 최소 높이 72px, 카드 사이 8px.

| 위치 | 내용 |
|---|---|
| 1줄 왼쪽 | 로고 32px + 이름 14px / 600 + 보조명 12px / 500 `--text3` |
| 1줄 오른쪽 | 대표 숫자 17px / 700 `--text1`, 오른쪽 정렬 |
| 2줄 | `라벨 값` 쌍 2~3개, 12px, 라벨 `--text3` 값 `--text1` 600 |
| 3줄 | 진행 바 4px 또는 배지 (선택) |

### States
pressed `--pressed`, 선택 `--accent-subtle` + inset 1.5px `--accent`. 카드 전체가 누르는 영역.

## 31. SUMMARY BAR (derived)

### Specs
우측 패널의 모바일 접힌 상태. 높이 64px + safe-area, 하단 고정, `--surface1`, 위 헤어라인. 왼쪽 요약(예: "비교함 3/5", "내 참여 50억") 13px / 600, 오른쪽 Primary md 버튼 1개. 누르면 Bottom Sheet 로 펼친다.
