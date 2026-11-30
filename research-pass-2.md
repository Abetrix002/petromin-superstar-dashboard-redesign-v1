# Visit Detail: research pass 2 (v4 → v4.1)

Date: 2026-11-30. Time-boxed. Evidence is in `../references-v4.1/` (24 files). Pass 1 notes: `../visit-detail-v4/research.md`.

## 0. What was reachable and what wasn't

**Label key:** **seen-full** = I opened the image at ≥1000px and read it. **seen-sheet** = seen only as a thumbnail on a contact sheet; I did not inspect it at full size, so I extract no detailed claim from it. **recalled** = from memory; not verified this session.

Important caveat about "real in-app": the Linear, Notion and Field Agent files are real screens from shipped products. The 18 Dribbble files are **designer concept shots, not shipped products**. They show good patterns but are not evidence of what a product actually does.

| Source | Result |
|---|---|
| Dribbble (browser, logged out) | **Worked.** 8 searches, 82 shots downloaded at 1200px, 18 kept. Full-size URLs come from stripping the `?resize=` param on `cdn.dribbble.com/userupload/...`. |
| Linear docs | Worked. One 2820px image of the real app (issue list, dark). The issue *detail* page was not shown. |
| Notion help | Worked. Three 1920px real in-app images (page properties, comments, backlinks). |
| Field Agent (fieldagent.net) | Worked, but mostly illustrations. Two UI fragments kept (share-of-shelf chart, price-check list). Three illustration/marketing images were deleted. |
| Mobbin | Reached `/browse/ios/apps` logged out. It shows only a marketing hero ("Join for free"). No app screens. **Unreachable.** |
| Refero | Home loads; the only large images are 5 "Black Friday" banners. No product screens logged out. **Unreachable.** |
| Collect UI | Page loads; the "order-summary" category says "No posts yet". **Empty.** |
| Land-book | Cloudflare "Just a moment…" bot check. **Blocked.** |
| Shopify Help | 403 by curl; Cloudflare challenge in the browser. **Blocked.** No Shopify admin order page seen. |
| Stripe docs | Only logos/icons (512px, 180px) and a support banner; no dashboard payment page. The files were deleted. **Not obtained.** |
| HubSpot KB | My guessed URL returned 404 and I did not search for a correct one. **Not obtained.** |
| Zendesk help | Article loads but has no screenshots in the DOM. **Not obtained.** |
| Google Maps Timeline help | Loads, no images. **Not obtained.** |
| Repsly / Salesforce Retail Execution / Spotio | Repsly: product URL 404, blog has only marketing graphics. Salesforce: 404. Spotio: host did not resolve. **Not obtained.** |
| Behance, Pinterest, Awwwards, Muzli, UI8, Page Flows | **Not attempted this pass** (time). Behance was a 403 in pass 1. |

So the Shopify, Stripe, Salesforce, Repsly and Google Timeline patterns from pass 1 are **still recalled, not verified**. I replaced them where possible with Dribbble concepts that show the same pattern and which I did see.

## 1. Evidence and what to borrow

| File | Label | What it shows | Borrow |
|---|---|---|---|
| `01-linear-issue-conceptual-model.png` (Linear) | seen-full | Dense list: status icon, ID, title, label chips, date, assignee on one row; grouped under "In Review 12" | Chips carry meaning at row level → finding chips in verdict (D1). Group header with count. |
| `04-notion-db-page.png`, `05`, `06` (Notion) | 04 seen-full; 05, 06 seen-sheet | Page with a *properties list* (label left, value right; "5 more properties" collapse), comment composer under it | Key facts as label/value property rows, not loose text (D2). |
| `08-fieldagent-sos.png`, `10-fieldagent-price-checks.png` | 10 seen-full; 08 seen-full | Retail-execution list rows: product thumbnail + id + name + status arrow + value; share-of-shelf donut | Thumbnail on the row that the data is about → photo on the finding row (D5). |
| `16-dribbble-audit-dark-dashboard.png` | seen-full | Four KPI cards on top: "Security score 0%", "0 of 16 checks passed", status in red "CRITICAL EXPOSURE", then detail | Verdict + 4 KPI cards before detail; "N of M checks passed" as a headline number (D3). |
| `17-dribbble-compliance-dashboard.png` | seen-full | Big score card with delta, activity bars | Reinforces large numerals; no new layout. Low value. |
| `18-dribbble-field-job-detail-web.png` | seen-full | Back + name + contact chips; **prev/next arrows top-right**; tab bar with count badge; main column + **right "Job details" panel** with status chip, assignee, notes; start/due card | Prev/next in the header (v4 has it); right panel as property list with a status chip (D2). Tabs with counts (v4 has it). |
| `19-dribbble-field-jobs-mobile.png` | seen-full | Mobile job: status chip first, address, one bottom tab bar, content scrolls under | Status first on mobile; a short fold (D6). |
| `20-dribbble-jobs-board-and-detail.png` | seen-sheet | Jobs board + detail | None extracted. |
| `21-dribbble-job-detail-web.png` | seen-full | Equipment page: identity header (photo, name, status "Connected", contract "Warranty: Expired" chips); **amber "Recurring issue" callout** above everything; checklist 2/5 with ticks; "Required parts" with green/red availability dots | Exception callout above the neutral facts; red/green dot + word for state (D1, D4). |
| `22-dribbble-order-detail-web.png` | seen-full | Order page: ID + two status chips in the title row; prev/next + "More actions"; main column of cards each with its own primary button; right column of small notes/customer cards | Status chips next to the title; each card owns its action (D8). |
| `24-dribbble-order-detail-dark-timeline.png` | seen-full | Order panel: Created / Payment / Status as a 3-column header strip; timeline with check icons, one-line event + one line of detail + date | Header strip of facts; timeline rows with a check icon and a detail line (kept from v4). |
| `27-dribbble-ticket-detail.png` | seen-full | Ticket: title, then **property list** (Status dropdown, Priority chip, Assigned to + "Change", dates), thread on the right | Property list with inline "Change" (D2, follow-up card). |
| `31-dribbble-activity-history.png` | seen-full | Activity: actor + verb + date; attachments inline as cards; tab counts | Actor + verb phrasing for the log (v4 has actor; kept). |
| `23, 25, 26, 28, 29, 30, 32, 33` | seen-sheet | Order/ticket/timeline/audit concepts | Not used for any decision. Included so the search is auditable. |

