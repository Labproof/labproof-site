# Labproof site — STATUS

Living status for the **labproof.tech** site.
**Read this first each session to catch up; update it before you finish** (refresh "Current state", add a dated Log entry, adjust "Open threads"). Setup/deploy rules live in `CLAUDE.md`.

## Current state — 2026-12-04 (deployed)
- New **`/learnings`** page live (linked from /shou-yu and the footer), seeded with the six-virtues saying in Chinese,
  pinyin and literal English. Committed and pushed (`7c8451f`).

## Current state — 2026-11-23 (deployed)
- **14 notes.** *The Second Memory* is live, with note lists and the tablet home layout fixed (`c81fea2`).
- `Deploy-VPS.ps1` ran end to end on the real VPS: nginx test, reload and health check all passed with no manual step.

## Current state — 2026-09-28 (notes round)
- **13 notes.** Three research-backed notes published, one per neglected pillar: *The Six-Year Clock*
  (malaysian-market-insights), *Reach Is Not Quality* (intelligence-service-building), *One Wrong Suggestion
  Costs More Than Ten Misses* (products-for-intermediaries). Each cites its sources; links now styled.

## Current state — 2026-09-28
- **Card accuracy pass done.** All four project cards checked against their live products. BLUEOS card
  (and the `/blueos` landing page it links to) rewritten from v1 to v2 — counter tickets, catalogue,
  customer menu + booking, payments on record, prepaid packages. Deployed and live-verified (`4d1704d`).
  OUTLINK / THE EXCHANGE / KOVR accurate as they stand. Notes count unchanged at **10**.

## Current state — 2026-07-23 (superseded by the entry above)
- **Two new notes published** (both `automation-professional-services`, one per pillar of the
  2026-07-14 topic menu — Ron picked "two, one per pillar" this round): **Walking Skeleton,
  Day One** (`walking-skeleton-day-one` — deploy the thinnest end-to-end slice on the real URL
  before building features) and **Lock Scope Before You Prompt** (`lock-scope-before-you-prompt`
  — written scope doc before building; cheap building makes ambiguity the expensive failure).
  Notes count now **10**. Committed (`9aea9cc`), pushed to GitHub, deployed via
  `Deploy-VPS.ps1` — live-verified (both article pages 200, listed on /notes, site 200).

## Current state — 2026-07-15 (superseded by the entry above)
- **THE EXCHANGE card fix — LIVE.** Part of the same-session Exchange Brand System v2.0 rollout
  (see HKSE Tracker's STATUS.md for full context). `stocktracker-card.svg`'s mark colors were
  wrong — reversed order and off-spec hexes (`#5CE09A`/`#1DBE68`/`#12A356`, lightest bar on top).
  Fixed to the spec's actual dark-theme green ramp `#17AE5E`/`#2ED47A`/`#54EE9A` (darkest on top,
  matching every other rendering of the mark across the three tracker apps). `index.astro`'s card
  entry (title/blurb/tag/href) already read correctly — no copy change needed. Committed
  (`b796a96`), pushed to GitHub, deployed via `Deploy-VPS.ps1`, external health 200.

