## Agent skills

### Issue tracker

Issues and PRDs live as markdown files under `.scratch/` (no external tracker). See `docs/agents/issue-tracker.md`.

### Triage labels

Uses the five canonical triage roles verbatim (`needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, `wontfix`). See `docs/agents/triage-labels.md`.

### Domain docs

Single-context layout: one `CONTEXT.md` + `docs/adr/` at the repo root. See `docs/agents/domain.md`.

## Engineering conduct

### Prefer engine/platform built-ins over hand-rolled code

Before proposing custom code to do something an engine or platform already provides, **first check its built-in API surface** — delegate to @librarian when uncertain. Only hand-roll when no built-in fits the need. Engine facilities come before custom code, every time.

Rationale: during planning, Godot's `AStarGrid2D` was missed and a hand-written A\* was proposed instead. Recording the rule here so the gap doesn't recur.
