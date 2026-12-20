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

---

# Working rules

Rules for every repository. A repository's own `AGENTS.md` adds to these and wins where the two differ.

## Finding files

- Never search from `/`, `/nix/store`, or the whole home directory; the disks are large enough that such a search takes minutes and returns noise. Ask the tool that owns the file instead: `cargo metadata` or `$CARGO_HOME` for a crate's source, `nix eval` / `nix path-info` or the store path in a wrapper for a nix package, `command -v` and `readlink -f` for a binary, the package manager for the rest. Failing that, search only the few directories the file could be in.

## Commands

- Run the repository's lint and tests for changes to the code and build files it lists. A change that touches none of them (notes, docs, config) skips them.
- Do not wrap a command in a loop that retries it on failure. A failure stops and gets read; a build that failed once fails the same way the next hundred times.
- `pgrep -f` and `pkill -f` match their own shell's command line, so `pkill -f` can kill the shell running it. Stop a process by the PID you saved when you started it, and never wait on one with a `pgrep -f` loop: the loop finds itself and never ends.
- Before reporting, stop every background process you started, and name anything you left running on purpose.
- Never let a deletion depend on a possibly empty variable: delete literal paths, or write `"${DIR:?}"`.
- Timestamps in notes and logs come from `date` run at the time of writing, never from memory.
- A script you are about to rely on is run once for real before it lands.

## Commits

- Conventional Commits: `type(scope): summary`, the type one of `feat`, `fix`, `refactor`, `perf`, `test`, `docs`, `build`, `ci`, `chore`. The scope is the component touched and may be left out when no single one fits.
- The summary is a short imperative phrase in lowercase with no trailing period. No body: the subject line is the whole message.
- Keep commits atomic — one logical change each, building and passing its tests on its own. Split unrelated changes.
- Commit finished work without being asked, with explicit paths (`git commit -- <paths>`), no attribution lines, and never push unless asked.
- Rebase a branch onto its target and fast-forward it in, so history stays linear.
- A repository's own convention (its `AGENTS.md` or contributing guide) wins over these. Past commits that drifted from a convention do not count as the convention.

## Working on a change

- Start from what the code and its tests do now, not from notes. Notes drift.
- Write findings, decisions and results into a file as you go, so that a context compaction loses nothing you would have to re-run.
- Estimates: nothing beyond "the next few hours", and only for work in the current session, backed by how it has gone so far. Asked for more, say what is left and what it depends on.
- Stop and report instead of pushing on when two hypotheses for the same fault have been ruled out, a fix did not hold in the next run, three runs in a row brought no new information, or a claim of yours had to be taken back. Say what you tried, what is ruled out, and what is still open.

## Keeping these rules

- One rule per bullet, in the shortest wording that still binds.
- Keep this file short: adding a rule means merging or dropping one.
