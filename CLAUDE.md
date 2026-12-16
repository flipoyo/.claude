# adminSys

*Created: 2026-12-01*

*Fills in: ../../.distant/dev-sync/SpecTree.md*

## Abstract — read this first

**What this document is.** The map for anyone, human or coding agent, doing development
work in this repo: what to load first, where each kind of rule lives, and the titles of
the eight steps that finish a change. It holds no command and no rule that is stated
elsewhere.

**Why it exists.** Every agentic topic has a shared *pattern* in `.agent/.distant/` and,
where this project makes a choice, one short *fill-in* in `.agent/.local/` that opens with
a `*Fills in:*` line ([SpecTree.md](../../.distant/dev-sync/SpecTree.md) §2). This file
is the way in. It was seeded from ComplexGitSync's on 2026-12-01, through HTAS's, and
adapted.

**What you will find.** What the project is, the developer install, the layout of the two
levels, what to do for each owner command that `pixi run agentic --help` lists
(`implement`, `update agent`, `transfer ticket`, `write DevPlanTicket`, `plan`), the eight
checklist steps, and the few rules that have no other home.

**Who it is for.** Anyone changing scripts or docs in this repo. Server admins go through
[README.md](../../../README.md).

**What you need to do with it.** **Load [digest.md](../.localSpec/digest.md) in full,
now:** it is every `MUST`/`NEVER` rule this spec tree states, one line each. Then follow
the steps below, and read the fill-in a step points to.

```mermaid
graph TD
    CLAUDE["CLAUDE.md<br/>YOU ARE HERE"] -->|"load in full, every session"| DIGEST["digest.md"]
    CLAUDE -->|"'implement X': ask, work,<br/>launch the orchestrator"| PAIR["worker + orchestrator"]
    CLAUDE -->|"'update agent': pull what moved,<br/>re-derive the local level"| DIST
    CLAUDE -->|"the eight steps"| DEV["as-dev.md<br/>(.dev)"]
    DEV --> VER["Versioning.md"]
    CLAUDE -->|"tickets"| TK["DevTickets/README.md"]
    CLAUDE -->|"architecture"| SPEC["AdditionalSpecs.md"]
    CLAUDE -->|"the patterns"| DIST[".agent/.distant/<br/>DevSpecs · AgentConduct<br/>SpecTree · TICKETLIFECYCLE · DOCSTYLE"]
    CLAUDE -->|"gate before commit"| CI["lint + sys detect + check-public<br/>+ status errors=0 + tree_integrity"]

    classDef here fill:#1565C0,color:#fff,stroke:#111,stroke-width:2px;
    class CLAUDE here;
```

---

adminSys administers Linux-like servers with one rule: what depends on the distribution
lives in `os/<family>/`, nothing else may know which one runs. In the DigitalTwin
infrastructure it installs the hardware level of the GATEs, the servers that host TWINs
(Operating Spaces with an atCGS gate); keys and identities belong to sshKeyGen and atCGS.
Its command line is `bin/sys` (bash) and, since 0.2.0, `asys`, the command line of the Python
package `adminsys` (ticket `AsPackage`, delivered on fakes, then run on a real Debian host by `Molo1Takeover`, archived; its interfaces are frozen in
[AdditionalSpecs.md](../.localSpec/AdditionalSpecs.md) §8). Admin-facing overview:
[README.md](../../../README.md).

## Layout — the developer install and the two levels

- **`.config/asys-dev-beta.cgs`** is the developer install on `HT-BETA`: the project,
  ComplexGitSync as a read-only tool, the `.omniscience` ledger, `.memory` at
  `.cgitsync`, the secrets repository `adminSys-secrets` at `secrets/` (a `private/local` mount
  the owner creates, git-crypt encrypted, locked until `pixi run genkey crypt-unlock secrets`, `git-crypt unlock` with a key file being only the way back; adminSys tracks nothing
  under it), and every agentic mount. Its header lists the install commands; the
  checklist is in [as-dev.md](../.dev/as-dev.md). **`.config/as.cgs`** is the server
  install (adminSys and sshKeyGen, on `main`, no agentic mount).
- `bin/sys`, `common/`, `lib/`, `os/<family>/`; the admin's docs are
  `README.md`, `CLASSIFICATION.md`, `docs/`, `TUTOS/`.
- **`.agent/`** is a plain directory, never a repository.
  [AgenticManifest.md](../.localSpec/AgenticManifest.md) is the one list of its mounts
  and spec files. The path answers "may I edit this?":

