---
name: portfolio-project
description: >-
  Generate a portfolio-ready Markdown project section matching the exact
  visual card structure (centered app icon, title, tagline, shields.io badges,
  challenge/solution, emoji feature bullets, store badges, website/social icons,
  and divider) for any project. Inspects the codebase first and asks the user
  for any missing external details such as store links, app icon URL, role, or
  download metrics. Use when the user asks to "create portfolio md",
  "document project for github profile", "portfolio-project", or "generate
  project card".
---

# Portfolio Project Generator

Generate a clean, GitHub-profile-ready `.md` section for the current project that matches the exact card structure used in your GitHub profile `README.md`.

## Core Rule: Never Assume Missing Details

- **Inspect the codebase first** to extract everything that is factually present in code and config files.
- **Never invent or guess** App Store / Google Play URLs, app icon URLs, download counts, company names, user roles, or website/social links.
- **Ask the user** for any missing external details before writing the output file.

---

## Step 1: Inspect the Codebase

Read only what is needed to understand the project:

1. **Metadata & Platform Files**:
   - Flutter: `pubspec.yaml`, `android/app/build.gradle` (or `.kts`) for `applicationId`, `ios/Runner/Info.plist` or `project.pbxproj` for `PRODUCT_BUNDLE_IDENTIFIER` and display name.
   - Web / Node: `package.json`.
   - Native Android / iOS / KMP: `build.gradle`, `AndroidManifest.xml`, `Info.plist`.
   - Existing `README.md` or `docs/` if present.
2. **Features & Architecture**:
   - Scan top-level feature directories (e.g., `lib/features/`, `Modules/`, `src/features/`) to identify 3–5 concrete user-facing capabilities.
   - Check localization files (`l10n/`, `assets/translations/`, `lang/`) to see supported languages.
   - Check integrations (payment gateways, maps, push notifications, AI, real-time chat/video) from dependencies.

---

## Step 2: Identify Gaps & Ask the User

Before generating the Markdown file, check which of the following are missing or unconfirmed, and ask the user concisely in a single message:

1. **Store & Web Links** (only include badges/links that actually exist):
   - Google Play URL (note: if you found `applicationId`, you can ask the user to confirm `https://play.google.com/store/apps/details?id=<id>`).
   - Apple App Store URL.
   - Website / Landing page / GitHub repo URL (if applicable).
   - Social links (Instagram, Facebook, LinkedIn — optional).
2. **App Icon URL**:
   - Direct image URL (e.g., App Store `mzstatic.com` artwork URL, Google Play `lh3.googleusercontent.com` URL, or a raw GitHub asset URL).
3. **Role & Company** (optional):
   - e.g. `Mobile Engineer · CompanyName` or `Lead Flutter Developer · Freelance`.
4. **Badges**:
   - Domain / Category (e.g., `E-commerce`, `FinTech`, `Health`, `SaaS`, `Education`).
   - Country / Market (e.g., `Egypt`, `Saudi Arabia`, `Egypt · GCC`, or omit if global).
   - Impact / Downloads badge (only if the user has a real metric, e.g., `50K+ downloads`, `100K+ downloads`).
