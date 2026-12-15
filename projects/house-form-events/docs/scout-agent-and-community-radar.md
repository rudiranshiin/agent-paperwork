# House Form Scout Agent and Community Radar

**Version 2 — 15 December 2026 (updated after first implementation)**
Living document: this Markdown file in the repo is the canonical, always-up-to-date
version. The designed PDF is generated from it. Update this file in the same commit
as any system change it describes.

## What this is

House Form's event board is powered by a scout agent that tracks house dance
events, verifies them against official sources, and publishes a shared JSON feed
that any consumer (the Lovable event board today, freestylehub.vercel.app/events
next, a personal agent later) fetches and renders. The website never maintains
event data by hand.

- Feed: `data/events.json` (19 records, feed v2, Europe/UK)
- Raw URL: https://raw.githubusercontent.com/rudiranshiin/agent-paperwork/main/projects/house-form-events/data/events.json
- Schema: `data/events.schema.json` · Watchlist: `data/sources.json`
- Reports: `reports/` (dated refresh/expansion/backfill reports)

## Principles

1. Don't scrape the whole internet — keep a watchlist, check only what changed.
2. Official source or it doesn't publish. Aggregators discover, Instagram signals,
   official organiser/ticketing pages decide dates, prices and registration.
3. TBA stays TBA. `start`/`end` and `price.from` are `null` until confirmed.
4. Benchmarks (past editions) and predictions are separate, labelled fields —
   never shown as current fact.
5. Every listing carries `source_url`, `last_verified`, `organizer`, and
   `organizer_instagram` (null when unverified, never guessed).
6. Event types are never lumped together: residential camps, festivals/battles,
   qualifiers, prelims, intensives, workshops and jams are distinct trips.

## System overview

```mermaid
flowchart LR
  subgraph Sources
    T1[Tier 1: Official organiser + ticketing pages]
    T2[Tier 2: Aggregators and8 / Cyphly]
    T3[Tier 3: Community radar - 12 Instagram accounts]
    T4[Tier 4: Organiser submissions]
  end
  T1 --> Scout
  T2 --> Scout
  T3 --> Scout
  T4 --> Inbox[inbox/ review queue]
  Scout[Scout agent: schedule, diff check, extract, dedupe, normalise, verify, predict] --> Gate{Publish gate}
  Gate -->|verified + schema-valid| Feed[data/events.json on GitHub main]
  Gate -->|uncertain| Inbox
  Inbox -->|verified| Feed
  Feed --> Board[Lovable Event Board - runtime fetch]
  Feed --> Site[freestylehub /events - planned]
  Feed --> Agent[Personal agent alerts + prep - planned]
  Board --> Dancer[Dancer saves, prepares, attends]
  Dancer -->|corrections, reflections| Inbox
```

## Source trust tiers

| Tier | Sources | Trusted for |
|---|---|---|
| 1 | Official organiser sites, linked ticketing/venue pages | Dates, prices, registration — the truth |
| 2 | and8.dance, Cyphly | Discovery only; triggers a Tier 1 check |
| 3 | 12 Instagram radar accounts | Early signals / save-the-dates only |
| 4 | Organiser/community submissions | Long tail; verified before publishing |

Radar accounts: freespiritfestival, flavouramafestival, freestyle.lab,
fillyourmindevent, portodancesessions, randomcircles, deep_in_house_camp,
feel.da.house, hyperweek_pjd, myhousedancecamp, ambassadeur.dance.camp,
sdkeurope_official. Worldwide expansion adds regional radars (North America,
Japan/Korea, Brazil, South Africa) to `data/sources.json`.

Lesson already learned: Cyphly listed Summer Dance Forever Weekender as
5–8 Feb 2027; the official FAQ says 5–7 Feb. Tier 1 wins, feed corrected.

## End-to-end journey

1. **Signal** — radar post, aggregator listing, submission, or scheduled re-check.
2. **Verify** — scout checks the official source; extracts and normalises fields.
3. **Gate** — schema-valid + sourced + verified publishes; anything shaky waits
   in `inbox/` for human review.
4. **Publish** — commit to `main` with a dated report in `reports/`; verify the
   raw feed serves the update (GitHub raw can lag a few minutes).
5. **Discover** — board renders filters (type, scope, organiser, country, month,
   max price, residential, saved), detail sheets, predicted windows.
6. **Prepare** — dancer saves events; personal agent (planned) alerts on
   deadlines/price changes and builds prep plans. The agent never books, pays,
   messages people, or posts without approval.
7. **Attend & reflect** — registration happens with the organiser; post-event
   reflection and corrections feed back into radar curation.

