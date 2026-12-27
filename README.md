# Gemini Skills

A curated collection of **10 production-ready `SKILL.md` files** built for the native **Gemini Skills** system. Upload them into the Gemini app once, invoke them inline with `@`, and chain multiple skills together inside the same conversation.

> **Trigger Note:** Gemini updated skill triggers from `/` to `@`. All skills in this repository are invoked using **`@skill-name`** inside the Gemini app. *(Pack 01 `SKILL.md` files were originally authored with `/skill-name` syntax in their internal examples — both describe the same skill behavior when invoked via `@`.)*

---

## Table of Contents

- [Included Skills](#included-skills)
  - [Pack 01 — Core Productivity & Utility](#pack-01--core-productivity--utility)
  - [Pack 02 — Visual, Data & UI Workflows](#pack-02--visual-data--ui-workflows)
- [Detailed Skill Reference](#detailed-skill-reference)
  - [Pack 01 Details](#pack-01-details)
  - [Pack 02 Details](#pack-02-details)
- [Chaining Skills in One Chat](#chaining-skills-in-one-chat)
- [Repository Structure](#repository-structure)
- [How to Install](#how-to-install)
- [Tips for Best Results](#tips-for-best-results)
- [License](#license)

---

## Included Skills

### Pack 01 — Core Productivity & Utility

| Command | Name | What It Does | Best Input |
| :--- | :--- | :--- | :--- |
| **`@enhance`** | Prompt Intent Enhancer | Infers the true intent behind vague, brief, or incomplete prompts and directly executes the full task at an expert level. | Short, rough, or half-formed requests |
| **`@explain`** | Universal Mental Model Explainer | Translates complex concepts, legal clauses, finance terms, or technical systems into intuitive explanations across 6 modes. | Terms, contracts, code concepts, or dense text |
| **`@latest`** | Real-Time Fact Engine | Performs live web retrieval across any domain (news, tech, finance, sports, law) with date-anchored facts and sources. | Current events, releases, prices, or live updates |
| **`@rewrite`** | Dynamic Tone & Persona Rewriter | Transforms drafts and copy into 14+ target voices (workplace, social media, education, creative) while keeping core facts intact. | Emails, threads, posts, or rough drafts |
| **`@summarizer`** | Universal Content Summarizer | Condenses docs, articles, GitHub repos, changelogs, legal terms, or prior chat context into a structured 3-pillar executive brief. | URLs, release notes, long text, or prior research |

### Pack 02 — Visual, Data & UI Workflows

| Command | Name | What It Does | Best Input |
| :--- | :--- | :--- | :--- |
| **`@reverse`** | Image-to-Prompt Reverse Engineer | Reverse-engineers any reference image into a copyable, self-contained **Nano Banana 3** reconstruction prompt (80–180 words). | Any photo, render, logo, poster, or graphic |
| **`@compare`** | Decision Comparison Engine | Evaluates 2+ options against your budget, use case, and hard requirements, outputting a verdict, spec table, and flip condition. | Product screenshots, spec sheets, docs, or URLs |
| **`@slides`** | Presentation Deck Builder | Turns notes, documents, articles, or chat context into a coherent multi-slide presentation (native deck, HTML deck, or structured slides). | PDFs, notes, reports, or prior chat context |
| **`@json`** | Machine-Readable JSON Tool | Extracts, converts, repairs, validates, formats, minifies, or generates fictional JSON from prose, tables, CSV/XML/YAML, or screenshots. | Screenshots, raw text, tables, or malformed JSON |
| **`@cloneui`** | UI Screenshot Reconstructor | Recreates an interface screenshot as a responsive, interactive single-file HTML/CSS/JS frontend prototype (ideal in Gemini Canvas). | UI, dashboard, or storefront screenshots |

---

## Detailed Skill Reference

### Pack 01 Details

#### `@enhance` — Prompt Intent Enhancer & Direct Executor
- **Purpose:** Skips "here's a better prompt" advice and immediately delivers the complete, expert-level result for what you actually meant.
- **Output Format:**
  1. `*Inferred Goal: [Concise statement of the inferred objective]*`
  2. The full, polished deliverable.
- **Example:** `@enhance landing page hero copy for an AI note-taking app`

#### `@explain` — Universal Mental Model & Conceptual Explainer
- **Syntax:** `@explain [mode] {topic, term, clause, or text}`
- **Default Output (no mode):** 3-Part Architecture — **Physical Analogy** → **Plain-English Mechanics** → **Why It Matters to You**.
- **Supported Modes:**
  - `[eli5]` — Zero background knowledge assumed; simplest possible terms.
  - `[analogy]` — One vivid, memorable real-world metaphor.
  - `[legal]` — Demystifies contracts and policies; highlights rights, obligations, and red flags.
  - `[finance]` — Translates economics, taxes, investing, and financial instruments into plain numbers.
  - `[first-principles]` — Deconstructs to core logic and foundational components.
  - `[executive]` — High-level brief: what it is, practical impact, and trade-offs.
- **Example:** `@explain [legal] {paste indemnity clause}`

#### `@latest` — Universal Real-Time Fact & Intelligence Engine
- **Purpose:** Bypasses static knowledge cutoffs by mandating live web retrieval, anchoring results to today's date, and citing primary sources.
- **Coverage:** Breaking news, markets/crypto/earnings, software & AI model releases, sports scores, policies, and legal changes.
- **Output Layout:**
  - **Current Status (as of today)**
  - **Key Details & Verified Facts**
  - **Verified Sources**
- **Example:** `@latest Gemini API latest model releases and pricing`

#### `@rewrite` — Dynamic Tone & Persona Rewriter
- **Syntax:** `@rewrite [style] {text}` *(defaults to crisp, professional, and concise if omitted)*
- **Output Format:** Returns **only** the rewritten text inside a clean blockquote with zero preamble.
- **Supported Styles:**
  - **Workplace & Business:** `[executive]`, `[diplomatic]`, `[cold-email]`, `[assertive]`
  - **Social Media & Digital:** `[x-thread]`, `[linkedin]`, `[casual-reddit]`, `[viral-hook]`
  - **Education & Simplification:** `[eli5]`, `[bullet-brief]`, `[academic]`
  - **Creative & Copywriting:** `[persuasive]`, `[storyteller]`, `[witty]`
- **Example:** `@rewrite [diplomatic] Tell the client we can't ship Friday because their assets are late.`

#### `@summarizer` — Universal Content & Documentation Summarizer
- **Syntax:** `@summarizer {url_or_pasted_text}` *(or invoke with no arguments to digest prior chat output)*
- **Output Schema:**
  - **Core Takeaway** — Single bold sentence capturing the thesis or highlight.
  - **Structural Breakdown** — Context / Problem, Key Details / What Changed, and Impact & Practical Value.
  - **Action Items & Code / Syntax** — Commands, checklists, or snippets extracted directly from the source.

---

### Pack 02 Details

#### `@reverse` — Image-to-Prompt Reverse Engineer
- **Purpose:** Analyzes an attached or earlier image and produces a self-contained plain-text reconstruction prompt (typically 80–180 words) optimized for **Nano Banana 3**.
- **What It Captures:** Medium, dominant subject, estimated aspect ratio/orientation, frame mapping with fractional placement, lighting direction & shadow shape, material finishes, dominant colors, medium-specific cues (lens/depth for photos, line/shading for illustrations, primitives for logos, exact legible copy for posters), and targeted exclusions.
- **Extra Capabilities:**
  - Supports **multiple images** (one prompt per image or blended roles for composition, subject, and style).
  - Supports **style-only transfer** using a `[SUBJECT]` placeholder.
  - Supports **targeted edits** over a source image or **iterative fixes** when given a failed recreation.

#### `@compare` — Decision Comparison Engine
- **Purpose:** Compares 2+ options from text, screenshots, links, or documents to make a specific decision — separating hard requirements from preferences and normalizing billing periods/units (e.g., upfront annual vs. monthly cost over your actual time horizon).
- **Output Structure:**
  - One-sentence recommended option and decisive reason (or conditional pick / tie / "neither").
  - Compact table with criteria as rows, options as columns, and units in labels (3–6 most decisive differences).
  - Main sacrifice, flip condition, and any missing fact to verify before buying/committing.
- **Follow-Up Ready:** Reuses gathered evidence when you change budget or priorities.

#### `@slides` — Presentation Deck Builder
- **Purpose:** Converts notes, articles, documents, or an idea into a complete, coherent presentation with takeaway-driven headlines and audience-specific sequencing (decision, lesson, or pitch).
- **Delivery Modes:**
  - Native slide deck (when supported by the chat environment).
  - Slide-capable Canvas or self-contained responsive HTML deck (with keyboard navigation, slide counter, and print-per-slide layout).
  - Complete numbered text slides with headline, finished copy, visual direction, and source labels when only text is available.
- **Defaults:** 16:9 layout, ~6 slides (fewer for thin material — no filler), ~36 pt headings / 24 pt body hierarchy, optional speaker notes.

#### `@json` — Machine-Readable JSON Tool
- **Purpose:** Strictly outputs clean, valid JSON in a single fenced `json` block (or bare JSON when requesting `raw` or `minify`).
- **Supported Modes:**
  - `convert` *(default)* — Prose, screenshots, CSV, Markdown tables, XML, or YAML → JSON (preserves order, IDs/leading zeros as strings, numbers, booleans, `null`).
  - `repair` — Fixes unquoted keys, trailing commas, missing separators, and bad escapes without silently dropping duplicate keys.
  - `pretty` / `minify` — Whitespace-only formatting (2-space indent for `pretty`).
  - `validate` — Reports syntax and schema compliance separately with first actionable error.
  - `sample` — Generates fictional records (default 3) using `example.com` emails matching a requested shape.
- **Schema-Aware:** Explicit schemas always take precedence over inferred conventions.

#### `@cloneui` — UI Screenshot Reconstructor
- **Purpose:** Rebuilds an uploaded UI screenshot into a responsive, interactive frontend prototype with semantic HTML, CSS variables, responsive grid/flex layouts, inline SVG icons, and vanilla JavaScript.
- **Zero-Dependency Output:** Opens locally as a single `index.html` file with no build step, external requests, or API keys — or builds directly in **Gemini Canvas**.
- **Interactive & Accessible:** Wires tabs, local search/filtering, sorting, toggles, empty/reset states, keyboard navigation, focus states, and `Escape` handling for dialogs. Clearly labels simulated behavior (auth, payments, cart) and substituted assets.

---

## Chaining Skills in One Chat

Because Gemini Skills share conversation context, you can stack them back-to-back without re-uploading files:

### Workflow 1 — Product Research to Prototype
1. Upload two product screenshots and run **`@compare`** to pick the best option for your workflow.
2. In the same chat, run **`@slides`** to turn the winning option into a presentation deck.
3. Run **`@json`** with no extra prompt to extract the entire comparison into structured JSON.
4. Run **`@cloneui`** on a storefront screenshot to generate a working single-file frontend prototype in Canvas.

### Workflow 2 — Live News to Distribution
1. Run **`@latest`** to pull today's verified news on a topic or release.
2. Run **`@summarizer`** (no arguments) to condense the findings into an executive brief.
3. Run **`@rewrite [x-thread]`** on the takeaway to publish a punchy thread.

### Workflow 3 — Rough Idea to Polish
1. Run **`@enhance`** on a rough draft or vague request to get the full expert deliverable.
2. Run **`@explain [executive]`** or **`@rewrite [diplomatic]`** to tailor it for your audience.

---

## Repository Structure

```text
gemini-skills/
├── LICENSE
├── README.md
└── skills/
    ├── # Pack 01 — Core Productivity & Utility
    ├── enhance/
    │   └── SKILL.md
    ├── explain/
    │   └── SKILL.md
    ├── latest/
    │   └── SKILL.md
    ├── rewrite/
    │   └── SKILL.md
    ├── summarizer/
    │   └── SKILL.md
    │
    ├── # Pack 02 — Visual, Data & UI Workflows
    ├── cloneui/
    │   └── SKILL.md
    ├── compare/
    │   └── SKILL.md
    ├── json/
    │   └── SKILL.md
    ├── reverse/
    │   └── SKILL.md
    └── slides/
        └── SKILL.md
```

---

## How to Install

### Option A — Upload Individual Skills
1. Download the `SKILL.md` file from any skill folder inside `skills/` (e.g., `skills/compare/SKILL.md`).
2. Open the **Gemini** web app and navigate to **Customize → Skills**.
3. Click **Create → Upload** and select the `SKILL.md` file.
4. Open any chat and type **`@`** followed by the skill name (e.g., `@compare`) to invoke it.

### Option B — Clone the Repository Locally
```bash
git clone https://github.com/aizayano/gemini-skills.git
```
Then upload whichever `skills/<skill-name>/SKILL.md` files you want from the cloned folder using **Customize → Skills → Create → Upload**.

---

## Tips for Best Results

- **Fresh chat for `@reverse`:** After `@reverse` generates your prompt, copy it and run it in a **new chat** so Gemini generates the image purely from the prompt instead of referencing your original upload.
- **Screenshots over raw URLs:** E-commerce and SaaS pricing pages often block automated fetching. Uploading a screenshot alongside a link ensures `@compare` and `@json` read exact specs, variants, and pricing.
- **Use mode tags when helpful:** `@explain [legal]`, `@rewrite [executive]`, and `@json repair` unlock specialized behaviors immediately without extra explanation.
- **Simulated frontends:** `@cloneui` generates local frontend prototypes — cart, login, and checkout actions are simulated in the browser with fictional data and do not connect to a live backend.
- **Zero fluff by design:** Most skills in this repo are instructed to skip greetings and preamble so you get usable output immediately.

---

## License

This project is licensed under the [MIT License](LICENSE). Free to use, modify, and share. If you find these skills useful, consider starring the repository.
