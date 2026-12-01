# atCGS

*Created: 2026-12-01*

*Fills in: ../../.distant/dev-sync/SpecTree.md*

## Abstract — read this first

**What this document is.** The map for anyone, human or agent, doing development work in
atCGS: what to load first, where each kind of rule lives, the orders for
`implement <ticket>`, and the titles of the steps that finish a change. It holds no command
and no rule stated elsewhere.

**Why it exists.** atCGS became a ComplexGitSync Operating Space with the agentic layout on
2026-12-01 (`.config/cgs-dev-beta.cgs`, branch `HT-BETA`), as ComplexGitSync, sshKeyGen and
adminSys. Its rules follow the shared patterns in `.agent/.distant/`, filled in under
`.agent/.local/`.

**What you need to do with it.** **Load [digest.md](../.localSpec/digest.md) in full, now**:
every binding rule, one line each. Then follow the steps below and read the fill-in each
points to.

```mermaid
graph TD
    CLAUDE["CLAUDE.md<br/>YOU ARE HERE"] -->|"load in full, every session"| DIGEST["digest.md"]
    CLAUDE -->|"'implement X': ask, work,<br/>launch the orchestrator"| PAIR["worker + orchestrator<br/>(gated by cgitsync commit)"]
    CLAUDE -->|"the steps"| DEV["atcgs-dev.md (.dev)"]
    DEV --> VER["Versioning.md"]
    CLAUDE -->|"tickets"| TK["DevTickets/README.md"]
    CLAUDE -->|"architecture, security"| SPEC["AdditionalSpecs.md"]

    classDef here fill:#1565C0,color:#fff,stroke:#111,stroke-width:2px;
    class CLAUDE here;
```

---

atCGS is the gate of an Operating Space synchronised by ComplexGitSync: from a login and a
password it knows who you are, which repositories you may read or write, and runs `cgitsync`
with exactly those keys. Project `CGS`, Python package `atcgs`, command `cgs`
(`pixi run cgs`). User docs: [README.md](../../../README.md) and `TUTOS/`; the operator's
reference is `TUTOS/operator/REFERENCE.md`.

## Layout — the two levels

- `atcgs/` (the package), `scripts/`, `spec/`, `examples/` (the twins), `.config/` (the
  workspace), `tests/`, `TUTOS/`, `CHANGELOG.md`.
- **`.agent/`** is a plain directory, never a repository.
  [AgenticManifest.md](../.localSpec/AgenticManifest.md) lists its mounts. The path says
  whether you may edit:

| Under | Mount | Holds |
|---|---|---|
| `.agent/.distant/` — shared, **read-only** | `dev-sync`, `ticket`, `documentation` | DevSpecs, AgentConduct, Versioning, SpecTree, the AGENT template; TICKETLIFECYCLE; DOCSTYLE |
| `.agent/.local/` — **ours to write**, on `cgs_HT-BETA` | `.claude` | this file and `AGENT.md` |
| | `.localSpec` | [AdditionalSpecs.md](../.localSpec/AdditionalSpecs.md) (architecture, public interface, sshKeyGen contract, S1–S9), [AGENT.md](../.localSpec/AGENT.md), [audit.md](../.localSpec/audit.md), [digest.md](../.localSpec/digest.md) |
| | `.dev` | [atcgs-dev.md](../.dev/atcgs-dev.md), [Versioning.md](../.dev/Versioning.md), [DevTickets/](../.dev/DevTickets/README.md), `scripts/` (`bump_version.py`, `check_spectree.py`): **private**, the public repository holds no tickets |

`./ComplexGitSync` is the tool, mounted read-only: never edit it from here. `CLAUDE.md` and
`AGENT.md` at the project root are symbolic links into `.agent/.local/.claude/`.

## When the owner says `implement <ticket>`

These are orders ([AgentConduct.md](../../.distant/dev-sync/AgentConduct.md) §4.1). Do them in
this order.

1. **`implement <ticket>` is the explicit request for a subagent.** Launching the orchestrator
   needs no further permission.
2. **Read the ticket, then ask every open *Decisions for the owner* with `AskUserQuestion`
   before the first edit.** A recommendation is never the answer.
3. **Implement as the worker**: code, tests, docs, tutorials, REFERENCE rows. **Never** run
   `bump-version`, write a self-history record, or score your own work.
4. **Launch the orchestrator with the Agent tool, in the foreground.** Give it the ticket's
   name, every repository the diff touches, and the owner's answers. Tell it to quote the work
   against [atcgs-dev.md](../.dev/atcgs-dev.md) and AdditionalSpecs §3–§5, choose the level,
   run `pixi run bump-version`, write the CHANGELOG entry and the record
   (`pixi run cgitsync self-history add --ticket <Name>`), and propose **one** commit message
   for every repository touched.
5. **Fix every defect it reports, then send the work back to the same orchestrator.** Repeat
   until it reports no blocking defect.
6. **Only then archive the ticket and deliver the commit message.** `cgitsync commit` refuses
   a ticket archived without its orchestrator's record.

Drafting, ranking or closing a ticket is orchestration already and launches nobody.

## Before committing — the steps

Each step's command is in [atcgs-dev.md](../.dev/atcgs-dev.md).

1. `pixi run lint` and `pixi run test` pass.
2. `pixi run check-spectree` passes when a spec, a link or the manifest changed.
3. `pixi run cgitsync status` shows `errors=0`.
4. A released change is bumped: `pixi run bump-version`, `patch` at least, and its CHANGELOG entry.
5. The documentation follows: REFERENCE rows (`tests/test_docs.py`), TUTOS, a short README.
6. The specs stay true: AdditionalSpecs and the digest, in the same change.
7. `pixi run contract-inspect` passes when `spec/contracts.toml` or what it describes changed.
8. Deliver **one** commit message (`cgs-<version>`, three lines at most, no agent credit), used unchanged in every repository touched; never push without being asked.

## Security

atCGS turns a password into the keys of every repository a person may touch. Before changing
anything under `atcgs/` that derives, seals, signs or loads a key, read AdditionalSpecs §4
(S1–S9) and §5 (the frozen bytes, among them `atCGS/glyph/v1`).

## Document conventions

Follow [DOCSTYLE.md](../../.distant/documentation/DOCSTYLE.md): abstract first, a mermaid
graph, plain English, one authoritative file per purpose, a `*Created:*` line, and a
`*Fills in:*` line for a fill-in. **The exceptions are the public user documents**: the root
`README.md` (the front page, under 150 lines), `ALPHA.md`, the TUTOS and REFERENCE.md keep
their own shape.
