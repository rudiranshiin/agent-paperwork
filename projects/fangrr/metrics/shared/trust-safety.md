# Fangrr | Shared Trust and Safety Metrics

Secret outside, transparent inside. Clear face plus verification is the gate; safety is always free.

| Metric | Definition | Formula | Source event | Proposed target | Warning |
|---|---|---|---|---|---|
| Photo completion rate | Starters adding clear recent face photo | photo_added / onboarding_started | photo_added | Track | Face gate too scary or unclear |
| Photo-step drop-off | Abandoning at photo step | photo_abandoned / photo_started | onboarding_step | Track | Discretion fear, fix copy not gate |
| Verification pass rate | Submitted checks passing | passed / submitted | verification_result | Track | False rejects of real men |
| Verification time | Median minutes to result | median(passed_at - submitted_at) | verification_result | Under 10 min proposed | Pool entry friction |
| Report rate | Reports per 100 introductions | reports / intros x 100 | report_submitted | Down trend | Bad behaviour entering pool |
| Block rate | Blocks per 100 introductions | blocks / intros x 100 | block_created | Down trend | Matching or conduct problem |
| Safety incidents | Confirmed unsafe events | count, severity graded | incident_logged | Zero severe | Any severe incident stops scale |
| Moderation response time | Report to human action | median(action_at - report_at) | moderation_action | Under 24h proposed, urgent faster | Trust collapse risk |
| Screenshot leak reports | Photos shared outside reported | count | report_submitted | Zero | Club-wall breach, instant ban |
| Unsolicited explicit rate | Explicit images without consent | reports / chats x 100 | report_submitted | Zero tolerance | Consent rule failure |
| Ghost rate | Mutual intro, then silence | ghosted / intros | feedback_submitted | Down trend | Reliability system not working |
| No-show rate | Agreed meet, one absent | no_shows / agreed_meets | feedback_submitted | Down trend | Founding pool quality issue |
