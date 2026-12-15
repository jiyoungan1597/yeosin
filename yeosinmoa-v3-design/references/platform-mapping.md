# Yeosinmoa v3 · Platform Mapping

라이트 단일 모드. 모든 값은 `design-model.yaml` 에서 온다.

## 1. HTML / CSS / WEB

### Font Loading

```html
<link rel="stylesheet" href="https://cdn.jsdelivr.net/gh/orioncactus/pretendard@v1.3.9/dist/web/variable/pretendardvariable-dynamic-subset.min.css">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=JetBrains+Mono:wght@400&display=swap" rel="stylesheet">
<link rel="stylesheet" href="https://unpkg.com/@phosphor-icons/web@2/src/regular/style.css">
```

### CSS Custom Properties

```css
:root {
  /* primitives */
  --n-0: #FFFFFF; --n-50: #F6F7F8; --n-100: #EFF1F3; --n-200: #E3E6EA; --n-300: #CDD2D8;
  --n-400: #A9B0B8; --n-500: #848B94; --n-600: #646B74; --n-700: #474D55; --n-800: #2F343A; --n-900: #1B1E22;
  --b-50: #EEF5FF; --b-100: #DCEBFF; --b-200: #BCD8FE; --b-300: #8FBDFC; --b-400: #5C9DF9;
  --b-500: #3182F6; --b-600: #1F6FE5; --b-700: #1B5BC4; --b-800: #1A4A9C; --b-900: #163A75;
  --red-50: #FFF0F1; --red-500: #D8343F; --red-700: #B0242E;
  --ind-50: #EEF1FC; --ind-500: #2D4BC2; --ind-700: #22398F;
  --grn-50: #E8F6EF; --grn-500: #1E9E63; --grn-700: #157A4B;
  --org-50: #FFF3E0; --org-500: #E57A00; --org-700: #9A5200;

  /* semantic */
  --background: var(--n-50); --bg: var(--background);
  --surface1: var(--n-0); --surface2: var(--n-100); --surface3: var(--n-200);
  --border: rgba(27,30,34,0.08); --border-visible: rgba(27,30,34,0.20); --divider: rgba(27,30,34,0.05);
  --hairline-half: rgba(27,30,34,0.12);
  --text1: var(--n-900); --text2: var(--n-700); --text3: var(--n-600); --text4: var(--n-500);
  --accent: var(--b-500); --accent-hover: var(--b-600); --accent-pressed: var(--b-700);
  --accent-text: var(--b-700); --accent-subtle: rgba(49,130,246,0.09); --accent-subtle-hover: rgba(49,130,246,0.16);
  --on-accent: var(--n-0);
  --fill-weak: rgba(27,30,34,0.05); --hover: rgba(27,30,34,0.05); --pressed: rgba(27,30,34,0.08);
  --neutral-fill: var(--n-800); --inverse: var(--n-900); --on-inverse: var(--n-0);
  --positive: var(--red-500); --positive-weak: var(--red-50);
  --negative: var(--ind-500); --negative-weak: var(--ind-50);
  --success: var(--grn-500); --success-bg: var(--grn-50); --success-fg: var(--grn-700);
  --warning: var(--org-500); --warning-bg: var(--org-50); --warning-fg: var(--org-700);
  --error: var(--red-500); --error-bg: var(--red-50); --error-fg: var(--red-700);
  --focus-ring: 0 0 0 3px rgba(49,130,246,0.09);

  /* type */
  --font-body: "Pretendard Variable", Pretendard, -apple-system, "Apple SD Gothic Neo", sans-serif;
  --font-mono: "JetBrains Mono", ui-monospace, Consolas, monospace;
  --numeral: 28px; --display: 32px; --heading: 20px; --subheading: 17px; --body: 15px;
  --body-sm: 14px; --label: 13px; --caption: 12px; --micro: 11px;

  /* space, radius */
  --space-2xs: 2px; --space-xs: 4px; --space-sm: 8px; --space-ms: 12px; --space-md: 16px;
  --space-lg: 24px; --space-xl: 32px; --space-2xl: 40px; --space-3xl: 64px; --space-4xl: 96px;
  --radius-element: 4px; --radius-chip: 6px; --radius-control: 8px; --radius-component: 12px;
  --radius-container: 16px; --radius-pill: 999px;

  /* depth, motion */
  --shadow-1: 0 1px 2px rgba(20,24,40,0.06);
  --shadow-2: 0 4px 16px rgba(20,24,40,0.08), inset 0 0 0 1px rgba(27,30,34,0.06);
  --shadow-3: 0 12px 32px rgba(20,24,40,0.14);
  --ease: cubic-bezier(0.2, 0, 0, 1); --dur-color: 100ms; --dur-fast: 200ms; --dur-normal: 240ms;
}

body {
  font-family: var(--font-body); font-size: var(--body); font-weight: 500; line-height: 1.45;
  background: var(--bg); color: var(--text1);
  font-variant-numeric: tabular-nums; -webkit-font-smoothing: antialiased; word-break: keep-all;
}
```

