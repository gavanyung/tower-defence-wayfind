Type: task
Status: open
Owner: agent

# Wire the transactional-maintenance rule + game coupling

## Question

Establish *how* "every change touches the wiki" actually gets enforced, so the wiki doesn't rot. This is the discipline half of the hybrid maintenance model (decision 2).

## Checklist

- [ ] Add an **`AGENTS.md` engineering-conduct rule**: "Every code or decision change updates the relevant `docs/wiki/` page (or creates one) as a required step of finishing the work." Phrase it like the existing engine-builtins rule.
- [ ] Add a **work-flow reminder** to the wayfinder resolve step (in the spirit of `docs/agents/issue-tracker.md`): on ticket resolution, the doing-agent updates/creates the relevant wiki page and links it from the resolution.
- [ ] Define the **wiki-deep-dive sibling rule**: when a game-system ticket in `.scratch/protect-the-middle/` resolves, a sibling deep-dive task is created/updated in this effort. Document the cross-effort link convention.
- [ ] Distinguish the *periodic re-index* half (derived content) — leave a stub note pointing at the Fog entry (tooling undecided until real code exists); do not build it here.

## Notes

- The rule is only as good as its enforcement — the orchestrator must treat "update the wiki" as a non-optional checklist item, exactly like the engine-builtins rule.
- This ticket is process/wiring, not content.

## Blocked by

01
