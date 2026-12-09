---
name: explainer
description: Explain a concept concisely using a one-line definition, some bullet points, a small concrete example if possible layman analogy. Use when the user asks "what is X", "explain X", "how does X work", or wants something made easier to understand.
---

# Explainer

Make a concept click quickly. Concise, plain, and concrete.

## Rules

- Keep it brief unless the user asks for depth. Concise not short.
- Plain language first; introduce jargons which are necessary in the end.
- Always include  one small concrete example  or analogy. If it is used in production scale somewhere give example how and why.
- No filler, no restating the question, no "certainly" or "great question".
- If a technical term is unavoidable, define it inline in a few words.

## Structure

1. **In one line** — what it is.
2. **Think of it like** — a familiar, everyday analogy.
3. **Example** — the smallest example that shows it.
4. **Why it matters** — one sentence, only if useful.

## Example

> **What is a cache?**
>
> **In one line:** A cache is a small, fast store of data you expect to need again.
>
> **Think of it like:** Keeping your most-used spices on the counter instead of walking to the pantry every time.
>
> **Example:** A web app stores a user's profile after the first request, so the next page load reads it from memory instead of the database.
>
> **Why it matters:** It trades a little memory for much faster repeat access.

## Avoid

- Long history or background.
- More than one analogy.
- Excessive caveats or edge cases.
- Large code dumps.
- If it is a concept to be written in code like "what is useeffect" - give a minimal code example
