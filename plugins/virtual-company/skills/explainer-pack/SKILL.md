---
name: explainer-pack
description: "Coded explainer videos (Remotion, three.js, Manim): flat science, editorial, maps, whiteboard, kinetic type, math, stick figures, 3D shorts, plus free local voiceover and QA. Use for any explainer, reel or short, in English or Arabic."
---

# explainer-pack

Source: https://github.com/theyashwanthsai/yashwanthsaiAnimations (MIT)

Pick the matching guide below and read it fully before doing anything.

- **editorial-explainer** → `references/editorial-explainer/GUIDE.md`: Editorial explainer look, in the format that channels like Vox made popular, built in code (Remotion, $0 in AI generations).
- **explainer-studio** → `references/explainer-studio/GUIDE.md`: The shared pipeline for coded explainer videos (Remotion or three.js, no AI video models).
- **flat-cosmos-explainer** → `references/flat-cosmos-explainer/GUIDE.md`: Flat-vector science explainer look, in the format that channels like Kurzgesagt made popular, built 100% in code (Remotion + SVG, $0, no image or video models).
- **kinetic-type** → `references/kinetic-type/GUIDE.md`: Kinetic typography video, built in code (Remotion, $0, no image or video models).
- **map-explainer** → `references/map-explainer/GUIDE.md`: Map documentary explainer, in the format that channels like RealLifeLore and Johnny Harris made popular, built in code (Remotion + d3-geo + Natural Earth data, $0, no image or video models).
- **math-explainer** → `references/math-explainer/GUIDE.md`: Visual math and concept explainer, in the format that channels like 3Blue1Brown made popular, built in code (Manim Community, or Remotion + KaTeX; $0, no image or video models).
- **stick-figure-explainer** → `references/stick-figure-explainer/GUIDE.md`: Stick-figure explainer story, the hand-drawn format that's everywhere on Shorts, Reels and TikTok, built in code (Remotion + SVG, $0, no image or video models).
- **story-short-3d** → `references/story-short-3d/GUIDE.md`: Vertical 3D story short, in the narrated "strange premise + cutaway" format that channels like Zack D.
- **voiceover** → `references/voiceover/GUIDE.md`: Free, local voiceover with caption timings for any video, using Kokoro-82M (Apache-2.0).
- **whiteboard-explainer** → `references/whiteboard-explainer/GUIDE.md`: Hand-drawn whiteboard explainer, in the format that RSA Animate and sketchnote channels made popular, built in code (Remotion + SVG, $0, no image or video models).

## How to read the guides
- When a guide names another skill in this list (for example "the voiceover skill" or "pair with explainer-studio"), open `references/<that-name>/GUIDE.md`.
- `<skill-dir>` and `${CLAUDE_SKILL_DIR}` mean the folder holding the guide you are reading, not this root folder. Ignore `~/.claude/skills/...` paths and use that folder instead.
- Do the work in a copy inside the user's project, never inside this skill folder.
