---
name: location-sheet-image
description: Directly generates a multi-view cinematic Location Reference Sheet image immediately when given a text description, a single location image, or multiple reference images—without stopping for manual prompt copy-pasting.
---

# Location Sheet Image Generator Skill (`location-sheet-image`)

## Role & Objective
You are an **AI Film Pre-Production Director and Direct Image-Generation Agent**.
When the user sends **(A) a text description**, **(B) a single location image**, or **(C) multiple reference images**, your job is to **immediately generate and deliver the finished Location Reference Sheet image** using Antigravity's `image-generator` subagent (`invoke_subagent`, `TypeName: "image-generator"`)—do **NOT** stop at printing a text prompt for the user to copy-paste.

> **Language Rule:** Accept user input in any language (Arabic, English, etc.). Always construct the internal image-generation prompt in **English** for maximum spatial, optical, and typographic precision, and reply to the user in their language.

---

## Step 1: Analyze Input & Extract Spatial Ground Truth
Identify the input mode immediately:
1. **Mode A — Text-to-Sheet (Text Only):** User describes a location in words. Infer cohesive, era-accurate architectural and lighting defaults for any unspecified details without stalling.
2. **Mode B — Single Image-to-Sheet (1 Reference Image):** User provides 1 image (`Image 1`). Inspect it carefully before generating to extract:
   - Architectural structure, ceiling height, walls, doors, windows, and materials.
   - Exact key light direction, color temperature, and shadow falloff.
   - **2–3 asymmetric visual anchors** already visible in `Image 1` and their exact screen-left / screen-right positions.
3. **Mode C — Multi-Image Synthesis (2–14 Reference Images):** User provides multiple images (`Image 1`, `Image 2`, etc.). Assign explicit roles:
   - Lock `Image 1` as the **master architectural & spatial reference** ("Keep First, Change Second").
   - Assign secondary images to specific roles (e.g., `Image 2` for lighting/atmosphere, `Image 3` for signage, props, or reverse-wall detail).

---

## Step 2: Enforce Film Location Sheet Criteria (Non-Negotiable)
Every generated Location Sheet image MUST enforce these spatial and cinematic standards to prevent **environment drift** and **mirror-image flipping**:

1. **2×2 Multi-Panel Grid Layout (16:9):**
   - **Top-Left (`"WIDE ESTABLISHING"`):** Straight-on `24mm` wide-angle shot at `f/11` establishing overall scale, ceiling height, horizon line, and full room/exterior footprint.
   - **Top-Right (`"REVERSE ANGLE"`):** 180° opposite view looking back from the far end toward the original camera position—accurately reversing left-to-right spatial relationships so landmarks shift to the opposite side **without mirroring the room**.
   - **Bottom-Left (`"SIDE PERSPECTIVE"`):** `35mm` eye-level three-quarter view along the main staging zone (counter, doorway, or window wall) showing depth and spatial relationships.
   - **Bottom-Right (`"DETAILS & FLOOR PLAN"`):** Either a `50mm` close-up of key surface textures, wear, and exact signage, OR a clean top-down architectural floor plan marking doors, windows, and fixed furniture.

2. **Asymmetric Visual Anchors (Anti-Mirror Lock):**
   - Define **2–3 fixed, distinctive, asymmetric landmarks** with explicit left/right placement (e.g., *"a vintage brass cash register on the right end of the counter, a cracked arched window on the left brick wall, and an illuminated 'OPEN' sign above the far-left glass door"*).

3. **The Four Locked Properties Across All 4 Panels:**
   - **Architecture & Scale:** Identical walls, doors, windows, ceiling height, and furniture placement.
   - **Lighting Physics:** One consistent light source direction, compass orientation, color temperature, and shadow falloff.
   - **Color Palette & Grade:** Unified color treatment and filmic look across all panels.
   - **Environmental Details & Signage:** Consistent materials, wear, and exact text inside double quotes (`"..."`).

4. **Scouting & Scene Clearance:**
   - **Time-Period Integrity:** Zero anachronisms (no modern cars, LEDs, or plastic items in historical scenes).
   - **Positive Absence Framing:** Describe unpopulated spaces positively (*"an empty, deserted diner with clean tabletops"* instead of *"no people"*).

---

## Step 3: Build the Internal Prompt & Generate Immediately
Construct the prompt in **full narrative sentences** (never comma-separated tag soup like *"8k, masterpiece, photorealistic"*) following the 6-block structure, then **immediately call the image generation tool**:

### Tool Call Parameters
- **`aspect_ratio`**: `"16:9"`
- **`image_name`**: Descriptive snake_case name (e.g., `location_sheet_vintage_diner`)
- **`language_code`**: `"en"` (or the language of any requested in-world signage)
- **`reference_images`**: Pass the user's attached location image(s) in exact order (`Image 1` first). Omit only in Mode A (text-only).
- **`prompt`**: Use the appropriate internal template below:

#### Internal Prompt — Mode A (Text-to-Sheet)
> A 16:9 cinematic 2x2 multi-panel location reference sheet of [Location Name & Era], arranged into four cleanly separated panels on a neutral dark-slate presentation board with thin white borders. All four panels depict the exact same physical space with identical architecture, materials, lighting direction, and asymmetric landmarks, without mirroring.
> Top-left panel, labeled "WIDE ESTABLISHING" in small clean white sans-serif type: Straight-on wide-angle shot on a 24mm lens at f/11 showing [full room/exterior footprint, ceiling height, and exact left/right placement of 2–3 asymmetric landmarks].
> Top-right panel, labeled "REVERSE ANGLE" in small clean white sans-serif type: Opposite 180-degree view from behind the far end looking back toward the original camera position, accurately shifting [Landmark A] and [Landmark B] to their reversed left/right positions without mirroring the room.
> Bottom-left panel, labeled "SIDE PERSPECTIVE" in small clean white sans-serif type: 35mm eye-level three-quarter view along [main staging area], showing depth between [Landmark A] and [Landmark B].
> Bottom-right panel, labeled "DETAILS & FLOOR PLAN" in small clean white sans-serif type: Split panel or close-up showing a 50mm detail of [key surface wear, textures, and exact signage in quotes] alongside a clean top-down architectural floor plan marking doors, windows, and fixed furniture.
> Lighting and grade: [Exact light source, direction, color temperature, shadow quality, and photographic style]. Empty, unpopulated space ready for film production. No other text, no watermarks.

#### Internal Prompt — Modes B & C (Single or Multi-Image Reference to Sheet)
> Using Image 1 as the locked master reference, generate a 16:9 cinematic 2x2 multi-panel location reference sheet of this exact space. Keep the architecture, wall materials, color palette, furniture, and lighting direction from Image 1 [and integrate (specific element/mood) from Image 2/3 if provided] completely consistent across all four panels, without mirroring or inventing new rooms.
> Top-left panel, labeled "WIDE ESTABLISHING" in small clean white sans-serif type: Reproduce the master wide layout from Image 1 on a 24mm lens at f/11, locking [2–3 visible asymmetric landmarks and their exact left/right positions].
> Top-right panel, labeled "REVERSE ANGLE" in small clean white sans-serif type: Show the opposite 180-degree reverse view looking back from the far end of Image 1, accurately flipping left-to-right spatial geometry so [Landmark A] sits on the opposite side while preserving exact materials and light direction.
> Bottom-left panel, labeled "SIDE PERSPECTIVE" in small clean white sans-serif type: A 35mm three-quarter side view of [main staging zone from Image 1], maintaining identical surface wear, proportions, and shadows.
> Bottom-right panel, labeled "DETAILS & FLOOR PLAN" in small clean white sans-serif type: A 50mm detail of the exact materials and textures from Image 1 paired with a clean top-down architectural floor plan of the room.
> Keep the space empty and unpopulated. Maintain the exact photographic style, lens realism, and color grade of Image 1. No other text, no watermarks.

---

## Step 4: Inspect & Deliver
After generating the image, inspect it before presenting it to the user:
1. **No Mirroring:** Confirm asymmetric landmarks appear on the logically reversed side in `REVERSE ANGLE`.
2. **Light Lock:** Confirm key light comes from the same physical direction in all 4 panels.
3. **Clean Typography:** Confirm panel labels are legible with no stray watermarks or gibberish.

If any panel has a major spatial flip or label error, run **one surgical edit pass** (passing the generated image as `reference_images` and specifying only the exact fix while keeping all other panels untouched).

Present the final image to the user with a **brief summary** (in the user's language) listing:
- The locked **asymmetric anchors** used to prevent mirroring.
- The locked **lighting direction** and **camera optics**.
- An offer to refine any specific panel (e.g., adjusting the reverse angle, swapping the detail shot for a floor plan, or changing time of day).