| Under | Mount | Holds |
|---|---|---|
| `.agent/.distant/` — shared, **read-only** | `dev-sync` | [DevSpecs.md](../../.distant/dev-sync/DevSpecs.md), [AgentConduct.md](../../.distant/dev-sync/AgentConduct.md), [Versioning.md](../../.distant/dev-sync/Versioning.md), [SpecTree.md](../../.distant/dev-sync/SpecTree.md), the [AGENT.md](../../.distant/dev-sync/AGENT.md) template, [AgentDataContract.md](../../.distant/dev-sync/AgentDataContract.md) |
| | `ticket` | [TICKETLIFECYCLE.md](../../.distant/ticket/TICKETLIFECYCLE.md) |
| | `documentation` | [DOCSTYLE.md](../../.distant/documentation/DOCSTYLE.md) |
| `.agent/.local/` — **ours to write** | `.claude` | this file and `AGENT.md`, a pointer stating the reading order |
| | `.localSpec` | [AdditionalSpecs.md](../.localSpec/AdditionalSpecs.md) (layout, OS boundary, security), [AGENT.md](../.localSpec/AGENT.md) (roles), [audit.md](../.localSpec/audit.md), [digest.md](../.localSpec/digest.md) |
| | `.dev` | [README.md](../.dev/README.md): the checklist ([as-dev.md](../.dev/as-dev.md)), [Versioning.md](../.dev/Versioning.md), and [DevTickets/](../.dev/DevTickets/README.md) — **private** |

`CLAUDE.md` and `AGENT.md` at the project root are symbolic links into
`.agent/.local/.claude/`. The `ComplexGitSync/` checkout is the tool, on `HT-BETA`:
never edit it from this tree. sshKeyGen is developed in its own Operating Space.

## When the owner says `implement <ticket>`

These are orders, not a description, and they come before the eight steps. Do them in
this order.

1. **`implement <ticket>` is the explicit request for a subagent** that the harness's
   Agent tool asks for. Launching the orchestrator is not optional and needs no further
   permission.
2. **Read the ticket, then ask every open *Decisions for the owner* with
   `AskUserQuestion` before the first edit.** A recommendation is never the answer.
3. **Implement as the worker**: scripts, docs, tests where they exist. **Never** run
   `cgitsync version bump` or `bump-version`, write a self-history record, or score your
   own work.
4. **Launch the orchestrator with the Agent tool, in the foreground.** Give it the
   ticket's name, every repository the diff touches, and the owner's answers. Tell it to
   quote the work against the eight steps, with a *Docs touched* and a *Ran on* line,
   decide the version level, run `cgitsync version bump <level>` from the tree's root,
   and write the record with `cgitsync self-history add`. Tell it to propose **one**
   commit message, to be used unchanged in every repository the diff touches.
5. **Fix every defect it reports, then send the work back to the same orchestrator** for
   a re-quote. Repeat until it reports no blocking defect.
6. **Only then archive the ticket and deliver the commit message.**
7. **When the ticket names lanes, you are the lead, not a worker.** Have the orchestrator
   freeze the shared interfaces in the spec first. Then launch **one worker per lane, all
   the ready lanes in one message**, each with the Agent tool, `isolation: "worktree"`
   and `run_in_background: true`. Give each worker its lane, the files it owns, the
   frozen interfaces, and the stubs it may use. **One orchestrator for the whole ticket**:
   continue it with `SendMessage` rather than launching a second. Send each defect to
   the worker that owns the lane. Merge a lane only after the orchestrator passes it,
   then remove its worktree and its branch before the orchestrator quotes the merged
   whole. Never write a lane's code yourself while it has a worker. **Check each
   worktree's base**: the harness may cut it from a stale `origin/HEAD`; when it does
   (`git log -1` in the worktree is not the committed HEAD), create the worktree yourself
   with `git worktree add .claude/worktrees/<lane> -b lane-<lane> HEAD` and tell the worker.
9. **Run the integrity guard before delivering a commit message**
   ([AgentConduct.md](../../.distant/dev-sync/AgentConduct.md) §4.5): you and the
   orchestrator both, from the root of every repository the diff touches (command in
   [as-dev.md](../.dev/as-dev.md) *Commands*). Tell the orchestrator so in its launch
   prompt. A refusal is a blocking defect: no commit message while it stands.
8. **Nobody writes outside this tree** ([AgentConduct.md](../../.distant/dev-sync/AgentConduct.md)
   §4.4). Repeat it in the launch prompt of the orchestrator and of every worker. Work
   another Operating Space must do becomes a short ticket in
   `.agent/.local/.dev/DevTickets/dependencies/<name>/`, named in the report; the
   orchestrator treats a diff outside this tree as a blocking defect. Only the owner
   command `transfer ticket` carries it over.

