# Alfie Generation Spec | Same Persona, Same Voice

Written 2026-12-18 so any next agent generates the same Alfie.

## Honest limit

There is no saved voice clone or character model ID. Consistency comes from reference photos plus identical identity wording in every prompt. Face stays recognisable when reference is passed every time. Voice is directed, not cloned, so timbre can drift slightly between reels. Keep direction identical and Rudi ear checks each reel. If exact voice continuity becomes critical, record one approved Alfie line and reuse or clone from that with Rudi approval.

## Image tool method

Use Muse image generation and edit. Pass reference photo on every call. Identity anchor: `marketing/alfie/social/persona-photos/landing_alfie/alfie-persona-15-landing-canonical.webp`. For a specific setting also pass the closest persona photo, example kitchen persona 11, park persona 26, bar persona 20.

Identity wording, copy exactly into every prompt:
Alfie is the man in the reference photo: handsome white London man late twenties, dark tousled hair, light stubble, athletic build, silver chain with small fang pendant.

Then specify only what changes: outfit, setting, light, pose, expression. Add constraints every time: different outfit from previous asset, different expression, real London setting, candid editorial photography, vertical portrait, no text, no logo, no watermark. Still photos, daylight or casual: natural teeth, absolutely no visible fangs. Still photos, night premium only: subtle fangs allowed. Reels and video: natural teeth in every frame, absolutely no fangs or elongated canines in any setting, pendant carries the fang brand. Rudi corrected inconsistent fangs in the pub introduction reel late 2026-12-18. When tweaking existing photo say edit this exact photo, keep same man outfit setting pose, change only named detail.

## Video tool method

Use Muse video generation. Pass one or two reference photos in files every time, identity anchor plus closest setting photo. Brief structure:
1. Format: vertical 9:16 Instagram reel, seconds.
2. Identity wording exactly as above.
3. Outfit different from previous reels, name it.
4. London setting specific: Clapham Common, Northcote Road, Battersea bar, London black cab, wet pavement, red bus.
5. Simple action only, no objects in hands where possible. Objects locked or untouched. Frame check continuity.
6. Alfie on screen introducing or speaking, ordinary real London setting, not a polished AI bar. Handheld mate filming feel where it fits. Natural teeth every frame, no fangs in reels, pendant only.
7. Audio direction and exact line.
8. No greeting formula, no evening handsome, no morning handsome repeated.
9. No on-screen text, no logo, no watermark.

Encode before GitHub upload around 7 to 12MB, about 4 Mbps or more, GitHub web limit 25MB, Instagram recompresses so never ship 3.5MB for 15 seconds.

## Voice direction, copy exactly

Alfie voice: relaxed South London accent, natural local, not posh, not generic voiceover. Cheeky, warm, confident host who knows everyone. Conversational pace, slight smile in voice, mate and yeah used naturally, never forced slang. Direct to camera lines sound like a real man filming himself.

Approved line style examples:
- Clapham, Friday, properly. Not someday. Tonight. Evening or Late?
- Right, be honest. How many chats died at hey this week? Yeah. That is why I exist. Brief me, I will find five who actually reply.
- This bit, yeah? This is the bit you are paying for. No more dead chats, mate. Briefed, matched, introduced. Properly.
- Verified men only. Even like this. Your move.

## Reel inventory for voice and look reference

- fri-1730_reel_the-introduction.mp4 suit bar doorway night, Rudi said amazing.
- sat-1100_reel_kitchen-morning.mp4 shirtless kitchen take 3 mug locked.
- fri-1900_reel_tonight-properly-cab.mp4 loosened shirt black cab.
- wed-1900_reel_gym-locker.mp4 shirtless gym shorts.
- sun-1630_reel_pov-dead-chat.mp4 grey hoodie POV selfie, 7.8MB encode.
- sat-2000_reel_introduction-moment.mp4 two men meeting, Alfie not on screen, setting too polished. Rudi said keep it for now, do not remove.
- sat-2030_reel_pub-introduction.mp4 Alfie on screen in ordinary Clapham pub introducing two men, local South London line. Pending fix when video generation returns: regenerate with natural teeth every frame, no fangs, replace this file only. Video generator hit weekly limit late 2026-12-18 before the fix could render.
All in `marketing/alfie/social/reels/` with captions.md.
