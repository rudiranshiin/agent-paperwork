# Consumers

| Consumer | Reads | Notes |
|---|---|---|
| jackandloft.vercel.app | `domains/community/data/*.json` | Canonical URLs; render verified only |
| Lovable community rooms | same JSON | Switch from legacy `projects/house-form-events/` URLs at migration, verify counts/filters/calendar, then freeze legacy |
| Scout/refresh agent | domain docs + index + schemas + sources | Writes back with dated report |
| Future personal agent | public layers only | No private user data from this repo |

Migration rule: a consumer switches once, is verified against known counts
(19 events, 2 verified London local sessions, 2 verified spaces at
2026-12-16), and the legacy path is then tombstoned. No dual-writing.
