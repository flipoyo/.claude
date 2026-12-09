# claude

This project's Claude Code interface: `CLAUDE.md`, `AGENT.md`, the
permission-allowlist `settings.json`, and whatever the interface grows next
(skills, agents, commands).

Mount this repository at `.claude/` in a consuming project. This `main`
branch carries the shared baseline — currently just `settings.json`'s
permission allowlist, which every project inherits. Each consuming project
then gets its own branch, named after the project, merging `main` forward
and adding that project's `CLAUDE.md` and `AGENT.md`.

The `HydrologicalTwinBetaSeries_HT-BETA` branch was started without history
on 2026-12-09. Its files were adapted from `HydrologicalTwinAlphaSeries_HT-BETA`
and `ComplexGitSync_HT-BETA` (the seed chosen in HtbsFirstSpecs D8), whose
histories stay on their own branches. It does not carry `settings.json`:
mounted at `.agent/.local/.claude/`, it is never read by the harness.

The consuming project may track `CLAUDE.md` and `AGENT.md` at its own root as
symbolic links into this mount (`CLAUDE.md -> .agent/.local/.claude/CLAUDE.md`,
`AGENT.md -> .agent/.local/.claude/AGENT.md`), so Claude Code finds them at
the exact path it expects. HydrologicalTwinBetaSeries has them since 2026-12-10.
