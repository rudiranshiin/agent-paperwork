# Fangrr | Growth Shared Definitions

Adoption funnel steps and denominators: [../shared/adoption.md](../shared/adoption.md). This file defines the rates and loops built on that funnel.

## Adoption rate

Adoption is not signups. A man has adopted Fangrr when he is verified, has checked in, and has briefed or accepted an introduction. Report three rates, never one blended number:

| Metric | Definition | Formula | Source event | Proposed target | Warning |
|---|---|---|---|---|---|
| Verification adoption | Invited waitlist men becoming verified pool members | verified / invited, 14 days | verification_passed | Proposed 40% | Photo-step drop-off; see ../shared/trust-safety.md |
| Activation adoption | Verified men completing first check-in in 7 days | first_checkin / verified | checkin_completed | Proposed 50% | Verified but absent pool |
| Job adoption | Activated men reaching first mutual introduction in 30 days | first_intro / activated | intro_opened | Proposed 30% | Interest without a finished job |
| Adoption velocity | Net new job-adopted men per week, by cluster | job_adopted this week minus churned | intro_opened, account_paused | Positive 4 weeks running | Growth only from founding push |
| Time to adopt | Median days waitlist to first introduction | median(first_intro date minus waitlist date) | waitlist_joined, intro_opened | Proposed under 21 days beta | Slow verification or empty windows |

## Activation

Activation event: first check-in with window, area, and host or travel confirmed. Brief submission is intent; mutual introduction is value. Do not call a download or profile completion activation.

| Metric | Definition | Formula | Source event | Proposed target | Warning |
|---|---|---|---|---|---|
| Activation rate | See adoption above | first_checkin / verified, 7 days | checkin_completed | Proposed 50% | Onboarding friction or wrong segment |
| Brief conversion | Activated men submitting a brief in same window | brief / checkin, same window | brief_submitted | Proposed 60% | Check-in ritual without intent |
| Aha rate | First brief reaching qualified shortlist | qualified_shortlist / first_brief | shortlist_sent | Proposed 60%, unconfirmed gate | First experience is honest no-match too often |

## Retention cohorts

Cohort by verification week and cluster. Active means check-in, brief, or introduction, not app open.

| Metric | Definition | Formula | Source event | Proposed target | Warning |
|---|---|---|---|---|---|
| W1 retention | Cohort active in week 2 | active_W1 / verified cohort | checkin_completed | Track, no gate yet | Founding novelty only |
| W4 retention | Cohort active in week 5 | active_W4 / verified cohort | checkin_completed | Proposed 25% | No weekly ritual |
| Retained liquidity | Retained men who check in on peak windows | peak_checkin / retained | checkin_completed | Proposed 50% of retained | Retained but never available when it matters |
| Churn | Paused, deleted, or 60 days inactive after adoption | churned / job_adopted | account_paused, account_deleted | Track reason | Silent churn after bad meet |

## Referral and viral loop

Fangrr referral is vouched and capped by design: founding men invite men they would vouch for. This is a trust loop, not open virality. K below 1 is expected and fine if liquidity and retention hold.

| Metric | Definition | Formula | Source event | Proposed target | Warning |
|---|---|---|---|---|---|
| Invite rate | Adopted men sending at least one invite per month | inviters / job_adopted | invite_sent | Proposed 20% | No word of mouth in cluster |
| Invite conversion | Invites becoming verified men | verified_invitees / invites sent | invite_accepted, verification_passed | Proposed 30% | Invites sent to wrong segment |
| Referral K | New verified men generated per adopted man | invite_rate x invites_per_inviter x invite_conversion | invite_sent, verification_passed | Track; proposed 0.2 to 0.4 beta | K chased by lowering verification bar |
| Vouch quality | Invited men reaching first introduction without safety flag | clean_first_intro / verified_invitees | intro_opened, report_filed | Proposed 90% clean | Referral importing bad actors |
| Loop cycle time | Median days invite sent to invitee first check-in | median(first_checkin minus invite_sent) | invite_sent, checkin_completed | Proposed under 14 days | Loop too slow to thicken pool |

Loop: good introduction, hire again, vouched invite, thicker confirmed pool, better shortlists, more good introductions. Break point to watch: invite growth that unbalances role, hosting, or age mix. See cohort balance in ../shared/adoption.md.

## CAC and LTV | parked

Monetisation is parked. Track cost inputs now so later pricing is evidence-based; do not optimise CAC before market fit.

| Metric | Definition | Formula | Source event | Proposed target | Warning |
|---|---|---|---|---|---|
| Cost per verified man | Recruitment spend plus verification cost per verified man | total_acquisition_cost / verified | verification_passed, spend log | Track only | Paid growth hiding weak organic pull |
| Cost per adopted man | Acquisition cost per job-adopted man | total_acquisition_cost / job_adopted | intro_opened, spend log | Track only | Cheap signups, expensive adoption |
| LTV probe | Expected ticket value from repeat hire, later model | repeat_intros_per_man x ticket_price | intro_opened | Parked, no target | Quoting LTV before price is decided |
| CAC payback | Weeks for repeat value to cover acquisition cost | CAC / weekly_value_per_man | Parked | Parked | Premature paid scaling |
