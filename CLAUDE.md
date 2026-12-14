# HydrologicalTwinBetaSeries

*Created: 2026-12-09*

*Fills in: ../../.distant/dev-sync/SpecTree.md*

## Abstract — read this first

**What this document is.** The map for anyone, human or coding agent,
doing development work in this repo: what to load first, where each kind of
rule lives, and the titles of the eight steps that finish a change. It holds
no command and no rule that is stated elsewhere.

**Why it exists.** Every agentic topic has a shared *pattern* in
`.agent/.distant/` and, where this project makes a choice, one short
*fill-in* in `.agent/.local/` that opens with a `*Fills in:*` line
([SpecTree.md](../../.distant/dev-sync/SpecTree.md) §2). This file is the
way in. It was adapted on 2026-12-09 from HydrologicalTwinAlphaSeries's,
itself seeded from ComplexGitSync's.

**What you will find.** What the project is, the developer install, the
layout of the two levels, the orders of every owner command (listed by
`pixi run agentic --help`), the eight checklist steps, and the few rules
that have no other home.

**Who it is for.** Anyone changing code or docs in this repo. End users go
through [README.md](../../../README.md).

**What you need to do with it.** **Load [digest.md](../.localSpec/digest.md)
in full, now:** it is every `MUST`/`NEVER` rule this spec tree states, one
line each. Then follow the steps below, and read the fill-in a step points
to.

```mermaid
graph TD
    CLAUDE["CLAUDE.md<br/>YOU ARE HERE"] -->|"load in full, every session"| DIGEST["digest.md"]
    CLAUDE -->|"'implement X': ask, work,<br/>launch the orchestrator"| PAIR["worker + orchestrator"]
    CLAUDE -->|"the eight steps"| DEV["htbs-dev.md<br/>(.dev)"]
    DEV --> VER["Versioning.md"]
    CLAUDE -->|"tickets"| TK["DevTickets/README.md"]
    CLAUDE -->|"architecture"| SPEC["AdditionalSpecs.md"]
    CLAUDE -->|"the patterns"| DIST[".agent/.distant/<br/>DevSpecs · AgentConduct<br/>SpecTree · TICKETLIFECYCLE · DOCSTYLE"]
    CLAUDE -->|"gate before commit"| CI["lint + test<br/>+ status errors=0"]

    classDef here fill:#1565C0,color:#fff,stroke:#111,stroke-width:2px;
    class CLAUDE here;
```

---

HydrologicalTwinBetaSeries (HTBS) is HydrologicalTwin's Beta series: it adds
the orchestration of hydrological models to HydrologicalTwinAlphaSeries
(HTAS). Each HTBS Operating Space, of order 1, couples HTAS (the hypercubes
of state variables), a forward-model pipeline (CaWaQS for the proof of
concept) and the invariant data a run needs. HTBS is **ALPHA**; it becomes
**ALIVE** when its first twin, `ht-synthcase-1`, is resimulated bit for bit
from its invariant data. The plan is HtbsFirstSpecs (see
[DevTickets/README.md](../.dev/DevTickets/README.md) §1). User-facing
overview: [README.md](../../../README.md).

## Layout — the developer install and the two levels

- **`.config/htbs-dev-beta.cgs`** is the developer install on `HT-BETA`: the
  project, HTAS and CaWaQS read-only, ComplexGitSync as a read-only tool, the
  `.omniscience` ledger, `.memory` at `.cgitsync`, and every agentic mount.
  Its header lists the install commands; the checklist is in
  [htbs-dev.md](../.dev/htbs-dev.md). `.config/htbs.cgs` is the product tree,
  without the agentic mounts.
- `src/HydrologicalTwinBetaSeries/` source; `tests/unit/`.
- **`.agent/`** is a plain directory, never a repository.
  [AgenticManifest.md](../.localSpec/AgenticManifest.md) is the one list of
  its mounts and spec files. The path answers "may I edit this?":

