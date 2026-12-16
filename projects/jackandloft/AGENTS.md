# Operating rules — Jack & Loft

Read order for any work in this tree:

1. `README.md` (product map)
2. The domain README (e.g. `domains/community/README.md`)
3. The domain operating doc and data index before touching data
   (Community: `domains/community/docs/scout-agent-and-community-radar.md`,
   then `domains/community/data/index.json`, schemas and sources)

Non-negotiables:

- Never guess dates, prices, organisers, handles or venues. Unknown is TBA.
- Predictions are labelled, carry basis/history, and never fill confirmed
  fields or enable calendar export.
- Candidates never render to visitors; only `status: "verified"` records do.
- Keep private organiser/user details out of this public repo.
- Update the operating doc, index counts and a dated report in the same
  commit as any data or system change.
- Do not edit the legacy `projects/house-form-events/` tree after migration;
  it exists only until consumers switch, then it is removed or tombstoned.
