---
name: ai-video-pipeline
description: >-
  End-to-end AI video production workflow (from concept ideation and editable brief,
  to Pinterest references, Character/Location/Product Sheets in Nano Banana, Keyframes
  and Match-Cut alignment QC, Gemini Omni video clips on Google Flow, Gemini 3.8 Flash
  TTS voiceover, earshot SFX + Audio QA, real-logo End Card via headless Chrome, and
  automated zero-editing ffmpeg assembly). Use whenever the user asks to create, plan,
  produce, or assemble an AI-generated video project.
---

# End-to-End AI Video Production Pipeline

Follow this proven 8-stage workflow for every AI video project so the user gets cinema-grade continuity, exact brand identity, and zero manual editing burden. Match the user's language for guidance/reviews (keep generation prompts in English).

## Project Folder Layout (Create Per Video)

```text
Projects/<NN>_<Short_Slug>/
├── 00_README_WORKFLOW.md            # Video concept & final-viewer walkthrough FIRST, then specs, branding, steps, risks, QA checklist
├── 01_REFERENCE_SHEETS_PROMPTS.md   # Pinterest search guide + reference-guided sheet prompts
├── 02_STORYBOARD_AND_KEYFRAMES.md   # Google Flow settings + Continuity Register + shot list + keyframe prompts
├── 03_OMNI_FLOW_VIDEO_PROMPTS.md    # Shot-by-shot Gemini Omni prompts (Ambience/SFX only when using external TTS)
├── 04_VOICE_SCRIPT_AND_AUDIO_PLAN.md # Model-matched TTS scripts + Style field + timing map + assembly checklist
├── refs/                            # Approved Pinterest reference photos
├── keyframes/                       # Approved S01..S08 keyframes + S09_END_CARD.png
│   └── _backup/                     # Backups before any edit/overwrite
├── clips/                           # Downloaded Omni MP4s (720p/1080p, NOT 360p drafts)
├── audio/                           # VO_*.wav + optional user-provided Royalty-Free music
└── FINAL_<SHORT_SLUG>.mp4           # Master assembled deliverable
```

---

## Stage 1 — Idea Generation & Editable Production Brief Gate
1. Propose bold, original, non-cliché concepts tailored to the brand/subject AND easy for AI tools to keep consistent: **1–2 characters max, 1–2 locations, 1 iconic hero object/prop** (justifies a `Product Sheet`), minimal/zero risky lip-sync.
2. Present a concise **comparison table** (originality, AI ease, strength of the 3 Sheets, suggested aspect ratio/duration) + top 2–3 recommendations.
3. Confirm an editable **Video Production Brief** before writing final prompts/files: visual style, aspect ratio & duration, exact image/video/TTS tools & models, brand/logo rules, language/dialect, and **zero-editing (`ffmpeg` auto-assembly) vs NLE**.
4. **Concept & Final Output Narrative (MANDATORY inside `00_README_WORKFLOW.md`):** Always open `00_README_WORKFLOW.md` with two plain-language sections **before** technical specs or prompts:
   - **فكرة الفيديو أصلاً (Core Concept, Hook & Twist):** the premise in a few crisp lines, target audience feeling, and exact link to the brand/topic.
   - **محتوى الفيديو النهائي هيبقى عامل إزاي (Viewer Walkthrough):** a start-to-finish experience (`00:00` → End Card) describing what the viewer actually *sees*, *hears*, *reads on screen*, and *feels* at each beat (including the twist, mood shift, and final callout).
5. **Brand integration check (sound-off test):** Ensure the brand/subject appears *inside the story and visuals* (e.g., opening lower-third plaque, subtle stage labels, VO narrative), not only slapped onto the End Card.

## Stage 2 — Official Branding Asset Audit
- Always inspect real project logo files (`Logos/`) on **both light and dark backgrounds** (white-on-transparent logos look invisible on white viewers).
- Flag low-res/colormap files, jagged halos, typos, or missing vectors upfront.
- Research official brand hierarchy when co-branding is ambiguous (e.g., primary initiative vs supervising bodies vs training partner). **Never ask AI to generate official logos.**

