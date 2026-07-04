Type: grilling
Status: resolved
Owner: orchestrator

# Core decisions — agent-wiki shape

## Question

Surface and resolve the foundational decisions for a self-maintaining, Karpathy-style, agent-queryable wiki over the Godot game project, before any build tickets are charted.

## Answer

Resolved via a `/grilling` session. Decisions:

1. **Purpose.** A living, agent-readable knowledge base about the Godot game project that (a) maintains itself via agents, (b) an agent searches/queries at session start to orient itself, (c) is written Karpathy-style (deep, annotated, first-principles, narrative). *(The effort evolved from an initial — wrong — reading as a personal LLM-learning notebook collection; that thread was discarded.)*

2. **Maintenance = hybrid.** Transactional for judgment/why content (the doing-agent updates the relevant page as a required step of finishing the change — the only model that truly doesn't rot; already proven by the wayfinder map / ADR discipline). Periodic re-index for derived/code-structure content (regenerable from code; no make-work hand-updates). On-demand/drift read-repair avoided as primary (slow, surprising).

3. **Query = direct read + grep/glob + `INDEX.md` for v1.** Agents already excel at grep+read over well-structured markdown; the bottleneck is page quality, not retrieval. Full-text index / semantic vector search / chat-with-wiki (RAG) deferred until grep strains at scale — then bolt embeddings over the same markdown (content unchanged).

4. **Layer-on-top, not duplicate.** Existing artifacts keep their jobs (`AGENTS.md`=conduct, `docs/adr/`=why, wayfinder map=plan/state, `assets/`=research, `CONTEXT.md`=glossary). The wiki adds the missing categories — architecture map, system deep-dives, operations, gotchas — and `INDEX.md` routes every question type. Chosen over subsuming everything into one base (avoids two drifting sources of truth).

5. **Five wiki categories.** `INDEX` (routing spine) · architecture map (where things are) · system deep-dives (how things work, deeply — the Karpathy core) · operations (run/build/test) · gotchas.

6. **"Karpathy style" enforced via `STYLE.md` page template + one canonical example.** Template forces depth (fixed sections: *What this does → The data → Walkthrough of the code → Why it's this way (ADR link) → Gotchas → Status*); the canonical example is the gold standard every page pattern-matches. Formal @oracle review gate deferred until style drifts. Style attributes: first-principles, concrete real-code refs, narrative-not-list, how+why together, self-contained, honest about built-vs-planned state.

7. **MVP = machinery-first, validated on existing content.** Build INDEX/STYLE/folder/checklist now (independent of game code), and validate by promoting the existing `assets/godot-4.7-api-reference.md` into the canonical deep-dive page (real content, already Karpathy-flavored) — which doubles as the style standard. Chosen over wait-for-code (wastes the window, delays the standard) and document-the-plan (rots on implementation divergence).

8. **Coupling.** The wiki fills in as the game is built — each game-system ticket has a sibling wiki-deep-dive task; no deep-dives for unbuilt systems (anti-rot).

These are foundational; downstream tickets assume them. Reopen via `/grilling` if drift — or a playtest of the wiki (a cold agent orienting via it) — invalidates any.
