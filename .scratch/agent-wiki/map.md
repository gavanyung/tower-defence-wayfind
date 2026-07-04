# Wayfinder map: Agent wiki (self-maintaining, Karpathy-style)

## Notes

**Domain.** A living, agent-readable, **self-maintaining** knowledge base about the Godot tower-defence game project, written **Karpathy-style** (deep, annotated, first-principles, narrative — it teaches, not just lists). An agent queries it at session start to orient itself ("where is X, why did we pick Y, what are the gotchas") without a human re-explaining.

**Not greenfield — it layers on top of existing agent-readable artifacts** (it does not duplicate them):
- `AGENTS.md` → agent conduct
- `docs/adr/` → *why* we chose X (decisions)
- `.scratch/protect-the-middle/map.md` → current game plan/state
- `assets/` → research outputs
- `CONTEXT.md` (lazy, via `/domain-modeling`) → domain glossary

The wiki adds the missing categories and `INDEX.md` routes every question type to the right artifact.

**Wiki lives at** `docs/wiki/` (`INDEX.md` + category folders), composing with the existing `docs/` tree.

**Skills every session should consult.**
- `/grilling` + `/domain-modeling` for reopened decisions or new terms.
- `@librarian` for any tooling/MCP/embedding facts (esp. if graduating to semantic search).
- `/prototype` for cheap template/scaffold drafts.
- `@explorer` to map code as it lands (for derived/architecture content).

**Standing preferences for this effort.**
- **Maintenance = hybrid.** *Transactional* for judgment/why content — the doing-agent updates the relevant wiki page as a required step of finishing any change (the "why" is only known in the moment). *Periodic re-index* for derived/code-structure content (symbol/file maps regenerable from code).
- **Query = direct read + grep/glob + `INDEX.md`** for v1. Agents already read files well; the bottleneck is page quality, not retrieval. Semantic/vector search and chat-with-wiki (RAG) are *deferred* until grep strains at scale.
- **Layer-on-top, never duplicate.** Each existing artifact owns one concern; the wiki `INDEX.md` routes.
- **Five wiki categories:** `INDEX` (routing spine) · architecture map (where things are) · system deep-dives (how things work, deeply — the core) · operations (run/build/test) · gotchas.
- **"Karpathy style" enforced via a `STYLE.md` page template + one canonical example** every page pattern-matches. A formal @oracle review gate is *deferred* until style drifts.
- **The wiki couples to the game.** A system deep-dive lands when its game system lands — never write deep-dives for unbuilt systems (anti-rot: no plan-docs as content). Each game-system ticket in `.scratch/protect-the-middle/` has a sibling wiki-deep-dive task here.
- **Anti-rot principle.** Never write doc that implementation will invalidate. Capture the "why" transactionally or lose it.

## Decisions so far

- [Core decisions — agent-wiki shape](issues/00-core-decisions.md) — self-maintaining (hybrid: transactional + periodic) · query via direct-read+grep+`INDEX` (semantic deferred) · layer-on-top with 5 categories · Karpathy style via `STYLE.md` template + canonical example · MVP = machinery-first, validated by promoting the Godot 4.7 API reference into the canonical page.
- [Scaffold the wiki machinery](issues/01-scaffold-machinery.md) — `docs/wiki/` live: `INDEX.md` routing spine, `STYLE.md` page template + 6 Karpathy rules, three honest stubs (arch map wired to game tickets 04–08, operations, gotchas), deep-dives folder. Canonical filename `godot-4.7-api.md` (ticket 02). `STYLE.md` approved.
- [Canonical deep-dive — Godot 4.7 API](issues/02-canonical-deep-dive.md) — `system-deep-dives/godot-4.7-api.md` reshaped from game-ticket-01 API reference; all 7 subsystems preserved (AStarGrid2D, TileMapLayer, spawning, tower range, projectiles, enemy movement, scene structure). `[]` wall-off signal is the single load-bearing contract. Gold standard for every later deep-dive.

## Fog

- **Transactional-maintenance mechanics.** Exactly how "every change touches the wiki" is enforced — an `AGENTS.md` conduct rule? a wayfinder work-flow checklist field? a ticket-template line? Ticket 03 will resolve this; the rest stays fog until then.
- **Periodic re-indexer tooling.** What regenerates derived/structural content (a script? an agent pass? a ctags-style symbol map?) — can't specify until there's real code to index and a sense of scale. Revisit after a few game systems land.
- **Review gate.** When/how @oracle reviews pages against the Karpathy bar — deferred until several pages exist and style starts drifting.
- **Semantic search graduation.** When grep strains (hundreds of pages), bolt an embedding index over the same markdown — content unchanged, retrieval added. Revisit at scale.
- **Operations guide content.** Depends on the Godot project existing (game ticket 02) and its run/build choices; fills in when the project lands.
- **CONTEXT.md / glossary.** Created lazily via `/domain-modeling` when domain terms resolve; decide then whether glossary lives in `CONTEXT.md` or folds into the wiki.
