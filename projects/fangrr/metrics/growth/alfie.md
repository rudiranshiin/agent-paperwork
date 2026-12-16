# Fangrr | Alfie Growth Metrics

Alfie growth means thicker peak liquidity in Clapham & Battersea, not more downloads. Definitions shared with Meika: [shared.md](shared.md). Liquidity detail: [../alfie/liquidity.md](../alfie/liquidity.md). Beta design: ../../marketing/alfie/beta-launch.md.

## Founding 50 adoption

| Metric | Definition | Formula | Source event | Proposed target | Warning |
|---|---|---|---|---|---|
| Founding fill | Verified founding men against 50 cap | verified_founding / 50 | verification_passed | 50 before beta nights | Launching thin to hit a date |
| Founding activation | Founding men checking in on first beta Friday or Saturday | beta_checkin / verified_founding | checkin_completed | Proposed 60% | Free pass claimed, no show |
| Pass use rate | Free night passes torn on mutual opt-in | passes_torn / passes_issued | intro_opened | Proposed 50% in beta | Passes held as souvenirs |
| Founding repeat | Founding men briefing again within 30 days | repeat_brief / founding_first_intro | brief_submitted | Proposed 40% | Beta curiosity, no habit |
| Founding referral | Founding men inviting a vouched man | founding_inviters / verified_founding | invite_sent | Proposed 30% | Cohort will not vouch |

## Check-in growth

| Metric | Definition | Formula | Source event | Proposed target | Warning |
|---|---|---|---|---|---|
| Peak check-ins | Confirmed-available men, Friday and Saturday Evening/Late | count by window | checkin_completed | Growing week on week in beta | Growth only on quiet windows |
| Check-in rate | Verified men checking in per peak window | peak_checkin / verified_pool | checkin_completed | Proposed 40% | Pool exists, ritual does not |
| Ping conversion | Check-in pings answered Available | available_replies / pings_sent | checkin_completed | Proposed 35% | Notification fatigue; see anti-spam rules |
| Returning check-in | Men checking in 2 or more peak windows in 4 weeks | returning / peak_checkin_users | checkin_completed | Proposed 50% | One-night wonders |
| Supply growth balance | Net new confirmed men by role and hosting | net_new by segment | profile_completed, checkin_completed | No segment under 20% | Growth that worsens imbalance |

## Peak window liquidity growth

| Metric | Definition | Formula | Source event | Proposed target | Warning |
|---|---|---|---|---|---|
| Confirmed pool per peak window | Fit plus confirmed-available men at shortlist drop | count at drop time | shortlist_sent | Proposed 15 plus Friday 22:00 | Below this, shortlists feel empty |
| Fill rate growth | Briefs receiving qualified shortlist, week trend | qualified_shortlist / briefs | shortlist_sent | Proposed 60%, unconfirmed gate | Demand growing faster than supply |
| Honest fewer rate | Shortlists sent with under 5 confirmed men | fewer_than_5 / shortlists | shortlist_sent | Falling trend | Growth not reaching peak windows |
| Time to shortlist | Median brief to shortlist drop | median(shortlist_sent minus brief_submitted) | brief_submitted, shortlist_sent | Within same window | Men brief, then go to Grindr |

## Repeat hire and invites

| Metric | Definition | Formula | Source event | Proposed target | Warning |
|---|---|---|---|---|---|
| Repeat hire rate | Men with second mutual introduction in 30 days | second_intro / first_intro_users | intro_opened | Proposed 30% | Good meet, no return |
| Hire-again intent | Feedback saying would hire Alfie again | hire_again_yes / feedback | feedback_submitted | Proposed 70% | Polite meets, weak product |
| Invite conversion | Alfie invites becoming verified, checked-in men | invitee_checkin / invites_sent | invite_sent, checkin_completed | Proposed 25% | Invites outside cluster |
| Congestion share | Introductions going to top 5% most introduced men | top5_intros / all_intros | intro_opened | Proposed under 30% | Popular-user capture; see ../alfie/matching-quality.md |

## Cluster expansion triggers

Do not open a second cluster on waitlist size alone. Proposed triggers, all to confirm in ../../decisions.md:

1. Peak liquidity holds 4 consecutive weekends: confirmed pool and fill rate at proposed targets on Friday and Saturday Evening/Late.
2. Repeat hire and W4 retention hold without founding free passes.
3. Referral waitlist in the next cluster reaches 30 verified-ready men with balanced role and hosting mix.
4. Safety and moderation load per introduction is stable, with no unresolved incident backlog.
5. Alfie matching quality gates met: proposed 60% qualified shortlist, 40% double opt-in, labelled unconfirmed until locked.

Expansion copies the founding playbook cluster by cluster. It does not merge pools into a London-wide grid.