### Core component CSS

```css
.btn { display: inline-flex; align-items: center; justify-content: center; gap: 6px; height: 40px; padding: 0 16px;
  border: 0; border-radius: var(--radius-control); font: 600 14px/20px var(--font-body); cursor: pointer;
  transition: background var(--dur-fast) var(--ease), box-shadow var(--dur-fast) var(--ease), color var(--dur-color) var(--ease); }
.btn--primary { background: var(--accent); color: var(--on-accent); }
.btn--primary:hover { background: var(--accent-hover); }
.btn--primary:active { background: var(--accent-pressed); }
.btn--weak { background: var(--accent-subtle); color: var(--accent-text); }
.btn--outline { background: transparent; color: var(--text1); box-shadow: inset 0 0 0 1px var(--border-visible); }
.btn--outline:hover { background: var(--hover); }
.btn:focus-visible { outline: none; box-shadow: inset 0 0 0 2px var(--accent), var(--focus-ring); }

.card { background: var(--surface1); border-radius: var(--radius-component); padding: var(--space-md);
  box-shadow: inset 0 0 0 1px var(--border); }

.chip { height: 28px; padding: 0 8px; border: 0; border-radius: var(--radius-chip); background: transparent;
  font: 600 13px/20px var(--font-body); color: var(--text3); }
.chip.is-selected { background: var(--fill-weak); color: var(--text1); box-shadow: inset 0 0 0 0.5px var(--hairline-half); }

.delta--up { color: var(--positive); }   /* 항상 ▲ 기호와 함께 */
.delta--down { color: var(--negative); } /* 항상 ▼ 기호와 함께 */
```

### Responsive / Mobile (2026-12-15 추가)

```html
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
```