Count: 24 files. 6 are real shipped-product images (Linear 1, Notion 3, Field Agent 2). 18 are Dribbble concepts. Of the 24, I inspected 14 at full size.

## 2. Weaknesses found in v4 when held against these references

1. **Findings were prose.** The verdict listed "Low stock · Not engaged · Not assessed · One poster missing" as plain text. Nothing was tappable and the four items had no visual weight (job-detail concept shows a callout; Linear shows chips).
2. **Mobile first fold was dominated by chrome.** The demo state bar (3 rows) + breadcrumbs + eyebrow took ~190px; only 3 of 6 metric tiles were visible; the route progress and tabs were below the fold.
3. **Six metric tiles, two of them the same fact.** "Time on site" and "Visit time" are metadata, not outcomes. They diluted the four that matter.
4. **Photo evidence had a giant first tile.** The storefront photo (not related to any finding) took the most space; the two photos that prove the findings were small.
5. **Finding rows had a text link "Show photo"**, so evidence was one extra click from the finding and had no preview.
6. **Passed checks were hidden entirely** behind "1 passed", so the reviewer could not tell what passed without opening it.
7. **Metadata scattered.** Merchandiser, date and times were in three places.
8. **Rating tile was the tallest** (stars + number) and pushed the grid out of balance.
9. **Mobile bottom bar** had four equal buttons, none of which was the primary action. (The gold action stayed in the hero, which is in the fold now.)
10. **Clipping:** no real text clipping found in v4; v4.1 was audited the same way (see §4).

## 3. Decisions → v4 element changed

| # | Decision | Evidence | v4 element it changes | Result in v4.1 |
|---|---|---|---|---|
| D1 | Findings become **tappable chips** (icon + word, colour never alone) that jump to the check | 21, Linear | Verdict `p` text line | `.fchips` in the verdict; each chip scrolls to Checks |
| D2 | **Key facts on one meta line**: date · time range · duration; the two time tiles are removed | 04, 18, 27 | Metrics tiles 5 and 6; `.meta` | 4 tiles instead of 6; meta shows `4:11 pm–4:23 pm · 11 min on site` |
| D3 | **Four KPI tiles only**: Checks, Rating, Photos, Tasks; red/amber state on the tile that fails | 16 | `.metrics` grid | 2×2 desktop, 4-across on tablet and mobile; star row hidden inside the tile on mobile (number kept) |
| D4 | State = icon + word + colour; passed checks **named** in the collapsed summary | 21 | `details.pass` summary | "1 passed · Shop feel" |
| D5 | **Photo thumbnail on the finding row** | 10, 21 | "Show photo" text link | 64×48 thumbnail button with zoom badge, opens the lightbox |
| D6 | **Mobile fold budget**: verdict, chips, gold CTA, 4 KPIs, route progress and the tab bar all in 390×844 | 19 | Mobile CSS, demo bar, crumbs, medal, eyebrow | Demo bar is a single scrolling row; crumbs one line; eyebrow hidden; ghost CTA hidden on mobile (chips do that job) |
| D7 | **Evidence leads with proof of findings**; equal-size tiles | 22, 27 | `.ev` grid with a spanning first tile | 3 equal columns (2 on mobile); in the issues state, photos linked to a finding sort first |
| D8 | One primary action per card | 22 | Hero | Gold "Create follow-up" in hero and in the rail card; ghost action hidden on mobile |
| D9 | Lightbox image never exceeds the viewport | v4 screenshot | Lightbox `img` | `max-height: calc(100vh - 300px)`; `object-fit: contain` |

Not done: a "Recurring issue" callout (21) would need data we do not have (history of the same finding at this shop). Listed under "Next".

## 4. Verification run on v4.1

- Automated audit in headless Chrome over 3 viewports × 3 states × 2 languages (18 combos): text overflow check and WCAG contrast calculation on every visible text node. **Result: zero clipped text; zero contrast failures on visible text.** The only hits were `.sr` (screen-reader-only) spans, which are hidden by design.
- The contrast calculator takes the first colour of a gradient as the background, so it is approximate on the wine gradient and the gold buttons. Text on the wine hero is white or `#f4e4e7`, far above 4.5:1. Not a substitute for a manual axe/Lighthouse run.
- Screenshots I viewed: desktop issues, mobile fold (EN and AR), mobile issues (small), lightbox (desktop, mobile), before/after mobile fold. **I did not re-inspect every screenshot in `screenshots/`** (tablet, empty, loading, error were generated but not individually viewed).
- Mock-only: the "Mock state" bar is English-only and scrolls horizontally on mobile with a fade mask; it is not part of the product.

## 5. Next (not done)

- Verify Shopify, Stripe, Salesforce, Repsly against real screens (needs a logged-in session or a browser that passes Cloudflare).
- Add a "recurring issue at this shop" callout once history data exists.
- Real accessibility run (axe) and a native-Arabic review of the new strings (`الملاحظات`, `اذهب إلى هذا الفحص`, `عرض صورة: {0}`).
