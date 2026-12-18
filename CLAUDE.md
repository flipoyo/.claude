# ComplexGitSync

*Created: 2026-08-31*

*Fills in: ../../.distant/dev-sync/SpecTree.md*

## Abstract — read this first

**What this document is.** The map for anyone — human or coding agent —
doing development work in this repo: what to load first, where each kind of
rule lives, and the titles of the eight steps that finish a change. It holds
no command and no rule that is stated elsewhere.

**Why it exists.** The rules used to be written here, in full, and again in
three other files, and the copies drifted. Every agentic topic now has a
shared *pattern* in `.agent/.distant/` and, where this project makes a
choice, one short *fill-in* in `.agent/.local/` that opens with a
`*Fills in:*` line ([SpecTree.md](../../.distant/dev-sync/SpecTree.md) §2).
This file is the way in.

**What you will find.** What the project is, the two installs, the layout of
the two levels, what to do when the owner says one of the commands that
`pixi run agentic --help` lists (`implement`, `update agent`, `transfer ticket`,
`write DevPlanTicket`, `plan`), the eight checklist steps, and the few rules that have no
other home.

**Who it is for.** Anyone changing code or docs in this repo. End users only
need [README.md](../../../README.md); this file is for development.

**What you need to do with it.** **Load [digest.md](../.localSpec/digest.md)
in full, now:** it is every `MUST`/`NEVER` rule this spec tree states, one
line each, short enough to read in a session's opening moments, so a rule
like "an agent is never credited on a commit" sits in view instead of two
hops behind a pointer. Then follow the steps below, and read the fill-in a
step points to.

```mermaid
graph TD
    CLAUDE["CLAUDE.md<br/>YOU ARE HERE"] -->|"load in full, every session"| DIGEST["digest.md"]
    CLAUDE -->|"'implement X': ask, work,<br/>launch the orchestrator"| PAIR["worker + orchestrator<br/>(gated: check-tickets)"]
    CLAUDE -->|"'update agent': pull the shared<br/>mounts, re-derive the local level"| UPD["fill-ins · digest · orders"]
    CLAUDE -->|"the eight steps"| DEV["cgitsync-dev.md<br/>(.dev)"]
    DEV --> VER["Versioning.md"]
    CLAUDE -->|"tickets"| TK["DevTickets/README.md"]
    CLAUDE -->|"architecture"| SPEC["AdditionalSpecs.md"]
    CLAUDE -->|"the patterns"| DIST[".agent/.distant/<br/>DevSpecs · AgentConduct<br/>SpecTree · TICKETLIFECYCLE · DOCSTYLE"]
    CLAUDE -->|"gate before commit"| CI["lint + test + status errors=0"]

    classDef here fill:#1565C0,color:#fff,stroke:#111,stroke-width:2px;
    class CLAUDE here;
```

---

`cgitsync` synchronises a multi-repository Git workspace (a tree of nested
repos) from a hand-written `.cgs` spec and a generated `.gts` state
snapshot. User-facing docs and CLI usage: [README.md](../../../README.md).
File formats: `.cgs` (hand-written topology, TOML), `.gts` (generated
snapshot), `.lgr` (generated local register / append-only sync ledger).

## Layout — the two installs and the two levels

- **`install.cgs`** (repository root) is the *user* install: the tool and
  its documentation. **`.config/cgitsync-alpha.cgs`** is the *developer*
  install: the same, plus every agentic mount and `.memory` at `.cgitsync`.
  It is what CI dogfoods and what you bootstrap from (`DevSpecs.md`, *Two
  installs*; the commands are in [cgitsync-dev.md](../.dev/cgitsync-dev.md)).
- `src/ComplexGitSync/` source; `tests/unit/`, `tests/integration/`;
  `examples/`; `docs/` (LaTeX, built PDFs tracked).
- **`.agent/`** is a plain directory, never a repository.
  [AgenticManifest.md](../.localSpec/AgenticManifest.md) is the one list of
  its mounts and spec files; `pixi run check-spectree` fails when it and the
  developer `.cgs` disagree. The path answers "may I edit this?":