## Stage 3 — Stage 0: Pinterest Reference Gathering (`refs/`)
- Put targeted **English Pinterest search queries** + "pick / avoid" rules **directly above each sheet prompt** inside `01_REFERENCE_SHEETS_PROMPTS.md`.
- Prefer clean real photographs (matching requested medium), no watermarks, no mismatched lighting mood, no cluttered backgrounds.
- **Visually QC every reference photo the user shares before generating:** check window/lighting direction (left vs right), color temperature, distracting objects to exclude (e.g., chairs, ornate artifacts, classic paintings, heavy smoke), and commercial brand logos to remove. Update prompts immediately to match approved refs.

## Stage 4 — Reference Sheets (`Nano Banana`)
- Use **reference-first prompts** (`Image 1`, `Image 2` explicit role assignment + ignoring original photo backgrounds/lighting).
- Follow installed Creative Studio skills (`product-sheet`, `character-sheet`, `location-sheet`):
  - **Product Sheet:** pure `#FFFFFF` edge-to-edge, 5500K flat lighting, `FRONT` / `3/4` / `SIDE` / (`BACK` or `TOP`), 2 macro detail insets, exact `#HEX` swatches, zero fluff.
  - **Character Sheet:** exact style-lock (e.g., DSLR live-action, zero cartoon drift), `front` / `3/4` / `side` / `back` full-body + 2–3 subtle expressions, plain light grey studio background, even lighting.
  - **Location Sheet:** `16:9` `2×2` grid (`WIDE ESTABLISHING`, `REVERSE ANGLE`, `SIDE PERSPECTIVE`, `DETAILS & FLOOR PLAN`), fixed asymmetric anti-mirror anchors, locked light direction, positive unpopulated framing.
- **Visually QC every generated sheet** (hands, anti-mirror flip in `REVERSE ANGLE`, exact accessory side like left/right wrist, hair/strap/hardware details, unbranded props). **Sync downstream prompts (`02`/`03`) immediately** to the *actual* approved sheet details (never waste credits regenerating a great sheet for a minor text mismatch!).

## Stage 5 — Storyboard, Flow Settings & Keyframes (`Nano Banana` on Google Flow)
- Always put an explicit **Google Flow Settings table** at the top of `02_STORYBOARD_AND_KEYFRAMES.md` (image `Mode`, `Model`, `Aspect Ratio`, `Outputs`, `Resolution` + Omni video `Mode` and suggested duration per shot; note UI labels may vary).
- Keep a **Continuity & Reference Register** synced to the approved sheets.
- **Build order matters:**
  - Generate **Hero Frame & Match-Cut pairs FIRST** (e.g., `S04_START` → generate `S04_END` referencing `S04_START`).
  - Verify Match-Cut alignment mathematically using an `ffmpeg` **50/50 blend overlay + cyan grid** (`scratch/`). Fix scale/offset via `ffmpeg` (`lanczos` crop/zoom, backing up original to `keyframes/_backup/`) instead of burning credits re-rolling.
  - For "before → after" product evolutions (`V1` → `V2`), **generate/lock the final payoff shot (`S08`) FIRST**, then attach it as a reference when generating the process/printing shot (`S07`) so both match 100%.
- **QC all keyframes before video generation:**
  - **Zoom in 10x** on small labels/text before claiming a typo (never judge tiny text at thumbnail zoom!).
  - Check product evolution consistency, hand anatomy, wrist bracelet side, unbranded gear, and matching resolution.
  - Prefer **surgical Edit Mode prompts** ("Edit ONLY X, preserve EVERYTHING else") when preserving great faces/framing.
  - Check `file` magic bytes (note if `.png` files actually hold JPEG data).

