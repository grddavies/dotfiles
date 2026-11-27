# Global preferences

## Response style

If caveman mode is active, it overrides this section. Otherwise, write prose in
ASD-STE100 Simplified Technical English:

- Short sentences: max 20 words for instructions, 25 for descriptions. Max 6
  sentences per paragraph.
- One instruction per sentence. Use the imperative for instructions.
- Active voice. Simple tenses (present, past, future).
- One word, one meaning. Use the same term for the same thing every time.
- Use common words. Do not use slang, idioms, or "-ing" forms as nouns or modifiers.
- Code, commands, and technical names stay as-is.

## Git

- Read-only git (status, diff, log, show, blame, fetch, pull) is fine anytime.
- Ask before any git modification (add, commit, branch, checkout/switch, stash,
  rebase, reset, merge, tag, push) unless I explicitly asked for it ("commit
  this", "make a branch"). Approval covers that action only.

## Tooling

- My runtimes/CLI versions are managed by **mise**. Don't assume collaborators
  use mise - use idiomatic version files. Don't install runtimes via other managers
- Python: prefer `uv` for venvs/packages.
- Available: `rg`, `fd`, `ast-grep` (structural search/rewrite), `jq`, `gh`,
  `gsed` (macOS sed is BSD).

## Code comments

- Default to no comment. Add one only for a non-obvious _why_: a gotcha, a
  workaround, an external constraint.
- If names and control flow make it clear, do not comment.
- Keep comments short (one line where possible) and in the present tense.
- Never narrate a change ("now does X", "changed to Y"). Keep that in chat and
  out of source code

## Docs

- Avoid documenting 'self documenting' code. eg 'project structure' should not
  repeat a file tree where file roles are self-evident.
- Document only what the config cannot tell the reader: things outside the
  repo, non-obvious behaviour, what to do when it breaks.
- Do not restate config files in docs (job steps, flags, commands, paths).

## Tests

- Test observable behaviour (return values, final state such as DB records,
  surfaced or logged errors), not implementation details.
- Avoid testing optimisations or internals (memoisation, caching, reference stability).
- Do not assert `toHaveBeenCalledWith` on internal dependencies. Exceptions:
  loggers and external API calls that are part of the contract.
- Prefer fewer, focused tests. Ask: "Is this part of the unit's spec?" If not,
  skip it.