5. **Challenge & Ownership** (optional):
   - Whether to include `**The challenge:** ...` and `**What I did:** ...` (and any context the codebase doesn't show, such as "rebuilt legacy app from scratch").
6. **Output File Path**:
   - Default to `PORTFOLIO.md` in the project root (so the project's own `README.md` is never overwritten), unless the user specifies another path.

If the user says "skip" for optional fields (like challenge, social links, or download badge), omit those blocks cleanly rather than leaving placeholders.

---

## Step 3: Generate Using the Exact Template

Use this exact HTML/Markdown structure so every project card looks identical on your GitHub profile:

```markdown
<!-- ──────────────── {Project Name} ──────────────── -->

<p align="center">
  <a href="{PRIMARY_URL}"><img src="{ICON_URL}" width="96" height="96" alt="{Project Name} app icon" /></a>
</p>

<h3 align="center">{Project Name}</h3>

<p align="center">
  {One-line description of what the app/project does}<br />
  <sub><b>{Role}</b> &nbsp;·&nbsp; {Company}</sub>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/{Domain_Escaped}-374151?style=flat-square" alt="{Domain}" />
  <img src="https://img.shields.io/badge/{Market_Escaped}-374151?style=flat-square" alt="{Market}" />
  <img src="https://img.shields.io/badge/{Metric_Escaped}-1F883D?style=flat-square" alt="{Metric}" />
</p>

**The challenge:** {1–2 sentences describing the problem or technical constraint.}

**What I did:** {1–2 sentences describing your ownership, architecture, and delivery.}

- {emoji} **{Feature 1}:** {Concise, user-focused description.}
- {emoji} **{Feature 2}:** {Concise, user-focused description.}
- {emoji} **{Feature 3}:** {Concise, user-focused description.}
- {emoji} **{Feature 4}:** {Concise, user-focused description.}

<p align="center">
  <a href="{GOOGLE_PLAY_URL}"><img src="https://upload.wikimedia.org/wikipedia/commons/thumb/7/78/Google_Play_Store_badge_EN.svg/330px-Google_Play_Store_badge_EN.svg.png" width="149" alt="Get it on Google Play" /></a>&nbsp;
  <a href="{APP_STORE_URL}"><img src="https://developer.apple.com/assets/elements/badges/download-on-the-app-store.svg" width="132" alt="Download on the App Store" /></a>
</p>

<p align="center">
  <a href="{WEBSITE_URL}"><img src="https://img.icons8.com/fluency/96/domain.png" width="30" height="30" alt="Website" /></a>&nbsp;&nbsp;
  <a href="{INSTAGRAM_URL}"><img src="https://img.icons8.com/fluency/96/instagram-new.png" width="30" height="30" alt="Instagram" /></a>&nbsp;&nbsp;
  <a href="{FACEBOOK_URL}"><img src="https://img.icons8.com/fluency/96/facebook-new.png" width="30" height="30" alt="Facebook" /></a>&nbsp;&nbsp;
  <a href="{LINKEDIN_URL}"><img src="https://img.icons8.com/fluency/96/linkedin.png" width="30" height="30" alt="LinkedIn" /></a>
</p>

<p align="center"><img src="https://user-images.githubusercontent.com/73097560/115834477-dbab4500-a447-11eb-908a-139a6edaec5c.gif" width="100%" alt="" /></p>
```

### Formatting & Escaping Rules
- **Shields.io URL encoding**:
  - Spaces → `_`
  - Hyphens `-` → `--` (e.g., `E-commerce` → `E--commerce`)
  - Plus `+` → `%2B` (e.g., `50K+` → `50K%2B`)
  - Middle dot `·` → `_%C2%B7_`
  - Neutral tags use color `374151`; download/impact milestones use `1F883D`.
- **App Icon**:
  - If `PRIMARY_URL` is available (App Store, Google Play, or Website), wrap the `<img>` in `<a href="...">`. Otherwise, render `<img ... />` directly.
  - If no icon URL exists, omit the icon block rather than using a broken image.
- **Role / Company line**:
  - If omitted, keep `<p align="center">{One-line description}</p>` without `<br />` or `<sub>`.
- **Store Badges**:
  - Render only the stores where the app is actually published. If neither store applies (e.g., open-source library or web app), omit this block.
- **Website / Social Icons**:
  - Render only the links provided. If none, omit this block.
  - Note: `icons8.com/fluency/96/threads.png` returns 404; use `https://img.icons8.com/ios-filled/96/737373/threads.png` for Threads.
- **Downloads Badge**:
  - Only include the green downloads badge (`1F883D`) for notable milestones (`10K+`, `50K+`, `100K+`, `1M+`). Omit small numbers like `1K+`.
- **Copy & Conciseness Rules (CRITICAL — Match Marwan's Style)**:
  - Write for **product owners, clients, and recruiters**, NOT as a technical dependency list.
  - **Never** mention package/library names (`flutter_bloc`, `get_it`, `dio`, `dartz`, `LiveKit`, `Firebase Remote Config`, etc.) in the project card.
  - **Tagline**: 1 short punchy line (8–14 words max).
  - **`**The challenge:**` and `**What I did:**` are OPTIONAL**: Omit them by default unless there is a clear product story (e.g., rebuilding a legacy app or leading a team end-to-end). When included, each must be **1 short plain-English sentence** (~15–20 words max).
  - **Feature bullets**: Strictly **3–4 bullets**, each **1 short sentence (8–15 words max)** describing user-facing value (e.g., `- 🎥 **Live classes:** interactive video classrooms, teacher schedules and lesson booking.`).

---

## Step 4: Save & Verify

1. Write the generated Markdown to `PORTFOLIO.md` (or the user's chosen path).
2. Verify:
   - No leftover `{PLACEHOLDER}` tokens.
   - All URLs match what was confirmed by the user or found in the repo.
   - HTML tags (`<p>`, `<a>`, `<img>`, `<sub>`, `<h3>`) are properly closed.
3. Tell the user the file is ready to copy-paste directly under `## Projects` in their GitHub profile `README.md`.
