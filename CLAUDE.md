# sshKeyGen

*Created: 2026-12-01*

*Fills in: ../../.distant/dev-sync/SpecTree.md*

## Abstract — read this first

**What this document is.** The map for anyone, human or agent, doing development work in
sshKeyGen: what to load first, where each kind of rule lives, the orders for
`implement <ticket>` and `update agent`, and the titles of the steps that finish a change. It holds no
command and no rule stated elsewhere.

**Why it exists.** sshKeyGen became a ComplexGitSync Operating Space on 2026-12-01
(`.config/keygen-dev-beta.cgs`, branch `HT-BETA`). Its rules follow the shared patterns in
`.agent/.distant/`, filled in under `.agent/.local/`.

**What you need to do with it.** **Load [digest.md](../.localSpec/digest.md) in full,
now**: every binding rule, one line each. Then follow the steps below and read the fill-in
each points to.

```mermaid
graph TD
    CLAUDE["CLAUDE.md<br/>YOU ARE HERE"] -->|"load in full, every session"| DIGEST["digest.md"]
    CLAUDE -->|"'implement X': ask, work,<br/>launch the orchestrator"| PAIR["worker + orchestrator<br/>(gated by cgitsync commit)"]
    CLAUDE -->|"the steps"| DEV["sshKeyGen-dev.md (.dev)"]
    DEV --> VER["Versioning.md"]
    CLAUDE -->|"'update agent': pull the shared mounts,<br/>re-derive the local level"| UPD["SpecTree §7"]
    CLAUDE -->|"tickets"| TK["DevTickets/README.md"]
    CLAUDE -->|"architecture, security"| SPEC["AdditionalSpecs.md"]

    classDef here fill:#1565C0,color:#fff,stroke:#111,stroke-width:2px;
    class CLAUDE here;
```

---

sshKeyGen makes a user's ssh keys, sets up the ssh config and shows where to paste the
public key, for git providers and ssh servers. Project `sshKeyGen`, Python package
`sshKeyGen`, command `genkey` (`pixi run genkey`). User docs: [README.md](../../../README.md)
and `TUTOS/`.

## Layout — the two levels

- `src/sshKeyGen/` (one class, `KeyGen`), `tests/`, `TUTOS/`, `docs/`, `CHANGELOG.md`.
- **`.agent/`** is a plain directory, never a repository.
  [AgenticManifest.md](../.localSpec/AgenticManifest.md) lists its mounts. The path says
  whether you may edit:

| Under | Mount | Holds |
|---|---|---|
| `.agent/.distant/` — shared, **read-only** | `dev-sync`, `ticket`, `documentation` | DevSpecs, AgentConduct, Versioning, SpecTree, the AGENT template; TICKETLIFECYCLE; DOCSTYLE |
| `.agent/.local/` — **ours to write**, on `sshKeyGen_HT-BETA` | `.claude` | this file and `AGENT.md` |
| | `.localSpec` | [AdditionalSpecs.md](../.localSpec/AdditionalSpecs.md) (architecture, public interface, atCGS contract, S1–S15), [AGENT.md](../.localSpec/AGENT.md), [audit.md](../.localSpec/audit.md), [digest.md](../.localSpec/digest.md) |
| | `.dev` | [sshKeyGen-dev.md](../.dev/sshKeyGen-dev.md), [Versioning.md](../.dev/Versioning.md), [DevTickets/](../.dev/DevTickets/README.md): **private**, the public repository holds no tickets |

`CLAUDE.md` and `AGENT.md` at the project root are symbolic links into
`.agent/.local/.claude/`.

## When the owner says `implement <ticket>`

These are orders ([AgentConduct.md](../../.distant/dev-sync/AgentConduct.md) §4.1 and
§4.3). Do them in this order. You are the **lead**: the session the owner talks to.

1. **`implement <ticket>` is the explicit request for subagents**: the orchestrator, and
   one worker per lane when the ticket has lanes. Launching them needs no further
   permission.
2. **Read the ticket, then ask every open *Decisions for the owner* with
   `AskUserQuestion` before the first edit.** A recommendation is never the answer.