```css
:root { --touch-min: 44px; --appbar-h: 52px; --tabbar-h: 56px; --page-x: 32px; }

/* hover 는 마우스 기기에서만 */
@media (hover: hover) {
  .btn--primary:hover { background: var(--accent-hover); }
  .card-row:hover { background: var(--hover); }
}

/* tablet: 3단 → 한 열 */
@media (max-width: 1023px) {
  :root { --page-x: 24px; }
  .app { grid-template-columns: 1fr; }      /* 우측 패널은 메인 아래로 */
  .gnb-nav { display: none; }               /* 메뉴는 아이콘 버튼으로 */
}

/* mobile */
@media (max-width: 767px) {
  :root { --page-x: 16px; }
  .metrics { grid-template-columns: 1fr 1fr; }
  .chips { flex-wrap: nowrap; overflow-x: auto; scrollbar-width: none; }
  .chip { height: 32px; flex-shrink: 0; }
  .input { height: 48px; font-size: 16px; }
  .rt { display: none; }                    /* 5열 이상 표 → 카드 리스트 */
  .card-list { display: flex; }
  .side { display: none; }                  /* 우측 패널 → 요약 바 + 바텀시트 */
  .summary-bar { display: flex; }
}

.tabbar { position: fixed; left: 0; right: 0; bottom: 0; height: calc(var(--tabbar-h) + env(safe-area-inset-bottom));
  padding-bottom: env(safe-area-inset-bottom); display: flex; background: var(--surface1); box-shadow: inset 0 1px 0 var(--border); }
.tabbar a { flex: 1; display: flex; flex-direction: column; align-items: center; justify-content: center; gap: 2px;
  font: 600 11px/16px var(--font-body); color: var(--text4); }
.tabbar a i { font-size: 24px; }
.tabbar a.is-active { color: var(--text1); }   /* 블루 금지 */

.card-row { display: flex; flex-direction: column; gap: 8px; padding: 14px 16px; min-height: 72px;
  background: var(--surface1); border-radius: var(--radius-component); box-shadow: inset 0 0 0 1px var(--border); }
.card-row:active { background: var(--pressed); }

/* 작은 아이콘 버튼의 터치 영역만 44px 로 */
.icon-btn { position: relative; }
.icon-btn::before { content: ''; position: absolute; inset: 50% auto auto 50%; width: var(--touch-min); height: var(--touch-min); transform: translate(-50%, -50%); }
```

## 2. REACT / TAILWIND

```js
// tailwind.config.js
module.exports = {
  theme: {
    extend: {
      colors: {
        bg: '#F6F7F8', surface: { 1: '#FFFFFF', 2: '#EFF1F3', 3: '#E3E6EA' },
        ink: { 1: '#1B1E22', 2: '#474D55', 3: '#646B74', 4: '#848B94' },
        brand: { DEFAULT: '#3182F6', hover: '#1F6FE5', pressed: '#1B5BC4', text: '#1B5BC4', weak: 'rgba(49,130,246,0.09)' },
        neutralFill: '#2F343A',
        positive: { DEFAULT: '#D8343F', weak: '#FFF0F1' },
        negative: { DEFAULT: '#2D4BC2', weak: '#EEF1FC' },
        success: { DEFAULT: '#1E9E63', bg: '#E8F6EF', fg: '#157A4B' },
        warning: { DEFAULT: '#E57A00', bg: '#FFF3E0', fg: '#9A5200' },
        error: { DEFAULT: '#D8343F', bg: '#FFF0F1', fg: '#B0242E' },
        hairline: 'rgba(27,30,34,0.08)', divider: 'rgba(27,30,34,0.05)', hover: 'rgba(27,30,34,0.05)',
      },
      fontFamily: { sans: ['"Pretendard Variable"', 'Pretendard', '-apple-system', 'sans-serif'], mono: ['"JetBrains Mono"', 'ui-monospace', 'monospace'] },
      fontSize: {
        numeral: ['28px', { lineHeight: '1.3', letterSpacing: '-0.02em', fontWeight: '700' }],
        display: ['32px', { lineHeight: '1.3', letterSpacing: '-0.02em', fontWeight: '700' }],
        heading: ['20px', { lineHeight: '1.45', letterSpacing: '-0.01em', fontWeight: '700' }],
        subheading: ['17px', { lineHeight: '1.45', fontWeight: '700' }],
        body: ['15px', { lineHeight: '1.45', fontWeight: '500' }],
        'body-sm': ['14px', { lineHeight: '20px', fontWeight: '600' }],
        label: ['13px', { lineHeight: '20px', fontWeight: '600' }],
        caption: ['12px', { lineHeight: '16px', fontWeight: '500' }],
        micro: ['11px', { lineHeight: '16px', fontWeight: '500' }],
      },
      spacing: { '2xs': '2px', xs: '4px', sm: '8px', ms: '12px', md: '16px', lg: '24px', xl: '32px', '2xl': '40px', '3xl': '64px', '4xl': '96px' },
      borderRadius: { element: '4px', chip: '6px', control: '8px', component: '12px', container: '16px' },
      boxShadow: {
        hairline: 'inset 0 0 0 1px rgba(27,30,34,0.08)',
        1: '0 1px 2px rgba(20,24,40,0.06)',
        2: '0 4px 16px rgba(20,24,40,0.08), inset 0 0 0 1px rgba(27,30,34,0.06)',
        3: '0 12px 32px rgba(20,24,40,0.14)',
      },
      transitionTimingFunction: { ys: 'cubic-bezier(0.2, 0, 0, 1)' },
      minHeight: { touch: '44px' }, minWidth: { touch: '44px' },
      height: { appbar: '52px', tabbar: '56px' },
    },
    // 모바일 우선: 접두어 없는 클래스 = 모바일(375 기준), md: = 768 이상 tablet, lg: = 1024 이상 desktop
    screens: { md: '768px', lg: '1024px', xl: '1280px' },
  },
};
// 전역: <body className="font-sans tabular-nums bg-bg text-ink-1">
// 예) 3단 레이아웃: <div className="grid grid-cols-1 lg:grid-cols-[1fr_340px]">
// 예) 지표 카드:   <div className="grid grid-cols-2 lg:grid-cols-4 gap-ms">
// 예) 표/카드 전환: <table className="hidden md:table"> ... <ul className="flex flex-col gap-sm md:hidden">
// 예) 하단 탭바:   <nav className="fixed inset-x-0 bottom-0 h-tabbar pb-[env(safe-area-inset-bottom)] md:hidden">
// 예) hover 제한:  Tailwind v3.4+ 는 hover: 가 기본으로 (hover: hover) 기기에서만 동작하도록 future.hoverOnlyWhenSupported: true 설정
```