## Refresh lifecycle

- Cadence: daily near deadlines, weekly for active listings, monthly for
  TBA/watching, quarterly for dormant sources (from `data/sources.json`).
- Diff-only: unchanged source pages cost nothing further.
- Status lifecycle: watching/TBA → announced → registration open → closing soon
  → sold out / cancelled → past (archived as history/benchmark).
- **Not yet scheduled:** the weekly scout refresh (draft ready; proposed
  Mondays ~10:21 Europe/London, pushing to `main`). The older Monday job only
  refreshes the prototype tracker space and should be replaced, not duplicated.

## Predictions for TBA events

TBA listings carry a `prediction` object so dancers can plan before organisers
announce — without pretending an estimate is a fact.

```mermaid
flowchart LR
  H[History: up to 3 editions 2024-2026, each sourced] --> P[Pattern: weekday anchoring + drift + observed price growth]
  S[Organiser signals: save-the-dates] --> P
  P --> W[Predicted window + price range + confidence + basis]
  W --> A[Official announcement]
  A --> C[Confirmed fields replace prediction]
  A --> Score[Accuracy scored in refresh report]
```

Rules:
- Prediction never fills `start`/`end` or `price.from`; UI always labels it
  "Predicted" (dashed/muted, confidence shown); no calendar export from it.
- Date window from weekday anchoring and drift across editions; price range
  from observed annual growth on a comparable tier.
- Confidence: high = tight multi-edition pattern or organiser signal;
  medium = consistent season / two editions; low = scattered or single edition.
- No pattern, no prediction (e.g. Feel Da House: format/season changed, so its
  prediction was withdrawn). Weak patterns widen windows (Fill Your Mind).
- Examples (Dec 2026): Flavourama Finals = first Saturday of September 3/3
  years → predicted Sat 4 Sep 2027, high. Porto House Weekend = last Friday
  of September 3/3 → 24–26 Sep 2027, high. Deep in House → late Jun–early
  Jul 2027, €1,000–€1,100, medium.

History coverage after backfill: 2024 exact dates 5/12 (+2 confirmed not held),
2025 11/12, 2026 12/12. Each `history` entry carries its `source_url`.

## Consumer contract

```js
const FEED_URL = "https://raw.githubusercontent.com/rudiranshiin/agent-paperwork/main/projects/house-form-events/data/events.json";
const { events } = await fetch(FEED_URL).then(r => r.json());
const visible = events.filter(e => e.status === "verified");
```

Render `dates_label` / `price.summary` as-is; use `start` / `price.from` for
sorting and budget filters with prediction fallbacks (`window_start`,
`price.low`) clearly marked predicted; month filter includes prediction-window
overlaps; max-price includes predicted prices only behind a toggle (default
off); always show source + last-verified; organiser filter derives from
`organizer` with counts; Instagram link only when `organizer_instagram` is set.

Implemented consumer: Lovable "House Form Event Board" (workspace-gated preview,
not yet published; 35 tests passing). Next: publish it or port to
freestylehub.vercel.app/events, and wire the real "List your event" form.

## Roles

- **Scout agent** — scheduled checks, verification, predictions, commits, reports.
- **Founder** — review queue, radar curation, publish decisions.
- **Organisers** — submit/claim listings, corrections, takedown requests.
- **Community** — report corrections; submissions enter via `inbox/`.
- **Personal agent** (planned) — consumes the feed for alerts, prep, reflection.

## Compliance

Respect platform rules (Instagram = signals, not bulk scraping); link back and
credit organisers; organiser claim/correction/takedown path; never invent
prices, dates, handles, or line-ups.

## Status and roadmap

- ✅ Phase 1 — Feed on GitHub main + Lovable consumer rendering it live.
- ✅ Radar swept (12/12 accounts): feed 7 → 19 records, 15 organisers.
- ✅ Predictions with 3-year history; organiser fields + filter.
- ⏳ Schedule weekly scout refresh (push to main) — draft ready.
- ⏳ Publish board / port to freestylehub /events; wire List-your-event form.
- ⏳ Verify flagged items: Flavourama price conflict; aggregator-only signals
  (JD London 7 Mar 2027, HMDF Winter Edition); 14 aggregator finds in inbox.
- ⏳ Worldwide radar regions; personal-agent alerts; Supabase/API only if
  scale demands it.

## Changelog

- 2026-12-15 v1 — design doc (PDF) published.
- 2026-12-15 v2 — feed live (19 records), predictions + 3-year history,
  organiser fields, Lovable board live; this Markdown becomes canonical in-repo.