3. **Freeze, then split.**
   - **A ticket with lanes** (it lists them, with the files each owns): launch the
     orchestrator first (Agent tool) to freeze the shared interfaces in AdditionalSpecs.
     Then launch **every ready lane at once**, in one message: one Agent call per lane,
     `isolation: "worktree"`, each given its lane's row, the files it owns, the frozen
     interfaces and the owner's answers. A lane that waits for another's code starts
     anyway, on the frozen interface with a stub. Do not write a lane's code yourself
     while it has a worker.
   - **A ticket with no lanes**: implement it yourself, as the only worker.
   - Either way, no worker ever runs `bump-version`, writes a self-history record,
     scores its own work, or touches the version files, the CHANGELOG's version heading
     or the ticket.
4. **Launch the orchestrator with the Agent tool, and wait for its report.** Give it the
   ticket's name, every repository and lane the diff touches, and the owner's answers. Tell
   it to quote each lane on its own and then the merged whole against
   [sshKeyGen-dev.md](../.dev/sshKeyGen-dev.md) and AdditionalSpecs §4–§5; to choose the
   level and run `pixi run bump-version` once, for the whole; to write the CHANGELOG entry
   and one record per lane (`pixi run cgitsync self-history add --ticket <Name>`); and to
   propose **one** commit message for every repository touched. The lead first removes each merged lane's working copy and branch (`git worktree remove`, AgentConduct §4.5); the orchestrator runs the integrity guard and `pixi run agentic --check` among its checks.
5. **Send each defect to the worker that owns it** (SendMessage to that lane's agent, or
   fix it yourself when you are the only worker), then send the work back to **the same
   orchestrator**. Repeat until it reports no blocking defect. Merge a lane's worktree
   into `HT-BETA` only once the orchestrator has passed it.
6. **Only then archive the ticket and deliver the commit message.** `cgitsync commit`
   refuses a ticket archived without its orchestrator's record.

Drafting, ranking or closing a ticket is orchestration already and launches nobody.

## When the owner says `update agent`

These are orders ([SpecTree.md](../../.distant/dev-sync/SpecTree.md) §7). Do them in this
order, from the tree's root.

1. **Find what moved.** `pixi run cgitsync status --json`: the repositories whose `scope`
   is `private/distant` **and** whose path is under `.agent/.distant/`, with a `sync`
   that says `behind`. Name them. None: say so and stop. (`ComplexGitSync`, the tool, is
   private/distant too but is no spec mount: it moves with `pixi update -e cgs
   complexgitsync`, never here.)
2. **Note where each stands** (`git -C <mount> rev-parse HEAD`), then **bring them up**
   with `pixi run cgitsync pull`, which fast-forwards only. Never edit, merge into or push
   a mount under `.agent/.distant/`. One that cannot fast-forward: report it, leave it.
3. **Read what changed**: `git -C <mount> log --oneline <old>..HEAD` and
   `git -C <mount> diff <old>..HEAD`, file by file.
4. **Re-derive the local level** for each changed pattern, following
   [AgenticManifest.md](../.localSpec/AgenticManifest.md): the fill-ins whose `*Fills in:*`
   line names it (`.dev/sshKeyGen-dev.md`, `.dev/Versioning.md`,
   `.dev/DevTickets/README.md`, `.localSpec/AGENT.md`, `.localSpec/AgenticManifest.md`,
   this file); every line of [digest.md](../.localSpec/digest.md) citing it; the orders in
   this file; the manifest's spec-file table.
5. **Ask the owner, with `AskUserQuestion`, every choice** the new pattern leaves to the
   project, before writing it. Never invent one.
6. **Check**: every link in the files you changed resolves, every digest citation exists,
   `pixi run lint`, `pixi run test`, `pixi run cgitsync status` with `errors=0`.
7. **Report**: per mount, the commits it moved by; per local file, what changed and which
   pattern change caused it; the decisions asked. Deliver one commit message
   (`sshKeyGen-<version>`) for `.dev`, `.localSpec` and `.claude`. No bump, no commit and no
   push unless the owner asks.

## When the owner says `transfer ticket`

These are orders ([AgentConduct.md](../../.distant/dev-sync/AgentConduct.md) §4.4). The request is
the permission, and it is the one time an agent writes in another Operating Space. It is never
part of an `implement` run.

1. **List what waits**: every file under `.agent/.local/.dev/DevTickets/dependencies/`, or the
   ones the owner named. None: say so and stop.
2. **Find each target.** The subfolder is the receiving Operating Space's name; read its path,
   and where its `DevTickets/` sits, from that Operating Space. Ask the owner when it cannot be
   found for certain.
