# Fangrr | Verification and Safety

Vendor choice open. All costs are December 2026 estimates discussed in planning and must be confirmed before committing.

## Definition of verified

Pool entry requires all of: clear recent face photo, liveness or selfie match to profile photos, 18+ verification pass. Drafts may exist invisibly before that. No shortlist, no introduction, no chat before the gate passes.

## Three defence layers

1. **Website bombardment.** Edge protection and WAF (for example Cloudflare), bot management, caching, rate limits per IP, device, and account on sensitive endpoints with escalating delays, origin hidden.
2. **Spam registrations.** Challenge widget (for example Turnstile), honeypot and form-timing, email verification with disposable-email blocking, phone verification before an account can act, velocity and fingerprint risk scoring with challenge-or-queue instead of hard block, because discreet real users use VPNs. Invite and waitlist gating by neighbourhood batch. Warn on SMS pumping fraud.
3. **Fake profiles.** Age and ID plus liveness selfie matched to profile photos before first introduction, duplicate detection, reverse-image checks, no public grid or scrapeable profiles, double opt-in, new-account messaging limits, behaviour caps and flags for human review, manual review for the founding cohort.

## Recommended founding stack (proposal)

Challenge widget plus email plus phone OTP at signup, age estimation for everyone, full ID plus liveness only before first introduction or for flagged accounts. Store the vendor result or token, not raw ID images, where the vendor allows. Fingerprint and device signals are personal data under UK GDPR: disclose, minimise, set retention limits. Tune false positives; a false rejection of a real discreet user costs trust.

## Cost estimates, December 2026, confirm before committing

- Challenge widget free plan: unlimited challenges, up to 20 widgets, as reported then.
- Email verification: effectively free at founding scale.
- SMS OTP: about $0.11 per UK verification via one provider then; resends extra.
- Age-only check: about £0.15 per check with a £15 monthly minimum reported for one vendor in November 2026; parts quote-only, possible setup fee.
- Full ID plus selfie: about £1.25 per check UK via one provider then, first 50 free; alternatives from $0.80 with monthly minimums, or from $250 monthly on annual plans.
- Planning range: roughly £0.25 to £1.50 one-off per verified member.

## Safety operations

Free block and report, human moderation, incident log, safety check-in and share-plan-with-friend, law-enforcement request process, three-level bad-user enforcement (see business plan), explicit images only after explicit in-chat consent, screenshot warning and watermark inside, instant ban for sharing photos outside. Honest limit: screenshots cannot be fully prevented.
