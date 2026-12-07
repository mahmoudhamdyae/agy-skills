# Antigravity Config, Skills & Plugins (`agy-skills`)

Personal **Antigravity** (`~/.gemini/config`) workspace containing production-grade plugins, skills, global workflows, hooks, and MCP server configuration.

---

## 📁 Repository Structure

| Path | Description |
|---|---|
| `plugins/` | Antigravity plugins (tool integrations, workflows, rules, and agent packs). |
| `skills/` | Active skill entrypoints (standalone skills and symlinks into `plugins/`). |
| `GLOBAL_WORKFLOWS.md` | Global workflow and engineering governance rules. |
| `hooks.json` | Lifecycle hook configuration. |
| `mcp_config.json` | Model Context Protocol (MCP) server definitions. |
| `import_manifest.json` | Imported skill/plugin manifest. |

> Local machine files such as `config.json`, `projects/`, `node_modules/`, and `.migrated` are excluded via `.gitignore`.

---

## 📦 Included Plugins (`plugins/`)

| Plugin | Capabilities & Highlights |
|---|---|
| **`android-cli-plugin`** | Android CLI management, Compose Preview sidecar rendering, and device hub operations. |
| **`canva`** | Canva automation: brand kit compliance checks, bulk asset generation, design critique, and multi-format social media resizing. |
| **`caveman-compression`** | Lossless semantic compression for LLM contexts, prompts, and docs. |
| **`egm`** | Elephant-Goldfish Model submodule (`google/elephant-goldfish-model`) for multi-perspective document and design review. |
| **`figma`** | Advanced Figma integration: 3D transforms, Code Connect mapping, generative plugins, motion export, shader effects, and FigJam/Slides manipulation. |
| **`firebase`** | Comprehensive Firebase tooling: AI Logic (Gemini API), Authentication, Crashlytics, Data Connect (PostgreSQL), Remote Config, and Cloud Functions conversions. |
| **`flutter`** | Full Flutter & Dart suite: unit/widget/integration tests, mock generators, layout error diagnosis, FFI bindings, and `checks` migrations. |
| **`gcalendar`** | Google Calendar scheduling, event management, and meeting coordination. |
| **`gdocs`** | Google Docs creation, document styling, and collaborative authoring. |
| **`gdrive`** | Google Drive file searching, permission sharing, and folder structure automation. |
| **`global-workflows`** | Stack rules and workflows for Flutter Clean Architecture (S-S-W) and Laravel HMVC + Filament, plus Git/code-review skills. |
| **`graphify`** | Codebase knowledge graph indexing and query/path/explain tooling. |
| **`gsheets`** | Google Sheets spreadsheet manipulation, tabular data calculations, and formula automation. |
| **`gslides`** | Google Slides presentation generation, slide layout templating, and deck updates. |
| **`modern-web-guidance-plugin`** | Modern frontend and web development architecture, performance benchmarks, and best practices. |
| **`ponytail`** | Minimalist "smallest complete change" coding, review, and audit mode. |
| **`virtual-company`** | Multi-agent Virtual Company system (`/company`) with specialist roles and quality gates. |

---

## 🛠️ Setup & Installation

Clone directly into `~/.gemini/config` (including the `plugins/egm` submodule):

```bash
git clone --recursive https://github.com/mahmoudhamdyae/agy-skills.git ~/.gemini/config
```

If already cloned without submodules:

```bash
git submodule update --init --recursive
```

---

## 🔗 Related Ecosystem Repositories

- **Workflows & Methodologies:** [`agy-workflows`](https://github.com/mahmoudhamdyae/agy-workflows)
- **Virtual Company Multi-Agent System:** [`agy-company`](https://github.com/mahmoudhamdyae/agy-company)