| Under | Mount | Holds |
|---|---|---|
| `.agent/.distant/` — shared, **read-only** | `dev-sync` | [DevSpecs.md](../../.distant/dev-sync/DevSpecs.md), [AgentConduct.md](../../.distant/dev-sync/AgentConduct.md), [Versioning.md](../../.distant/dev-sync/Versioning.md), [SpecTree.md](../../.distant/dev-sync/SpecTree.md), the [AGENT.md](../../.distant/dev-sync/AGENT.md) template, [AgentDataContract.md](../../.distant/dev-sync/AgentDataContract.md) |
| | `ticket` | [TICKETLIFECYCLE.md](../../.distant/ticket/TICKETLIFECYCLE.md) |
| | `documentation` | [DOCSTYLE.md](../../.distant/documentation/DOCSTYLE.md) |
| `.agent/.local/` — **ours to write** | `.claude` | this file and `AGENT.md`, a pointer stating the reading order |
| | `.localSpec` | [AdditionalSpecs.md](../.localSpec/AdditionalSpecs.md) (what HTBS is made of), [AGENT.md](../.localSpec/AGENT.md) (roles), [audit.md](../.localSpec/audit.md), [digest.md](../.localSpec/digest.md) |
| | `.dev` | [README.md](../.dev/README.md): the checklist ([htbs-dev.md](../.dev/htbs-dev.md)), [Versioning.md](../.dev/Versioning.md), and [DevTickets/](../.dev/DevTickets/README.md) — **private**; the public repository holds no tickets |

`cawaqs/` (with its libraries) is another project's, mounted read-only, and
HTAS and ComplexGitSync are Pixi packages under `.pixi/`: never edit them
from this tree. A change one of
them needs is a ticket in `DevTickets/dependencies/<project>/`.

## When the owner says `implement <ticket>`

These are orders, not a description, and they come before the eight steps.
Do them in this order.

1. **`implement <ticket>` is the explicit request for a subagent** that the
   harness's Agent tool asks for. Launching the orchestrator is not
   optional and needs no further permission.
2. **Read the ticket, then ask every open *Decisions for the owner* with
   `AskUserQuestion` before the first edit.** A recommendation is never the
   answer. If the ticket carries a role (`ORX`, `DEV1`, `DEV2`, …) it is on
   a roadmap: read `.agent/.local/.dev/DevTickets/Roadmap/` before the first
   edit.
3. **Implement as the worker**: code, tests, docs. **Never** bump the
   version, write a self-history record, or score your own work.
4. **Launch the orchestrator with the Agent tool, in the foreground.** Give
   it the ticket's name, every repository the diff touches, and the
   owner's answers. Tell it to quote the work against the eight steps,
   with a *Docs touched* line (every document the doc-impact map names
   for the diff, and whether it was updated; a missing one is blocking),
   decide the version level, bump it ([Versioning.md](../.dev/Versioning.md)),
   run the integrity guard, and write the record with
   `cgitsync self-history add`. Tell it to propose **one** commit message,
   to be used unchanged in every repository the diff touches. **Repeat to
   every worker and to the orchestrator that nobody writes outside this
   Operating Space** ([AgentConduct.md](../../.distant/dev-sync/AgentConduct.md)
   §4.4): `cawaqs/`, `.pixi/` and `.agent/.distant/` are
   read-only, and work another Operating Space must do becomes a short
   ticket in `.agent/.local/.dev/DevTickets/dependencies/<that-space>/`, and
   nothing else. A diff that touches a path outside this tree is a blocking
   defect.
5. **Fix every defect it reports, then send the work back to the same
   orchestrator** for a re-quote. Repeat until it reports no blocking
   defect.
6. **Only then archive the ticket and deliver the commit message.** A ticket
   on a roadmap has its node recolored and its status updated in the
   archiving change ([TICKETLIFECYCLE.md](../../.distant/ticket/TICKETLIFECYCLE.md) §8).