## Current state — 2026-07-14 (superseded by the entry above)
- **Live:** https://labproof.tech — Hostinger VPS (Ubuntu + nginx), HTTPS via Let's Encrypt.
- **Repo:** https://github.com/Labproof/labproof-site (public) · **Local:** `C:\Work\Active Projects\Labproof Tech Website\labproof-site`
- **Pages:** Home (hero · intro strip · Projects · Notes CTA · footer) and Notes (index + 8 articles). About section removed.
- **Mobile:** hamburger menu, stacked hero/About images, responsive throughout.
- **Projects:** **OUTLINK** (→ https://outlink.my, card image `/img/outlink-card.svg`, type `live`), **BLUEOS** (→ `/blueos`, card image `/img/blueos-card.svg`), **THE EXCHANGE** (→ `/stocktracker`, card image `/img/stocktracker-card.svg`, tag `HKSE · KLSE` — consolidated from the single-market "Stock Tracker (HKSE)" card) and **KOVR** (→ `/kovr`, card image `/img/kovr-card.svg`, type `demo` — switched from live 2026-07-14). Live/Demo filters work.
- **Deploy:** `.\Deploy-VPS.ps1` (build → rsync/scp dist → reload nginx). Deploys from the working folder (not a pinned commit — see Open threads).

## Log (newest first)
### 2026-12-05 (close-out — obsidian-keep)
Learnings thread closed out: everything from 12-04 is deployed and committed (`7c8451f`, pushed). Decision on record:
the page carries Ron's own words only (Chinese, pinyin, literal English); no Claude-written interpretation unless he
writes or approves it. Next action unchanged: next content pick.

### 2026-12-04 (grammar + pinyin)
Ron asked for pinyin and proper Mandarin grammar. "=" replaced with 是, full-width punctuation, ending 。, 烟 → 煙
(traditional, to match the rest): 善是根（溫度），書是光（方向），和是牆（擋風），孝是路（延續），勤是柴（煙火），儉是權（底氣）。
Pinyin under the statement and on each line. Together with the (fix) entry below, **deployed 2026-12-04** on Ron's
go; live /learnings checked (200, new text present). Not committed to git yet.

### 2026-12-04 (fix)
Ron: the English was off and the explanations inaccurate. Six-virtues statement now shows only literal English per
line (Kindness is the root · Books are the light · Harmony is the wall · Filial piety is the road · Diligence is the
firewood · Thrift is power). Claude-written explanations and the "what it gives" lines removed. Built + checked locally.

### 2026-12-04 (later)
Ron: learnings should be their own page. New **`/learnings`** page (`src/pages/learnings.astro`): a list of
statements; each opens in place (`<details>`) to its deeper explanation. Data lives in the `statements` array at the
top of the file (add an object to add a statement; `parts` optional). Seeded with the six-virtues saying; the
explanations are Claude's draft for Ron to approve. Section removed from `/shou-yu`, replaced by a link card; footer
gets a "Learnings" link. Built + checked locally (desktop + 375px, no overflow). **Deployed 2026-12-04** on Ron's go
(live check OK). **Not committed yet.**

### 2026-12-04
守余 page (`src/pages/shou-yu.astro`): added an **Insightful Learnings** section between the Inner Question and the
closing card. Six cards from Ron's saying 善=根(溫度)、書=光(方向)、和=牆(擋風)、孝=路(延續)、勤=柴(烟火)、儉=權(底氣),
kept in Ron's own characters (traditional, plus 烟 as he wrote it). English lines are a draft for Ron to approve.
Built and checked locally at desktop and 375px (no overflow). **Deployed 2026-12-04** on Ron's go (live check OK);
**not committed yet.**

### 2026-11-23
Small fixes batch built (Ron picked fixes + notes round). Drift check clean. **Lists:** `.prose ul/ol` now show
bullets/numbers with green markers. **Tablet:** hero stacks and note cards go single-column below `lg`; hero buttons
no longer wrap; this also fixes the hero headline breaking over four lines at 768. **Deploy script:** judges remote
success by exit code, so nginx's stderr no longer aborts it; now stops on a failed build, pack or upload (an unchecked
failed upload would have continued into clearing the web root); `tar` pinned to System32.
Checked: build passes (16 pages); web-proof on `/` at 375/640/768/1024/1280 and one list-heavy note at
375/768/1024/1280, no overflow or broken images. Exit-code handling tested locally with simulated stderr; not yet run
against the VPS. Other 12 notes not individually viewed. Not committed or deployed; waiting on Ron's go.
**Note drafted:** Ron chose Obsidian memory + user profile as the topic, as one sequel to *The Folder Is the Memory*
(rejected: a two-note pair, which would expose more of how he operates). Research changed the thesis: a CHI 2026 study
found condensed user profiles had the largest effect on agreement sycophancy, so the note treats that as the main risk
and says the safeguards are unmeasured. Clark & Chalmers rests on search results and secondary summaries (primary page
returned 403); Wegner's transactive memory dropped because its results could not be verified. web-proof at 375/768/1280.
**Deployed (Ron: "Deploy both"):** `c81fea2`, secret scan clean. Live check: home, /notes, the new note, two older notes
and /shou-yu 200; neighbours /kovr, /blueos, /stocktracker, /stocktracker-my, /hkse 200. Live captures of `/` and the new
note at 375/768/1280: no overflow or broken images.

