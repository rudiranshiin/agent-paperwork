# Architecture

Git (`projects/jackandloft/`) is the source of truth for product knowledge
and public data. Consumers are replaceable:

- **Web** — https://jackandloft.vercel.app/ renders Practice/Session/
  Journey/Battle/Community/Roots. Community rooms fetch canonical JSON at
  runtime; no manual data edits in the site.
- **Lovable** — community rooms prototype/preview consuming the same JSON.
  It is a consumer, never the canonical store.
- **Agents/scouts** — read domain operating docs, verify against sources,
  write data + report back to Git after approval gates.
- **Personal agent (future)** — reads the same public layers; personal
  records live outside this public repo.

Boundaries:

- Public, shared, verified community knowledge → this tree.
- Private user practice, submissions with contact details, credentials →
  never this tree.
- Historical reports keep the brand/path names of their time; migration is
  recorded, history is not rewritten.
