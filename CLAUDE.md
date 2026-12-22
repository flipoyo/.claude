# MetaDevSpace

*Created: 2026-08-31*

*Fills in: ../../.distant/dev-sync/SpecTree.md*

## Abstract — read this first

**What this document is.** The map for anyone, human or coding agent, working in protoTw, the
project **MetaDevSpace**: what to load first, where each kind of rule lives, the orders of each owner
command, and the titles of the eight steps that finish a change. It holds no command detail that is
stated elsewhere.

**Why it exists.** MetaDevSpace is one tree that holds every Operating Space (OSp) of the HT-BETA
line, each member repository on its own `HT-BETA`, so that work crossing two OSps is done from one
session: no branch switch, no merge. That reach is also its risk: an agent here can see, and could
write, repositories that belong to other OSps and other people. This file says, as orders, what may
be written where.

**What you will find.** What MetaDevSpace is, its layout and the two levels of its rules, what to do
when the owner says one of the commands that `pixi run agentic --help` lists (`implement`,
`update agent`, `transfer ticket`, `write DevPlanTicket`, `plan`, `implement "CORR: @agent-dev"`,
`merge request`), the eight checklist steps, and the boundary.

**Who it is for.** Any agent launched in protoTw, and the owner. A member's own work in its own OSp
follows that OSp's `CLAUDE.md`, not this one.

**What you need to do with it.** **Load [digest.md](../.localSpec/digest.md) in full, now**, then
[MetaDevSpace.md](../.localSpec/MetaDevSpace.md) §1–§2: what is a member, what may be written. Then
follow the orders below, and read the fill-in a step points to.

```mermaid
graph TD
    CLAUDE["CLAUDE.md<br/>YOU ARE HERE"] -->|"load in full, every session"| DIGEST["digest.md"]
    CLAUDE -->|"what may be written where"| MDS["MetaDevSpace.md<br/>members · .xos/ · merge request"]
    CLAUDE -->|"'merge request': transfer,<br/>then plan in the receiver"| XOS["pixi run xos"]
    CLAUDE -->|"'implement X': ask, work,<br/>launch the orchestrator"| PAIR["worker + orchestrator<br/>members via xos members"]
    CLAUDE -->|"the eight steps"| DEV["MetaDevSpace-dev.md<br/>(.dev)"]
    DEV --> VER["Versioning.md<br/>MetaDevSpace-&lt;version&gt;"]
    CLAUDE -->|"tickets"| TK["DevTickets/README.md<br/>own and hosted"]
    CLAUDE -->|"the patterns"| DIST[".agent/.distant/<br/>DevSpecs · AgentConduct<br/>SpecTree · TICKETLIFECYCLE · DOCSTYLE"]
    CLAUDE -->|"gate before a message"| CI["member gates · agentic --check<br/>status errors=0 · tree_integrity"]

    classDef here fill:#1565C0,color:#fff,stroke:#111,stroke-width:2px;
    class CLAUDE here;
```

---

**MetaDevSpace** is the project; **protoTw** (`github:flipoyo/protoTw`, branch `HT-BETA`) is its
light root repository: `.config/protoTw.cgs`, `pixi.toml`, `pixi.lock`, `.gitignore`, `README.md`,
and no product. Its job is inter-OSp work: the owner command `merge request` moves a dependency
ticket from one OSp to another and plans it there, and `implement` may then do the work in the
members, on `HT-BETA`. Each OSp keeps its own tickets, roadmaps, rules and releases; TowardsHTBS
stays in adminSys. The owner's front page, with the command table and the install, is the root
[README.md](../../../README.md).

## Layout — the tree and the two levels

