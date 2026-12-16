# Jack & Loft — source of truth

Canonical product, content, data and operating knowledge for **Jack & Loft**
(https://jackandloft.vercel.app/). Git is the source of truth; the website,
Lovable rooms and future agents consume it and never become a second copy.

## Structure

```text
projects/jackandloft/
├── README.md                 # this map
├── AGENTS.md                 # operating rules for humans and agents
├── brand/                    # name, voice, visual identity decisions
├── consumers/                # who reads what, and their contracts
├── docs/                     # architecture, data contracts, decisions
├── shared/                   # cross-domain taxonomy, glossary, registries
└── domains/
    ├── community/            # events, local sessions, spaces, tickets
    ├── practice/             # foundations, drills, training content
    ├── session/              # guided sessions and session plans
    ├── journey/              # progression paths and milestones
    ├── battle/               # battle formats, preparation, judging
    └── roots/                # history, culture, lineage, references
```

Each domain owns its `README.md`, `data/`, `docs/`, `inbox/` and `reports/`
when it becomes active. A domain folder is created before its data model is
invented: the README records purpose, boundaries and open questions first.

## Current state

- **Community is live data**: events, local sessions, spaces, organisers and
  scout sources under `domains/community/data/`, governed by
  `domains/community/docs/scout-agent-and-community-radar.md`.
- Practice, Session, Journey, Battle and Roots are scaffolded domains for the
  revamp. They contain no invented content yet.
- The legacy `projects/house-form-events/` path is frozen after consumers
  switch to this tree. Never update both copies.

## Rules

1. One canonical copy. Consumers fetch; they do not fork data.
2. Public community data only in this public repo. Private user data,
   submissions with contact details, passwords and personal practice records
   never land here.
3. Verified facts carry `source_url` and `last_verified`; unknown stays TBA;
   predictions stay labelled and separate from confirmed fields.
4. Stable IDs survive renames and moves so saved items keep working.
5. Schema and operating doc change in the same commit as the system they
   describe.
