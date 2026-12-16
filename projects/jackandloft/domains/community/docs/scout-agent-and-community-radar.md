# Jack & Loft Scout Agent and Community Radar

**Version 2.5 — 16 December 2026**
Living document: this Markdown file in the repo is the canonical, always-up-to-date
version. The designed PDF is generated from it. Update this file in the same commit
as any system change it describes.

## What this is

Jack & Loft's community board is powered by a scout agent that tracks house dance
events, verifies them against official sources, and publishes a shared JSON feed
that any consumer (the Lovable event board today, jackandloft.vercel.app/community/events
next, a personal agent later) fetches and renders. The website never maintains
event data by hand.

- Feed: `data/events.json` (19 records, feed v2, Europe/UK)
- Raw URL: https://raw.githubusercontent.com/rudiranshiin/agent-paperwork/main/projects/jackandloft/domains/community/data/events.json
- Schema: `data/events.schema.json` · Watchlist: `data/sources.json`
- Reports: `reports/` (dated refresh/expansion/backfill reports)

## Source of truth (SOT)

Yes — this document is the operating SOT for updating `data/events.json`.
Any scout run (manual or scheduled) must read it first, together with
`data/events.schema.json` (shape/required fields) and `data/sources.json`
(what to check, cadence, trust tier). Division of authority:

- **This doc** = the rules: trust tiers, publish gate, prediction method,
  consumer contract, what must never be guessed.
- **`events.schema.json`** = the enforceable shape; validate before every push.
- **`sources.json`** = the watchlist; adding a source/region happens there.
- **Official organiser pages** = the facts; the doc never overrides a Tier 1
  source, and no fact enters the feed without `source_url` + `last_verified`.
- **`reports/`** = the audit trail; every refresh writes a dated report.
- **PDF** = a designed snapshot generated from this doc, never edited directly.

If a situation is not covered here, the scout does not improvise: the find
goes to `inbox/` and the rule is added to this doc in the same commit that
resolves it. If this doc and the schema/README ever disagree, fix the
disagreement in that commit — do not leave two versions of the truth.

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
  Feed --> Site[jackandloft /community/events - planned]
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

### Prediction algorithm (step by step)

1. **Collect history** — up to 3 previous editions (currently 2024, 2025,
   2026), each with exact start/end dates and, where comparable, the
   entry-level price, plus a `source_url` per edition. Record editions that
   did not happen (hiatus/cancellation) — absence is data.
2. **Find the anchor** — most events anchor to a weekday pattern, not a
   calendar date: "first Saturday of September", "last Friday of September",
   "Sunday-start week in mid-September", "18-23 April every year". Test the
   anchor against all editions; count how many fit.
3. **Measure drift** — if editions slide (e.g. Juste Debout London:
   16 Feb 2025 -> 28 Feb 2026, drifting later), project the drift direction
   and widen the window instead of pretending precision.
4. **Set the window** — `window_start`/`window_end` must comfortably contain
   the anchored projection plus observed drift. Tight pattern = narrow window;
   scattered editions = wide window or no prediction.
5. **Price range** — only from a comparable tier across editions: apply the
   observed annual growth rate to the latest price for the high end, latest
   price (or growth-adjusted floor) for the low end. Non-comparable tiers
   (spectator vs full pass) mean no price prediction.
6. **Confidence** — high: anchor fits 3/3 editions or organiser signal
   confirms it. Medium: consistent season, 2 editions, or moderate drift.
   Low: scattered dates, format/city changes, single edition. Format or
   season change with no stable pattern = withdraw the prediction entirely.
