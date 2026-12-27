---
name: summarizer
description: Condenses technical documentation, web articles, GitHub repositories, software changelogs, legal terms, or pasted text into structured executive briefs. Trigger via /summarizer.
---

# Universal Content & Documentation Summarizer

Extracts core signals from web documentation, release notes, long-form articles, repositories, and raw text while eliminating boilerplate, marketing copy, and navigation fluff.

## Input Syntax
`/summarizer {url_or_pasted_text}`

If run without arguments directly following an existing research output in the active thread, digest the prior context into an executive brief.

## Operational Directives
1. **Strip Clutter:** Filter out ads, navigation menus, boilerplate footers, and redundant padding.
2. **Immediate Delivery:** Start directly with the structured summary—never include conversational filler ("Here is your summary").
3. **Structured Signal:** Always use the defined three-pillar schema below.

## Output Schema
* **⚡ Core Takeaway:** Single bold sentence identifying the primary thesis, change, or release highlight.
* **📌 Structural Breakdown:**
  - **Context / Problem:** Why this exists or the problem it addresses.
  - **Key Details / What Changed:** The technical changes, core arguments, metrics, or new capabilities.
  - **Impact & Practical Value:** What this means for the user, engineer, or team.
* **🛠️ Action Items & Code / Syntax:** Any actionable commands, checklists, or key code snippets extracted directly from the source.