| Under | Mount | Holds |
|---|---|---|
| `.agent/.distant/` — shared, **read-only** | `dev-sync` | [DevSpecs.md](../../.distant/dev-sync/DevSpecs.md), [AgentConduct.md](../../.distant/dev-sync/AgentConduct.md), [Versioning.md](../../.distant/dev-sync/Versioning.md), [SpecTree.md](../../.distant/dev-sync/SpecTree.md), the [AGENT.md](../../.distant/dev-sync/AGENT.md) template, [AgentDataContract.md](../../.distant/dev-sync/AgentDataContract.md) |
| | `ticket` | [TICKETLIFECYCLE.md](../../.distant/ticket/TICKETLIFECYCLE.md) |
| | `documentation` | [DOCSTYLE.md](../../.distant/documentation/DOCSTYLE.md) |
| `.agent/.local/` — **ours to write** | `.claude` | this file and `AGENT.md`, a pointer stating the reading order |
| | `.localSpec` | [AdditionalSpecs.md](../.localSpec/AdditionalSpecs.md) (architecture, the module table), [AGENT.md](../.localSpec/AGENT.md) (roles), [audit.md](../.localSpec/audit.md), [digest.md](../.localSpec/digest.md) |
| | `.dev` | [README.md](../.dev/README.md): the checklist ([cgitsync-dev.md](../.dev/cgitsync-dev.md)), [Versioning.md](../.dev/Versioning.md), and [DevTickets/](../.dev/DevTickets/README.md) — **private**; the public repository holds no tickets |

`CLAUDE.md` and `AGENT.md` at the project root are symbolic links into
`.agent/.local/.claude/`.

## When the owner says `implement <ticket>`

These are orders, not a description, and they come before the eight steps
(owner, 2026-10-09, PairRuleGate). Do them in this order.

1. **`implement <ticket>` is the explicit request for a subagent** that the
   harness's Agent tool asks for. Launching the orchestrator is not
   optional and needs no further permission.
2. **Read the ticket, then ask every open *Decisions for the owner* with
   `AskUserQuestion` before the first edit.** A recommendation is never the
   answer. A raise of a ceiling baseline is asked the same way.
3. **Implement as the worker**: code, tests, docs, `pixi run bump-build`.
   **Never** run `bump-version`, write a self-history record, or score your
   own work.
4. **Launch the orchestrator with the Agent tool, in the foreground.** Give
   it the ticket's name, every repository the diff touches, and the
   owner's answers. Tell it to quote the work against the eight steps,
   decide the version level, run `pixi run bump-version`, rebuild the PDFs,
   and write the record with `cgitsync self-history add`. Tell it to
   propose **one** commit message, to be used unchanged in every repository
   the diff touches. **Repeat to every worker and to the orchestrator that
   nobody writes outside this Operating Space** ([AgentConduct.md](../../.distant/dev-sync/AgentConduct.md)
   §4.4): work another Operating Space must do becomes a short ticket in
   `.agent/.local/.dev/DevTickets/dependencies/<that-space>/`, and nothing
   else. A diff that touches a path outside this tree is a blocking defect.
5. **Fix every defect it reports, then send the work back to the same
   orchestrator** for a re-quote. Repeat until it reports no blocking
   defect.
6. **Only then archive the ticket and deliver the commit message.**
   `pixi run check-tickets` and `cgitsync commit` refuse a planning ticket
   archived without its orchestrator's record. If the ticket carries a role (`DEV1`,
   `DEV2`, `ORX`) it is on a roadmap: read `DevTickets/Roadmap/` before the first edit, and in the archiving change
   recolor its node and update its status, as [TICKETLIFECYCLE.md](../../.distant/ticket/TICKETLIFECYCLE.md) §8 says.