7. **Write the basis** — one plain sentence a dancer can audit, naming the
   pattern and editions (e.g. "Finals on first Saturday of September in
   2024, 2025 and 2026"). No basis, no prediction.
8. **Score on announcement** — when official dates/price land, the refresh
   report records hit/miss (inside window? inside range?) before replacing
   the prediction with confirmed fields. Misses tighten future windows.

Worked example — Flavourama World Finals: finals Sat 7 Sep 2024,
Sat 6 Sep 2025, Sat 5 Sep 2026 = first Saturday of September, 3/3.
Projection: Sat 4 Sep 2027, window 2-5 Sep, confidence high. Price history
supports €30-33. Contrast Fill Your Mind (Sep 2026 vs Oct 2025, no anchor):
window widened to Sep-Oct, confidence low.

History coverage after backfill: 2024 exact dates 5/12 (+2 confirmed not held),
2025 11/12, 2026 12/12. Each `history` entry carries its `source_url`.

## Information architecture (Community rooms)

Decided 2026-12-16. Everything community-facing lives under `/community`
with specific rooms; existing top-level slugs (Practice/Session/Journey/
Battle/Roots) unchanged.

- `/community` — hub: find your way into the room, radar, entry cards.
- `/community/events` — camps/festivals/battles/qualifiers (trip-planning,
  international, predictions). `/events` redirects/aliases here.
- `/community/local/<city>` — weekly layer per city, e.g. `local/london`,
  `local/paris`: recurring sessions, jams, club nights. "What's on this
  week", recurrence schema, separate from annual events.
- `/community/spaces` — training floors directory (planned).
- `/community/tickets` — spare-ticket exchange with expiry (planned).
- Travel connect = form + agent matching, no page.

Rationale (Houstyle London chat analysis, Dec 2026): the community's weekly
life is local and session-based; camps are annual trip-planning. One scout,
one SOT, shared verification; local data in `data/local.json` beside
`data/events.json`.

## Data layers (restructured 2026-12-16)

One manifest, `data/index.json`, lists every layer with file, schema, counts
and contracts. Scout and consumers start there.

| Layer | File | Room | Records |
|---|---|---|---|
| events | `data/events.json` (v2) | `/community/events` | 19 verified/watching |
| local | `data/local.json` (v1) | `/community/local/<city>` | 4 London candidates, 0 verified |
| spaces | `data/spaces.json` (v1) | `/community/spaces` | 3 London candidates, 0 verified |
| organizers | `data/organizers.json` (v1) | — (registry) | 15 verified |
| sources | `data/sources.json` | — (watchlist) | 7 sources, 4 tiers |

Rules:
- **Candidate vs verified:** local/spaces records start as
  `status:"candidate"` (chat mentions, submissions, aggregator finds).
  Consumers render ONLY `verified`. Flipping to verified requires an
  official/organiser source: set `source_url` + `last_verified` (schemas
  enforce this) and clear `verification_needed`.
- **Organiser registry:** `organizers.json` is canonical identity. Events
  carry `organizer_id` plus denormalized `organizer` /
  `organizer_instagram` / `official_website` for backward-compatible
  consumers (Lovable board). Update registry first, sync copies same commit.
  No private contact details in the registry.
- **Backward compatibility:** events feed stays **v2**; restructure added
  only additive fields (`organizer_id`, `check`). Existing fields, ids,
  order of meaning and the raw URL are unchanged, so the Lovable board
  needs no change. A version bump is only for breaking shape changes.
- **Scout efficiency:** every event/local record has
  `check {cadence, next_check, source_ids, reason}`. Dated within 120 days
  = weekly; TBA or further out = monthly; candidates = monthly verification
  queue. `sources.json` entries link back via `event_ids`/`organizer_ids`.

### Scout workflow (per run)
1. Read this doc, then `data/index.json`.
2. Collect due work: records with `check.next_check <= today` across
   events + local, plus candidate-verification queue.
3. For each, check its `source_ids` in trust-tier order (1 official →
   2 aggregator → 3 radar → 4 submissions), diff-only.
4. Verify against Tier 1; update record + organiser registry; score any
   prediction that just landed; advance `next_check` by cadence.
5. Validate ALL data files against their schemas; hold publish on failure.
6. Write dated report in `reports/`, update `index.json` counts, publish,
   verify the live feed + consumer render.

## Consumer contract

```js
const FEED_URL = "https://raw.githubusercontent.com/rudiranshiin/agent-paperwork/main/projects/jackandloft/domains/community/data/events.json";
const { events } = await fetch(FEED_URL).then(r => r.json());
const visible = events.filter(e => e.status === "verified");
```

Render `dates_label` / `price.summary` as-is; use `start` / `price.from` for
sorting and budget filters with prediction fallbacks (`window_start`,
`price.low`) clearly marked predicted; month filter includes prediction-window
overlaps; max-price includes predicted prices only behind a toggle (default
off); always show source + last-verified; organiser filter derives from
`organizer` with counts; Instagram link only when `organizer_instagram` is set. Show `official_website`
and `@organizer_instagram` side by side (Website | Instagram) in the detail
view; `official_website` is null until the organiser's own site is verified
(it is not the same as `source_url`, which may be an aggregator/venue page).

Implemented consumer: Lovable "Jack & Loft Community" (formerly Jack & Loft Event Board) (workspace-gated preview,
not yet published; Website | Instagram detail buttons, calendar view with
predicted windows). Repo stays public for now (decided 2026-12-16):
privatising would break the board's unauthenticated feed fetch; a split plan
exists if revisited. Lovable Git sync note: Lovable creates its own repo and
cannot attach to the existing jackandloft repo, so integrating /events into
the main site means either deploying the Lovable-synced repo at that route or
copying the UI into the main repo and editing there.

## Community signal and submissions

- **WhatsApp/community chats are not scraped.** The agent cannot read the
  founder's WhatsApp groups. Community insight enters human-in-the-loop:
  an exported chat (e.g. Houstyle London, analysed 2026-12-16: weekly local
  sessions/jams/club nights dominate; Instagram is the announcement layer)
  informs candidate listings and features, never publishes directly.
- **Add-a-listing route (proposed, not yet built):** form -> private
  responses (contact emails never enter the public repo) -> scout verifies
  official link + Instagram match, dedupes -> founder approves -> publish.
  The form never writes to the feed. Google Form is the recommended
  low-effort route; GitHub issues are unsuitable (public emails).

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
- ✅ First prediction scored: JD London predicted 1-12 Mar 2027, announced
  7 Mar 2027 — hit (report 2026-12-15-jd-london-confirmed).
- ✅ Community rooms IA + layered data (index/events/local/spaces/organizers).
- ⏳ Verify London local/spaces candidates (Houstyle, CSM, Rain Crew, Southbank).
- ⏳ Schedule weekly scout refresh (push to main) — draft ready, check fields live.
- ⏳ Publish board / integrate at jackandloft /community/events; wire form.
- ⏳ Verify flagged items: Flavourama price conflict; HMDF Winter Edition
  signal; 14 aggregator finds in inbox.
- ⏳ Worldwide radar regions; personal-agent alerts; Supabase/API only if
  scale demands it.

## Changelog

- 2026-12-16 v2.5 — header/status refreshed: JD prediction hit, repo-public
  decision, Lovable Git-sync constraint, community-signal + submission rules.
- 2026-12-15 v1 — design doc (PDF) published.
- 2026-12-16 v2.4 — data layers restructured: index manifest, organiser
  registry, local/spaces candidate layers, check scheduling fields.
- 2026-12-16 v2.3 — Community rooms IA decided (events/local/<city>/spaces/tickets).
- 2026-12-15 v2.2 — Instagram handles completed 19/19 (SDF, Juste Debout,
  HMDF verified); `official_website` field added for Website | Instagram display.
- 2026-12-15 v2.1 — doc declared operating SOT for events.json updates;
  prediction algorithm written step by step.
- 2026-12-15 v2 — feed live (19 records), predictions + 3-year history,
  organiser fields, Lovable board live; this Markdown becomes canonical in-repo.