3. **Copy, and only that**: each ticket, unchanged, to `DevTickets/shortTickets/<name>.md` of
   its target. A file of that name already there stops that ticket and is asked of the owner.
4. **Close it here**: add a last line saying where it went and when, move it to
   `archive/.closedUserTicket/<YYYYMMDD>_<name>.md`, remove an empty `dependencies/<name>/`.
5. **Report** each ticket, from where to where, and one commit message for both sides. No bump,
   commit or push unless the owner asks.

## When the owner says `write DevPlanTicket <object>`

These are orders ([TICKETLIFECYCLE.md](../../.distant/ticket/TICKETLIFECYCLE.md) §9.1). It is
orchestration: it launches nobody, implements nothing, and writes nothing outside this tree.

1. **Give the object a file**: a request said in the session becomes a short ticket in
   `DevTickets/shortTickets/`, in the owner's words.
2. **Read the whole pile** (`openTickets/` and the roadmap, if any): the plan agrees with it,
   or the tickets it collides with change in the same run.
3. **Ask with `AskUserQuestion`** what changes the shape of the plan; what the implementation
   needs decided goes under *Decisions for the owner*.
4. **Write the plan** as `HT-BETA_<priority>-<rank>_<Name>_DevPlanTicket.md`
   ([DevTickets/README.md](../.dev/DevTickets/README.md) §2): `*Created:*` and `*Branch:*`,
   abstract and graph, *Decisions for the owner*, and **Lanes** always (files each lane alone
   owns, shared interfaces, waves and gates). Work for another Operating Space is a ticket in
   `dependencies/`, not a lane. No address, account or name of a person.
5. **Archive the object in the same change**: a short ticket to `archive/.closedUserTicket/`, a
   plan rewritten or split to `archive/` with its deep copy.
6. **Report** the plans, their lanes, the questions and one commit message. No commit or push
   unless the owner asks.

## When the owner says `plan <goal>`

These are orders ([TICKETLIFECYCLE.md](../../.distant/ticket/TICKETLIFECYCLE.md) §9.2). The roles
it writes are held by people, never the lanes of one `implement` run.

1. **Read** the goal, every open ticket, and the goal's roadmap in `DevTickets/Roadmap/`, if any.
2. **Ask with `AskUserQuestion`, never invent people**: how many `DEV` roles, what each holds,
   who holds `ORX` and each `DEV`, and the branch.
3. **Cut the goal into tickets, one role each**, as `write DevPlanTicket` writes them; `ORX`
   holds the gates and the last ticket.
4. **Write `DevTickets/Roadmap/<Goal>_Roadmap.md`** (TICKETLIFECYCLE §8) and register it in
   [DevTickets/README.md](../.dev/DevTickets/README.md).
5. **Report** the roadmap, the tickets and one commit message. No commit or push unless asked.

## Before committing — the steps

Each step's command is in [sshKeyGen-dev.md](../.dev/sshKeyGen-dev.md).

1. `pixi run lint` and `pixi run test` pass.
2. `pixi run cgitsync status` shows `errors=0`, `pixi run agentic --check` agrees, and `tree_integrity.py` passes in every repository touched (a refusal blocks the commit message).
3. A change under `src/`, or to what `genkey` or a pixi task does, is released: `pixi run bump-version`, `patch` at least, and its CHANGELOG entry.
4. The specs stay true: AdditionalSpecs and the digest, in the same change.
5. The README stays a short front page; a use case gets a tutorial in `TUTOS/`.
6. Deliver **one** commit message (`sshKeyGen-<version>`, three lines at most, no agent credit, and no apostrophe, double quote, backtick or `$`: check it before delivering), used unchanged in every repository touched; never push without being asked.

## Security

`genkey` turns a password into key material. Before changing anything under
`src/sshKeyGen/`, read AdditionalSpecs §4 (S1–S15) and §5 (what may never change, among
them the `gk/…/v1` HKDF strings). Claude Code asks once per session
(`.claude/hooks/security-reminder.py`).

## Document conventions

Follow [DOCSTYLE.md](../../.distant/documentation/DOCSTYLE.md): abstract first, a mermaid
graph, plain English, one authoritative file per purpose, a `*Created:*` line, and a
`*Fills in:*` line for a fill-in. **The one exception is the root `README.md`**, the user's
front page: it opens with what genkey is for and stays under 150 lines.