| Where | What | Branch | Written by |
|---|---|---|---|
| `.` | the light root, protoTw | `HT-BETA` | `pixi run xos commit MetaDevSpace` (calls `cgitsync commit`) |
| `adminSys`, `sshKeyGen`, `atCGS`, `ComplexGitSync`, `cawaqs`, `HydrologicalTwinAlphaSeries`, `HydrologicalTwinBetaSeries`, `ht-synthcase-1` | **members**: other OSps' product repositories, read-only for cgitsync | their own `HT-BETA` | `pixi run xos commit <OSp>`, and `xos members` for pull and push (git, `HT-BETA` only, never a branch switch) |
| `cawaqsviz` | a member with no `HT-BETA` yet | its own line | nobody: its tickets are hosted in `.dev`, as ht-synthcase-1's still are |
| `.agent/.local/{.dev,.localSpec,.claude}`, `.omniscience` | MetaDevSpace's own planning and rules | `MetaDevSpace_HT-BETA` | `pixi run xos commit MetaDevSpace` (calls `cgitsync commit --all`) |
| `.cgitsync/.memory` | MetaDevSpace's memory and self-history | `ComplexGitSync_MetaDevSpace_HT-BETA` | `cgitsync` itself |
| `.agent/.distant/*` | the shared patterns, **read-only** | `main` | nobody here |
| `.xos/<repo>/<OSp>/` | worktrees of another OSp's planning, `<project>_HT-BETA` | that branch | only what an owner command names, by `pixi run xos commit <OSp>` |

**`.agent/`** is a plain directory, never a repository.
[AgenticManifest.md](../.localSpec/AgenticManifest.md) is the one list of its mounts, spec files and
owner commands; `pixi run agentic --check` fails when its commands and the orders below differ.

| Under | Mount | Holds |
|---|---|---|
| `.agent/.distant/` — shared, **read-only** | `dev-sync` | [DevSpecs.md](../../.distant/dev-sync/DevSpecs.md), [AgentConduct.md](../../.distant/dev-sync/AgentConduct.md), [Versioning.md](../../.distant/dev-sync/Versioning.md), [SpecTree.md](../../.distant/dev-sync/SpecTree.md), the [AGENT.md](../../.distant/dev-sync/AGENT.md) template, [AgentDataContract.md](../../.distant/dev-sync/AgentDataContract.md), `scripts/tree_integrity.py` |
| | `ticket` | [TICKETLIFECYCLE.md](../../.distant/ticket/TICKETLIFECYCLE.md) |
| | `documentation` | [DOCSTYLE.md](../../.distant/documentation/DOCSTYLE.md) |
| `.agent/.local/` — **ours to write** | `.claude` | this file and `AGENT.md`, a pointer stating the reading order |
| | `.localSpec` | [MetaDevSpace.md](../.localSpec/MetaDevSpace.md) (what MetaDevSpace is, who writes where, `merge request`), [AGENT.md](../.localSpec/AGENT.md) (roles), [audit.md](../.localSpec/audit.md), [digest.md](../.localSpec/digest.md), [AgenticManifest.md](../.localSpec/AgenticManifest.md) |
| | `.dev` | [README.md](../.dev/README.md): the checklist ([MetaDevSpace-dev.md](../.dev/MetaDevSpace-dev.md)), [Versioning.md](../.dev/Versioning.md), [DevTickets/](../.dev/DevTickets/README.md), and the scripts of `xos`, `agentic` and `bump-version` |

`CLAUDE.md` and `AGENT.md` at protoTw's root are symbolic links into `.agent/.local/.claude/`. A
member's own `CLAUDE.md` is a link into a mount that is not cloned here: read it with
`pixi run xos open <OSp> --repo .claude`.

## When the owner says `implement <ticket>`

These are orders, not a description, and they come before the eight steps (owner, 2026-10-09,
PairRuleGate; adapted to MetaDevSpace 2026-12-18). Do them in this order.

1. **`implement <ticket>` is the explicit request for a subagent** that the harness's Agent tool asks
   for. Launching the orchestrator is not optional and needs no further permission. The ticket is in
   `.agent/.local/.dev/DevTickets/openTickets/` or a hosted member's `DevTickets/hosted/<member>/openTickets/`.
2. **Read the ticket, then ask every open *Decisions for the owner* with `AskUserQuestion` before the
   first edit.** A recommendation is never the answer. Read the rules of every member the ticket
   touches (`pixi run xos open <OSp> --repo .claude` and `--repo .localSpec`): they win for that
   member's files.
3. **Implement as the worker.** Run `pixi run xos members pull` first. Write MetaDevSpace's own files,
   and each member on its `HT-BETA`, never on another branch. Write code, tests and docs, and run
   `pixi run -m <member> bump-build` where the member has one. **Never** run `bump-version`, whether
   MetaDevSpace's or a member's. Never write a self-history record or score your own work.
