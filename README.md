# Visit Detail v4.1

Local single-file mock. Not deployed. v4 is untouched. Open `index.html` (works from `file://`; fonts are in `fonts/`; no CDN).

Brand kept: Super Stars wine/gold, Space Grotesk, Arabic RTL, EN + AR, 1440 / 768 / 390, plus states (default, issues, empty, loading, error).

Research: `research-pass-2.md`. References: `../references-v4.1/` (6 real shipped-product images, 18 Dribbble concept shots).

## What changed from v4

| Area | v4 | v4.1 |
|---|---|---|
| Findings in verdict | Plain text line | Tappable chips (icon + word) that jump to Checks |
| Metrics | 6 tiles | 4 tiles (Checks, Rating, Photos, Tasks). Time moved to the meta line |
| Meta line | Name · date | Name · date · time range · minutes on site |
| Mobile first fold (390×844) | Chrome, 3 of 6 tiles, no route/tabs | Verdict, 4 finding chips, gold CTA, 4 KPIs, route progress and tab bar all visible |
| Finding → photo | "Show photo" text link | 64×48 thumbnail on the row, opens lightbox |
| Evidence grid | Large first tile (unrelated storefront) | Equal tiles; finding-linked photos first in the issues state |
| Passed checks | "1 passed" | "1 passed · Shop feel" (names shown) |
| Lightbox | Image could touch the bottom controls | Image capped to the viewport |
| Mock-state bar (mobile) | 3 wrapped rows | One scrolling row with edge fade |

## Before / after
`screenshots/before-after-*.png` (left v4, right v4.1): desktop default and issues, tablet issues, mobile issues, mobile fold.

## Screenshots
`screenshots/`: desktop-1440, tablet-768, mobile-390 in default / issues / ar-issues; `mobile-390-fold-*` (EN issues, AR issues, default); `*-lightbox`; `*-empty`; desktop loading and error; `desktop-1440-issues-after-actions`.

## Dev notes
- Same data model and render functions as v4. New CSS blocks: `.fchips/.fchip`, `.fthumb`, 4-up `.metrics`, simplified `.ev`.
- Metric labels have two spans (`.lg` / `.sm`); mobile shows the short one.
- Chip colour is paired with an icon and text (not colour alone). Chips use `data-goto="checks"`.
- `.fthumb` needs a real photo URL; here it uses the generated SVG placeholders.
- New AR strings: `الفحوصات`, `المهام`, `الملاحظات`, `اذهب إلى هذا الفحص`, `عرض صورة: {0}`. Need native review.
- Mock actions (prev/next, escalate, export) still show toasts only.

## Checked
Automated clip + contrast audit across 18 viewport/state/language combos: no clipped text, no visible-text contrast failures (approximate on gradients; run axe before shipping). Not checked: real devices, screen reader, native Arabic review.
