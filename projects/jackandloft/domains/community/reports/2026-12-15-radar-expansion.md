# House Form Events — radar expansion report, 15 Dec 2026

Feed v2: 7 → **19 records**, pushed to `main` at the owner's direction.

## What changed
- Audited all 12 Community-radar Instagram accounts (signal only; verified
  on official/ticketing pages). 2 were already in the feed, 3 records were
  ready to publish, 9 were watching/TBA, 0 dead ends.
- **Added verified:** Freestyle Lab Summer Camp 2027 Week 1 (12–18 Jul,
  Dworp BE, €895) and Week 2 (8–14 Aug, €895); Hyper Week 2027
  (18–25 Jul, Catania IT, price TBA). Both are multi-style camps with
  recurring house faculty; 2027 house coaches TBA, labelled as such.
- **Added watching/TBA:** Free Spirit Düsseldorf, Flavourama World Finals
  Salzburg (Sep 2027), Fill Your Mind Brussels, Porto Dance Sessions House
  Edition, Random Circles Frankfurt, Feel Da House Sofia, My House Dance
  Camp Annecy, Ambassadeur House Track Le Jura, SDK Europe Brno.
- **New `prediction` field (schema v2):** for TBA records, an estimated
  date window and/or price range derived from historical editions and
  organiser signals, with label, confidence (low/medium/high), basis,
  `predicted_at`, and the `history` it rests on. Predictions never fill
  `start`/`end` or `price.from`; consumers must render them labelled
  "Predicted". Organiser save-the-dates (Random Circles 2–5 Sep 2027,
  SDK Europe 3–5 Jul 2027) are high-confidence predictions until official
  pages confirm. Accuracy will be scored here when announcements land.

## Flagged for verification (not changed)
- Flavourama Qualifier price "from €50" conflicts with TQW battle-day
  prices (€28/€23/€14, participants €14) — verify what €50 covered.
- Juste Debout London Prelims: aggregator lists 7 Mar 2027 — kept as TBA
  with a prediction until officially confirmed.
- House Music & Dance Festival: aggregator lists a Winter Edition
  8–13 Feb 2027 — unverified; summer prediction kept, signal noted.
- Aggregator sweep found 14 further 2027 Europe/UK finds (Club In Europe
  Strasbourg, Camp of Hip-Hop Spain, Soul Sessions Oslo date-confirmed;
  Juste Debout Rotterdam/Liège/Milan qualifiers and others unverified) —
  held for official verification before publishing.

## Feed state
- 19 records, each with source_url + last_verified 2026-12-15.
- TBA dates/prices remain null; benchmarks and predictions are separate,
  labelled fields. UK gap stands: no confirmed UK residential house-only
  camp for 2027 yet.
