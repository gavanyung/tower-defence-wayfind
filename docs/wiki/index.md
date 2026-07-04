# Wiki index

This is an agent-readable, self-maintaining, Karpathy-style knowledge base for the Godot tower-defence game project. It **layers on top of** existing artifacts (`AGENTS.md`, `docs/adr/`, the wayfinder maps, `assets/`, the future `CONTEXT.md`); it does not duplicate them. This page is the routing spine — query it at session start to find the right artifact for any question type.

## Routing table — if you're asking X, go to Y

Paths are relative to this file (`docs/wiki/`); `../../` reaches the repo root.

| Question | Go to |
| --- | --- |
| How does a system work, deeply? | [`system-deep-dives/<system>.md`](system-deep-dives/) |
| Why did we choose X over Y? | [`../../docs/adr/`](../../docs/adr/) |
| What does domain term Y mean? | [`../../CONTEXT.md`](../../CONTEXT.md) (not yet created — see `docs/agents/domain.md`) |
| What's the current plan / what's been decided? | [`../../.scratch/protect-the-middle/map.md`](../../.scratch/protect-the-middle/map.md) |
| What are the agent conduct rules? | [`../../AGENTS.md`](../../AGENTS.md) |
| Where is everything / file tree? | [`architecture-map.md`](architecture-map.md) |
| How do I run / build / test? | [`operations.md`](operations.md) |
| What traps / gotchas exist? | [`gotchas.md`](gotchas.md) |
| How should a wiki page be written? | [`STYLE.md`](STYLE.md) |
| Godot 4.7 API facts? | [`system-deep-dives/godot-4.7-api.md`](system-deep-dives/godot-4.7-api.md) (canonical deep-dive) — origin: [`../../.scratch/protect-the-middle/assets/godot-4.7-api-reference.md`](../../.scratch/protect-the-middle/assets/godot-4.7-api-reference.md) |

## How this wiki stays alive

Pages land as the game's systems land — never deep-dive an unbuilt system (anti-rot: a deep-dive that describes a plan rots the moment the implementation diverges, and the plan already lives in the wayfinder map). The "why" of any decision is captured **transactionally** — the agent that changes a system updates its page as a required step of finishing the change, because the why is only fully known in the moment. See `STYLE.md` for the page standard and `AGENTS.md` for the conduct rule.
