---
name: figma-cli
description: >-
  Read, inspect, build, and edit designs directly in the open Figma Desktop file
  using the `figma-cli` terminal command (local connection, no API key). Use
  whenever the user asks to read/inspect an open Figma design, implement a
  screen/component from Figma in their frontend/mobile project, or create/edit
  Figma frames, components, design tokens, or run accessibility audits. Triggers
  on "use figma-cli", "implement screen from Figma", "read open Figma file",
  "check Figma design", "build/make X in Figma", "export design system".
---

# Using figma-cli

`figma-cli` controls **Figma Desktop** directly over a local connection (no API key required) and runs from any working directory.

## 1. Connect (once per session)
- `figma-cli connect` — Yolo (default): patches Figma Desktop once, fully automatic.
- `figma-cli connect --browser` — Browser mode: drives Figma in Chromium without modifying the desktop app.
- `figma-cli connect --safe` — Safe mode: uses the official FigCli development plugin (`Plugins → Development → FigCli`).

## 2. Reading & Inspecting Open Designs (for Frontend / UI Implementation)
When the user asks to implement a screen or component from the currently open Figma file:
1. **List pages / find target frame** in one `eval` call:
   ```bash
   figma-cli eval 'await figma.loadAllPagesAsync(); return figma.root.children.map(p => ({ id: p.id, name: p.name }));'
   ```
   Or locate a specific frame/screen by name and inspect its structure with `$describe`:
   ```bash
   figma-cli eval 'await figma.loadAllPagesAsync(); const nodes = figma.root.findAllWithCriteria({ types: ["FRAME", "COMPONENT", "COMPONENT_SET"] }).filter(n => /home/i.test(n.name)); return nodes.slice(0, 10).map(n => ({ id: n.id, name: n.name, w: n.width, h: n.height, page: n.parent?.name }));'
   ```
2. **Inspect subtree layout, typography, colors, spacing & tokens**:
   ```bash
   figma-cli eval 'const n = await figma.getNodeByIdAsync("<NODE_ID>"); return $describe(n);'
   ```
   - Read exact styles/fills/strokes/layout/text/boundVariables via `eval` when implementing pixel-accurate UI.
   - Export the file's design tokens/system if needed: `figma-cli extract` (writes `DESIGN.md` in current directory).
3. **Visual verification**:
   - Capture a sharp screenshot of any node to inspect visually with `read_file`:
     ```bash
     figma-cli verify "<NODE_ID>" --scale 2 --measure
     ```

## 3. Writing & Editing in Figma
1. **Create frames with `render` / `render-batch`** (smart positioning; never use `eval` to create visual nodes).
2. **"N buttons/cards" = N separate top-level nodes**, using `render-batch '[...]'` or `shadcn add <c> --count N`.
3. **Never delete existing user nodes.**
4. **Verify after creating**: `figma-cli verify "<id>" --measure`.
5. **Bind design tokens** with `var:name` (e.g. `bg="var:primary"`, `color="var:on-primary"`).

### JSX Cheatsheet (`render`)
- Layout: `flex="row|col" gap={16} p={24} px py pt pr pb pl justify="center|between" items="center"`
- Size: `w={320} h={200} w="fill" w="hug" w="60%"`
- Look: `bg="#fff" stroke="#000" strokeWidth={2} rounded={12} shadow="..." opacity={0.8}`
- Text: `<Text size={14} weight="semibold" color="#000" lineHeight={20} truncate maxLines={2} w="fill">`
- Icons: `<Icon name="lucide:home" size={20} color="var:primary" />`

## 4. Handy Commands
```bash
figma-cli eval '<code>'                 # Run Figma Plugin API JS in the open file
figma-cli verify "<id>" --scale 2        # Save sharp PNG screenshot + dimensions
figma-cli extract                        # Export open file design system -> DESIGN.md
figma-cli spec <Component>               # Authoritative variant axes + sample size
figma-cli a11y audit                     # Contrast / touch / text checks
figma-cli render '<Frame>...</Frame>'    # Create frame
figma-cli render-batch '[...]' --direction row
```
