# House Form Events — shared events feed

The shared place the House Form website consumes. The scout/refresh agent
verifies house dance events and updates `data/events.json`; the website
(https://freestylehub.vercel.app/events) only fetches and renders it.
No manual updating on the site, ever.

**Design doc:** [docs/scout-agent-and-community-radar.md](docs/scout-agent-and-community-radar.md)
— how the scout, radar, predictions and consumers work, end to end. It is the
canonical living version and the **operating SOT** for updating `events.json`
(read it + schema + sources before every scout run); update it in the same
commit as any system change.

## Layout
- `data/events.json` — the published feed: verified events only, each with
  `source_url` and `last_verified`. Currently 19 Europe/UK records (verified + watching),
  last verified 2026-12-15; worldwide expansion pending.
- `data/events.schema.json` — the contract every refresh must pass before
  publishing.
- `data/sources.json` — the scout watchlist across 4 trust tiers (official
  organiser/ticketing pages, aggregators, the 12-account Instagram community
  radar, organiser submissions), with cadence rules.
- `inbox/` — unverified finds and organiser submissions. Never served to
  the site.
- `reports/` — dated refresh reports: what changed, what was corrected,
  and the sources checked.
- `prototype/` — UI reference for the consumer page.

## How House Form consumes it
```js
const FEED_URL = "https://raw.githubusercontent.com/rudiranshiin/agent-paperwork/main/projects/house-form-events/data/events.json";
const { events } = await fetch(FEED_URL).then(r => r.json());

// Only ever show verified listings; TBA dates/prices render as their label, never a guess.
const visible = events.filter(e => e.status === "verified");
// Filters map straight onto fields: country, type, scope, price.from, start month.
```

Render `dates_label` and `price.summary` as-is (they carry the honest
"TBA — watching" text), use `start`/`price.from` only for sorting and
budget filters, and always show `source_url` + `last_verified` on the card.

## How the scout updates it
1. On a cadence (daily near deadlines, weekly for active listings, monthly
   for TBA-watching), the scout checks the sources in `data/sources.json`,
   diff-only: unchanged pages cost nothing further.
2. New/changed finds are verified against the official source (Tier 1).
   Aggregators (and8, Cyphly) and the Instagram radar are discovery/signals
   only. Uncertain finds stay in `inbox/` for review.
3. The agent commits the updated feed plus a dated report (visible history,
   easy rollback). House Form picks it up on next page load. The same feed
   later powers personal-agent alerts, calendar export, and deadline reminders.

## Rules baked into the schema
- Every event needs `source_url` and `last_verified` — no source, no publish.
- `start`/`end` and `price.from` are `null` until confirmed; TBA stays TBA.
- `benchmark_note` (past-edition prices) is separate from `price` and must be
  labelled as a benchmark in the UI, never shown as a current price.
- `id` is stable across refreshes, so saved events and watchlists survive
  updates.
- Every event carries `organizer` (display name, powers the Organiser
  filter) and `organizer_instagram` (handle without @, or null when not
  verified — never guessed).
- Event types are never lumped together: residential camps, festivals/
  battles, qualifiers, prelims, intensives, workshops, and jams are distinct.
- `prediction` (feed v2) estimates a TBA event's likely date window and
  price range from historical editions and organiser signals. It is always
  rendered labelled "Predicted" with its basis and confidence, never fills
  `start`/`end` or `price.from`, never enables calendar export, and is
  replaced by confirmed data on announcement. Prediction accuracy is
  scored in the refresh report when the real announcement lands. Predictions
  rest on up to three editions of history (2024–2026 backfilled 2026-12-15):
  weekday anchoring and drift set the date window, observed annual price
  growth sets the range, and high confidence requires a tight multi-edition
  pattern or an organiser signal. Each history entry carries its source.
