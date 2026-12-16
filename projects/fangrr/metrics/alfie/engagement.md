# Alfie by Fangrr | Engagement With the User

Alfie engagement is not screen time. Alfie wins when a man answers fast, decides clearly, meets, and comes back next window, spending **less** time in the app than he would on a grid. Every metric here is read against that: fast, decisive, repeat engagement is good; long, undecided, notification-fatigued engagement is failure.

Related: [liquidity.md](liquidity.md) for confirmed pool and peak windows, [matching-quality.md](matching-quality.md) for shortlist and meet quality, [../growth/alfie.md](../growth/alfie.md) for adoption, repeat hire, and expansion. Targets marked **proposed** are not locked; confirm in ../../decisions.md.

## 1. Check-in engagement

Alfie pings near each opted-in window: Day "Today?", Evening "Tonight?", Late "Still out?" for opt-ins only. One ping per window, no nagging.

| Metric | Definition | Formula | Source event | Proposed target | Warning |
|---|---|---|---|---|---|
| Check-in response rate | Pings answered at all, Available, Tomorrow, or Not tonight | responses / pings delivered | checkin_ping_sent, checkin_responded | Proposed 60% | Silence means ritual, timing, or trust is wrong |
| Available rate | Responses saying Available this window | available / responses | checkin_completed | Track by window | High response, low Available means wrong windows |
| Response time | Ping delivered to one-tap reply | median minutes | checkin_responded | Proposed under 30 min peak | Slow replies stale the pool before shortlist drop |
| Confirm completion | Available taps finishing 10-second window, area, host/travel confirm | confirmed / available taps | checkin_completed | Proposed 85% | Confirm flow friction |
| Ping ignore rate | No reply before window ends | ignored / pings delivered | checkin_ping_sent | Down trend, proposed under 40% | Spam feeling; adapt frequency down per user |
| Snooze and pause rate | Men snoozing a window or pausing pings | snoozed or paused / pinged men | notification_snoozed | Track, low | Copy or timing feels intrusive |
| Notification opt-in rate | Verified men allowing window pings | opted_in / verified pool | notification_permission | Proposed 70% | Without pings, no freshness signal |
| Notification mute and opt-out | Men muting Alfie or revoking permission | muted / opted_in, weekly | notification_muted | Proposed under 2% weekly | One bad ping copy can kill the ritual |
| Late opt-in share | Men opting into Late pings | late_opted / verified pool | notification_permission | Track | Late pool depends on this, never ping non-opt-ins |

## 2. Brief engagement

| Metric | Definition | Formula | Source event | Proposed target | Warning |
|---|---|---|---|---|---|
| Brief start rate | Checked-in men starting a brief | brief_started / checked_in | brief_started | Track by window | Checked in but not briefing means intent unclear |
| Brief completion rate | Started briefs submitted | brief_submitted / brief_started | brief_submitted | Proposed 80% | Brief asks too much, too early |
| Time to complete brief | Start to submit | median minutes | brief_submitted | Proposed under 3 min | Alfie should feel like a servant, not a form |
| Clarifying question answer rate | Alfie questions answered | answered / questions asked | clarifying_asked, clarifying_answered | Proposed 75% | Questions feel like interrogation or slop |
| Questions per brief | Clarifying questions needed | mean per submitted brief | clarifying_asked | Down trend, proposed 2 or fewer | Brief schema or taste memory weak |
| Brief abandon point | Last step before abandoning | share by step | brief_started | Review weekly | Same step repeating is a product bug |
| Repeat brief rate | Second brief within 30 days | repeat / first brief users | brief_submitted | See ../growth/alfie.md | Novelty only, no habit |

## 3. Shortlist engagement

Shortlist of 5 is fit plus confirmed available only. Engagement here is decision speed and clarity, not browsing depth.

| Metric | Definition | Formula | Source event | Proposed target | Warning |
|---|---|---|---|---|---|
| Shortlist view rate | Sent shortlists opened in window | viewed / shortlist_sent | shortlist_viewed | Proposed 85% | Drop timing or notification preview weak |
| Time to first view | Shortlist sent to opened | median minutes | shortlist_viewed | Proposed under 30 min peak | Tonight intent decays to Grindr |
| Decide rate | Viewed shortlists with at least one yes or all decided | decided / viewed | optin_yes, decline_reason | Proposed 70% | Why-him not convincing, or fit wrong |
| Full decision rate | All 5 decided yes or no | fully_decided / viewed | decline_reason | Track | Men cherry-pick one, ignore rest; supply fatigue |
| Time to decision | View to first opt-in tap | median minutes | optin_yes | Track, faster peak | Long deliberation means weak shortlist |
| Opt-in tap rate | Men tapping Introduce me on at least one | tapped / viewed | optin_yes | Link matching-quality double opt-in | See proposed 40% double opt-in gate, unconfirmed |
| Decline with reason rate | Declines giving one-tap reason | reason_given / declines | decline_reason | Proposed 50% | No reasons, no taste learning |
| Profile depth viewed | Profiles opened per shortlist | mean opens | profile_viewed | Track, not maximise | Deep browsing means Alfie is becoming a grid |
| Refresh request rate | Men asking for another shortlist same window | refresh / viewed | shortlist_sent | Track, capped | Exhaustion or pickiness; never infinite swipe |

## 4. Introduction and chat engagement

