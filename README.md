# Visit Detail v6: v5 clarity + real iconography

Local single-file mock. Open `index.html`. v5 and v4.1 are untouched.
Query params: `?state=ready|issues|empty|loading|error`, `&lang=ar`, `&more=1`, `&lightbox=1`, `&fu=1`, `&menu=1`, `&dev=1` (opens the dev panel).

Feedback: "It looks too minimalistic right now. I want it to use good visual iconography too".

## Icon set
**Lucide** (ISC licence, `icons/LICENSE-lucide.txt`), lucide-static 0.468.0. 39 SVGs are in `icons/` and inlined as one local sprite in `index.html` (no CDN). 24px grid, stroke forced to 1.75px in CSS, round caps and joins. Drawn at 24px, or 20px inline beside text. Never smaller.
Icons used: package (stock), smile (shop feel), handshake (programme engagement), badge-check (Super Star partner), image (posters), circle-check / triangle-alert / circle-x / circle-minus (pass / attention / fail / not assessed), user, calendar, clock, timer, log-in / log-out (started / completed), map-pin (route stop), camera, message-square, languages, flag, circle-arrow-up (escalate), download (export), share-2, clipboard-check (follow-up), star (rating, filled), medal (tier), list-checks, chevrons, ellipsis, x, refresh-cw, image-off, sparkles (dev panel).
Also in `icons/` but unused in the page: store, route, trophy, shield-check. Spare. (`check-x` in the sprite is a plain tick path drawn by me, not from Lucide.)

## Added vs v5
| Area | v5 | v6 |
|---|---|---|
| Verdict header | text only | Shield emblem (the Super Stars crest shape) with a large status glyph; faint crest watermark; verdict inside a tinted panel with status icon |
| Meta line | plain text | icons for person, date and time |
| Key figures | 3 plain numbers | 5 icon tiles: Checks, Rating (star row), Photos, Time on site, Tier (Gold, medal icon; Bronze/Silver/Gold/Platinum colours supported, tier is illustrative mock data) |
| Checks | only failing ones, round status dots | all 5 checks, worst first. Each row has a tinted tile with the check's own icon, a status pill (icon + word + colour) and a coloured edge. Photo thumb stays on the failing ones |
| Section headings | text | text plus a tinted icon tile |
| Comment | text | tile with a translate icon |
| Empty / error | text | icon tiles, dashed empty cards |
| More details | passed checks, task, timeline | one disclosure with icon rows (completed by, started, completed, duration, route stop, task) and an icon timeline. Passed checks moved up into Checks |
| Buttons | text | icons on the primary action, dialog and lightbox buttons |
| Icon-only buttons | aria-label | aria-label plus a visible 14px+ tooltip on hover and focus (CSS `data-tip`) |
| Header | solid wine | gold 3px underline from the superstars.petrolubegroup.com palette (black, gold, wine) |
| Depth | none | 1px borders, soft tinted fills, one soft shadow on the verdict. One gradient (verdict only) as in v5 |

Brand source: I viewed superstars.petrolubegroup.com (EN). The site is dark, near-black with gold CTA, Space Grotesk, crest logo. I borrowed palette, type and the crest motif only. I did NOT view `/ar/` (see "Not verified").

## Kept from v5
Single column, one primary action (gold Create follow-up) plus the "…" overflow menu, one disclosure, no eyebrows, no uppercase, no letter-spacing, nothing under 14px, EN and AR RTL (chevrons mirror, layout mirrors), 1440 / 768 / 390, states default, issues, empty, loading, error, lightbox, follow-up dialog, focus ring, reduced motion.

## v5 gap fixed: state switcher
It was in the page header at 14px. Now a **floating developer panel** (bottom corner, `Mock states` button, 14px text, 44px target), outside the product layout. Marked `data-dev` and excluded from the checks below. It covers a bit of the page on mobile; it is a demo tool, not part of the design.

## Checks (browser, computed styles, `fontcheck.json`)
Run over 3 widths (1440, 768, 390) x 10 states (ready, issues, empty, loading, error, AR, more open, menu open, dialog open, lightbox open) = 30 combos.
- Text: **0 violations**. Smallest computed font size 16px. No uppercase, no letter-spacing >0.5px.
- Icons: **all rendered icons >= 20px** (smallest 20px; 45-52 icons per state).
- Icon contrast: composited icon colour vs the real background, **minimum 4.13:1** (needs 3:1). The verdict gradient is approximated by its lighter end (#881023), which is the worst case for white and light icons.
- No horizontal overflow in any combo.

## Screenshots (`screenshots/`)
- Default: `desktop-1440-default.png`, `tablet-768-default.png`, `mobile-390-fold-default.png`
- Issues: `desktop-1440-issues.png`, `desktop-1440-issues-more-open.png`, `tablet-768-issues.png`, `mobile-390-issues.png`
- AR: `desktop-1440-ar-issues.png`, `mobile-390-fold-ar-issues.png`
- Mobile fold: `mobile-390-fold-issues.png` (shop, verdict, primary button visible)
- Lightbox: `desktop-1440-lightbox.png`, `mobile-390-lightbox.png`
- States: `desktop-1440-empty.png`, `-error.png`, `-loading.png`, `-menu.png`, `-followup-dialog.png`, `-devpanel.png`
- Before (v5) vs after (v6): `before-after-desktop-1440-issues.png`, `before-after-mobile-390-fold-issues.png`

## Not verified
- `/ar/` of the live site was not opened; Arabic page brand cues are unchecked.
- Screenshots I looked at: mobile fold (issues), desktop default, issues, AR, empty, more-open, menu, lightbox, tablet issues, both before/after. NOT looked at: error, loading, dialog, devpanel, mobile-390-issues, mobile fold AR/default, mobile lightbox, tablet default. Contrast numbers came from the script for those.
- No screen reader, keyboard-only or real-device pass. Tooltips are hover and focus only, so touch users rely on aria-label.
- Arabic strings are illustrative, need native review. Tier is mock data; the real field was not confirmed.
- Contrast checked in code, not with an external tool. Not deployed to Vercel.