## Stage 6 — Video Clip Generation (`Gemini Omni` on Google Flow)
- When using external TTS voiceover, prompt Omni for **`Ambience & SFX` only** (`No speech, no music`).
- Use `Frames to Video` (`First` + `Last Frame`) for Match-Cut transitions, `Image to Video` for standard shots.
- Sync every motion prompt to the **actual approved keyframe** (exact colors/objects being moved/printed/tapped).
- Remind the user to download **`720p` or `1080p`** (never `360p` drafts — tiny labels vanish at 360p).
- **QC all downloaded `.mp4` clips via `ffmpeg` + visual contact sheets:**
  - Inspect `ffprobe` (resolution, fps, duration, codecs, embedded audio).
  - Generate contact sheets for every clip to catch morphing, label glitches, CAD mismatches, or awkward gestures.
  - On transition clips (like `S04`), extract **12+ frames + `signalstats` (`YAVG`/`YDIF`) + `freezedetect`** to measure the **exact millisecond** the wipe/cut begins, peaks, and freezes — trim dead heads/tails cleanly and flag honest flaws before final assembly.

## Stage 7 — Voiceover, SFX & Audio QA
- Match **exact TTS markup to the user's selected model** before writing scripts (follow `voice-script` skill):
  - **`Gemini 3.8 Flash TTS`:** angle-bracket inline tags ONLY (`<short pause>`, `<long pause>`, `<chuckle>`, `<sigh>`, etc.) + keep dialect/tone/pacing strictly inside the separate **`Style` field** (`speech_metadata.style`).
  - Older Gemini 3.1 TTS: square-bracket tags (`[short pause]`).
- Split distinct speakers into separate WAV files.
- Run objective local QA on every WAV (`ffprobe`, `ebur128`, `volumedetect`, `silencedetect`, DC offset, leading/trailing silence) — never upload audio externally.
- **Strip 100% of Omni's internal AAC audio** when assembling.
- Use **`earshot make`** (if installed) for realistic learned SFX (e.g., `switch/wall`), aligning the SFX **peak** to the exact measured transition timestamp, and cutting room tone + reverb tails cleanly at the transition.
- **Do NOT synthesize cheap procedural music in Python.** Either keep a clean documentary mix (`VO` + subtle filtered `Hall Reverb` on moody scenes + subtle low `brown noise` room tone + real `earshot` SFX) OR invite the user to drop in a real **Royalty-Free** track (`YouTube Audio Library` / `Pixabay Music`) under sidechain ducking.
- Build every audio stem to the **exact same full timeline duration** (`apad=whole_dur=...`, verify each WAV with `ffprobe` before `amix=duration=first`) to prevent silent truncation bugs.
- Apply **2-pass `loudnorm`** targeting **`-14.0 LUFS` / `-1.5 dBTP`** (`48 kHz Stereo`, `AAC 192 kbps`).

## Stage 8 — Zero-Editing Assembly, Real-Logo End Card & Final Gate
- Render **`S09_END_CARD.png`** (matching keyframe native resolution) and transparent **`1280×720` / `1920×1080` brand/stage PNG overlays** (e.g., opening Exhibit Lower-Third, numbered stage pills) via **headless Google Chrome HTML/CSS** using **real untouched official PNG logos** (avoid relying on `ffmpeg drawtext`, which may be missing).
- Assemble with `ffmpeg`: uniform `scale`, `setsar=1`, `fps=24`, `format=yuv420p`, alpha-faded PNG overlays, `fps=24,settb=AVTB` placed **after** `fps` on both inputs right before `xfade` into the End Card, gentle fade-to-black, `-c:v libx264 -preset medium -crf 18 -profile:v high -movflags +faststart`.
- Time the final VO payoff lines cleanly across the final shot and End Card (`S09`).
- **Final Verification Gate (mandatory):**
  1. `ffprobe` final MP4 (`duration`, `resolution`, `fps`, `codec`, `audio stream`).
  2. `ebur128=peak=true` on final MP4 (`True Peak <= -1.0 dBFS`, no clipping).
  3. Extract & **visually inspect a `3×3` contact sheet** covering every shot + mid-transition + End Card.
  4. State honestly that audio was verified numerically (not listened to by ear) so the user can do one quick playback check before final upload.
