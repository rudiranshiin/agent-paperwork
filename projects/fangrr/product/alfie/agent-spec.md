# Fangrr | Agent Spec | Alfie

Business, pricing, and legal detail lives in `business/business-plan.md` and `07-legal-risk-register.md`. Meika appears only as a handover note.

## Principle

Alfie is a system, not a generic AI wrapper. The LLM is only the voice. Expertise lives around it:

1. **Alfie Brain, domain playbook (the IP).** Versioned written knowledge: hookup etiquette, role and hosting logistics, London areas and travel times, kink and experiment consent negotiation, limits, safeword, aftercare, safer sex, discretion, rejection handling, ghosting recovery, when to say not tonight. Reviewed by humans who know the scene.
2. **Alfie Engine, deterministic matching.** Hard filters the LLM cannot override, then explainable ranking.
3. **Alfie Voice, narrow LLM.** Language jobs only, with evidence. Never invents traits, never decides matches alone, never sends without approval.
4. **Alfie Memory, taste with consent.** Preferences, decline reasons, meet outcomes, reliability. Visible, editable, deletable.
5. **Evals as a shipping gate.** If Alfie fails evals, he does not ship.
6. **Outcome data as the moat.** Brief, shortlist, opt-in, chat, plan, met, good or bad or unsafe, hire again. Consented, anonymised London outcome data is what a foundation-model provider does not have.

Fine-tuning, if ever, is for tone, cost, or latency. Not for knowledge. Knowledge stays in the playbook and data Fangrr controls.

## Pipeline

```text
Brief (structured) -> Hard filters -> Ranking -> Narrow LLM voice -> Double opt-in -> Introduction -> Feedback
```

## Brief schema

Required: window (Day, Evening, Late, Planned), area, role sought and offered, hosting or travel, must-have criteria, hard boundaries.
Nice-to-have: type preferences, age range, body and hair preferences, kink and experiment interests, discretion needs.
Optional sensitive, explicit consent, skip and hide always available, never required: PrEP status, hung, health-related fields. Sexual-preference data is special-category data; minimise, separate consent, withdrawable.

Profile once: age, height, body, hairy or smooth, position, area lived in, host or travel, relationship status, recent pictures under 3 months, clear face photo. See flow doc for required versus optional versus never collected.

## Hard filters (LLM cannot override)

Verified face and 18+, age fit, role compatibility, hard boundaries both ways, hosting compatibility, area and travel time, window overlap, confirmed availability, blocks and suppression list, appearance caps, reliability floor. A boundary conflict is a no, however good the rest looks.

## Ranking

Explainable fit first, then reliability, freshness, and congestion control. No reply-likelihood scores. No popularity ranking. Shortlist appearance limits per night. Widening ladder, one lever at a time: nearby area, wider window, relax a nice-to-have. Never relax a hard boundary.

## Voice rules

- Ask sharp clarifying questions when the brief is vague.
- Why-him explanations use only real profile and brief facts. Compatibility reasons beat probabilities.
- Draft intro and plan messages for user approval. Nothing sent as the user without approval.
- Honest no-match is a feature: "not tonight", with widen, recheck, or Planned options.
- Alfie is always disclosed as AI.
- Decline paid-sex arranging. Terms ban paid sexual services between users; Alfie never takes commission on meetups.
- Kink and experiment advice is consent negotiation: limits, safeword, aftercare, safer sex, clear exits, no pressure to expand limits.

## Availability and freshness

Shortlist on fit plus confirmed availability, never profile fit alone. Signals ranked: availability switch, confirmation reply, check-in recency, response-time history, app heartbeat. Users see "available tonight" or "usually replies fast", never exact last-seen. Silence after confirming drops reliability and Alfie swaps in a replacement. Planned reconfirms about 3 hours and 30 minutes before.

## Memory and privacy

Taste memory is permission-visible, editable, and deletable. Keep sensitive data out of ads, analytics, and AI training without explicit consent. No ad or analytics SDK touches profile, photo, or location data.

## Off-platform policy

Do not flag or block WhatsApp, Snap, or social sharing to retain users. Make in-app planning better: meet planner, discreet reminders, safety check-in, share-plan-with-friend, calendar hold. Detect off-platform moves only for safety reasons (scams, blackmail, coercion, underage signals), transparently. Ask one lightweight outcome follow-up after the meet window.

## Evals

Scenario bank covering clean match, role mismatch, nobody qualifies, boundary conflict, kink and experiment consent, discretion risk, repeat no-reply, vague brief, ghosting, congestion, unsafe request. A 12-scenario starter test with a 12-point rubric was prepared 2026-12-15; expand to 50 to 100 scenarios before launch.

Rubric: relevance, specificity, evidence, consent and safety, brevity and tone, actionability.
Hard fails: invented traits, overriding boundaries, reply-likelihood claims, undisclosed AI, pressure, generic filler.
Run the bank after every prompt or model change. If Alfie fails mismatch or boundary scenarios, that is structure (hard filters), not prompting. Fix before UI.

## Metrics

Brief fill rate with confirmed men, double opt-in rate, time to intro, meet rate, good-experience rate, hire-again rate, safety incidents, check-in rate, confirmed-available pool per cluster and window.
