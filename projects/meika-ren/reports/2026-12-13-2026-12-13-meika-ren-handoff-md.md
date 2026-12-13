# Meika / Ren handoff for another Muse + Lovable account

Date: 2026-12-13
Owner: Rudi
Purpose: Continue the landing page and product prototype work from a different Muse/Lovable account with enough Lovable credit. This document is the source of truth for what was built, what Rudi approved, what was verified live, what is broken, and what to do next. Do not restart from zero. Do not treat builder self-reports as verified without independent live testing.

## TL;DR

Product: proactive AI matchmaking for gay and bi men. User hires a personal AI instead of browsing profiles. Two personas/modes in one product:
- Ren, gay AI hookupmaker: fun tonight, Grindr alternative, attacks the grid.
- Meika, queer AI matchmaker: date or something real, attacks endless swiping/ghosting.

Landing page exists and redesign v2 is live, but independent mobile testing found hero and swipe images rendering as black voids. Fix images first. Waitlist still saves nothing. Photos are generated and must be replaced with consented stock or a shoot before launch. Rudi's current Lovable account is low on credit, hence this handoff.

## Links and project IDs

Landing page:
- Live: https://meika-matchmaker.lovable.app
- Lovable editor: https://lovable.dev/projects/4b724f2d-c2f0-4947-82dc-aa1bc70a87bf
- Project ID: 4b724f2d-c2f0-4947-82dc-aa1bc70a87bf
- Preview: https://id-preview--4b724f2d-c2f0-4947-82dc-aa1bc70a87bf.lovable.app

Wingman product prototype:
- Live: https://mutual-spark-matchmaker.lovable.app
- Lovable editor: https://lovable.dev/projects/66fb4634-fab0-4f5e-9ab3-f6668a1a10e7
- Project ID: 66fb4634-fab0-4f5e-9ab3-f6668a1a10e7
- Mock data only, in-memory state resets on refresh.

GitHub paperwork repo:
- rudiranshiin/agent-paperwork
- Existing Grindr report: projects/grindr-extension/reports/2026-12-12-grindr-pain-points-extensions.md
- Visual report: https://rudi-agent-toolbox-app.vercel.app/report?path=projects%2Fgrindr-extension%2Freports%2F2026-12-12-grindr-pain-points-extensions.md
- Gallery: https://rudi-agent-toolbox-app.vercel.app/reports

Note: Lovable projects belong to Rudi's current Lovable workspace, "Rudi's Lovable", workspace ID 8d1qhe6EgIBxxtPlcZKp, Pro plan at last check. If the other account cannot access these projects, Rudi may need to invite/share, transfer, remix, or recreate from this handoff. Check access before assuming.

## User pain and product direction

Rudi's core Grindr pain, stated 2026-12-12: using Grindr wastes a lot of time, many profiles are empty, men he messages do not reply, too many restrictions, and he must proactively search the map and inspect profiles manually.

Agreed direction: proactive AI matching agent/matchmaker who knows the rules. It learns preferences such as type, position, intent, boundaries, timing, hosting, and travel area, then brings mutual, likely-to-reply introductions instead of a grid or swipe deck to browse.

Rudi wants a proper app, not slop, maximum convenience. Preference learning should be visual from picture swipes instead of many questions. Swipe cards must actually have images. No exact distances: users do not stay in a non-browsing app, so distance would be stale/inaccurate. Use coarse area, travel band, and fresh availability windows.

Core product rules:
- Up to three introductions per round.
- Two-sided screening: both men's rules must pass.
- Disclosed AI pre-check, nothing sent without user approval.
- Double opt-in before chat/contact.
- Safety, blocking, reporting, verification always free.
- Discreet notifications.
- AI personas always disclose they are AI, never pretend human.
- Dating type preferences are private matching criteria based on self-described attributes only, never inferred from photos, never shown as public exclusion text, policy-check before launch.