7. **When the ticket names lanes, launch one worker per lane, in parallel**
   ([AgentConduct.md](../../.distant/dev-sync/AgentConduct.md) §4.3). You
   are the lead:
   - **The orchestrator goes first.** It freezes the interfaces the lanes
     share, in the spec, before any worker starts.
   - **Launch every ready lane in one message.** Each is an Agent call with
     `isolation: "worktree"`, which writes its copy under
     `.claude/worktrees/` at the HTBS root. Add `.claude/worktrees/` to the
     root `.gitignore` in the change that first runs lanes.
   - **A lane owns only files of the root repository** (`src/`, `tests/`,
     `.config/`, `pixi.toml`). A worktree does not copy the mounts, so you
     make the `.agent/` and ticket edits yourself, after the merge (owner,
     2026-12-09).
   - **Never write a lane's code yourself, and never merge a lane the
     orchestrator has not passed.** Send each defect to the worker that
     owns the lane.
   - **Once a lane is merged, remove its working copy and its branch**
     (`git worktree remove .claude/worktrees/agent-<id>`, then
     `git branch -D` its branch), before the orchestrator quotes the merged
     whole. `git worktree list` then shows the main tree only
     ([AgentConduct.md](../../.distant/dev-sync/AgentConduct.md) §4.5).
   - **One orchestrator quotes each lane, then the merged whole.** It makes
     the release call once, for the merged whole.

   Never split a ticket into two lanes that edit the same file.

Drafting, ranking or closing a ticket is orchestration already and
launches nobody. Why the pair exists:
[AgentConduct.md](../../.distant/dev-sync/AgentConduct.md) §4 and §4.1. This
block restates §4.1 on purpose: the orders bind only in the file every
session loads.

## When the owner says `update agent`

These are orders (owner, 2026-12-09; the pattern is
[SpecTree.md](../../.distant/dev-sync/SpecTree.md) §7). The request is the
permission. The work is what a shared mount changed, and nothing else.

1. **Find what moved.** Run `git -C .agent/.distant/<mount> fetch` and
   `cgitsync status` from this tree's root, and name each `.agent/.distant/`
   mount that is behind its remote. None is behind: find the commits each
   mount moved by since the local level was last brought up (the last
   `update agent` commit of `.agent/.local/.claude`, or
   `git -C .agent/.distant/<mount> reflog`). Nothing new and
   `pixi run agentic --check` clean: say so, and stop.
2. **Bring them up.** Run `git -C .agent/.distant/<mount> pull --ff-only`
   on each mount that is behind, and on no other repository. Never edit,
   merge into or push a shared mount. A mount that cannot fast-forward is
   reported and left alone.
3. **Read the diff**, `git -C .agent/.distant/<mount> diff <old>..<new>`,
   file by file.
4. **Re-derive the local level** from that diff only:
   - each fill-in whose `*Fills in:*` line names a changed pattern;
   - every [digest.md](../.localSpec/digest.md) line citing it;
   - the orders in this file, and the *Owner commands* table of
     [AgenticManifest.md](../.localSpec/AgenticManifest.md);
   - the manifest's spec files, when a shared spec file was added or
     removed.
5. **Ask, with `AskUserQuestion`, every choice the new pattern leaves to
   this project**, before writing it. A recommendation is never the answer.
6. **Check.** Run `pixi run agentic --check`, `pixi run lint`,
   `pixi run test`, the integrity guard and `cgitsync status` (`errors=0`).
   A local file that contradicts a pattern is a failure.
7. **Report.**
   - For each mount: the commits it moved by, one line each.
   - For each local file: what changed and the pattern change that caused
     it.
   - The questions asked and their answers.
   - One commit message for the local repositories.

**Never** change `src/` (a pattern that asks for code becomes a ticket),
bump a version, commit or push unless the owner asks.

## When the owner says `implement "CORR: @agent-dev"`