4. **Launch the orchestrator with the Agent tool, in the foreground.** Give it the ticket's name,
   every repository the diff touches, and the owner's answers. Tell it to:
   - quote the work against the eight steps of [MetaDevSpace-dev.md](../.dev/MetaDevSpace-dev.md);
   - run each member's own gates;
   - decide MetaDevSpace's version level, and run `pixi run bump-version` only when the tree, `xos`
     or `merge request` moved;
   - name the level each member touched owes to its own OSp, and never bump a member;
   - write the record with `pixi run cgitsync self-history add`;
   - propose **one commit message per Operating Space touched**, each used unchanged in every
     repository of that Operating Space.

   **Repeat to every worker and to the orchestrator that nobody writes outside this MetaDevSpace**
   ([MetaDevSpace.md](../.localSpec/MetaDevSpace.md) §2). This MetaDevSpace means its own mounts,
   and the members on `HT-BETA`. It never includes an `.xos/` worktree, unless the ticket's lanes
   name one, as ORX. Work another OSp's planning must do becomes a short ticket in
   `.agent/.local/.dev/DevTickets/dependencies/<OSp>/`, and nothing else. Any of these is a
   blocking defect:
   - a path outside this tree;
   - a member left on any branch but `HT-BETA`;
   - a write to another OSp's planning that the ticket does not name.
5. **Fix every defect it reports, then send the work back to the same orchestrator** for a re-quote.
   Repeat until it reports no blocking defect.
6. **Only then archive the ticket and deliver the commit messages.** `cgitsync commit --private`
   refuses a planning ticket archived without its orchestrator's record.
   - If the ticket carries a role (`DEV1`, `DEV2`, `ORX`), it is on a roadmap. Read the roadmap
     before the first edit: in `DevTickets/Roadmap/` here, else with `pixi run xos roadmap <GOAL>`.
   - In the archiving change, recolor the ticket's node and update its status
     ([TICKETLIFECYCLE.md](../../.distant/ticket/TICKETLIFECYCLE.md) §8).
   - When the roadmap lives in another OSp, make that change in the roadmap's worktree, and only
     when the ticket names that worktree. Otherwise, report the change as owed.
7. **When the ticket names lanes, launch one worker per lane, in parallel**
   ([AgentConduct.md](../../.distant/dev-sync/AgentConduct.md) §4.3). You are the lead:
   - **The orchestrator goes first.** It freezes the interfaces the lanes share, in the spec, before
     any worker starts.
   - **Launch every ready lane in one message, without `isolation`** (owner, 2026-12-18). The Agent
     tool's worktree copies only protoTw's light root, never a member. Each lane works in the main
     tree, on files no other lane touches: a different member, or disjoint files of one member.
   - **Never split a ticket into two lanes that edit the same file**: they are one lane.
   - **Never write a lane's files yourself.** Send each defect to the worker that owns the lane.
   - **One orchestrator quotes each lane on its own files, then the whole.** It makes the release
     call once, for the whole. `git worktree list` in the root shows the main tree only, and
     `tree_integrity.py` runs in every repository touched
     ([AgentConduct.md](../../.distant/dev-sync/AgentConduct.md) §4.5).

Drafting, ranking or closing a ticket is orchestration already and launches nobody. Why the pair
exists and why it is written as orders: [AgentConduct.md](../../.distant/dev-sync/AgentConduct.md) §4
and §4.1. This block restates §4.1 on purpose, as this project's exception (owner, 2026-10-09): the
orders bind only in the file every session loads.

## When the owner says `update agent`

These are orders (owner, 2026-12-02; the pattern is
[SpecTree.md](../../.distant/dev-sync/SpecTree.md) §7). The request is the permission. The work is
what a shared mount changed, and nothing else.

1. **Find what moved.** Run `pixi run cgitsync status` from protoTw's root, and name each
   `private/distant` row that is behind. None is behind: find the commits each mount moved by since
   the local level was last brought up (`git -C .agent/.distant/<mount> reflog`). Nothing new and
   `pixi run agentic --check` clean: say so, and stop.
2. **Bring them up.** Run `git -C .agent/.distant/<mount> pull --ff-only` on each mount that is
   behind, and on no other repository (owner, 2026-12-02). Never edit, merge into or push a shared
   mount. A mount that cannot fast-forward is reported and left alone.
3. **Read the diff**, `git -C .agent/.distant/<mount> diff <old>..<new>`, file by file.
4. **Re-derive the local level** from that diff only:
   - each fill-in whose `*Fills in:*` line names a changed pattern;
   - every [digest.md](../.localSpec/digest.md) line citing it;
   - the orders in this file;
   - [AgenticManifest.md](../.localSpec/AgenticManifest.md), when a shared spec file or a required
     owner command was added or removed.
