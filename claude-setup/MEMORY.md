# Temporal Memory System (Obsidian)

Primary persistent memory lives in Obsidian vault: `/path/to/your/vault/Memory/`

<!-- Update the path above to match your vault location -->

When resuming work, read in this order:
1. `Now.md` — last ~1h, current task state
2. `Recent.md` — last ~6h, active threads
3. `Today.md` — day summary
4. `This Week.md` / `This Month.md` / `Archive.md` — as needed

Stop as soon as you have enough context. Start with Now and cascade down only if it's stale.

## Update Cadence

- **Now.md** — update every session. Overwrite with current task.
- **Recent.md** — every few sessions. Promote from Now, trim completed threads.
- **Today.md** — end of day. Summarize what actually got done.
- **This Week.md** — end of week. Distill the days.
- **Archive.md** — as needed. Stable lessons that never go stale.

## Cascade Rule

When a task completes: move its essence **up** (Now → Recent → Today), don't duplicate it. Prune as you go. The goal is a system that gets denser with signal over time, not longer.