Proper-app architecture conclusions from earlier spec:
- Deterministic tested matching/rules engine decides; LLM limited to interview, explanations from score components, opener drafts, summaries with structured outputs.
- Three rule layers in code: user rules, mutual rules, platform rules.
- Learning with caps, audit log, evaluation and bias audits.
- Responsiveness model and one exploration slot.
- Phase 0 concierge validation with 30-50 London users matched by hand before real MVP.
- Phase 1 invite-only MVP in one London neighbourhood/segment: auth, age assurance, verified profiles, matching rounds, chat, moderation.
- Suggested stack: Expo React Native or Next.js PWA, Postgres with pgvector, Redis queues, separate API/matching/agent/moderation services, age-assurance/photo-verification/image-moderation providers.
- Metrics: reply rate per introduction, ghost rate, time to meaningful chat, 100% hard-rule compliance, trust, safety reports, moderation response.
- Risks: liquidity/cold start, trust/safety/age assurance, sensitive-data privacy, app-store/payment policy, incumbent response.

## Naming and positioning

Meika, pronounced MAY-ka. Rationale: Mei matchmaker-coach archetype from Marriage Toxin reference plus Mika persona. Sounds like a person users hire, personal and ownable, nods to reference without copying protected names. Tagline options: "Hopeless at dating? Good. That's my type." and "You don't need more profiles. You need a matchmaker." Trademark/app-store clearance still needed. Rudi has not explicitly approved final name clearance.

Business model concept Rudi liked: user pays the app to hire the matchmaker. Copy: "Hire your matchmaker", "Meika works for you, not for engagement." Free profile, verification, safety, taste calibration, waitlist. Paid active searching, briefings, pre-checks, introductions.

Dual-persona direction, 2026-12-13: target is men on Grindr casually looking for fun. Meika as matchmaker sounds like commitment, so hookupmaker mode is being experimented with alongside matchmaker positioning. Separate personal AI for hookupmaker, a man named Ren. Meika handles matchmaker mode. Same product, same taste model, switch per mood/round to avoid splitting liquidity.

Critical copy rule from Rudi: grid language belongs only to Grindr/hookup context, never Meika matchmaker mode, because Bumble, Hinge, Tinder have no grid layout.
- Ren copy attacks grid, empty profiles, no replies, exact distance, map searching. Competitors: Grindr Edge, Sniffies, SCRUFF.
- Meika copy attacks endless swiping, profile fatigue, ghosting, paywalled visibility. Competitors: Bumble Bee/Bumble, Hinge, Tinder Chemistry.
- Meika mode must contain zero occurrences of the word grid. Audit full page including FAQ, pricing, swipe result, waitlist, footer.

Pricing is experiment only, not final:
- Ren night pass: £9.99 tonight, Friday/Saturday tested £14.99, capped introductions, expires morning, no renewal.
- Ren per introduction that replies: £12.
- Ren bundle: £24.99 for three introductions, lapse after a week.
- Meika retainer: intended test £49/month, but builds have shown £19/month and independent test saw £14.99/month. Resolve to one price everywhere: pricing, FAQ, comparison. Rudi has not approved final price.
- Meika per introduction that replies: £12.
- Clarify prices do not stack unless user chooses. Founding test prices, nothing charged today.

## Competitor context

Research date 2026-12-12, web-reported, verify before external use.
- Grindr Edge: direct threat, reported live worldwide since 17 November 2026, $120/month or $70/week US, compatibility/reply-likelihood Insights, five curated profiles daily, Reconnect summaries. Still grid/carousel, no double opt-in introduction, availability window, or disclosed pre-check. Price creates umbrella.
- Bumble Bee/Dates: closest concept clone, conversational onboarding and introductions with why-you-match, small invited New York City pilot as of November 2026 reporting. Bumble Bee does not message for you.
- Tinder Chemistry: daily curated recommendations from Q&A, optional camera-roll Photo Insights, Learning Mode. Swipe-first, not gay-specific.
- Hinge AI: coaches prompts/openers, mutual-interest prediction, avoids hookup intent.
- Taimi Match Guide: auto-like/auto-message drew user backlash. Consent is wedge.
- SCRUFF/Hornet/ROMEO/Sniffies/Jack'd: no comparable AI matchmaker found. Threat is habit/density.
- Brolo: mutual grid, AI photo moderation, selfie verification, free stealth, about €9.99/month. Safety-free/fair pricing table stakes.
- Sitch/Amata/Known validate pay-per-introduction/date-arranging, longer interviews/calls.