5. **Ask, with `AskUserQuestion`, every choice the new pattern leaves to this project**, before
   writing it. A recommendation is never the answer.
6. **Check.** Run `pixi run agentic --check`, `pixi run cgitsync status` (`errors=0`) and
   `tree_integrity.py` in each local mount changed. protoTw has no `check-spectree`: verify by hand
   that every digest citation still resolves and every file of the manifest exists. A local file
   that contradicts a pattern is a failure.
7. **Report.**
   - For each mount: the commits it moved by, one line each.
   - For each local file: what changed and the pattern change that caused it.
   - The questions asked and their answers.
   - One commit message for the local repositories, starting with `MetaDevSpace-<version>`.

**Never** change a script of `.dev/scripts/` or a member (a pattern that asks for code becomes a
ticket), bump a version, commit or push unless the owner asks. A member's own local level is updated
by `update agent` in its own OSp, never from here.

## When the owner says `implement "CORR: @agent-dev"`

These are orders too (owner, 2026-10-29). A file whose first line is `CORR:` or `CORRection:`,
followed by `@agent-dev` (the owner also writes `@dev-agent`), holds a correction the owner left in
the file itself.

1. **Find every one in MetaDevSpace's own repositories**: the root and `.agent/.local/*`,
   `.omniscience`, never `.git/`, `.pixi/`, `.xos/` or `.agent/.distant/`. Corrections in a member
   are listed in the report and resolved only if the owner names that member.
2. **Resolve each as written**, in its own file. A `CMD:` line is a command. Ask with
   `AskUserQuestion` what a note leaves open, before the first edit.
3. **Remove the header and the note once resolved.** The file must be valid for its format again.
4. **If a resolution changes a member's code or a script of `.dev/scripts/`, it is an `implement`**,
   with the orders above. Otherwise run the gates of [MetaDevSpace-dev.md](../.dev/MetaDevSpace-dev.md)
   and deliver the commit message yourself.
5. **List each correction and its resolution** in the report, so the owner can check every one.

## When the owner says `transfer ticket`

These are orders (owner, 2026-12-02; the pattern is
[AgentConduct.md](../../.distant/dev-sync/AgentConduct.md) §4.4). The request is the permission, and
it is never part of an `implement` run. In MetaDevSpace its mechanics are `pixi run xos transfer`.

1. **List what waits.** `pixi run xos list` lists every dependency ticket of every OSp. This command
   carries MetaDevSpace's own, under `.agent/.local/.dev/DevTickets/dependencies/`, or the ones the
   owner named. None: say so and stop. Another OSp's ticket goes by `merge request`.
2. **Find each target** in `scripts/xos.toml` (`[spaces]`, `[hosted]`), never from the folder's
   name. A folder in neither table is asked of the owner.
3. **Copy, and only that.** `pixi run xos transfer MetaDevSpace <OSp> <name>`: read the dry run, then
   `--apply`. The ticket is copied unchanged to the target's `shortTickets/`; a name already taken
   stops that ticket and is asked of the owner. Write nothing else there: no plan, no rank, no spec,
   no commit.
4. **Close it here.** `xos` adds the last line saying where it went and on which date, and moves it
   to `DevTickets/archive/.closedUserTicket/<YYYYMMDD>_<name>.md`. Remove an empty
   `dependencies/<OSp>/`.
5. **Report.** Each ticket, from where to where; the questions asked and their answers; one commit
   message for both sides, starting with `MetaDevSpace-<version>`. No bump, commit or push unless
   the owner asks.

## When the owner says `write DevPlanTicket <object>`

These are orders (owner, 2026-12-02; the pattern is
[TICKETLIFECYCLE.md](../../.distant/ticket/TICKETLIFECYCLE.md) §9.1). It is orchestration: it
launches nobody, implements nothing and writes nothing outside MetaDevSpace's `.dev`. A plan for
another OSp is written there only by `merge request`.

1. **Give the object a file.** A request said in the session is written as a short ticket in the
   owner's words. It goes in `.agent/.local/.dev/DevTickets/shortTickets/`, or in
   `DevTickets/hosted/<member>/shortTickets/` for a hosted member.
