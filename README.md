# Visit Detail v5: minimalist

Local single-file mock. Open `index.html`. v4.1 is untouched.
Query params: `?state=ready|issues|empty|loading|error`, `&lang=ar`, `&more=1`, `&lightbox=1`, `&fu=1`, `&menu=1`.

Feedback: "remove small texts, eyebrow texts and make the design minimalistic instead of making it crowded and cluttered."

## What the page answers
Was it done, how well, anything to act on, proof. Each question has one place:
1. **Verdict block** (wine): shop name, one meta line, one verdict sentence, one gold **Create follow-up** button, 3 figures (Checks, Rating, Photos).
2. **Needs attention**: only failing checks, each with its photo thumbnail. Hidden when all passed.
3. **Photos**: 4 plain thumbnails. Tap one to open the lightbox.
4. **Comment**: text plus a text link to show the English translation.
5. **More details**: one disclosure holding passed checks, task, and timeline.

## Removed from v4.1, and why
| Removed | Why |
|---|---|
| Eyebrow "VISIT DETAIL · DAY 7", uppercase "NEEDS ATTENTION FIRST", "Stop" label on the medal, photo source tags | User asked for no eyebrows. Titles are self-explanatory. |
| Gold medal "06" badge | Decoration. "Stop 6 of 14" is now plain text. |
| Route progress bar, legend, "5 done / 8 to go" | Not needed to judge the visit. Prev/next remain. |
| Finding chips repeated in verdict | Duplicated the Needs attention list. |
| "See what needs attention" ghost button | Second CTA. There is now one primary action. |
| 4th figure (Tasks done 1/1), 5-star row, time on site, "11 min on site" in meta | Repeated or low-value. Duration is kept in the timeline. |
| Sticky section tabs with count chips and mini header | A 5-section page does not need navigation. |
| Filter chips (All/Visit/Task/Shop) and "(4)" counts | 4 photos do not need filtering. |
| Photo overlay captions, zoom icons, "Linked to" tags | Tiny text over images. Alt text is kept for screen readers. |
| Status pills per row ("Pass" / "Needs attention" repeated) | The icon and value already say it. |
| Questionnaire card with "4 need attention" pill plus a separate "1 passed" list | Merged into Needs attention plus the disclosure. |
| Original/English segmented control and disclaimer card | Replaced by one link. The disclaimer only shows when the translation is open. |
| Task submissions card with numeral "01" and a duplicate photo | Moved into More details. The photo is already in Photos. |
| Follow-up side card, timeline card, Activity log | The form is now a dialog opened by the primary button. The timeline is in More details. The activity log was dropped. |
| Toolbar with Flag / Escalate / Export / Share buttons, mobile bottom bar | One "…" overflow menu. |
| Breadcrumb "Day 7", Prev/Next with Arabic shop names | "Route plan" back link, "Stop 6 of 14", and icon arrows. |
| Lightbox zoom, source tag, "Close ✕" glyph | Prev/Next, thumbnails, Close. |
| Shadows, borders, card-in-card | Plain white rows on a light ground. One gradient only, on the verdict. |
| Two-column layout | Single column, 960px max, 48px section gaps. |

## Rules applied
- Type scale: 14 (meta) / 16 (body) / 20 (heading and verdict, 18 on mobile) / 36 (title, 28 on mobile). Nothing is below 14px, no uppercase, no letter-spacing.
- Spacing is on an 8pt grid. Section gaps are 48px (40px on mobile).
- Brand: wine only on the app bar and verdict, gold only on the primary button, Space Grotesk and Noto Sans Arabic bundled in `fonts/`, no CDN.
- EN and AR (RTL, with logical CSS properties and mirrored icons).
- Responsive at 1440, 768 and 390. At 390 the first fold holds the shop, verdict and **Create follow-up**.
- States: default, issues, empty, loading, error. Also the lightbox, the follow-up dialog, and the overflow menu.
- Accessibility: AA contrast (muted text #5a5353 on white is about 7:1, light text #f1dede on wine is above 9:1). Visible 3px focus ring. Controls are at least 44px. The menu closes on Esc and returns focus. `prefers-reduced-motion` is respected.

## Check: no text under 14px
Script run in the browser over every visible text node's computed style. It flags font-size < 14px, `text-transform: uppercase`, or letter-spacing > 0.5px.

```js
const w=document.createTreeWalker(document.body,NodeFilter.SHOW_TEXT);let n,bad=[];
while(n=w.nextNode()){if(!n.textContent.trim())continue;const el=n.parentElement;
 if(el.closest('script,style'))continue;const cs=getComputedStyle(el);
 if(cs.display==='none')continue;
 if(parseFloat(cs.fontSize)<14||cs.textTransform==='uppercase'||parseFloat(cs.letterSpacing)>0.5)bad.push(n.textContent)}
```

Result: **0 violations in all 17 viewport/state combinations** (1440, 768 and 390; default, issues, empty, loading, error, AR, menu, dialog, lightbox). The smallest computed size is 14px. No horizontal overflow at any width. Raw output is in `fontcheck.json`.

Caveats: Arabic strings are illustrative and need native review. Photos are placeholders. Actions are mocked.

## Screenshots (`screenshots/`, all viewed)
- Default: `desktop-1440-default.png`, `tablet-768-default.png`, `mobile-390-fold-default.png`
- Issues: `desktop-1440-issues.png`, `desktop-1440-issues-more-open.png`, `tablet-768-issues.png`, `mobile-390-issues.png`
- AR: `desktop-1440-ar-issues.png`, `mobile-390-fold-ar-issues.png`
- Mobile fold: `mobile-390-fold-issues.png`
- Lightbox: `desktop-1440-lightbox.png`, `mobile-390-lightbox.png`
- Other states: `desktop-1440-empty.png`, `-loading.png`, `-error.png`, `-menu.png`, `-followup-dialog.png`
- Before and after: `before-after-desktop-1440-issues.png`, `before-after-mobile-390-fold-issues.png` (sources: `_before-*.png`)
