# Migration report — 16 Dec 2026: community data restructure

Local only at time of writing; not yet pushed. Trigger: Community rooms IA
(events / local/<city> / spaces / tickets) + Houstyle London analysis showing
the weekly local layer. Goal: a personal/community agent can scout by due
date and tier without re-deriving structure each run.

## Before
- `data/events.json` v2, 19 records, organiser fields denormalized only.
- `data/sources.json`, 7 sources, partial event_ids, no organiser links.
- No local/spaces layers, no manifest, no per-record check scheduling.

## After
- `data/index.json` (+schema): manifest, counts, consumer/scout contracts.
- `data/organizers.json` (+schema): 15 organisers deduplicated from 19
  events (Flavourama, Summer Dance Forever, Juste Debout, Freestyle Lab ×2).
  Instagram 15/15, official_website 12/15 (null: HMDF, Fill Your Mind,
  Feel Da House). Base city = first event's city, flagged to confirm.
- `events.json`: additive `organizer_id` + `check {cadence,next_check,
  source_ids,reason}` on all 19. 4 weekly (dated ≤120d: SDF Weekender,
  Flavourama Qualifier, JD Paris, JD London; next_check 2026-12-23),
  15 monthly (next_check 2027-01-16). Version stays 2.
- `data/local.json` (+schema): 4 London candidates, 0 verified — Houstyle
  weekly session, CSM King's Cross Tuesdays, Rain Crew Charing Cross
  Library Fridays 19:00–21:00, Southbank. Each has verification_needed.
- `data/spaces.json` (+schema): 3 London candidates, 0 verified — CSM,
  Southbank Centre, Charing Cross Library.
- `sources.json`: organizer_ids added to all sources; radar source now
  lists its 12 event_ids explicitly.
- README + SOT doc updated (v2.4): layers, candidate/verified rule,
  scout workflow.

## Validation
- jsonschema: events, organizers, local, spaces, index — all VALID.
- Backward compat: programmatic diff confirms every pre-existing event
  field/value unchanged; only organizer_id + check added. Lovable board
  contract intact (same URL, version, fields).
- Referential integrity: every organizer_id resolves, registry event_ids
  and denormalized name/instagram match, every check.source_id exists.

## Still unverified / next
- All 7 local/spaces candidates need organiser/venue confirmation before
  any consumer shows them (schemas block verified without source+date).
- Organiser base city/country is inferred from first event — confirm.
- Tickets room: no data layer yet (needs expiry/moderation design).
- Push + Lovable local-room build are separate, user-approved steps.
