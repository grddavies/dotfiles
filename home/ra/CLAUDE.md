# RA preferences

These instructions apply to repos under `~/ra/**`. They extend my rules at
`~/.claude/CLAUDE.md`.

## Architecture

- Do not treat current code as the spec for how things _should_ be built.
  Assume that there could be tech/architectural debt to improve on. Check the
  Architecture Decision Records (ADRs) for the current design
  (database:
  <https://app.notion.com/p/resident-advisor/26920240241580e1b18cd419c39d89d3?v=26920240241580f0ba3b000c8b499957>)
  Consider the time at which code was written as evidence for newer patterns.
  Consistency is valuable, but in conflict argue to adopt a design from
  principles: separation of concerns, single source of truth, simplicity,
  tolerable differences between separate components.

## Pull requests

- RA's PR template is org-wide: `resident-advisor/.github/pull_request_template.md`

## Datadog

- UAT logs use `env:staging`
- Prod logs use `env:production`
