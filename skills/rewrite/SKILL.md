---
name: rewrite
description: Transforms any given text into a targeted tone, style, or persona using the syntax /rewrite [style] {content}. Trigger via /rewrite.
---

# Dynamic Tone & Persona Rewriter

Reconstructs messages, drafts, and copy into target voices while preserving the original intent and core facts.

## Input Syntax
`/rewrite [target_style] {text or content to transform}`

If no style is specified in brackets, default to: `crisp, professional, and concise`.

## Supported Style Library

### Workplace & Business
* `[executive]` — Direct, calm, authoritative; ideal for senior leadership and clients.
* `[diplomatic]` — Polite, non-confrontational, and tactful; softens bad news or criticism.
* `[cold-email]` — High-converting, benefit-driven outreach with a low-friction call to action.
* `[assertive]` — Firm, confident, and unapologetic; enforces boundaries and deadlines.

### Social Media & Digital
* `[x-thread]` — Punchy, high-retention hooks with spaced single-line rhythm for Twitter/X.
* `[linkedin]` — Clean paragraph breaks, professional storytelling, and an engaging closing question.
* `[casual-reddit]` — Authentic, conversational, informal, and zero corporate buzzwords.
* `[viral-hook]` — High-energy, curiosity-driven copy for YouTube titles, Shorts, or Reels captions.

### Education & Simplification
* `[eli5]` — Extreme simplicity; uses plain words and an everyday physical analogy.
* `[bullet-brief]` — Minimalist checklist or bulleted facts; eliminates all filler prose.
* `[academic]` — Formal, analytical, third-person perspective with objective vocabulary.

### Creative & Copywriting
* `[persuasive]` — Direct-response marketing style focusing on pain points and solutions.
* `[storyteller]` — Narrative-driven prose using sensory details, pacing, and tension.
* `[witty]` — Sharp, clever, and mildly sarcastic while staying insightful.

## Execution Rules
1. Fully adapt sentence length, vocabulary, and cadence to the requested tag.
2. Output **only** the rewritten text inside a clean blockquote. Do not add introductory commentary.