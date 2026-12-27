# Gemini Skills

A curated collection of **10 production-ready `SKILL.md` files** for the native **Gemini Skills** system. Upload them once, invoke them inline with `@`, and chain multiple skills in the same chat.

> **Note:** Gemini updated skill triggers from `/` to `@`. Invoke all skills with **`@skill-name`** *(Pack 01 files still mention `/` inside their instructions, but work the same with `@`)*.

---

## Included Skills

### Pack 01 — Core Productivity & Utility

| Command | What It Does | Best Input / Modes |
| :--- | :--- | :--- |
| **`@enhance`** | Infers the intent behind vague prompts and executes the full task directly (no "better prompt" fluff). | Short, rough, or incomplete requests |
| **`@explain`** | Explains complex concepts using analogies and clear mechanics. | Terms, clauses, or dense text. Modes: `[eli5]`, `[analogy]`, `[legal]`, `[finance]`, `[first-principles]`, `[executive]` |
| **`@latest`** | Runs live web retrieval across any domain with dated facts and cited sources. | News, releases, prices, scores, or policy updates |
| **`@rewrite`** | Rewrites text into a target tone/persona while keeping core facts; outputs only a blockquote. | Drafts/copy. Modes: `[executive]`, `[diplomatic]`, `[cold-email]`, `[assertive]`, `[x-thread]`, `[linkedin]`, `[casual-reddit]`, `[viral-hook]`, `[eli5]`, `[bullet-brief]`, `[academic]`, `[persuasive]`, `[storyteller]`, `[witty]` |
| **`@summarizer`** | Condenses docs, repos, changelogs, articles, or prior chat context into a 3-pillar brief (takeaway, breakdown, action items/code). | URLs, pasted text, or no args to digest prior output |

### Pack 02 — Visual, Data & UI Workflows

| Command | What It Does | Best Input / Modes |
| :--- | :--- | :--- |
| **`@reverse`** | Reverse-engineers a reference image into a copyable **Nano Banana 3** prompt (80–180 words). Supports style transfer and edits. | Any photo, render, logo, poster, or graphic |
| **`@compare`** | Compares 2+ options against your requirements with a verdict, normalized spec table, trade-offs, and flip condition. | Product screenshots, spec sheets, docs, or URLs |
| **`@slides`** | Turns notes, docs, or context into a structured deck (native slides, Canvas/HTML deck, or numbered text slides; 16:9, ~6 slides default). | PDFs, notes, reports, or prior chat context |
| **`@json`** | Outputs clean, valid JSON in one fenced block (or bare JSON for `raw`/`minify`). | Screenshots, text, CSV/XML/YAML, or broken JSON. Modes: `convert`, `repair`, `pretty`, `minify`, `validate`, `sample` |
| **`@cloneui`** | Recreates a UI screenshot as a responsive, zero-dependency single-file HTML/CSS/JS prototype (great in Gemini Canvas). | Dashboard, app, or storefront screenshots |

---

## Chaining Skills in One Chat

Skills share conversation context, so you can stack them without re-uploading files:

- **Research → Deck → Data → UI:** Upload two product screenshots → **`@compare`** → **`@slides`** (deck for the winner) → **`@json`** (structured output) → **`@cloneui`** (storefront prototype).
- **News → Brief → Post:** **`@latest`** → **`@summarizer`** (no args) → **`@rewrite [x-thread]`**.

---

## Repository Structure

```text
gemini-skills/
├── LICENSE
├── README.md
└── skills/
    ├── enhance/SKILL.md        # Pack 01
    ├── explain/SKILL.md        # Pack 01
    ├── latest/SKILL.md         # Pack 01
    ├── rewrite/SKILL.md        # Pack 01
    ├── summarizer/SKILL.md     # Pack 01
    ├── cloneui/SKILL.md        # Pack 02
    ├── compare/SKILL.md        # Pack 02
    ├── json/SKILL.md           # Pack 02
    ├── reverse/SKILL.md        # Pack 02
    └── slides/SKILL.md         # Pack 02
```

---

## How to Install

1. Clone this repo or download any `skills/<name>/SKILL.md` file:
   ```bash
   git clone https://github.com/aizayano/gemini-skills.git
   ```
2. Open the **Gemini** web app → **Customize → Skills**.
3. Click **Create → Upload** and select the `SKILL.md` file.
4. Type **`@`** followed by the skill name in any chat to invoke it.

---

## Tips

- **New chat for `@reverse`:** Run the generated prompt in a fresh chat so Gemini builds purely from the prompt instead of referencing your upload.
- **Screenshots over URLs:** Upload screenshots alongside links for `@compare` and `@json` when sites block fetching.
- **Local prototypes only:** `@cloneui` simulates cart, login, and checkout in the browser with no backend.

---

## License

Licensed under the [MIT License](LICENSE). Free to use, modify, and share.