Grindr pain research summary: 39 two/three-star App Store reviews scanned in detail, 62% mentioned price/paywalls, 41% ads, 26% bots/fakes/scams. Recent GB sample distribution was heavily 1-star. Reviewer-reported prices are quotes, not verified price list. Do not build paywall unlockers, ad-bypass core, private-API scrapers, auto-DM bots.

## Wingman prototype status

V1: age gate, seven-question onboarding, Tonight with three ranked mock matches, why-him, opener approve/edit/regenerate/pass, Activity, Preferences, Matches, Privacy & safety.
V2: Mika persona, Rules, hard-rule filtering, three-introduction rounds, why-him audits, disclosed agent pre-check, double opt-in, capped learning. Lovable reported 26 tests passed.
Rudi critique: too many questions, bad UI, weird slop, first-time user wants to leave, exact distances inaccurate in non-browsing app.
V3: sample introduction, 12 swipe cards, one three-question screen, Mika briefing, area instead of exact distance, availability toggle, discreet notification, double opt-in. Live test found calibration cards had no images and calibration did not drive introductions, why-him false.
V3.1 approved and live-tested 2026-12-12 evening: all 12 calibration cards labelled fictional portraits, undo works, slim/hairy calibration produced Jamie/Elliot/Ravi with truthful why-him, opposite muscular/smooth calibration produced Leon/Nico/Reece, screening maths reconciled, no exact kilometres/active-minutes, double opt-in and Matches worked. Lovable reported 48 tests and lint passing.
Remaining Wingman polish: position fit not explained in why-him, vague age/style chips, confirmation banner possibly off-screen, introductions usable before availability check-in, mock user assumed Alex, some introduction portraits reuse calibration faces, head-and-shoulders portraits do not always substantiate build/hair tags, Lovable overlay/navigation lag.

## Landing page history

V1 Meika landing, 2026-12-12: dark ink/poison-green/cream editorial, illustrated Meika, hero, sample introductions, swipe demo, Grindr Edge/Bumble AI/Tinder comparison, hire pricing £49/month vs £12 per introduction, FAQ, London waitlist, sticky mobile CTA. Initial live test found portraits black/invisible due scroll-reveal/lazy loading. Fixed and retested: images visible, three introductions cycling, comparison/pricing/FAQ/waitlist passing. Verdict: distinctive but not beating incumbents on trust/polish/proof/conversion. Waitlist mock, legal drafts, placeholder contact, Lovable badge, pricing stacking unclear, no social proof.

Dual-persona landing, 2026-12-13 morning: Ren hookupmaker default, grid copy, pricing tests night pass £9.99, Fri/Sat £14.99, £12 per introduction, £24.99 bundle. Meika mode grid audit zero. Meika retainer showed £19/month rather than intended £49. Polish issues: header scroll offset clipping, stale waitlist success after persona switch, reused portraits, page jump on switching, Lovable badge, placeholder contact.

Rudi critique from mobile screenshot, 2026-12-13: switching button very bad, huge and unprofessional; switching just okay, nothing stunning; expected surprising/amazing animation; change colours/themes to differentiate intent; anime character looks fake, how earn trust; brand character should represent gay also for Meika; nobody will sign up since looks very AI/AI-generated slop.

Redesign v2 brief sent and built 2026-12-13:
- Remove giant toggle, small professional Tonight/Date segmented control.
- Photography/product lead, characters support. Editorial photography gay men London, Ren nightlife, Meika date warmth, diverse, tasteful clothed, labelled fictional/sample, never real members. Anime faces demoted to small avatar marks or abstract poison droplet + ring.
- Meika represents queer community: Ren gay AI hookupmaker, Meika queer AI matchmaker, AI disclosed, built for gay/bi men, safety/discretion first.
- Switching animation moment: whole-page theme morph, Ren black/acid-green nightlife sharper/faster vs Meika warm cream/deep plum rose/gold editorial slower, headline animates, sample flips, pricing/comparison update in place, respect reduced-motion.
- Trust above fold: verified profiles, safety free, discreet notifications, area never exact distance, nothing sent without approval, London founding cohort, honest waitlist.
- Fix header offset, stale waitlist persona, distinct portraits, validation clearing, comparison density, legal/contact draft status.

