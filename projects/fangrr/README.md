# Fangrr | Alfie & Meika by Fangrr

> Don't grind. Get bitten.

**Status:** pre-launch, market fit first. Monetisation parked.
**Last updated:** 2026-12-16
**Landing:** fangrr.vercel.app (private preview gate observed 2026-12-16 evening; content behind gate not verified). `.com` to buy later. Trademark clearance open.

Fangrr is an AI introduction app for gay and bi men in London. **Alfie** (full name Alfred) is the hookupmaker persona for tonight. **Meika** is the matchmaker persona for dating and chemistry, currently parked. The master brand is **FANGRR** (pronounced FANG-rrrrrr), separate from the personas so a persona rename never forces a site or app rename.

Goal, in the founder's words: help users find the right person, enjoy it maximally, have a pleasant experience, and not waste time. Time is precious.

## Source of truth rules

This folder in Git is the source of truth (SOT) for Fangrr decisions.

1. If a decision is not in `docs/00-decisions.md`, it is not locked.
2. Locked decisions carry a date. Proposals and estimates are labelled as such and must not be quoted as locked.
3. To change a locked decision: edit `docs/00-decisions.md` first (add a new dated entry, mark the old one superseded, do not silently delete), then update the affected doc in the same commit.
4. One topic per document. Do not merge business plan, agent spec, and flow back into one big document.
5. Brand and title lines use a pipe separator: `Fangrr | Alfie & Meika by Fangrr`. No dash brand lines.
6. Old persona names (Ren, Mei, Mika) appear only in naming history. Current names are Alfie and Meika.
7. Research files are evidence with caveats, not decisions. Check dates and limits before citing figures.
8. Legal content is general information, not legal advice. UK lawyer review is still open.

## Document map

| File | What it holds | Status |
|---|---|---|
| `docs/00-decisions.md` | Locked and open decision log | Living |
| `docs/01-brand.md` | Master brand, personas, naming history, tagline | Locked 2026-12-16, clearance open |
| `docs/02-business-plan.md` | Thesis, ICP, model, recruitment, risks | Draft, monetisation parked |
| `docs/03-agent-spec.md` | Alfie as a system, not a wrapper | Draft |
| `docs/04-end-to-end-flow.md` | App flow, windows, check-ins, privacy model | Draft |
| `docs/05-build-playbook.md` | Steps 0 to 10, gates | Step 0 locked, Step 1 next |
| `docs/06-step1-interview-kit.md` | Interview outreach, script, synthesis | Ready to use |
| `docs/07-legal-risk-register.md` | Brand and business legal risks | General information only |
| `docs/08-competitors.md` | Competitor map and empty square | Checked 2026-12-15 |
| `docs/09-verification-safety.md` | Bot defence, verification, safety | Vendor open, costs are estimates |
| `docs/fangrr-alfie-business-model.md` | Founder brainstorming input, added 2026-12-16 | **Preserve. Do not overwrite.** Reconcile into `02-business-plan.md` via decision log |
| `research/grindr-edge.md` | Grindr Edge research summary | 2026-12-14, see caveats |
| `research/grindr-uk-reviews.md` | Grindr UK App Store review summary | 2026-12-14, see caveats |
| `archive/README.md` | Superseded Ren-era documents | Archive |

## Current position in one paragraph

Step 0 is locked: Clapham & Battersea first, founding segment gay and bi men aged 25 to 38 (18 to 40 waitlist), 30 to 50 verified founding cohort, Evening and Late windows, Friday and Saturday concierge first. Clear face photo plus liveness and 18+ verification gate pool entry. Privacy model is secret outside, transparent inside. Availability is window-based check-ins, and the shortlist of 5 is fit plus confirmed available only, never offline bait. Next step is Step 1 interviews: reach 40, book 15, complete 12 in 7 days.

## Visual documents

Visual versions live in visual/ for review. This markdown set is the SOT. If they disagree, this folder wins and the visual doc should be updated or archived.

- visual/end-to-end-flow.html | Step 0 user data collection to Step 5 meet and feedback
- visual/step1-interview-kit.html | Build Step 1 interviews
- visual/build-playbook.html | Build Steps 0 to 10
- visual/agent-spec.html | Alfie agent spec
- visual/business-plan.html | Fangrr business plan
