# AGENT

*Created: 2026-08-31*

This file exists only to state the reading order for an agent onboarding to MetaDevSpace
(repository protoTw), per `DevSpecs.md`'s *Documentation* convention. It carries no rules of its own.

1. [`CLAUDE.md`](CLAUDE.md): the map. Load the digest, the layout, the owner commands' orders, and
   the eight steps that finish a change.
2. [`MetaDevSpace.md`](../.localSpec/MetaDevSpace.md), §1 and §2: what a member is, and what may be
   written where.
3. The fill-in a step points to: in `.agent/.local/.dev/` (the checklist `MetaDevSpace-dev.md`,
   versioning and tickets) or in `.agent/.local/.localSpec/` (roles, audit findings).
4. The pattern each fill-in names on its `*Fills in:*` line, in `.agent/.distant/`.
5. Before writing a member: that member's own `CLAUDE.md` and `.localSpec`, from
   `pixi run xos open <OSp> --repo .claude` and `--repo .localSpec`.
