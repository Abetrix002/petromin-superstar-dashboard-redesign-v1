# Visit Detail v3 – Petromin Super Stars brand restyle

v2 (`../visit-detail-v2/`) is untouched. v3 keeps all v2 UX copy and layout improvements (Visit photos gallery, stop #, collapsible task cards, single feedback card, 5 states, lightbox) and restyles them to https://superstars.petrolubegroup.com.

Open `index.html` directly (no build, no CDN). Query params: `?state=ready|issues|empty|loading|error` and `?lang=ar`. The in-page switcher has the same controls (EN / عربي toggle flips the whole page to RTL).

## Files
- `index.html` – single-file mock; fonts in `fonts/`
- `fonts/SpaceGrotesk-latin.woff2`, `fonts/NotoSansArabic-arabic.woff2`, `fonts/LICENSE-OFL.txt` – bundled locally (both SIL OFL 1.1)
- `screenshots/` – desktop-1440-{default,issues,empty,loading,error,ar-issues}, mobile-390-{default,issues,ar-default}, **brand-vs-mock.png**
- Site references (live capture, 1440 wide): `../references/superstars-site/` (hero, how-it-works, benefits, audience, tiers, FAQ, join/footer, Arabic hero)

## What the live site actually uses (verified from computed styles + screenshots)
- **Dark/hero:** near-black `#0b0d11` hero over photo; header and "benefits/download" bands use a **wine gradient** `145deg #2b080d → #881023` (download band `#a7162b`). So the primary dark = black + deep wine, not plain red.
- **Red `#dd042b`** = accent for *numbers and controls only*: the big "01/02/03" step numerals and the FAQ ± icon. Never large fills.
- **Gold** `#e6b103` / `#f5e6a3` = primary button gradient (`90deg light→gold`, dark `#252525` text, radius 12), eyebrow dash, line icons, emphasised words on dark ("Ready to become a Petrolube"), active-nav underline. Gold is never used as text on white (1.97:1).
- **Cream/warm white** `#f9f4f4` section bg, `#fafae1` cream tint; tier tiles use pastel metal gradients (bronze orange, silver blue-grey, gold, platinum grey).
- **Headings:** Space Grotesk, *regular* weight with the emphasised phrase in *bold* (two-tone by weight, not colour, on light bg; gold/white on dark). Eyebrow tag: dark navy chip with gold uppercase text. Body: system-ui (Inter in footer).
- **Shapes:** step cards radius 24, FAQ/panels 20–26, benefit cards 12, buttons 12; shadow `0 10px 30px -5px rgba(10,17,40,.1)`.
- Arabic page uses a proprietary face ("GE SS Two"), so we fall back to Noto Sans Arabic.

## Tokens (CSS variables in `:root`)
| Group | Variable | Value | Use |
|---|---|---|---|
| Colour | `--ink` | `#252525` | headings, body text (15.3:1 on white) |
| | `--ink-2` / `--ink-3` | `#4b4545` / `#5f5858` | secondary / muted text (6.4:1 on `#f9f4f4`) |
| | `--dark` | `#0b0d11` | eyebrow tags, chips, rating pill, icon tile, lightbox |
| | `--wine-900 → --wine-700` | `#2b080d → #881023` | summary card + app bar gradient (`--grad-wine`) |
| | `--red` | `#dd042b` | task numerals, chevrons, Fail icon, follow-up flag (5.1:1 with white) |
| | `--gold` / `--gold-light` | `#e6b103` / `#f5e6a3` | stars, stop medal, primary button (`--grad-gold`), warn icon, eyebrow dash |
| | `--cream` | `#fafae1` | hover, comment box, warn-row tint |
| | `--bg` / `--card` / `--line` | `#f9f4f4` / `#fff` / `#eadfdf` | page, cards, borders |
| | `--ok` / `--ok-100` | `#0b6b3a` / `#e3f3ea` | **only** semantic Pass (5.75:1) |
| | `--gold-ink` on `--gold-100` | `#7a5600` on `#fdf0c4` | Needs-attention text (5.8:1) |
| | `--wine-600` on `--red-100` | `#a7162b` on `#fde3e7` | Fail chip text (6.2:1) |
| Type | `--font-head` | Space Grotesk 400/700 (+ Noto Sans Arabic) | h1/h2/numerals/eyebrows |
| | `--font` | system-ui, Noto Sans Arabic fallback | body |
| | scale | h1 30/22 (mobile), h2 24/21, numerals 36/28, body 14, caption 12 | |
| Radius | `--r-btn` 12 · `--r-md` 14 · `--r-lg` 20 · `--r-xl` 24 · `--r-sm` 8 · `--r-pill` 999 | buttons, tiles, task cards, section cards, tags, chips |
| Shadow | `--shadow-card` | `0 10px 30px -5px rgba(10,17,40,.10), 0 4px 6px -4px rgba(10,17,40,.05)` | section cards |
| | `--shadow-sm` | `0 2px 8px rgba(10,17,40,.06)` | task cards |

### Brand motifs borrowed
- **Numbered steps** → task cards show red `01` numerals (site "01/02/03").
- **Medal** → gold circular **Stop 06** badge (tier-medal feel); Needs-attention icon is a gold medal dot.
- **Two-tone titles** → `<h2 class="t2">Visit <b>photos</b></h2>`.
- **Eyebrow** gold dash + uppercase; dark tag chips with gold text; gold gradient primary button (Retry).
- Not copied: hero photography, product shots, tier artwork, the real logo (a generic shield+star placeholder mark is used in the app bar).

## Dev notes
- Colours are all variables; swap `--grad-wine` / `--dark` to re-theme. Green exists only as `--ok*`.
- Logical properties used throughout (`margin-inline`, `inset-inline-end`, `text-align:start`, `border-inline-start`), so `dir="rtl"` on `<html>` mirrors everything; only the back-arrow SVG is flipped via `scaleX(-1)`.
- Arabic text (shop name, merchandiser comment) is `dir="rtl" lang="ar"` isolated; dates/times wrapped in `<bdi>` so "29 Nov 2026" doesn't scramble in RTL.
- Fonts: `@font-face` with `unicode-range` – Latin from Space Grotesk (variable 300–700), Arabic script from Noto Sans Arabic (variable). Total ≈190 KB. Licence: SIL OFL 1.1 for both (see `fonts/LICENSE-OFL.txt`).
- Status never relies on colour alone: icon shape (✓ ! ✕ –), text chip, and a screen-reader prefix.
- Arabic UI strings in the mock are illustrative machine-quality translations – need native review before ship.
- Focus ring: blue `#0b57d0` on light, gold on dark surfaces.

## v2 nits fixed
- "Both posters up" chip no longer wraps: questionnaire is now one row per question (icon · label · nowrap chip) at all widths.
- Desktop gallery no longer leaves empty space on the right: visit photos use `repeat(auto-fit,minmax(260px,1fr))` at 16:9, so 2 photos fill the row; task/feedback galleries are capped tiles with visible captions.

## Self-review checklist
- [x] Live site opened in headless Chrome + browser; hero, How it works, Benefits, Audience, Tiers, FAQ, Join/footer, AR hero captured and viewed.
- [x] No clipped text at 1440 and 390 in any state (checked visually plus a scrollWidth overflow probe: no horizontal scroll; only decorative glow is clipped).
- [x] Contrast (WCAG ratios computed): body 15.3, muted 6.4, red/white 5.1, Pass 5.75, warn 5.8, fail 6.2, gold on wine-900 9.3, gold on wine-700 4.97 (large 26px "11 min" only), light-gold on wine 7.8. Gold never used as text on white.
- [x] Arabic RTL: full-page mirror verified in `desktop-1440-ar-issues.png` and `mobile-390-ar-default.png`; Arabic font renders (Noto Sans Arabic bundled).
- [x] All screenshots viewed by me.
- Known gaps: Space Grotesk bundled is the Latin subset only (no latin-ext/vietnamese); site tier medal artwork/real logo not reproduced; lightbox and loading/error/empty states were rendered but only desktop; keyboard/screen-reader pass done by markup review, not with AT.