| Metric | Definition | Formula | Source event | Proposed target | Warning |
|---|---|---|---|---|---|
| Chat reply rate | Intros where both reply | both_replied / intro_opened | intro_opened, message_sent | Proposed 70% | Mutual yes, then silence is ghosting leakage |
| Time to first reply | Intro opened to first reply each side | median minutes | message_sent | Track peak | Momentum lost, plan never forms |
| Chat depth | Messages before plan agreed | median messages | message_sent | Enough to plan, not maximise | Long chat, no meet is chat theatre |
| Plan agreed rate | Intros agreeing time and place | plan_agreed / intros | plan_agreed | Link matching-quality | Alfie introduced, then abandoned them |
| Contact share rate | Intros sharing phone or socials | shared / intros | contact_shared | Track, allowed | Do not block; keep plan and safety in app |
| Draft approval rate | Alfie draft messages approved without edit | approved_unedited / drafts shown | draft_approved | Proposed 60%, rising | Low means voice is slop; high too fast may mean rubber-stamping |
| Draft edit distance | How much men rewrite Alfie drafts | mean edit share | draft_approved | Down trend | Tone or facts wrong |
| Draft rejection rate | Drafts discarded | rejected / drafts shown | draft_rejected | Down trend | Trust in Alfie voice falling |

Draft approval is a trust signal, not a vanity metric: nothing is sent without approval, and rising unedited approval with good meet outcomes means Alfie sounds like the user. Rising approval with bad outcomes means men stopped reading.

## 5. Feedback and repeat engagement

| Metric | Definition | Formula | Source event | Proposed target | Warning |
|---|---|---|---|---|---|
| Feedback response rate | Meet-window follow-ups answered | feedback / follow-ups sent | feedback_submitted | Proposed 60% | No feedback, no outcome labels, no moat |
| Feedback time | Follow-up sent to answered | median hours | feedback_submitted | Same day | Late feedback is reconstructed, not remembered |
| Hire-again intent | Feedback saying would hire Alfie again | yes / feedback | feedback_submitted | Proposed 60 to 70% | Polite meets, weak product |
| Repeat brief, 7 and 30 day | Briefing again after first intro | repeat / first intro users | brief_submitted | See ../growth/alfie.md | Beta curiosity, no habit |
| Repeat check-in | Checking in 2 or more peak windows in 4 weeks | returning / peak check-in users | checkin_completed | Proposed 50% | One-night wonders |
| Win-back response | Lapsed men answering a later check-in | responded / lapsed pinged | checkin_responded | Track, low frequency only | Win-back spam destroys notification trust |

## 6. Active users and session quality

| Metric | Definition | Formula | Source event | Proposed target | Warning |
|---|---|---|---|---|---|
| WAU in windows | Verified men active in any window, weekly | distinct active / verified pool | checkin_completed, brief_submitted | Track founding cohort weekly | Registered pool is not an active pool |
| Peak DAU | Active men Friday and Saturday Evening/Late | distinct active peak day | checkin_completed | Growing in beta | Growth only on quiet days is not liquidity |
| DAU to WAU stickiness | Peak DAU divided by WAU | DAU / WAU | checkin_completed | Track, weekend-shaped | Do not force daily use; Alfie is window-shaped |
| Sessions per active man | App opens per active man per window | sessions / active men | session_started | Low and purposeful | Many opens, no decision is anxiety checking |
| Session length | Median minutes per session | median session minutes | session_started, session_ended | Short, proposed under 5 min | **Longer is worse.** Success is less time wasting, not more screen time |
| Time brief to decision | Brief submitted to opt-in tap | median minutes | brief_submitted, optin_yes | Same window | The core time-saved promise |
| Time saved proxy | Self-reported time versus grid apps, interview and feedback | survey median | feedback_submitted | Track qualitatively | Do not invent a saving figure without evidence |

Never set a target to increase session length, messages, or profile views. Those are Grindr incentives. Alfie engagement targets are response, decision, meet, and return.

## 7. Drop-off by product step

Segment every step by cluster, day, window, and cohort. Founding 50 first.

| Step | Entry | Exit that matters | Drop-off metric | Warning |
|---|---|---|---|---|
| Step 0 data collection | Signup started | Clear face plus verification passed | Photo-step drop-off, verification abandon | Face gate friction or trust copy weak |
| Step 1 check-in and brief | Ping delivered | Brief submitted | Ping ignore, brief abandon | Ritual timing or brief length |
| Step 2 shortlist | Shortlist sent | At least one opt-in tap | View without decide | Fit, why-him, or availability stale |
| Step 3 double opt-in | Opt-in tap | Both yes, chat opens | One-sided yes expiry | Other side not truly confirmed |
| Step 4 introduction | Chat opens | Plan agreed | Reply silence, chat theatre | Ghosting, weak plan help |
| Step 5 meet and feedback | Plan agreed | Feedback submitted | No-show, feedback silence | Reliability and outcome-data loss |

## 8. Cohorts and peak engagement

- **Founding 50 cohort:** report every metric above for founding men separately until beta ends. Small numbers: show counts beside percentages, never percentage alone.
- **Peak windows:** Friday and Saturday Evening/Late are the engagement exam. Weekday engagement cannot rescue a dead Friday.
- **New versus returning:** first-window engagement versus second and later windows. Alfie should get faster and more trusted with taste memory, not need more questions.
- **Supply versus demand side:** men mainly briefing versus men mainly being shortlisted. Shortlisted men who never decide burn out; cap appearances, see matching-quality congestion.
- **Free pass cohort:** founding free-pass engagement versus later paid, parked. Free engagement that vanishes when payment starts was never product engagement.

## 9. Engagement quality versus vanity

Good engagement: check-in answered, brief completed, shortlist decided, plan agreed, feedback given, repeat brief. Each ends in a decision.

Vanity engagement, track only as warning: session length, profile views, messages without plan, refresh requests, notification opens without reply, downloads, registered users.

Weekly review question: did men decide faster and come back next peak window, or did they just spend longer in the app? Only the first is Alfie working.