7. **When the ticket names lanes, launch one worker per lane, in parallel**
   ([AgentConduct.md](../../.distant/dev-sync/AgentConduct.md) §4.3). You
   are the lead:
   - **The orchestrator goes first.** It freezes the interfaces the lanes
     share, in the spec, before any worker starts.
   - **Launch every ready lane in one message.** Each is an Agent call with
     `isolation: "worktree"`.
   - **A lane owns only files of the root repository** (`src/`, `tests/`,
     `scripts/`). A worktree does not copy the nested repositories, so you
     make the `docs/`, `.agent/` and ticket edits yourself, after the merge
     (owner, 2026-12-02).
   - **Never write a lane's code yourself, and never merge a lane the
     orchestrator has not passed.** Send each defect to the worker that
     owns the lane.
   - **Once a lane is merged, remove its working copy and its branch**
     (`git worktree remove .claude/worktrees/agent-<id>`, then
     `git branch -D` its branch), before the orchestrator quotes the merged
     whole. `git worktree list` then shows the main tree only. A copy left
     behind becomes a gitlink to an unpushed commit at the next
     `git add --all`: this is what broke `HT-BETA` in 9.1.0 and 9.2.0
     ([AgentConduct.md](../../.distant/dev-sync/AgentConduct.md) §4.5,
     owner, 2026-12-04).
   - **One orchestrator quotes each lane, then the merged whole.** It makes
     the release call once, for the merged whole.

   Never split a ticket into two lanes that edit the same file.

Drafting, ranking or closing a ticket is orchestration already and
launches nobody. Why the pair exists and why it is written as orders:
[AgentConduct.md](../../.distant/dev-sync/AgentConduct.md) §4 and §4.1. This
block restates §4.1 on purpose, as this project's exception (owner,
2026-10-09): the orders bind only in the file every session loads.

## When the owner says `update agent`

These are orders (owner, 2026-12-02; the pattern is
[SpecTree.md](../../.distant/dev-sync/SpecTree.md) §7). The request is the
permission. The work is what a shared mount changed, and nothing else.

1. **Find what moved.** Run `cgitsync status` from this tree's root, and
   name each `private/distant` row that is behind. None is behind: find the
   commits each mount moved by since the local level was last brought up
   (`git -C .agent/.distant/<mount> reflog`). Nothing new and
   `pixi run check-spectree` clean: say so, and stop.
2. **Bring them up.** Run `git -C .agent/.distant/<mount> pull --ff-only`
   on each mount that is behind, and on no other repository (owner,
   2026-12-02). Never edit, merge into or push a shared mount. A mount that
   cannot fast-forward is reported and left alone.
3. **Read the diff**, `git -C .agent/.distant/<mount> diff <old>..<new>`,
   file by file.
4. **Re-derive the local level** from that diff only:
   - each fill-in whose `*Fills in:*` line names a changed pattern;
   - every [digest.md](../.localSpec/digest.md) line citing it;
   - the orders in this file;
   - [AgenticManifest.md](../.localSpec/AgenticManifest.md), when a shared
     spec file was added or removed.
5. **Ask, with `AskUserQuestion`, every choice the new pattern leaves to
   this project**, before writing it. A recommendation is never the answer.
6. **Check.** Run `pixi run check-spectree`, `pixi run lint`,
   `pixi run test` and `cgitsync status` (`errors=0`). A local file that
   contradicts a pattern is a failure.
7. **Report.**
   - For each mount: the commits it moved by, one line each.
   - For each local file: what changed and the pattern change that caused
     it.
   - The questions asked and their answers.
   - One commit message for the local repositories.

**Never** change `src/` (a pattern that asks for code becomes a ticket),
bump a version, commit or push unless the owner asks.

## When the owner says `implement "CORR: @agent-dev"`

These are orders too (owner, 2026-10-29). A file whose first line is `CORR:` or `CORRection:`, followed by
`@agent-dev` (the owner also writes `@dev-agent`), holds a correction the owner left in the file itself.

1. **Find every one in the current Operating Space**: every repository of the tree, never `.git/` or `.pixi/`.
2. **Resolve each as written**, in its own file. A `CMD:` line is a command. Ask with `AskUserQuestion`
   what a note leaves open, before the first edit.
3. **Remove the header and the note once resolved.** The file must be valid for its format again.
4. **If a resolution changes `src/`, it is an `implement`**, with the orders above. Otherwise run the gates
   (lint, test, `status`) and deliver the commit message yourself.
5. **List each correction and its resolution** in the report, so the owner can check every one.

## When the owner says `transfer ticket`

These are orders (owner, 2026-12-02; the pattern is
[AgentConduct.md](../../.distant/dev-sync/AgentConduct.md) §4.4). The request is
the permission, and it is the one time an agent writes in another Operating
Space. It is never part of an `implement` run.

1. **List what waits.** Every file under
   `.agent/.local/.dev/DevTickets/dependencies/`, or the ones the owner
   named. None: say so and stop.