Drafting, ranking or closing a ticket is orchestration already and launches nobody. Why
the pair exists: [AgentConduct.md](../../.distant/dev-sync/AgentConduct.md) §4, §4.1;
the lanes: §4.3.

## When the owner says `update agent`

A shared pattern in `.agent/.distant/` has moved and this project's own level must follow
it. The request is the permission. Do these in order; the reason for each is
[SpecTree.md](../../.distant/dev-sync/SpecTree.md) §7.

1. **Find what moved.** `pixi run cgitsync fetch`, then `pixi run cgitsync status`: name
   each `private/distant` mount under `.agent/.distant/` that is behind. None behind
   and the last check clean: say so and stop. A mount already moved since the local
   level was last written counts too: compare its log with the dates of the local
   repositories' last commits.
2. **Bring them up**, only those: `git -C <mount> pull --ff-only`. Never edit, merge into
   or push a shared mount; one that cannot fast-forward is reported and left alone.
   **`ComplexGitSync/` is never fast-forwarded here**, although `cgitsync status` lists it
   as `private/distant`: it is the tool, not an agentic mount, and moves only by the
   owner's decision.
3. **Read the diff**, old commit to new, file by file. Only what moved is work.
4. **Re-derive the local level** from it: each fill-in whose `*Fills in:*` line names a
   changed pattern, every line of [digest.md](../.localSpec/digest.md) citing it, the
   owner-command orders in this file, and
   [AgenticManifest.md](../.localSpec/AgenticManifest.md) if a shared spec file was
   added or removed.
5. **Ask with `AskUserQuestion`** every choice the new pattern leaves to the project,
   before writing it.
6. **Check**: every link of the touched specs resolves, `pixi run cgitsync status` shows
   `errors=0`. A local file that contradicts a pattern is a failure.
7. **Report**: per mount, its commits in one line each; per local file, what changed and
   why; the questions and answers; one commit message for the local repositories.
   **No version bump, no commit, no push** unless the owner asks.

## When the owner says `transfer ticket`

These are orders ([AgentConduct.md](../../.distant/dev-sync/AgentConduct.md) §4.4). The
request is the permission, and it is the one time an agent writes in another Operating
Space. It is never part of an `implement` run; every launch prompt of an `implement` run
repeats that nobody writes outside this tree.

1. **List what waits.** Every file under `.agent/.local/.dev/DevTickets/dependencies/`, or
   the ones the owner named. None: say so and stop.
2. **Find each target.** The subfolder is the receiving Operating Space's name. Read its
   path, and where its own `DevTickets/` sits, from that Operating Space itself; ask the
   owner when it cannot be found for certain.
3. **Copy, and only that.** Each ticket, unchanged, to `DevTickets/shortTickets/<name>.md`
   of its target. A file of that name already there stops that ticket and is asked of the
   owner. Write nothing else there: no plan, no rank, no spec, no commit.
4. **Close it here.** Add one last line saying where it went and on which date, move it to
   `DevTickets/archive/.closedUserTicket/<YYYYMMDD>_<name>.md`, and remove an empty
   `dependencies/<name>/`.
5. **Report.** Each ticket, from where to where; the questions asked and their answers; one
   commit message for both sides, starting with `adminSys-<version>`. No bump, commit or
   push unless the owner asks.

## When the owner says `write DevPlanTicket <object>`

These are orders ([TICKETLIFECYCLE.md](../../.distant/ticket/TICKETLIFECYCLE.md) §9.1).
It is orchestration: it launches nobody, implements nothing and writes nothing outside
this tree.

1. **Give the object a file.** A request said in the session is written as a short ticket
   in `.agent/.local/.dev/DevTickets/shortTickets/`, in the owner's words.
2. **Read the whole pile**: every ticket of `openTickets/` and the roadmap of
   `DevTickets/Roadmap/` the object belongs to. The new plan agrees with them, or the ones
   it collides with change in the same run.
3. **Ask with `AskUserQuestion`** what changes the shape of the plan (branch, priority, a
   choice between designs) before writing. What the implementation will need decided goes
   into the plan under *Decisions for the owner*.
