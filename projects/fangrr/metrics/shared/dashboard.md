# Fangrr | Shared Dashboard and Instrumentation

## Weekly scorecard template

| Week | Cluster | Verified pool | Check-in rate | Confirmed Fri Eve | Briefs | Qualified shortlist % | Double opt-in % | Meets | Good % | Hire again % | Reports | Notes |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---|
| YYYY-Www | Clapham & Battersea |  |  |  |  |  |  |  |  |  |  |  |

Meika scorecard is separate and parked; see ../meika/. Never merge Alfie tonight and Meika date outcomes into one conversion rate.

## Events to instrument

waitlist_joined, onboarding_started, photo_added, verification_submitted, verification_result, profile_completed, checkin_ping_sent, checkin_completed, brief_submitted, shortlist_shown, shortlist_declined, decline_reason, optin_yes, optin_no, intro_opened, message_sent, plan_agreed, contact_shared, meet_confirmed, feedback_submitted, report_submitted, block_created, invite_sent, ticket_reserved, ticket_torn, ticket_returned.

Each event: user_id hashed, cluster, window, day, cohort week, persona (alfie or meika), timestamp. No sensitive profile content in analytics. No ad or analytics SDK touching profile, photo, or location.

## Definitions

- Confirmed available: checked in for window and confirmed again when Alfie pings on real fit, or checked in within window with no expiry.
- Qualified shortlist: 5 men, or fewer honestly shown, all fit plus confirmed available, hard filters passed.
- Double opt-in: both men tap yes before chat opens.
- Meet: both confirm met, or one confirms with no dispute in feedback.
- Good experience: feedback good, not neutral, bad, or unsafe.

## Review cadence

- Friday and Saturday night: live liquidity and safety watch during concierge.
- Monday: weekly scorecard, decline reasons, ghost and no-show review.
- After 5, 10, 15 interviews: update playbook hypotheses, not targets.
- Monthly: cohort retention, balance, congestion, trust review.