### 2026-09-28 (close-out — obsidian-keep)
Session covered two threads (card accuracy pass; notes round), both shipped and logged below. Close-out: next
action set to the small fixes batch. Vault corrected: Limitation Act claims in `Credit & Debt Recovery
(Malaysia).md` and `Markets/Malaysia.md` (Peninsular-only 6 years; Sabah/Sarawak 3; time-barred ≠ extinguished).
Same inaccurate "permanently unenforceable" wording found in the AR AP Analyzer's client-report instructions —
flagged as a separate task, not edited here.

### 2026-09-28 (second thread — notes round)
Ron asked for more content ideas → a 23-idea bank drawn from the vault (Principles, Gotchas, Domains).
**Picked, each with "do more research" first:** #9 *The six-year clock* (Limitation Act → malaysian-market-insights),
#15 *Reach is not quality* (visibility vs rating → intelligence-service-building), #20 *One false positive costs
more than ten misses* (precision over recall → products-for-intermediaries). One per neglected pillar — first
non-automation notes since June. Guardrails: no client names, no client-derived default-rate figures.
Three parallel research passes changed each thesis before writing:
- **Six-year clock:** 6 years is Peninsular Malaysia only (s.1(2)); Sabah/Sarawak ordinances give **3 years** for
  price of goods sold. Not "permanently unenforceable": the bar must be pleaded (s.4), the debt survives (Contracts
  Act s.26(c)). Only the debtor's signed written acknowledgment or part payment restarts it (ss.26(2), 27) — an SMS
  counts (*Yam Kong Seng*, FC 2014); letters of demand don't. Ariely & Wertenbroch (2002) avoided (reported retracted).
- **Reach is not quality:** anchored on Li & Hecht 2020 (Google Maps: chains more reviews, lower rating). "Volume beats
  stars" dropped as overstated. No credible SEA discovery survey exists — SEA read attributed to our own censuses.
- **Wrong suggestion:** "ten" stated as a rule of thumb (no study gives a ratio). Rule split by task: completeness
  tasks (e-discovery, screening) favour recall; suggestion tasks favour precision. Added "say what you didn't check"
  (automation-bias omission errors).
Also: `.prose a` link style added to `notes/[slug].astro` (no existing note had links). web-proof on the 3 notes +
/notes + one existing note at 375/1280: clean. Committed `0625590`, deployed, pushed; live-verified (all 200, listed).
Notes count now **13**. Deploy script hit the known nginx-stderr abort again; reload finished by hand.

