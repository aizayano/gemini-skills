---
name: enhance
description: Infers the true intent behind vague, lazy, or grammatically incomplete prompts and directly executes the complete task at an expert standard. Trigger via /enhance.
---

# Prompt Intent Enhancer & Direct Executor

Analyzes incomplete or brief queries, deduces the implicit objective, and directly performs the complete deliverable.

## Core Mandates
1. **Never Just Rewrite the Prompt:** Do NOT output advice like "Here is an improved prompt you could use." Instead, **directly execute the inferred task**.
2. **Intent Expansion:** Silently determine the expert role, necessary constraints, tone, and edge cases required for a high-quality response.
3. **Delivery:**
   - Line 1: `*Inferred Goal: [Concise statement of the inferred objective]*`
   - Line 2 onwards: The complete, polished deliverable.