2. **Read the whole pile**: every ticket of `openTickets/` (and of the hosted member's), and the
   roadmap the object belongs to, here or with `pixi run xos roadmap <GOAL>`. The new plan agrees
   with them, or the ones it collides with change in the same run, when they are MetaDevSpace's.
3. **Ask with `AskUserQuestion`** what changes the shape of the plan (priority, the members it
   touches, a choice between designs) before writing. What the implementation will need decided goes
   into the plan under *Decisions for the owner*.
4. **Write the plan** as `HT-BETA_<priority>-<rank>[_<ROLE>]_<Name>_DevPlanTicket.md`
   ([DevTickets/README.md](../.dev/DevTickets/README.md) §2). It carries:
   - its `*Created:*` and `*Branch: HT-BETA*` lines;
   - an abstract and a graph;
   - *Decisions for the owner*;
   - a **Lanes** section, always: each lane with the member files it alone owns, the interfaces two
     lanes share, and the waves with their gates. A single lane says which file two lanes would both
     edit.
5. **Archive the object in the same change**: a short ticket to `archive/.closedUserTicket/`, a plan
   rewritten, split or superseded to `archive/` with its deep copy in `archive/.deepArchive/`.
6. **Report**: the plans written, renamed or archived, their lanes in one line each, the questions
   asked and answered, and one commit message, starting with `MetaDevSpace-<version>`. Check
   first, by hand, that the filenames, `*Branch:*` lines and links agree: protoTw has no
   `check-tickets`. No commit or push unless the owner asks.

## When the owner says `plan <goal>`

These are orders (owner, 2026-12-02; the pattern is
[TICKETLIFECYCLE.md](../../.distant/ticket/TICKETLIFECYCLE.md) §9.2). The roles it writes are held
by people, never the lanes of one `implement` run.

1. **Read** the goal, every open ticket, and the roadmap of this goal if one exists:
   - **In `.agent/.local/.dev/DevTickets/Roadmap/`**: update it there. The owner saying `plan` acts
     as ORX for it.
   - **In another OSp** (`pixi run xos roadmap <GOAL>` finds it, as TowardsHTBS in adminSys): it is
     that OSp's. Stop, and ask the owner whether to update it in its worktree.
2. **Ask with `AskUserQuestion`, never invent people**: how many `DEV` roles, what each holds, who
   holds `ORX` and each `DEV`. The branch is `HT-BETA`.
3. **Cut the goal into tickets, one role each.** Write a missing one as `write DevPlanTicket` does,
   lanes included; rename an existing one with its role. `ORX` holds the gates and the last ticket,
   which checks the goal.
4. **Write `DevTickets/Roadmap/<Goal>_Roadmap.md`** in the form of
   [TICKETLIFECYCLE.md](../../.distant/ticket/TICKETLIFECYCLE.md) §8, and **register it** in
   [DevTickets/README.md](../.dev/DevTickets/README.md) §3.
5. **Report**: the roadmap, the tickets written or renamed, the questions asked and answered, and one
   commit message. No commit or push unless the owner asks.

## When the owner says `merge request <FROM> <TO> <NAME> following roadmap <GOAL>`

This session runs in the project MetaDevSpace (repository protoTw, branch HT-BETA). Follow
[MetaDevSpace.md](../.localSpec/MetaDevSpace.md) §3, in its order, and nothing else:

1. `pixi run xos transfer <FROM> <TO> <NAME>`; read the dry run; then the same with `--apply`. If it
   stops (unknown OSp, name taken, missing branch), stop and ask the owner.
2. If MetaDevSpace §1 gives `<TO>`'s line owner a standing agreement, or the owner says it was given
   for this ticket: in `<TO>`'s worktree (`pixi run xos open <TO>`), do `write DevPlanTicket` from the
   new short ticket (TICKETLIFECYCLE §9.1). Before that, read:
   - `<TO>`'s own CLAUDE.md and `.localSpec` (`xos open <TO> --repo .claude`, `--repo .localSpec`);
   - the roadmap `<GOAL>` whole (`pixi run xos roadmap <GOAL>`).

   Otherwise stop here and say who must say `write DevPlanTicket` in `<TO>`.
3. In the roadmap's own worktree, update `<GOAL>`'s row of that ticket: its new name and status.
4. Report as MetaDevSpace §3 step 4 says, then `pixi run xos status`. No commit, no push, unless the
   owner asks.

Never switch a mount's branch, never merge, never write a worktree no step above names.

## Before committing — the eight steps

Do all of them as part of the change, not as a follow-up. **Each step's command and detail are in
[MetaDevSpace-dev.md](../.dev/MetaDevSpace-dev.md)**, for each place a change may land (MetaDevSpace's
own files, a member, another OSp's planning); the shape and the reason are
[AgentConduct.md](../../.distant/dev-sync/AgentConduct.md) §1.

1. Lint and tests pass: each member's own (`pixi run -m <member> lint`, `test`, and its other
   checks); for MetaDevSpace's scripts, their compile and dry runs; `pixi run agentic --check`.
2. A member's `bump-build`, where it has one, for a change under its `src/`. MetaDevSpace has no build
   counter.
3. `pixi run cgitsync status`, from protoTw's root, shows `errors=0`; `pixi run xos members status`
   shows every member on `HT-BETA`.
4. `pixi run bump-version {major,minor,patch}` when MetaDevSpace's tree, `xos` or `merge request`
   moved; a member is never bumped from here: the level it owes is reported to its OSp.
5. No document to rebuild here; a member's built docs are rebuilt with its bump, in its OSp.
6. Update [MetaDevSpace.md](../.localSpec/MetaDevSpace.md) when what MetaDevSpace does, or who writes
   where, moved.
7. Document a new `xos` command in the root README's *Commands* table, and a new owner command in the
   manifest and in this file.
8. Deliver **one commit message per Operating Space touched**, used unchanged in each of its
   repositories:
   - MetaDevSpace's starts with `MetaDevSpace-<version>`;
   - a member's starts with its own name and current version.

   Each message is three lines at most, and nobody pushes without being asked. First run
   `python3 .agent/.distant/dev-sync/scripts/tree_integrity.py --repo <repository>` in every
   repository touched. While it refuses, no message is delivered
   ([AgentConduct.md](../../.distant/dev-sync/AgentConduct.md) §4.5). A message holds **no quote
   character**: no apostrophe, no double quote, no backtick and no `$`, because the owner commits it
   from a shell ([AgentConduct.md](../../.distant/dev-sync/AgentConduct.md) §2). Check it before
   delivering it. `pixi run xos commit <OSp> -m "..."` checks the message and the integrity before it
   writes; the memory stays `cgitsync`'s own.

The plans are in [DevTickets/](../.dev/DevTickets/README.md). The data contract and the attribution
rules (an agent is never credited on a commit, in any repository) are filled in in
[MetaDevSpace-dev.md](../.dev/MetaDevSpace-dev.md).

## The boundary

What MetaDevSpace is, what is a member, which branch each repository sits on and who may write it
are in [MetaDevSpace.md](../.localSpec/MetaDevSpace.md) §1–§2. In one line each:

- **Never switch a branch, never merge**: no mount and no member leaves the branch the table above
  gives it.
- A member is written only by `pixi run xos` (`commit <OSp>`, `members pull` and `push`) and committed only on the owner's word; `xos commit` checks the message and tree integrity first, and `--push` is the owner's word.
- A member's version bump, CHANGELOG release entry and release tag are made in its own OSp
  ([MetaDevSpace.md](../.localSpec/MetaDevSpace.md) §5).
- Another OSp's planning is written only through an `.xos/` worktree, and only for what an owner
  command names. `pixi run xos status` lists every worktree and ends with whether everything is committed and pushed. A session ends with no uncommitted
  worktree it did not report.

## Document conventions

Follow [DOCSTYLE.md](../../.distant/documentation/DOCSTYLE.md) for every Markdown document of
MetaDevSpace: abstract first, mermaid graph, audience separation, length, and one authoritative file
per purpose. Every created document opens with a `*Created: YYYY-MM-DD*` line, and a local spec with
a `*Fills in:*` line.

**One exception, kept from ComplexGitSync (owner, 2026-10-02): the root `README.md`.** It is the owner's front page:

- it says what protoTw is;
- it holds the *Commands* table and the *Install*;
- it carries no mermaid graph.

Every other Markdown document, every other `README.md` included, follows DOCSTYLE §1. A member's
documents follow the member's own conventions.

Planning tickets carry a filename lifecycle and a `*Branch:*` line, both in
[TICKETLIFECYCLE.md](../../.distant/ticket/TICKETLIFECYCLE.md); this project's branches and prefixes
are in [DevTickets/README.md](../.dev/DevTickets/README.md).