Builder report for redesign v2 claimed: anime gone, editorial photos Soho night/dinner labelled illustrative not members, droplet-in-ring mark, switch 262x42px, themes Ren black/acid-green condensed quick vs Meika deep plum/rose-gold serif slower, theme wash circle from switch, headline word by word, trust panel above fold, gay/queer copy, Lovable badge hidden, 34 checks passed phone/desktop, Meika grid zero, prices Ren £9.99/£14.99/£12/£24.99 and Meika £49/£12, comparisons correct, waitlist success follows switch. Builder caveats: Safari/real phones not checked, slow connection fallback font pushes trust panel below fold momentarily, waitlist saves nothing, photos generated need consented stock/shoot, "by people who know the scene" needs Rudi confirm true, founder note/contact/legal/product screenshots not built, phone switch at top plus switch links down page not top bar.

Independent live mobile test, 402x812, 2026-12-13 09:44-09:48 GMT, fake emails only. This overrides builder claims where they conflict:
- Ren default fresh load/reload. Switch compact professional segmented pill about 348x42px, Tonight · Ren / Date · Meika. No Lovable badge.
- FAIL photo: underlying asset editorial photoreal two men laughing London bar, not anime, but on-page crop shows only black band, faces cropped out, label floating on black, load/reload/waiting, both modes.
- Ren eyebrow YOUR GAY AI HOOKUPMAKER. Headline Stop scrolling the grid. Get introduced tonight. Subcopy explains swipes, around/up for same thing, up to three mutual introductions. CTAs Meet Ren, Join waitlist.
- Trust panel above fold: Built for gay and bi men / Verified profiles only / Safety is free / Discreet notifications / Your area, never a distance / Nothing sent without your OK. Then London founding cohort. Waitlist preview nothing saved yet.
- Switch animation exists: thumb slides, colour/type morph, photo crossfade, scroll preserved mid-page. Ren near-black green lime condensed; Meika deep plum/burgundy peach/cream serif italic softer. Different moods same skeleton.
- Meika eyebrow YOUR QUEER AI MATCHMAKER. Headline Dating, handled with care. CTAs Meet Meika / Join waitlist.
- State quirks: switching resets sample intro, pricing tab, comparison tab; FAQ/waitlist carry; Ren success re-renders as You picked Meika after switching, misleading.
- Meika grid audit zero. Problem cards endless swiping/profile fatigue/ghosting/paywalled visibility.
- Ren comparison Grindr Edge/Sniffies/SCRUFF. Meika comparison Bumble/Hinge/Tinder. Five rows, phone shows three plus show all.
- Ren pricing £9.99 night pass, Fri/Sat £14.99, £12 per introduction, £24.99 bundle. Meika pricing in independent test £14.99/month retainer, £12 per introduction. Conflict with builder £49 claim. Resolve.
- Sample intros distinct portraits labelled fictional: Ren Rafael 27 Dalston, Dev 31, Marcus 29. Meika Jonah 34, Callum 31, Jun 33. Why him Ren type/roles/hosting/window, Meika values/intent/lifestyle/pace. Some faces top-cropped Callum/Jun.
- Swipe demo works drag/buttons 1 to 3, result taste noted, but all three style portraits black/empty and same cards reused both modes.
- FAQ persona-specific works. Waitlist validation good, fake submissions succeed persona-correct, but preview only not saved/no email. Success mirrors duplicate forms. Start again retains fields.
- Sticky header/bottom bar professional, hides near form/footer.
- Verdict: themes differentiate, copy less slop, but black hero/swipe and waitlist saves nothing means Grindr casual user taps Meet Ren, probably does not leave email.

A fix pass for black images/pricing/state was prepared but Rudi declined the Lovable approval prompt because current Lovable account credit is low. Do not assume fix was sent. Next Muse should send fix from account with credit after Rudi approves.

