# atCGS

*Created: 2026-12-01*

*Fills in: ../../.distant/dev-sync/SpecTree.md*

## Abstract — read this first

**What this document is.** The map for anyone, human or agent, doing development work in
atCGS: what to load first, where each kind of rule lives, the orders of each owner command
that `pixi run agentic --help` lists (`implement`, `update agent`, `transfer ticket`,
`write DevPlanTicket`, `plan`), and the titles of the steps that finish a change. It holds no command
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
    CLAUDE -->|"'update agent': pull the shared mounts,<br/>re-derive the local level"| UPD["fill-ins, digest, orders"]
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

These are orders ([AgentConduct.md](../../.distant/dev-sync/AgentConduct.md) §4.1 and §4.3).
Do them in this order. You are the **lead**: the session the owner talks to.

1. **`implement <ticket>` is the explicit request for subagents**: the orchestrator, and one
   worker per lane when the ticket has lanes. Launching them needs no further permission.
2. **Read the ticket, then ask every open *Decisions for the owner* with `AskUserQuestion`
   before the first edit.** A recommendation is never the answer.
3. **Freeze, then split.**
   - **A ticket with lanes** (it lists them, with the files each owns): launch the
     orchestrator first (Agent tool) to freeze the shared interfaces in AdditionalSpecs.
     Then launch **every ready lane at once**, in one message: one Agent call per lane,
     `isolation: "worktree"`, each given its lane's row, the files it owns, the frozen
     interfaces and the owner's answers. A lane that waits for another's code starts
     anyway, on the frozen interface with a stub. Do not write a lane's code yourself while
     it has a worker.
   - **A ticket with no lanes**: implement it yourself, as the only worker: code, tests,
     docs, tutorials, REFERENCE rows.
   - Either way, no worker ever runs `bump-version`, writes a self-history record, scores
     its own work, or touches the version files, the CHANGELOG's version heading or the
     ticket.
4. **Launch the orchestrator with the Agent tool, and wait for its report.** Give it the
   ticket's name, every repository and lane the diff touches, and the owner's answers. Tell
   it to quote each lane on its own and then the merged whole against
   [atcgs-dev.md](../.dev/atcgs-dev.md) and AdditionalSpecs §3–§5; to choose the level and
   run `pixi run bump-version` once, for the whole; to write the CHANGELOG entry and one
   record per lane (`pixi run cgitsync self-history add --ticket <Name>`); and to propose
   **one** commit message for every repository touched.
5. **Send each defect to the worker that owns it** (SendMessage to that lane's agent, or fix
   it yourself when you are the only worker), then send the work back to **the same
   orchestrator**. Repeat until it reports no blocking defect. Merge a lane's worktree into
   `HT-BETA` only once the orchestrator has passed it.
6. **Only then archive the ticket and deliver the commit message.** `cgitsync commit`
   refuses a ticket archived without its orchestrator's record.

7. **Nobody writes outside this tree** ([AgentConduct.md](../../.distant/dev-sync/AgentConduct.md)
   §4.4), neither you, nor a worker, nor the orchestrator. Repeat it in the launch prompt of
   the orchestrator and of every worker. Work another Operating Space must do becomes a
   short ticket in `.agent/.local/.dev/DevTickets/dependencies/<name>/`, named in the
   report, and nothing else; the orchestrator treats a diff outside this tree as a blocking
   defect. Only the owner command `transfer ticket` carries it over.

Drafting, ranking or closing a ticket is orchestration already and launches nobody.

## When the owner says `update agent`

These are orders ([SpecTree.md](../../.distant/dev-sync/SpecTree.md) §7). Do them in this
order, from the tree's root.

1. **Find what moved.** `pixi run cgitsync fetch`, then `pixi run cgitsync status --json`:
   the repositories whose path is under `.agent/.distant/` with a `sync` that says `behind`.
   **A mount that is not behind can still have moved**: one the owner pulled, or cloned
   afresh (no old commit in its reflog), is `synced` and still newer than the local level.
   So also compare `git -C <mount> log -1 --format=%cI` of each shared mount with the date
   of the last commit of `.dev`, `.localSpec` and `.claude`: a shared commit later than
   them is work. Name them. None either way, and the last `pixi run check-spectree` clean:
   say so and stop. (`ComplexGitSync`, the tool, is no spec mount: its pin moves with
   `pixi update complexgitsync`, a released change, never here.)
