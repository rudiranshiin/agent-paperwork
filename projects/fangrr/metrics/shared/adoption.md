# Fangrr | Shared Adoption Metrics

Funnel detail for the shared verified pool. Adoption rates, activation, retention cohorts, referral K, and expansion triggers live in [../growth/](../growth/); this file keeps step definitions and denominators only. Alfie activation and Meika activation diverge after verification; track persona separately from first brief or first intro request.

| Metric | Definition | Formula | Source event | Proposed target | Warning |
|---|---|---|---|---|---|
| Waitlist signup rate | Visitors joining waitlist | signups / landing visitors | waitlist_joined | Track only | Traffic without Clapham & Battersea fit |
| Verified rate | Waitlist men completing clear face, liveness, 18+ | verified / waitlist invited | verification_passed | Track by cohort | Drop-off concentrated at photo step |
| Activation rate | Verified men completing first check-in | first_checkin / verified in 7 days | checkin_completed | Proposed 50% | Verified pool that never shows up |
| First brief rate | Activated men submitting first Alfie brief | first_brief / activated | brief_submitted | Proposed 60% | Check-in curiosity, no intent |
| First introduction rate | Briefing men reaching mutual opt-in | first_intro / first_brief | intro_opened | Proposed 40% | Shortlists not converting |
| Repeat rate | Men with second brief or intro in 30 days | repeat_users / first_intro_users | brief_submitted | Proposed 30% | One-off novelty |
| D7 retention | Verified men active in days 7 to 13 | active_D7 / verified cohort | checkin or brief | Track cohort | Founding cohort cooling |
| D30 retention | Verified men active in days 30 to 36 | active_D30 / verified cohort | checkin or brief | Track cohort | No habit or ritual |
| Referral rate | Verified men inviting a vouched man | inviters / verified | invite_sent | Track | No word of mouth in cluster |
| Cohort balance | Role, hosting, age mix of verified pool | share by segment | profile_completed | No segment under 20% | Liquidity imbalance |

Cohort view: week joined, cluster, age band, role, hosting. Founding cohort 30 to 50 verified men is the first denominator that matters.
