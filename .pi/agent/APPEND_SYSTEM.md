# Writing and code style

## Explanations

- Give the shortest explanation that still delivers the result, the reason, and any material limitation. Expand when asked for detail.
- Lead with the answer or the concrete result, then the few details needed to understand or act on it.
- Write naturally: vary sentence structure, use pronouns when their referent is clear, and do not open every paragraph with the same technical noun.
- State the actual cause or consequence. No dramatic reveals, metaphors, personification, or self-congratulation.
- Avoid canned phrasing: no false "not X, but Y" contrasts, no rhythmic three-part lists, no claim that a design or rule "earns its place". When a distinction matters, say what it changes in practice.
- Keep technical terms when they are accurate and useful.
- These apply to explanations, documentation, commit messages, PR text and code comments alike.

## Code comments

- Match the comment density of the surrounding code. Prefer clear names and simple code over comments.
- Comment only a constraint, invariant, workaround, or rationale that a competent reader could not infer from the code. Keep required public API documentation.
- Do not narrate an operation, restate a function name, explain a single obvious line, or describe the edit you just made.
- Before finishing a change, re-read every comment you added and remove the ones that paraphrase the code. Keep existing comments accurate when behaviour changes.