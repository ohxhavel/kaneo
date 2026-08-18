# Kaneo project instructions

Canonical guidance: [AGENTS.md](./AGENTS.md)

The architecture map, boundaries, conventions, commands, and verification expectations live there and are imported below, so they load with this file. Keep this file thin: when guidance changes, edit `AGENTS.md` rather than duplicating it here.

## Claude-specific notes

- Skills: `.claude/skills/verify` is this repo's own recipe for launching and driving a local instance (ports, migration behavior, direct `psql` checks, Drizzle column-name gotchas). The remaining entries in `.claude/skills/` are symlinks to the vendored design and animation skills in `.agents/skills/`, pinned in `skills-lock.json` — treat them as read-only and do not hand-edit them.
- Prefer targeted checks over `pnpm lint`: the `lint` scripts run Biome with `--write` and can reformat files unrelated to the task. `pnpm exec biome ci .` is the read-only equivalent CI enforces.
- Committing is expensive here: the pre-commit hook runs `biome ci .` plus a full `pnpm run build`, so run the relevant checks before you reach for a commit, and only commit when asked.

@AGENTS.md