2. **Note where each stands** (`git -C <mount> rev-parse HEAD`; for a mount already moved,
   the last commit older than the local level's date), then **bring them up** with
   `pixi run cgitsync pull`, which fast-forwards only. Never edit, merge into or push a
   mount under `.agent/.distant/`. One that cannot fast-forward: report it, leave it. A mount
   the owner already pulled: take its old commit from `git -C <mount> reflog`.
3. **Read what changed**: `git -C <mount> log --oneline <old>..HEAD` and
   `git -C <mount> diff <old>..HEAD`, file by file.
4. **Re-derive the local level** for each changed pattern, following
   [AgenticManifest.md](../.localSpec/AgenticManifest.md): the fill-ins whose `*Fills in:*`
   line names it (`.dev/atcgs-dev.md`, `.dev/Versioning.md`, `.dev/DevTickets/README.md`,
   `.localSpec/AGENT.md`, `.localSpec/AgenticManifest.md`, this file); every line of
   [digest.md](../.localSpec/digest.md) citing it; the orders in this file; the manifest's
   spec-file table.
5. **Ask the owner, with `AskUserQuestion`, every choice** the new pattern leaves to the
   project, before writing it. Never invent one.
6. **Check**: `pixi run check-spectree`, `pixi run lint`, `pixi run test`,
   `pixi run cgitsync status` with `errors=0`.
7. **Report**: per mount, the commits it moved by; per local file, what changed and which
   pattern change caused it; the decisions asked. Deliver one commit message
   (`cgs-<version>`, the current version) for `.dev`, `.localSpec` and `.claude`. Never
   change `atcgs/`: a pattern that asks for a code change becomes a ticket. No bump, no
   commit and no push unless the owner asks.

## When the owner says `transfer ticket`

These are orders ([AgentConduct.md](../../.distant/dev-sync/AgentConduct.md) §4.4). The
request is the permission, and it is the one time an agent writes in another Operating
Space. It is never part of an `implement` run.

1. **List what waits.** Every file under `.agent/.local/.dev/DevTickets/dependencies/`, or
   the ones the owner named. None: say so and stop.
2. **Find each target.** The subfolder is the receiving Operating Space's name. Read its
   path, and where its own `DevTickets/` sits, from that Operating Space itself; ask the
   owner with `AskUserQuestion` when it cannot be found for certain.
3. **Copy, and only that.** Each ticket, unchanged, to `DevTickets/shortTickets/<name>.md`
   of its target. A file of that name already there stops that ticket and is asked of the
   owner. Write nothing else there: no plan, no rank, no spec, no commit.
4. **Close it here.** Add one last line saying where it went and on which date, move it to
   `DevTickets/archive/.closedUserTicket/<YYYYMMDD>_<name>.md`, and remove an empty
   `dependencies/<name>/`.
5. **Report.** Each ticket, from where to where; the questions asked and their answers; one
   commit message for both sides, starting with `cgs-<version>`. No bump, commit or push
   unless the owner asks.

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
4. **Write the plan** as `HT-BETA_<priority>-<rank>[_<ROLE>]_<Name>_DevPlanTicket.md`
   ([DevTickets/README.md](../.dev/DevTickets/README.md) §2), with its `*Created:*` and
   `*Branch:*` lines, an abstract and a graph, *Decisions for the owner*, and a **Lanes**
   section, always: each lane with the files it alone owns, the interfaces two lanes share,
   and the waves with their gates. A single lane says which file two lanes would both edit.
   Work for another Operating Space is not a lane: it is a ticket in
   `DevTickets/dependencies/<name>/`.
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

## Before committing — the steps

Each step's command is in [atcgs-dev.md](../.dev/atcgs-dev.md).

1. `pixi run lint` and `pixi run test` pass.
2. `pixi run check-spectree` passes when a spec, a link or the manifest changed.
3. `pixi run cgitsync status` shows `errors=0`.
4. A released change is bumped: `pixi run bump-version`, `patch` at least, and its CHANGELOG entry.
5. The documentation follows: REFERENCE rows (`tests/unit/test_docs.py`), TUTOS, a short README.
6. The specs stay true: AdditionalSpecs and the digest, in the same change.
7. `pixi run contract-inspect` passes when `spec/contracts.toml` or what it describes changed.
8. Deliver **one** commit message (`cgs-<version>`, three lines at most, no apostrophe, double quote, backtick or `$`, no agent credit), used unchanged in every repository touched; never push without being asked.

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