## 3. SWIFTUI

```swift
import SwiftUI

extension Color {
    static let ysBackground = Color(hex: 0xF6F7F8)
    static let ysSurface1 = Color.white
    static let ysSurface2 = Color(hex: 0xEFF1F3)
    static let ysSurface3 = Color(hex: 0xE3E6EA)
    static let ysText1 = Color(hex: 0x1B1E22)
    static let ysText2 = Color(hex: 0x474D55)
    static let ysText3 = Color(hex: 0x646B74)
    static let ysText4 = Color(hex: 0x848B94)
    static let ysAccent = Color(hex: 0x3182F6)
    static let ysAccentPressed = Color(hex: 0x1B5BC4)
    static let ysAccentText = Color(hex: 0x1B5BC4)
    static let ysPositive = Color(hex: 0xD8343F)
    static let ysNegative = Color(hex: 0x2D4BC2)
    static let ysSuccess = Color(hex: 0x1E9E63)
    static let ysWarning = Color(hex: 0xE57A00)
    static let ysError = Color(hex: 0xD8343F)
    static let ysHairline = Color(red: 27/255, green: 30/255, blue: 34/255).opacity(0.08)

    init(hex: UInt32) {
        self.init(red: Double((hex >> 16) & 0xFF) / 255, green: Double((hex >> 8) & 0xFF) / 255, blue: Double(hex & 0xFF) / 255)
    }
}

extension Font {
    // Pretendard 를 번들에 포함하고 Info.plist 에 등록. 숫자는 .monospacedDigit()
    static func ys(_ size: CGFloat, _ weight: Font.Weight) -> Font { .custom("Pretendard", size: size).weight(weight) }
    static let ysNumeral = ys(28, .bold).monospacedDigit()
    static let ysHeading = ys(20, .bold)
    static let ysSubheading = ys(17, .bold)
    static let ysBody = ys(15, .medium)
    static let ysLabel = ys(13, .semibold)
    static let ysCaption = ys(12, .medium)
}

struct YSCard: ViewModifier {
    func body(content: Content) -> some View {
        content
            .padding(16)
            .background(Color.ysSurface1)
            .clipShape(RoundedRectangle(cornerRadius: 12, style: .continuous))
            .overlay(RoundedRectangle(cornerRadius: 12, style: .continuous).strokeBorder(Color.ysHairline, lineWidth: 1))
    }
}
```
