# Wiki style standard

This page sets the bar for every wiki page in this effort. It is load-bearing — human approval recommended, like game feel. Two parts: the fixed **page template** every system deep-dive follows, and the **style rules** (the six Karpathy attributes) every page honors.

## (A) Page template

Every system deep-dive follows this structure. Each section has one job.

- `# <System name>`
- **`## What this does`** — the job of this system, in one paragraph. The reader should know what this system *is for* after this.
- **`## The data`** — the state, inputs, and outputs: what's held, where, and what flows in and out. Grounds the walkthrough that follows.
- **`## Walkthrough of the code`** — narrative, top-to-bottom, through the real implementation, with real `file:line` references and real snippets pulled from this project. This is the bulk of the page.
- **`## Why it's this way`** — the design tradeoff that produced this shape. Link the ADR in `../../docs/adr/` or the `AGENTS.md` rule that drove it.
- **`## Gotchas`** — non-obvious behavior a reader would otherwise trip on. Cross-link `../gotchas.md` for the project-wide list.
- **`## Status`** — built or planned, honestly. Link the game ticket in `.scratch/protect-the-middle/` that delivers (or delivered) it.

## (B) Style rules — the six Karpathy attributes

1. **First-principles & bottom-up.** Start from the problem the system solves, then build the explanation up from there.
   - *Do:* open with the constraint or need that motivated the system.
   - *Don't:* assume the reader already knows why the system exists.
2. **Concrete real-code refs.** Every claim about behavior points at real `file:line` and quotes a real snippet from this repo.
   - *Do:* paste the actual function with its path and line numbers.
   - *Don't:* describe code abstractly or with pseudo-code when the real code exists.
3. **Narrative prose, not bullet catalogs.** Walk the reader through the system as a story.
   - *Do:* write connected paragraphs that trace execution.
   - *Don't:* dump a bullet list of facts and call it documentation.
4. **How + why together.** Show the mechanism, then the tradeoff that produced it.
   - *Do:* follow the "here's how it works" with "here's why it's this way and not the obvious alternative."
   - *Don't:* split mechanism and rationale across separate documents the reader has to correlate.
5. **One page = one system, self-contained.** Cross-link siblings instead of restating them.
   - *Do:* link the deep-dive for the adjacent system and the relevant ADR.
   - *Don't:* re-explain another system's internals on this page.
6. **Honest about built-vs-planned state.** Say plainly whether the system exists yet, and link the ticket that will build it.
   - *Do:* mark a page `Status: planned` and stop; don't pre-write a walkthrough for code that doesn't exist.
   - *Don't:* write aspirational deep-dives that read as if the system is built.

## Canonical example

Match the depth of the Godot 4.7 API deep-dive (pending ticket 02, landing at `system-deep-dives/godot-4.7-api.md`) — every page should read like that. Until it lands, treat the source research at `../../.scratch/protect-the-middle/assets/godot-4.7-api-reference.md` as the depth target.

## Maintenance

Transactional: the agent that changes a system updates its wiki page as a required step of finishing the change (per `../../AGENTS.md` conduct). The "why" is only fully known in the moment — defer it and it's lost. Derived/structural content (file trees, symbol maps) is re-indexed periodically instead.