### 2026-09-28
Card accuracy pass (Ron picked it over a notes round). Drift check clean (nothing changed since
07-23; repo in sync with origin; site 200 on v4 + v6). OUTLINK / THE EXCHANGE / KOVR cards
checked against their live products — accurate. **BLUEOS card is stale, and so is the `/blueos`
landing page it links to** (both still v1: "WhatsApp-first", "book by messaging the shop's number"
— the WA bot was never connected to Meta, so that claim was never true; v2 since 09-09 is counter
tickets + catalogue + menu booking + payments + entitlements, Telegram as demo channel).
**Decision:** rewrite card AND landing page to v2 as it runs today, no channel claims we can't
back (rejected: card only — would contradict the page it links to; strip-claims only — keeps
the old product description). Landing page lives in the BLUEOS app (`Car Wash WhatsApp Booking\app\app\page.tsx`),
so it's two deploys, each on Ron's go.
**Shipped (Ron: "Deploy both"):** BLUEOS landing copy rewritten (layout untouched; v1 page archived in that
project's `_archive/landing-v1-2026-09-28/`) and deployed — `/blueos` 200, zero "WhatsApp" on the page, menu/login
200, counter 307, Telegram webhook configured. Card blurb/tag/alt updated here, committed (`4d1704d`), deployed,
pushed; live-verified (new blurb on the home page, card SVG 200, v4 + v6 200). web-proof pass on both pages at
375/768/1280 before deploy — 6 captures looked at, DOM audit clean apart from pre-existing design choices.
Deploy note: `Deploy-VPS.ps1` aborts under PS 5.1 when `nginx -t` writes "syntax is ok" to stderr (after
extract + perms, before reload) — content was already live; reload run by hand.

### 2026-07-23
Notes round: two published, one per pillar from the 2026-07-14 menu — **Walking Skeleton, Day
One** (shipping: go live day one; deployment is where the surprises live; everything after is a
small delta; verify on the real URL) and **Lock Scope Before You Prompt** (process: scope on
paper before building; short instructions become safe; "done" checkable; drift visible). Both
builder's-diary voiced per `NOTES_GUIDE.md`. Committed (`9aea9cc`), pushed, deployed via
`Deploy-VPS.ps1`, live-verified (both pages 200 and listed on /notes). Also committed leftover
07-15 housekeeping (STATUS entry, `CLAUDE.md.bak` → `_archive/`). Noted: `/shou-yu` (personal principles page) shipped 2026-07-13 in `d0835ff` but
was never logged here — already live, no action.

### 2026-07-15
Fixed `stocktracker-card.svg`'s mark colors as part of the cross-project "The Exchange Brand
System v2.0" rollout (Ron grouped the three tracker apps under that name and authored a v2.0
spec in claude.ai/design, pulled via DesignSync — see HKSE Tracker's STATUS.md for full context).
The card's green ramp was reversed and off-spec (`#5CE09A`/`#1DBE68`/`#12A356`); corrected to
`#17AE5E`/`#2ED47A`/`#54EE9A` (darkest bar on top), matching the mark everywhere else it renders.
No copy changes to the card entry in `index.astro`. Committed (`b796a96`), pushed to GitHub,
deployed via `Deploy-VPS.ps1` alongside the tracker apps' rebrand — external health 200.

### 2026-07-14 (second entry)
Shipped the **OUTLINK** project card (newest-first, above BLUEOS) — link-in-bio + dynamic
QR platform for Kraken's clients, external href https://outlink.my, card SVG
`/img/outlink-card.svg`. The card had been drafted uncommitted in an earlier afternoon
session (built but never deployed — caught by the drift check). Also switched the **KOVR
card to `demo`** (Ron's call — was `live`). Committed + pushed (`6ae6708`), deployed via
`Deploy-VPS.ps1`, live-verified (OUTLINK card renders, SVG 200, KOVR shows Demo badge).

### 2026-07-14
Two new notes published (both `automation-professional-services` pillar, a builder's-diary
angle Ron chose over credit/intermediary topics this round): **The Folder Is the Memory**
(`folder-is-the-memory` — STATUS-file session-continuity method, generalized) and
**The 2-Hour Product** (`two-hour-product` — one-client software, build-to-throw-away,
bottleneck moved to selection + verification). Notes count now 8 (STATUS previously said 4 —
was stale; 6 existed before this session). Committed + pushed (`9693a66`), deployed via
`Deploy-VPS.ps1`, live-verified (both pages 200 and listed on /notes).

### 2026-07-13 (fifth entry)
KOVR card redesigned as a full-bleed 16:10 brand SVG (`/img/kovr-card.svg` — navy field,
blue radial glow, Shield-Check mark + wordmark, "Family. Covered." tagline; per the guide's
OG/listing template), replacing the `logo` icon+text lockup so all three project cards now
use the same `image` pattern. `kovr-icon.svg` kept for other uses. Built, deployed,
live-verified (SVG 200, referenced from home).

### 2026-07-13 (fourth entry)
KOVR card refreshed per the new **KOVR Brand Guide v1.0** (in `..\..\KOVR\brand\`):
`/img/kovr-icon.svg` replaced with the new Shield-Check mark (navy field, cream shield,
blue check), blurb rewritten to the brand one-liner (Emergency Card lead), card wordmark
tuned (`font-black tracking-[0.03em]` — applies to any `logo`-field card). KOVR side
shipped too: /kovr now opens a full-width branded landing page for logged-out visitors.
Built, deployed via `Deploy-VPS.ps1`, live-verified (new copy + icon serving).

### 2026-07-13 (third entry)
Consolidated the **Stock Tracker (HKSE)** card to **THE EXCHANGE** (tag `HKSE · KLSE`) —
the Stock Tracker project now positions itself as a multi-market platform (HKSE + a new
KLSE/Bursa Malaysia sibling live same-day at `/stocktracker-my`, see `..\Stock Tracker MY\`),
and the linked landing page (`/stocktracker`) was rewritten as the platform hub explaining
THE EXCHANGE before branching to each market. Card image text updated (`THE EXCHANGE` /
`HKSE · KLSE`); href/route unchanged. First attempt used two grouped cards (one per market)
— Ron corrected to a single consolidated card. Built, deployed via `Deploy-VPS.ps1`,
live-verified (card + linked hub page + both market cross-links), committed + pushed
(`66c8cc3`).

### 2026-07-13 (second entry)
- Added **BLUEOS** project card (newest-first, above Stock Tracker) → links to `/blueos`,
  the new platform landing page served by the carwash app (see its project folder
  `..\..\Car Wash WhatsApp Booking\`, decision #33). Card = 16:10 brand SVG
  (`/img/blueos-card.svg`, navy gradient + water-O mark + wordmark), same `image`-field
  route as the Stock Tracker card. Built, deployed via `Deploy-VPS.ps1`, verified live
  (card renders first in the grid; asset 200).

### 2026-07-13
- Added **Stock Tracker (HKSE)** project card (newest-first, above KOVR) → links to
  `/stocktracker` (the public multi-user tracker deployed 2026-07-12; see its project
  folder `..\..\Stock Tracker\`). Card uses a 16:10 brand SVG (`/img/stocktracker-card.svg`,
  forest tile + stripe mark + wordmark) via the `image` field — the `logo` lockup path has
  KOVR's navy hardcoded, so a full-bleed image was the no-template-change route. Built,
  deployed via `Deploy-VPS.ps1`, live-verified (card + SVG 200), committed + pushed
  (`d0835ff`).

### 2026-06-15
- **Consolidated folders:** repo moved into `Labproof Tech Website\labproof-site`; original design files tucked into `Labproof Tech Website\design-bundle\`; empty `labproof-astro` deleted. Updated path references (preview launch.json, this file, memory).
- Added **STATUS.md** (session continuity) + `docs/session-continuity.md` (reusable setup instructions for other projects).
- Added **KOVR** project card. Fixed icon not loading — `/kovr-icon.svg` collided with nginx `location /kovr`; moved to `/img/kovr-icon.svg`.
- Documented multi-session VPS/route coordination rules in `CLAUDE.md`.
- Created GitHub org **Labproof** + repo; pushed site. Installed gh + Git; scrubbed Hostinger API token from tracked files.
- Removed **About** section (and its nav/links). Added shared **Footer**; fixed Notes pages (footer + working back-links).
- Built **mobile** layout (hamburger nav, stacked images). Added wordmark logo (header + footer), green CTA arrows, left-aligned header. Wired hero/About images.

### 2026-06-14
- Initial site built (Astro + Tailwind), deployed to VPS, DNS pointed to VPS, SSL enabled.

## Open threads / next steps
- **/learnings — add statements as Ron gives them** (one object in the `statements` array of `src/pages/learnings.astro`).
  Literal English only; a `body` explanation only in Ron's words or with his approval.
- **← NEXT ACTION (2026-11-23): next content pick — project pages, or the next notes (#11, #16, #21 suggested).** Ron decides.
- ~~Small fixes batch~~ — shipped 2026-11-23 (`c81fea2`). Original scope:
  lists in notes render without bullets/numbers · tablet-width clipping on home note cards + squeezed hero
  buttons · `Deploy-VPS.ps1` aborting on nginx's stderr. Build, web-proof at 375/768/1280, deploy on his go.
- **BLUEOS Basic/Premium split — proposed, shipped, not yet confirmed by Ron.** Basic = run the counter;
  Premium = menu, bookings, chat, packages, customer records. The "Booking in chat" line rests on the
  Telegram bot, whose production test (flow D of BLUEOS's UAT plan) hasn't run — if it fails, drop the line.
- **Resolved 2026-11-23 — tablet-width layout bug on the home page (found 2026-09-28):** at ~768px the note cards
  clip their dates ("23 JUL 26…") past the card edge and the hero buttons squeeze to three lines. Small CSS
  fix; not started.
- **Resolved 2026-11-23 — `Deploy-VPS.ps1` stderr abort:** under PS 5.1 + `$ErrorActionPreference='Stop'`, `nginx -t`'s stderr
  kills the script before `systemctl reload nginx` and the HTTP check. Harmless for static content but the
  script reports failure. Fix: wrap the ssh call so stderr isn't fatal (e.g. `2>&1 | Out-String` or a local
  `$ErrorActionPreference='Continue'` around it).
- **OUTLINK card:** revisit when Outlink QR moves from test deployment to production (cutover pending). Also check its
  wording against Outlink's re-filing as Kraken-owned (2026-11, per the workspace registry) — not done 2026-11-23.
- **Project grid at desktop (seen 2026-11-23):** four cards in a three-column grid leave KOVR alone on the second row.
  Cosmetic; not started.
- **Notes pipeline:** a 23-idea bank was offered 2026-09-28 (#1–8 process/shipping, #9–23 from the vault's
  Principles, Gotchas and Domains); #9, #15, #20 published. Bank lives in the vault hub note (not this public
  repo). Ron picks per round and asked for research first last time — re-offer, don't assume.
- **Resolved 2026-11-23 — lists in notes render without bullets/numbers** (Tailwind preflight; `.prose ul/ol` sets no list-style) —
  pre-existing, affects older notes too. Small template fix if wanted.
- **Deploy coordination (deferred, discussed not started):** multiple Claude sessions deploy to the same VPS and have clobbered each other's SSH `authorized_keys`. Plan: a `manifest` (project → repo → VPS path → URL → local folder) + a manifest-driven **deploy agent** (rsync, append-safe key, deploy lock, stamp deployed commit) + a read-only **dashboard**. Possibly an Obsidian human-knowledge layer on top.
- **Deploy discipline to adopt:** *commit → deploy that exact commit → stamp the SHA on the server*, so local always provably matches live.
- ~~KOVR thumbnail~~ — resolved: card redesigned as full-bleed brand SVG 2026-07-13; card
  switched to `demo` 2026-07-14.
- ~~Security: rotate the Hostinger API token~~ — resolved 2026-07-13 per the area
  `CLAUDE.md`: token deleted in hPanel (no replacement; nothing uses the API), VPS root
  password already rotated 2026-07-05.
