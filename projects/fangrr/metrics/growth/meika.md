# Fangrr | Meika Growth Metrics | Parked

Meika is parked. This file defines future measurement only. Do not set current targets, do not judge Alfie by Meika growth, and do not launch Meika growth work before Alfie liquidity and trust hold.

Shared definitions: [shared.md](shared.md). Matching detail: [../meika/matching-quality.md](../meika/matching-quality.md).

## Slower growth engine

Meika growth unit is an introduced pair reaching a second date. Cadence is weeks, not peak windows. There is no Friday-night liquidity logic; growth comes from trust, date quality, and referral after a good experience.

| Metric | Definition | Formula | Source event | Proposed target | Warning |
|---|---|---|---|---|---|
| Meika activation | Verified men completing dating brief and preferences | meika_brief / verified_pool | meika_brief_submitted | Parked, track later | Alfie users pushed into dating mode |
| Intro acceptance | Meika introductions accepted by both sides | mutual_accept / intros_offered | meika_intro_opened | Parked | Curated but unwanted intros |
| First date rate | Accepted intros reaching a first date | first_date / mutual_accept | date_feedback | Parked | Chat without meeting |
| Second date rate | First dates reaching a second date | second_date / first_date | date_feedback | Parked, core quality signal | Pleasant dates, no chemistry |
| Momentum rate | Pairs still in contact at 30 days | contact_30d / first_date | date_feedback | Parked | Slow fade hidden by intro volume |

## Referral after success

| Metric | Definition | Formula | Source event | Proposed target | Warning |
|---|---|---|---|---|---|
| Success referral | Men in a good outcome inviting a vouched man | success_inviters / good_outcome_users | invite_sent | Parked | Referral asked before value delivered |
| Story consent | Couples or daters consenting to anonymised story | consented_stories / good_outcomes | consent_given | Parked | Marketing using private outcomes without consent |

## Success churn

Meika success creates churn by design: a man who finds a partner leaves. Measure it as success, not failure, and separate it from dissatisfaction churn.

| Metric | Definition | Formula | Source event | Proposed target | Warning |
|---|---|---|---|---|---|
| Success churn | Leaving or pausing due to relationship or good outcome | success_exits / exits | account_paused, exit_reason | Parked, celebrate and record | Treating success exits as product failure |
| Dissatisfaction churn | Leaving after poor intros or no chemistry | unhappy_exits / exits | account_paused, exit_reason | Parked, minimise | Blended churn hiding quality problems |
| Return after breakup | Former success-churned men returning later | returns / success_exits | account_reactivated | Parked | No trusted way back |
| Pool drain | Net verified pool change from Meika success exits | success_exits minus new_verified | verification_passed, account_paused | Parked | Success shrinking Alfie liquidity unnoticed |

Business model for Meika growth, subscription or success-based, is undecided and parked. See [../meika/business.md](../meika/business.md).