A file whose first line is `CORR:` or `CORRection:`, followed by
`@agent-dev` (or `@dev-agent`), holds a correction the owner left in the
file itself.

1. **Find every one in the current Operating Space**: every repository of
   the tree, never `.git/` or `.pixi/`.
2. **Resolve each as written**, in its own file. A `CMD:` line is a
   command. Ask with `AskUserQuestion` what a note leaves open, before the
   first edit.
3. **Remove the header and the note once resolved.** The file must be valid
   for its format again.
4. **If a resolution changes `src/`, it is an `implement`**, with the orders
   above. Otherwise run the gates (lint, test, `status`) and deliver the
   commit message yourself.
5. **List each correction and its resolution** in the report.

## When the owner says `transfer ticket`

These are orders (owner, 2026-12-09; the pattern is
[AgentConduct.md](../../.distant/dev-sync/AgentConduct.md) §4.4). The request
is the permission, and it is the one time an agent writes in another
Operating Space. It is never part of an `implement` run.

1. **List what waits.** Every file under
   `.agent/.local/.dev/DevTickets/dependencies/`, or the ones the owner
   named. None: say so and stop.
2. **Find each target.** The subfolder is the receiving Operating Space's
   name. Read its path, and where its own `DevTickets/` sits, from that
   Operating Space itself; ask the owner when it cannot be found for
   certain.
3. **Copy, and only that.** Each ticket, unchanged, to
   `DevTickets/shortTickets/<name>.md` of its target. A file of that name
   already there stops that ticket and is asked of the owner. Write nothing
   else there: no plan, no rank, no spec, no commit.
4. **Close it here.** Add one last line saying where it went and on which
   date, move it to `DevTickets/archive/.closedUserTicket/<YYYYMMDD>_<name>.md`,
   and remove an empty `dependencies/<name>/`.
5. **Report.** Each ticket, from where to where; the questions asked and
   their answers; one commit message for both sides, starting with
   `HydrologicalTwinBetaSeries-<version>`. No bump, commit or push unless
   the owner asks.

## When the owner says `write DevPlanTicket <object>`

These are orders (owner, 2026-12-09; the pattern is
[TICKETLIFECYCLE.md](../../.distant/ticket/TICKETLIFECYCLE.md) §9.1). It is
orchestration: it launches nobody, implements nothing and writes nothing
outside this tree.

1. **Give the object a file.** A request said in the session is written as a
   short ticket in `.agent/.local/.dev/DevTickets/shortTickets/`, in the
   owner's words.
2. **Read the whole pile**: every ticket of `openTickets/` and the roadmap of
   `DevTickets/Roadmap/` the object belongs to. The new plan agrees with
   them, or the ones it collides with change in the same run.
3. **Ask with `AskUserQuestion`** what changes the shape of the plan
   (branch, priority, a choice between designs) before writing. What the
   implementation will need decided goes into the plan under *Decisions for
   the owner*.
4. **Write the plan** as `<branch>_<priority>-<rank>[_<ROLE>]_<Name>_DevPlanTicket.md`
   with this project's branches and prefixes
   ([DevTickets/README.md](../.dev/DevTickets/README.md) §2), its
   `*Created:*` and `*Branch:*` lines, an abstract and a graph, *Decisions
   for the owner*, and a **Lanes** section, always: each lane with the files
   it alone owns (root-repository files only, as in `implement` step 7), the
   interfaces two lanes share, and the waves with their gates. A single lane
   says which file two lanes would both edit.
5. **Archive the object in the same change**: a short ticket to
   `archive/.closedUserTicket/`, a plan rewritten, split or superseded to
   `archive/` with its deep copy in `archive/.deepArchive/`.
6. **Report**: the plans written, renamed or archived, their lanes in one
   line each, the questions asked and answered, and one commit message. Run
   `pixi run agentic --check` first. No commit or push unless the owner
   asks.

## When the owner says `plan <goal>`