4. **Write the plan** as `<branch>_<priority>-<rank>[_<ROLE>]_<Name>_DevPlanTicket.md` with
   this project's branch and prefix ([DevTickets/README.md](../.dev/DevTickets/README.md)
   §2), its `*Created:*` and `*Branch:*` lines, an abstract and a graph, *Decisions for
   the owner*, and a **Lanes** section, always: each lane with the files it alone owns,
   the interfaces two lanes share, and the waves with their gates. A single lane says
   which file two lanes would both edit. Work for another Operating Space is not a lane:
   it is a ticket in `DevTickets/dependencies/<name>/`.
5. **Archive the object in the same change**: a short ticket to
   `archive/.closedUserTicket/`, a plan rewritten, split or superseded to `archive/` with
   its deep copy in `archive/.deepArchive/`.
6. **Report**: the plans written, renamed or archived, their lanes in one line each, the
   questions asked and answered, and one commit message. No commit or push unless the
   owner asks.

## When the owner says `plan <goal>`

These are orders ([TICKETLIFECYCLE.md](../../.distant/ticket/TICKETLIFECYCLE.md) §9.2). The
roles it writes are held by people, never the lanes of one `implement` run.

1. **Read** the goal, every open ticket, and the roadmap of this goal if one exists in
   `.agent/.local/.dev/DevTickets/Roadmap/`: then update it, and the owner saying `plan`
   acts as ORX for it.
2. **Ask with `AskUserQuestion`, never invent people**: how many `DEV` roles, what each
   holds, who holds `ORX` and each `DEV`, and the branch.
3. **Cut the goal into tickets, one role each.** Write a missing one as `write
   DevPlanTicket` does, lanes included; rename an existing one with its role. `ORX` holds
   the gates and the last ticket, which checks the goal.
4. **Write `DevTickets/Roadmap/<Goal>_Roadmap.md`** in the form of
   [TICKETLIFECYCLE.md](../../.distant/ticket/TICKETLIFECYCLE.md) §8, and **register it**
   in [DevTickets/README.md](../.dev/DevTickets/README.md).
5. **Report**: the roadmap, the tickets written or renamed, the questions asked and
   answered, and one commit message. No commit or push unless the owner asks.

## When the owner says `implement "CORR: @agent-dev"`

A file whose first line is `CORR:` or `CORRection:`, followed by `@agent-dev` (or
`@dev-agent`), holds a correction the owner left in the file itself.

1. **Find every one in the current Operating Space**: every repository of the tree,
   never `.git/` or `.pixi/`.
2. **Resolve each as written**, in its own file. A `CMD:` line is a command. Ask with
   `AskUserQuestion` what a note leaves open, before the first edit.
3. **Remove the header and the note once resolved.**
4. **If a resolution changes a script, it is an `implement`**, with the orders above.
   Otherwise run the gates and deliver the commit message yourself.
5. **List each correction and its resolution** in the report.

## Before committing — the eight steps

Do all of them as part of the change, not as a follow-up. **Each step's command and
detail are in [as-dev.md](../.dev/as-dev.md)**; the shape and the reason are
[AgentConduct.md](../../.distant/dev-sync/AgentConduct.md) §1.

1. `pixi run lint` passes with no new finding, and `pixi run sys detect` prints a `family` line.
2. No build counter (nothing is built); `pixi run test` and `pixi run lint-py` (environment `py`) pass for a change to `src/adminsys/` or `tests/`.
3. `cgitsync status`, run from this tree's own root, must show `errors=0`, and the integrity guard must find every touched repository clean.
4. `cgitsync version bump {patch,minor,major}` (it runs `pixi run bump-version`), `patch` at least, for every change to a script, a spec, a task or a user document; never hand-edit a version field.
5. Write the version's `CHANGELOG.md` entry.
6. Update `AdditionalSpecs.md` and `CLASSIFICATION.md` if a responsibility moved between the portable part and `os/<family>/`.
7. Update every document the doc-impact map names for the change, in the same change.
8. Deliver **one** commit message (`adminSys-<version> <summary>`, three lines, no apostrophe, double quote, backtick or `$`), used unchanged in every repository touched; never push without being asked.

## Document conventions

Follow [DOCSTYLE.md](../../.distant/documentation/DOCSTYLE.md) for every Markdown document
in the private spec tree: abstract first, mermaid graph, one authoritative file per
purpose. Every created document opens with a `*Created: YYYY-MM-DD*` line, and a local
spec with a `*Fills in:*` line. The root `README.md` is the admin's front page, in the
order of an install. Planning tickets carry a filename lifecycle and a `*Branch:*` line
([TICKETLIFECYCLE.md](../../.distant/ticket/TICKETLIFECYCLE.md)); this project's branches
are in [DevTickets/README.md](../.dev/DevTickets/README.md).
