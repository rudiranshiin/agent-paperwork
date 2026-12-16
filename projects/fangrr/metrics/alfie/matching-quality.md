# Alfie by Fangrr | Matching Quality Tonight

| Metric | Definition | Formula | Source event | Proposed target | Warning |
|---|---|---|---|---|---|
| Qualified shortlist rate | Briefs with fit plus confirmed shortlist | qualified / briefs | shortlist_shown | Proposed gate 60%, unconfirmed | Alfie fails publicly on peak night |
| Double opt-in rate | Shortlisted pairs both yes | mutual yes / pairs shown | optin_yes | Proposed gate 40%, unconfirmed | Why-him weak or fit wrong |
| Decline reason mix | Why men say no | share by reason | decline_reason | Review weekly | Same reason repeating is a product bug |
| Time to shortlist | Brief to shortlist shown | median minutes | shortlist_shown | Track by window | Tonight intent decays |
| Time to introduction | Brief to chat open | median minutes | intro_opened | Track | Momentum lost |
| 2-way reply rate | Both men reply at least once | both_replied / opened | message_sent per side | Proposed 75% | Mutual yes, then silence |
| Substantive rate | At least 3 turns each or 6 messages, both contributing | substantive / opened | message_sent per side | Proposed 60% | Hey-only is not success |
| Hey-death rate | Greeting only, then dies in window | hey_only / opened | message_sent, chat_closed | Proposed under 20% | Alfie opens unwanted chats |
| Dead-chat rate | Hey-only, one-sided, ghost, slow death | dead / opened | chat_closed, derived | Proposed under 35%, falling | Headline matching failure |
| Polite decline rate | Explicit healthy no | polite_decline / opened | chat_closed, decline_reason | Track, healthy | Clear no beats dead hey, never penalise |
| Plan conversion | Opened chats agreeing plan | plan_agreed / opened | plan_agreed | Proposed 45% | Chat theatre, no meet |
| Meet rate | Plans that happen | meets / plans | meet_confirmed | Track | Ghost and no-show leakage |
| Good experience rate | Meets rated good | good / feedback | feedback_submitted | Proposed 70% | Matching quality, not volume |
| Hire again rate | Men who would hire Alfie again | hire_again yes / feedback | feedback_submitted | Proposed 60% | No repeat engine |
| Repeat brief rate | Second brief within 30 days | repeat / first brief users | brief_submitted | Track cohort | Novelty only |
| Ghost rate | Silence after mutual opt-in | ghosted / intros | feedback_submitted | Down trend | Reliability penalties needed |
| No-show rate | Agreed meet absent | no_shows / plans | feedback_submitted | Down trend | Pool quality |
| Congestion | Share of intros to top 5% men | top5 intros / all intros | intro_opened | Cap and review | Popular-user burnout, fit not fame |
| Honest no-match rate | Briefs told fewer or none | honest_empty / briefs | shortlist_shown | Honest, never padded | Offline bait destroys trust |

## Mutual interaction funnel

Chat open is not success. Both saying hey then dying is a dead chat, counted as failure.

Opened, then both replied, then substantive exchange, then plan signals, then plan agreed, then met, then good, then hire again. Full definitions, dead-chat taxonomy, intervention triggers, ticket-return proposal, and metadata-only privacy rule: [engagement.md](engagement.md) section 4.

Matching read: high double opt-in with high hey-death means why-him oversells or fit is shallow. High substantive with low plan conversion means logistics, hosting, travel, or timing mismatch. High plan with low meet means reliability. Each stage points to a different fix, so never report introductions as one number.

Engagement detail: [engagement.md](engagement.md).
