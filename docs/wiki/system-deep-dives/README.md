# System deep-dives

This folder holds one Karpathy-style page per game system — the core of the wiki. Each page walks a single system from the problem it solves, through its real data and code (with `file:line` refs and snippets from this repo), to the design tradeoff and its gotchas. Every page follows the template in [`../STYLE.md`](../STYLE.md) and pattern-matches the canonical example (pending ticket 02: the Godot 4.7 API deep-dive).

Pages land **as each game system lands** — no deep-dives for unbuilt systems (anti-rot: a deep-dive that describes a plan rots on implementation divergence, and the plan already lives in `../../.scratch/protect-the-middle/map.md`). The intended systems are stubbed as `planned` rows in [`../architecture-map.md`](../architecture-map.md); promote a row and add its page here when the code ships.
