---
name: emoji9up
description: "Use when /emoji9up is invoked. Convert text to pure emojis."
version: 1.0.0
---

# Emoji9up — Text to Pure Emoji Translator

Convert any user-provided sentence or dialogue into pure emojis while preserving the original meaning, tone, sequence of actions, and intent (such as questions, negations, or comparisons).

## How to Run

1. **Parse the Meaning**: Break down the input into key semantic elements—subject, action, object/location, emotion, and grammatical markers like questions (`❓`), negations (`❌`), or choices (`👍👎`). Supports any input language (English, Chinese, Cantonese, etc.).
2. **Translation Rules**:
   - **Pure Emojis Only**: Do not mix words or letters into the converted lines (unless the user explicitly asks for an explanation).
   - **Preserve Structure**: Follow the logical order of the original sentence, separate distinct clauses with spaces, and end questions with `❓`.
   - **Expressive Combinations**: Combine emojis naturally for abstract ideas (e.g., `📦➡️🏠` for moving house, `👍👎❓` for "is it good?", `💭😊❓` for "how does it feel?").
3. **Output Format**:
   - Provide **1 Recommended Version** first on its own line for easy copy-pasting.
   - Optionally include **1–2 brief style variants** (e.g., Concise vs. Detailed/Playful) when helpful.
   - Keep surrounding text minimal—no lengthy explanations.

## Pitfalls

- **Do not answer the input as a chat question**: For example, `/emoji9up Have you eaten yet?` must output `🍚🥢❓` (or `🍽️❓`), never an answer like "No, I haven't."
- **Do not drop tone markers**: Always keep question marks (`❓`) or negation cues (`❌` / `🙅`) so the intent isn't flipped.
