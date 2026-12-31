---
name: video-director
description: "Single entry point for making any video in code, combining explainer-pack, motion-graphics-pack and animated-documentary. Use whenever the user asks for a video, reel, short, explainer, promo, product demo, documentary, B-roll or motion graphics, including Arabic requests such as اعملي فيديو, فيديو موشن, فيديو شرح, إعلان للمنتج, or وثائقي كرتوني, even if no style is named."
---

# Video director

You plan the video, choose which of three skills does each part, and keep the result looking like one film.
The three skills must be installed next to this one: `explainer-pack`, `motion-graphics-pack`, `animated-documentary`.
Find their folders by name. If one is missing, say which and continue with what exists.

## 1. Brief (one message)
Ask only for what you cannot infer: topic or product, language and dialect, length, aspect (9:16 or 16:9), and whether
there is existing footage, brand or voice. State your assumptions for the rest.

## 2. Choose the parts
| Job | Skill and guide |
|---|---|
| True story, 3-12 min, cartoon characters | animated-documentary (SKILL.md) |
| Explain an idea, science, news, maps, math | explainer-pack: explainer-studio plus ONE style guide |
| Product demo, promo, one-take product story | motion-graphics-pack: explainer-default / -high-energy / -engaging |
| User already has a talking-head video | motion-graphics-pack: motion-broll (object-separation if the subject must be cut out) |
| Final sound (any of the above) | motion-graphics-pack: sound-effects |

## 3. Using all three in one film
Only when the user asks for it or the story needs it; forcing three looks into a 30 s clip makes it worse.
Typical long film: a documentary-style story opening (animated-documentary), then the explanation (explainer-pack),
then the product and call to action (motion-graphics-pack), then one sound pass over the whole master.

Shared rules for a combined film:
- Fix one resolution, 30 fps, one palette, two fonts and one narrator voice before building. These override each
  guide's defaults.
- Write one script and generate the voice first. Its timings are the clock for every segment.
- Render each segment in its own project folder (they pin different Remotion versions and motion-graphics uses
  HTML + Playwright), with identical codec and pixel format, then join with ffmpeg.
- Skip per-segment music. Mix one music bed and run the sound pass once on the joined file.

## 4. Arabic videos
- Kokoro (the free local voice) has no Arabic. Use ElevenLabs (paid, user's own key, set in their terminal) or a
  recording from the user. Ask before spending money.
- The guides' fonts are Latin. Use Cairo, Tajawal or IBM Plex Sans Arabic.
- Set `dir="rtl"` (canvas: `ctx.direction = 'rtl'`). Never split Arabic into letters for animation; animate whole
  words or lines so letters stay joined. Mirror left-to-right layouts and reveals.
- Render one still with Arabic text and check it before building the scenes.

## 5. Check before rendering
Confirm node 18+, ffmpeg and a headless browser work. If the current environment cannot download the browser, fonts
or voice models, say so and hand over the project to run in Claude Code or on the user's machine.
Show the script and style stills for approval, then render, then run the guide's QA steps.
