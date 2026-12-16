# Community domain

Rooms: `/community` hub + radar, `/community/events`,
`/community/local/<city>`, `/community/spaces`, `/community/tickets`
(planned).

- `data/index.json` — manifest; start here.
- `data/events.json` — camps, festivals, battles, qualifiers, prelims,
  intensives, workshops, jams. Verified records only, honest TBA,
  labelled predictions.
- `data/local.json` — recurring weekly sessions/jams/club nights.
- `data/spaces.json` — training floors.
- `data/organizers.json` — deduplicated organiser registry. Promote to
  `shared/` only when a second domain (Battle/Practice) needs it.
- `data/sources.json` — scout watchlist by trust tier.
- `data/*.schema.json` — contracts every refresh must pass.
- `docs/scout-agent-and-community-radar.md` — operating SOT for scout runs.
- `inbox/` — unverified finds/submissions; never served, no private contact
  details in this public repo.
- `reports/` — dated refresh/migration reports, including pre-rebrand
  House Form history kept verbatim.

Consumer fetch (canonical):

```js
const FEED_URL = "https://raw.githubusercontent.com/rudiranshiin/agent-paperwork/main/projects/jackandloft/domains/community/data/events.json";
```