## Immediate next steps for other Muse

1. Confirm Lovable access to landing project 4b724f2d-c2f0-4947-82dc-aa1bc70a87bf and Wingman project 66fb4634-fab0-4f5e-9ab3-f6668a1a10e7. If no access, ask Rudi to share/invite/transfer/remix. Do not recreate silently.
2. Fix black hero and swipe images first. Crop/object-position/aspect mobile/desktop both modes, faces visible immediately, no black band, fallback background/caption, distinct swipe portraits per mode, fix top-cropped sample faces. Verify rendered screenshots 390/402px and desktop fresh load/reload both modes. Asset existence is not verification.
3. Resolve Meika retainer price conflict £49 vs £19 vs £14.99. Ask Rudi or use £49 founding test consistently in pricing/FAQ/comparison until he decides.
4. Fix waitlist success persona re-render, preserve sample/pricing/comparison state on switch where sensible, reduce repeated preview copy while honest.
5. Connect real waitlist storage with confirmation, launch window/cohort plan, contact email, final privacy/terms, founder note, product screenshots. Only claim saved after backend verified.
6. Replace generated photos/portraits with consented stock or commissioned shoot before launch. Keep illustrative/fictional labels until then.
7. Confirm with Rudi whether "by people who know the scene" is true. Do not publish false team claims.
8. Re-test live mobile/desktop both modes: compact switch, theme morph animation, scroll preserved, images visible, grid audit Meika zero, comparison/pricing, swipe, FAQ, waitlist, sticky bars, no badge, no overlap.
9. Judge conversion honestly: would Grindr casual user leave email? Report remaining slop/trust gaps plainly.
10. After landing trust fixes, concierge validation 30-50 London users before more product code. Landing experiment measures: persona selection share, price frame clicks, waitlist conversion, then payment/reply/meet/repeat in concierge.

## Prompt to paste to other Muse

Continue Meika/Ren landing work from GitHub handoff in rudiranshiin/agent-paperwork. Read the handoff first. Check Lovable access to landing project 4b724f2d-c2f0-4947-82dc-aa1bc70a87bf and Wingman project 66fb4634-fab0-4f5e-9ab3-f6668a1a10e7. Fix black hero/swipe image crops first, resolve Meika retainer price conflict, fix waitlist persona state, then live-test mobile/desktop both modes including Meika grid audit zero. Do not trust builder self-report; verify rendered page screenshots. Keep grid language only in Ren hookupmaker mode. Ask me before connecting real waitlist storage, changing final pricing, or publishing team/founder claims.

## Local files in original Muse workspace

These may not exist in other Muse workspace. This handoff summarises them.
- ~/workspace/grindr-research/grindr-pain-points-extensions.md
- ~/workspace/grindr-research/proactive-ai-matching-prototype-brief.md
- ~/workspace/grindr-research/wingman-proper-app-spec.md
- ~/workspace/grindr-research/wingman-validation-test-script.md
- ~/workspace/grindr-research/wingman-v3-market-fit-redesign.md
- ~/workspace/grindr-research/matchmaker-competitor-pain-research.md
- ~/workspace/grindr-research/meika-competitor-ai-threats.md
- ~/workspace/grindr-research/meika-landing-page-brief.md
- ~/workspace/grindr-research/meika-hookupmaker-experiment.md
- ~/workspace/grindr-research/meika-dual-persona-pricing-experiment.md
- ~/workspace/grindr-research/meika-landing-redesign-v2.md
- ~/workspace/grindr-research/gay-sex-ai-agent-prototype-brief.md superseded coach framing

## Boundaries

- Personal MCP toolbox has no bank/wallet access. Never route financial-account work through it.
- Save reports to GitHub via toolbox only when Rudi asks. This handoff was requested by Rudi on 2026-12-13 because Lovable credit low and he will switch account/Muse.
- Use toolbox free tools first, Apify pay-per-event cost-capped selective.
- Do not book tickets, charge payment, connect waitlist backend, publish legal/founder claims, or change final pricing without Rudi approval.
- Verify prices, promos, competitor claims, availability live before external use.
