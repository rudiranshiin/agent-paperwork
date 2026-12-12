# Grindr pain points and extension opportunities

Date: 2026-12-12. Method: Rudi Agent Toolbox market-discovery flow, free channels first, then selective Apify.

## TL;DR

- [Verified] The sharpest pain is monetisation fatigue: ads plus stacked paywalls. In 39 fetched 2-3 star App Store reviews (GB + US), 62% mentioned price/paywall and 41% mentioned ads.
- [Verified] Trust is the second pain: bots, fake profiles, scams and allegedly manipulated counts appeared in 26% of those reviews.
- [Inferred] The best wedge is not an ad-blocker or paywall bypass. It is a local-first companion for paying Grindr Web users: private notes and tags, follow-up reminders, scam-phrase highlighting and accessibility fixes, with no automation and no private API.

## Sources audited

| Channel | Query / target | Items | Status |
|---|---|---:|---|
| Apple App Store GB | Grindr id319881193, 2-3 star | 150 scanned, 16 returned | Verified |
| Apple App Store US | Grindr id319881193, 2-3 star | 150 scanned, 23 returned | Verified |
| Hacker News | grindr | 10 | Verified, mostly older privacy stories |
| GitHub Issues | web.grindr.com extension | 2 | Verified |
| Google Play via Apify | com.grindrapp.android, GB | 3 | Low signal |
| Reddit free + Apify | grindr alternative / paywall | 0 | Degraded, timed out |
| Chrome Web Store via Apify | grindr | 0 | Failed, server cost cap below actor $0.50 minimum |

Recent-review sample rating distribution, GB: 1 star 111, 2 star 11, 3 star 5, 4 star 3, 5 star 20. US: 1 star 110, 2 star 17, 3 star 6, 4 star 3, 5 star 14. This is a recent RSS sample, not the overall GB rating of 4.28 from 56,612 ratings.

## Verified pain themes

### 1. Paywall stacking and price escalation

- "Basic features that should be free (like looking at profiles that viewed you) are locked behind ever increasing paywalls. The latest “AI” tier wants £70 a week!" App Store GB, 2 star, 2026-11-30. https://itunes.apple.com/gb/review?id=319881193&type=Purple%20Software
- "You pay for “premium” $20, only to get limited features and being bombarded with pop ups to upgrade for an additional $27." App Store US, 2 star, 2026-12-05. https://itunes.apple.com/us/review?id=319881193&type=Purple%20Software
- "It has become so expensive that normal guys have fled and are using other apps, or have quit using dating apps." App Store US, 3 star, 2026-11-23. https://itunes.apple.com/us/review?id=319881193&type=Purple%20Software

### 2. Ad fatigue making free tier near-unusable

- "Practically unusable unless you pay £16 a month due to pop up adverts. Open a profile and go back and there’s an ad." App Store GB, 2 star, 2026-11-17. https://itunes.apple.com/gb/review?id=319881193&type=Purple%20Software
- "You get 1 min ads between every 5 or so clicks that require 3-5 clicks to close the ads themselves." App Store US, 2 star, 2026-11-27. https://itunes.apple.com/us/review?id=319881193&type=Purple%20Software
- "This app is not the most Blind friendly. I spent more than half of the time trying to get out of ads and commercial commercials than what I do on the actual app." App Store US, 3 star, 2026-11-18. https://itunes.apple.com/us/review?id=319881193&type=Purple%20Software

### 3. Bots, fakes, scams and manipulated-feeling counts

- "Add in the fact it’s riddled with bot profiles." App Store GB, 2 star, 2026-11-17. https://itunes.apple.com/gb/review?id=319881193&type=Purple%20Software
- "The new update which suggests I have 35 messages and I can pay to unlock if totally untrue." App Store GB, 2 star, 2026-11-28. https://itunes.apple.com/gb/review?id=319881193&type=Purple%20Software
- "They haven’t succeeded in screening out all the fraudulent scams that plague this service" App Store US, 2 star, 2026-11-20. https://itunes.apple.com/us/review?id=319881193&type=Purple%20Software

### 4. Bugs, support and privacy trust

- "there’s so much focus on AI, but even something as simple as the imperial vs metric units now don’t even work properly." App Store GB, 3 star, 2026-10-31. https://itunes.apple.com/gb/review?id=319881193&type=Purple%20Software
- "Not sure if anyone even checks emails for support here." App Store US, 2 star, 2026-12-10. https://itunes.apple.com/us/review?id=319881193&type=Purple%20Software
- Hacker News history is dominated by privacy and data-sharing stories, for example "Grindr Shares Personal Information With Third-Parties" (2018) https://news.ycombinator.com/item?id=16735956 and "Grindr user data has been for sale for years" (2022) https://news.ycombinator.com/item?id=31235106

## Extension and companion ideas [Inferred]

| Idea | Type | Pain solved | Risk | Verdict |
|---|---|---|---|---|
| Private notes, tags, reminders, scam highlighting and accessibility overlay for Grindr Web, stored locally, user-initiated only | Chrome extension | Trust, memory, accessibility, payer frustration | Medium. DOM-only and no automation lowers risk, but Grindr terms and DOM changes still matter. Web access needs XTRA or Unlimited per https://github.com/xb3sox/sway/issues/86 | Top pick to validate |
| Scam and safety companion: paste a chat or screenshot, get scam-pattern flags, verification checklist, meetup timer and trusted-contact share | Standalone companion | Bots, scams, safety | Low. No Grindr integration needed | Strong |
| Cross-app dating CRM: who you met, preferences, boundaries, follow-ups, testing reminders, entered manually | Standalone companion | Memory, repeat conversations, safety | Low | Strong |
| Profile and opener coach using only text the user pastes, drafts sent manually by the user | Standalone or overlay | Conversation quality | Low standalone, medium as overlay | Watchlist, crowded |
| Privacy and discretion audit: permissions, notifications, location settings, tracker explainer | Standalone companion | Privacy trust | Low if educational. Blocking ads to evade monetisation is higher risk | Watchlist |
| Verified, ad-light, transparent-pricing alternative | Focused alternative | Price, ads, bots | High cold-start and liquidity risk | Do not start here |
| Private-API scraper, auto-DM bot, paywall unlocker or ad-bypass as the core product | Extension or bot | Price and ads | High platform, store and terms risk | Do not build |

## Existing spend and alternatives

- Grindr GB overall: 4.28 stars, 56,612 ratings, free download. Reviewers quoted £16/month, $20 premium plus $27 upsell, and about £70/week for the AI/Edge tier. Those are reviewer-reported prices, not a verified price list.
- SCRUFF GB: 4.33 stars, 3,668 ratings. Daddyhunt GB: 4.34 stars, 1,645 ratings. Source: App Store search via toolbox, 2026-12-12.

## Validation next steps

Mom Test questions, past behaviour only:

1. Tell me about the last time you paid for Grindr or cancelled. What triggered it?
2. When did you last suspect a profile was a bot or scam? What did you do next?
3. How do you currently remember who you have talked to or met across apps?
4. Tell me about the last time an ad or paywall made you close the app. What were you trying to do?
5. What have you already tried to make Grindr safer, cheaper or less annoying?

Micro-commitments: join a waitlist with email, or install a local-only prototype and use it for one week.

Public test angles using reviewer language: "Practically unusable unless you pay", "riddled with bot profiles", and "paying More for less". Measure waitlist signups and replies with a personal story, not likes.