These are orders (owner, 2026-12-09; the pattern is
[TICKETLIFECYCLE.md](../../.distant/ticket/TICKETLIFECYCLE.md) §9.2). The
roles it writes are held by people, never the lanes of one `implement` run.

1. **Read** the goal, every open ticket, and the roadmap of this goal if one
   exists in `.agent/.local/.dev/DevTickets/Roadmap/`: then update it, and
   the owner saying `plan` acts as ORX for it.
2. **Ask with `AskUserQuestion`, never invent people**: how many `DEV`
   roles, what each holds, who holds `ORX` and each `DEV`, and the branch.
3. **Cut the goal into tickets, one role each.** Write a missing one as
   `write DevPlanTicket` does, lanes included; rename an existing one with
   its role. `ORX` holds the gates and the last ticket, which checks the
   goal.
4. **Write `DevTickets/Roadmap/<Goal>_Roadmap.md`** in the form of
   [TICKETLIFECYCLE.md](../../.distant/ticket/TICKETLIFECYCLE.md) §8, and
   **register it** in [DevTickets/README.md](../.dev/DevTickets/README.md)
   §2.1.
5. **Report**: the roadmap, the tickets written or renamed, the questions
   asked and answered, and one commit message. No commit or push unless the
   owner asks.

## Before committing — the eight steps

Do all of them as part of the change, not as a follow-up. **Each step's
command and detail are in [htbs-dev.md](../.dev/htbs-dev.md)**; the shape
and the reason are [AgentConduct.md](../../.distant/dev-sync/AgentConduct.md) §1.
HTBS is laid out as ComplexGitSync is: `pixi.toml` holds the version,
`pyproject.toml` the build.

1. `pixi run lint` and `pixi run test` must both pass.
2. Build counter: none yet (`audit.md`); nothing to do until HTBS has one.
3. `cgitsync status`, run from this tree's own root, must show `errors=0`, and the integrity guard (`tree_integrity.py`, a `pre-commit` hook in every repository of this tree) must find each touched repository clean.
4. Bump the version for every change under `src/`, `patch` at least: all four copies in one change, which `test_version.py` holds equal, until a `bump-version` task exists ([Versioning.md](../.dev/Versioning.md)); nothing automatic writes one: there is no CI.
5. User guide: none yet; nothing to rebuild.
6. Update `AdditionalSpecs.md` if a responsibility moved between components.
7. Update every document the doc-impact map names for the change, in the same change: `src/` is the reference, and a document names nothing `src/` lacks. The README stays user-facing, at most 250 lines.
8. Deliver **one** commit message (`HydrologicalTwinBetaSeries-<version>`, three lines, with no apostrophe, double quote, backtick or `$`), used unchanged in every repository touched; never push without being asked.

The plans are in [DevTickets/](../.dev/DevTickets/README.md). The
attribution rules (an agent is never credited on a commit; the public front
uses `vendor-name` and `model-name`) are filled in in
[htbs-dev.md](../.dev/htbs-dev.md).

## Architecture boundary

What HTBS is made of, and what it may and may not write, is in
[AdditionalSpecs.md](../.localSpec/AdditionalSpecs.md). Data flow (target):
`invariant DATA → forward model (CaWaQS) → output DATA → HTAS hypercube →
compare with the reference`.

## Document conventions

Follow [DOCSTYLE.md](../../.distant/documentation/DOCSTYLE.md) for every
Markdown document in the private spec tree: abstract first, mermaid graph,
audience separation, one authoritative file per purpose. Every created
document opens with a `*Created: YYYY-MM-DD*` line, and a local spec with a
`*Fills in:*` line. The root `README.md` is the user's front page and opens
with the project's name and purpose instead.

Planning tickets carry a filename lifecycle and a `*Branch:*` line, both in
[TICKETLIFECYCLE.md](../../.distant/ticket/TICKETLIFECYCLE.md); this
project's branches and prefixes are in
[DevTickets/README.md](../.dev/DevTickets/README.md).