2. **Find each target.** The subfolder is the receiving Operating Space's
   name. Read its path, and where its own `DevTickets/` sits, from that
   Operating Space itself; ask the owner when it cannot be found for certain.
3. **Copy, and only that.** Each ticket, unchanged, to
   `DevTickets/shortTickets/<name>.md` of its target. A file of that name
   already there stops that ticket and is asked of the owner. Write nothing
   else there: no plan, no rank, no spec, no commit.
4. **Close it here.** Add one last line saying where it went and on which
   date, move it to `DevTickets/archive/.closedUserTicket/<YYYYMMDD>_<name>.md`,
   and remove an empty `dependencies/<name>/`.
5. **Report.** Each ticket, from where to where; the questions asked and
   their answers; one commit message for both sides, starting with
   `cgitsync-<version>`. No bump, commit or push unless the owner asks.

## When the owner says `write DevPlanTicket <object>`

These are orders (owner, 2026-12-02; the pattern is
[TICKETLIFECYCLE.md](../../.distant/ticket/TICKETLIFECYCLE.md) §9.1). It is
orchestration: it launches nobody, implements nothing and writes nothing
outside this tree.

1. **Give the object a file.** A request said in the session is written as a
   short ticket in `.agent/.local/.dev/DevTickets/shortTickets/`, in the
   owner's words.
2. **Read the whole pile**: every ticket of `openTickets/` and the roadmap of
   `DevTickets/Roadmap/` the object belongs to. The new plan agrees with them,
   or the ones it collides with change in the same run.
3. **Ask with `AskUserQuestion`** what changes the shape of the plan (branch,
   priority, a choice between designs) before writing. What the
   implementation will need decided goes into the plan under *Decisions for the
   owner*.
4. **Write the plan** as `<branch>_<priority>-<rank>[_<ROLE>]_<Name>_DevPlanTicket.md`
   with this project's branches and prefixes ([DevTickets/README.md](../.dev/DevTickets/README.md) §2),
   its `*Created:*` and `*Branch:*` lines, an abstract and a graph, *Decisions
   for the owner*, and a **Lanes** section, always: each lane with the files it
   alone owns, the interfaces two lanes share, and the waves with their gates.
   A single lane says which file two lanes would both edit.
5. **Archive the object in the same change**: a short ticket to
   `archive/.closedUserTicket/`, a plan rewritten, split or superseded to
   `archive/` with its deep copy in `archive/.deepArchive/`.
6. **Report**: the plans written, renamed or archived, their lanes in one line
   each, the questions asked and answered, and one commit message. Run
   `pixi run check-tickets` and `pixi run check-spectree` first. No commit or
   push unless the owner asks.

## When the owner says `plan <goal>`

These are orders (owner, 2026-12-02; the pattern is
[TICKETLIFECYCLE.md](../../.distant/ticket/TICKETLIFECYCLE.md) §9.2). The roles
it writes are held by people, never the lanes of one `implement` run.

1. **Read** the goal, every open ticket, and the roadmap of this goal if one
   exists in `.agent/.local/.dev/DevTickets/Roadmap/`: then update it, and the
   owner saying `plan` acts as ORX for it.
2. **Ask with `AskUserQuestion`, never invent people**: how many `DEV` roles,
   what each holds, who holds `ORX` and each `DEV`, and the branch.
3. **Cut the goal into tickets, one role each.** Write a missing one as
   `write DevPlanTicket` does, lanes included; rename an existing one with its
   role. `ORX` holds the gates and the last ticket, which checks the goal.
4. **Write `DevTickets/Roadmap/<Goal>_Roadmap.md`** in the form of
   [TICKETLIFECYCLE.md](../../.distant/ticket/TICKETLIFECYCLE.md) §8, and
   **register it** in [DevTickets/README.md](../.dev/DevTickets/README.md) §2.1.
5. **Report**: the roadmap, the tickets written or renamed, the questions
   asked and answered, and one commit message. No commit or push unless the
   owner asks.

## When the owner says `merge request <FROM> <TO> <NAME> following roadmap <GOAL>`

This session runs in the project MetaDevSpace (repository protoTw, branch HT-BETA). Follow `.agent/.local/.localSpec/MetaDevSpace.md` §3,
in its order, and nothing else:

1. `pixi run xos transfer <FROM> <TO> <NAME>`; read the dry run; then the same with `--apply`. If it stops
   (unknown OSp, name taken, missing branch), stop and ask the owner.
2. If MetaDevSpace §1 gives `<TO>`'s line owner a standing agreement, or the owner says it was given for this
   ticket: in `<TO>`'s worktree (`pixi run xos open <TO>`), do `write DevPlanTicket` from the new short ticket
   (TICKETLIFECYCLE §9.1), after reading `<TO>`'s own CLAUDE.md and `.localSpec` (`xos open <TO> --repo .claude`,
   `--repo .localSpec`) and the roadmap `<GOAL>` whole (`pixi run xos roadmap <GOAL>`). Otherwise stop here and
   say who must say `write DevPlanTicket` in `<TO>`.
3. In the roadmap's own worktree, update `<GOAL>`'s row of that ticket: its new name and status.
4. Report as MetaDevSpace §3 step 4 says, then `pixi run xos status`. No commit, no push, unless the owner asks.

Never switch a mount's branch, never merge, never write a worktree no step above names.

## Before committing — the eight steps

Do all of them as part of the change, not as a follow-up. **Each step's
command and detail are in [cgitsync-dev.md](../.dev/cgitsync-dev.md)**; the
shape and the reason are [AgentConduct.md](../../.distant/dev-sync/AgentConduct.md) §1.

1. `pixi run lint` and `pixi run test` must both pass.
2. `pixi run bump-build` for any change under `src/`.
3. `cgitsync status`, run from this tree's own root, must show `errors=0`.
4. `pixi run bump-version {major,minor,patch}` after every `bump-build`, `patch` at least (or `cgitsync version bump {patch,minor,major}`, which runs it across the tree).
5. Rebuild the docs PDFs after every `bump-version` and every docs change.
6. Update `AdditionalSpecs.md`'s architecture section if module responsibility moved.
7. Document any new CLI command in the user guide and the API docs; never in `README.md`.
8. Deliver **one** commit message (`cgitsync-<version>`, three lines), used unchanged in every repository touched; never push without being asked. First run `python3 .agent/.distant/dev-sync/scripts/tree_integrity.py` in every repository touched, for every change: while it refuses, no message is delivered ([AgentConduct.md](../../.distant/dev-sync/AgentConduct.md) §4.5). It holds **no quote character**: no apostrophe, no double quote, no backtick and no `$`, because the owner commits it from a shell ([AgentConduct.md](../../.distant/dev-sync/AgentConduct.md) §2). Check it before delivering it.

The plans are in [DevTickets/](../.dev/DevTickets/README.md). The data
contract and the attribution rules (an agent is never credited on a commit;
the public front uses `vendor-name` and `model-name`) are filled in in
[cgitsync-dev.md](../.dev/cgitsync-dev.md).

## Architecture boundary

The module responsibilities, the ring model and the single-implementation
rules (`parse_repo_id()`, `git_branch.py`, `git_runner.py`,
`universal_clock.py`, the CLI mirroring the Python API) are in
[AdditionalSpecs.md](../.localSpec/AdditionalSpecs.md), *Responsibility
boundaries*. Data flow: `CLI / Python caller → ComplexGitSyncClient →
cgs_format.py → CgsDocument → GitTree → orchestre/ → registry.py /
operations/ → GitRepo / git_runner.py`.

## Document conventions

Follow [DOCSTYLE.md](../../.distant/documentation/DOCSTYLE.md) for every
Markdown document in this repo — abstract first, mermaid graph, audience
separation, length, one authoritative file per purpose. Every created
document opens with a `*Created: YYYY-MM-DD*` line, and a local spec with a
`*Fills in:*` line.

**One exception (owner, 2026-10-02): the project's root `README.md`.** It is
the user's front page, so it opens with the tool's name and what it is for,
not with an abstract and graph. It stays short and user-facing — step 7 says
what it holds and what it never does. Every other Markdown document, every
other `README.md` included, follows DOCSTYLE §1.

Planning tickets carry a filename lifecycle and a `*Branch:*` line, both in
[TICKETLIFECYCLE.md](../../.distant/ticket/TICKETLIFECYCLE.md); this
project's branches and prefixes are in
[DevTickets/README.md](../.dev/DevTickets/README.md).
