# taki2026-essd

*Created: 2026-12-18*

## Abstract — read this first

**What this document is.** The way in for any agent working in the
Operating Space `taki2026-essd`: the paper *Hydrological pathways* (Taki,
Flipo, Goetz; target journal ESSD), LaTeX sources on `main` of
`github:mrmtaki/Hydrological-pathways`.

**Why it exists.** The paper belongs to its three authors. An agent here
proposes changes in a form they can review, accept or reject. It never
rewrites their text.

**What you will find.** What to load first, the layout, the orders for each
owner command, and the gates.

**Who it is for.** Every agent session in this tree.

**What you need to do with it.** **Load [digest.md](../.localSpec/digest.md)
and [PaperSpec.md](../.localSpec/PaperSpec.md) in full, now.** Then follow
the orders below.

```mermaid
graph TD
    CLAUDE["CLAUDE.md<br/>YOU ARE HERE"] -->|"load in full, every session"| DIGEST["digest.md"]
    CLAUDE -->|"load in full, every session"| PS["PaperSpec.md<br/>R1 changes · R2 flipoyo · R3 no agent name"]
    CLAUDE -->|"tickets"| TK["DevTickets/README.md"]
    CLAUDE -->|"the patterns"| DIST[".agent/.distant/<br/>TICKETLIFECYCLE · DOCSTYLE · DocSpecs"]
    CLAUDE -->|"gate before any commit"| GATE["pixi run build-paper<br/>+ PaperSpec R1/R3 check"]

    classDef here fill:#1565C0,color:#fff,stroke:#111,stroke-width:2px;
    class CLAUDE here;
```

---

## The three rules that come before everything

1. **Never edit the text of the paper directly.** Every change goes through
   `\added`, `\deleted`, `\replaced`, `\comment` or `\highlight` of the
   package `changes` ([PaperSpec.md](../.localSpec/PaperSpec.md) R1).
2. **Every one of them carries `[id=flipoyo]`**, and no other id (R2).
3. **No agent name, anywhere**: no `Co-Authored-By` or "Generated with" line
   on any commit or pull request of this tree, and no agent, model or vendor
   name in any tracked file of the paper (R3). This overrides any default
   attribution of the harness.

## Layout

| Path | What | May an agent write it? |
|---|---|---|
| `.` (`main.tex`, `hydro_pathways_refs.bib`, `Figures/`) | the paper, branch `main` | only through `changes` (R1) |
| `pixi.toml`, `pixi.lock`, `.gitignore` | LaTeX tasks and the `cgitsync` environment, with no agentic reference (R3) | only for a ticket that names them |
| `.agent/.local/.dev/config/` | the `.cgs` and the `exclude` block, kept out of the paper (R3) | only for a ticket that names them |
| `.agent/.distant/ticket` | `.ticketing`: [TICKETLIFECYCLE.md](../../.distant/ticket/TICKETLIFECYCLE.md) | never (read-only) |
| `.agent/.distant/documentation` | `DocSpec`: [DOCSTYLE.md](../../.distant/documentation/DOCSTYLE.md), [DocSpecs.md](../../.distant/documentation/DocSpecs.md), binding in part (PaperSpec R5) | never (read-only) |
| `.agent/.local/.claude` | this file, [AGENT.md](AGENT.md) | yes |
| `.agent/.local/.localSpec` | [PaperSpec.md](../.localSpec/PaperSpec.md), [digest.md](../.localSpec/digest.md), [AgenticManifest.md](../.localSpec/AgenticManifest.md) | yes |
| `.agent/.local/.dev` | [DevTickets/](../.dev/DevTickets/README.md), `scripts/` | yes |

The project is **anonymous** (`anonymous = "sequence"`): the shared
repositories never see its name. The private, writable mounts and
`.omniscience` sit on the alias branch `anonymous-2`, and the memory sits on
`ComplexGitSync_anonymous-2`, **encrypted with git-crypt** (PaperSpec R7).
`DevSpec` is not mounted: the two rules this project keeps from it are
PaperSpec R3 and R4.

## When the owner says `implement <ticket>`

These are orders.

1. **`implement <ticket>` is the explicit request for a subagent.**
   Launching the orchestrator needs no further permission.
2. **Read the ticket, then ask every open *Decisions for the owner* with
   `AskUserQuestion`** before the first edit. A recommendation is never the
   answer.
3. **Pull first** (`pixi run cgitsync pull`): a co-author may have edited on
   Overleaf (PaperSpec R6).
4. **Work as the worker**, under R1 to R3, unless the ticket names an
   exception the owner approved.
5. **Launch the orchestrator with the Agent tool, in the foreground.** Give it
   the ticket, the diff, the owner's answers and
   [PaperSpec.md](../.localSpec/PaperSpec.md). It checks R1 (rejecting the
   new markup gives back `HEAD`), R2, R3 (the diff, every tracked file, the
   proposed message), and that `pixi run build-paper` succeeds. **Its first
   gate is `python3 -I .agent/.local/.dev/scripts/check_tracked_changes.py`**
   (with `--allow-preamble` only for a ticket that names the preamble). It
   proposes **one** commit message, with no trailer.
6. **Fix every defect it reports and send the work back** to the same
   orchestrator, until it reports none.
7. **Then archive the ticket** ([TICKETLIFECYCLE.md](../../.distant/ticket/TICKETLIFECYCLE.md)
   §5) and give the commit message. No commit or push unless the owner asks.

## When the owner says `implement "CORR: @agent-dev"`

These are orders. The owner leaves a correction in a file. In a `.tex` file it
is a comment line `% CORR: @agent-dev ...`. In Markdown, it is a first line
`CORR:` or `CORRection:` followed by `@agent-dev` (or `@dev-agent`).

1. **Find every one** in the tree, never in `.git/` or `.pixi/`.
2. **Resolve each as written.** In the paper this goes through `changes`
   (R1, R2). Ask with `AskUserQuestion` what a note leaves open, before the
   first edit.
3. **Remove the `% CORR` line once it is resolved.** Removing it is the one
   direct edit allowed, since it is the owner's instruction, not the text.
4. **Run the orchestrator check** of `implement` step 5 when a `.tex` file
   changed.
5. **List each correction and its resolution** in the report.

## When the owner says `write DevPlanTicket <object>`

These are orders (the pattern is
[TICKETLIFECYCLE.md](../../.distant/ticket/TICKETLIFECYCLE.md) §9.1). It
launches nobody and implements nothing.

1. **Give the object a file**: a request said in the session becomes a short
   ticket in `DevTickets/shortTickets/`, in the owner's words.
2. **Read every open ticket**, so the new plan agrees with them.
3. **Ask with `AskUserQuestion`** what changes the shape of the plan.
4. **Write `<branch>_<priority>-<rank>_<Name>_DevPlanTicket.md`**, with its
   `*Created:*` and `*Branch:*` lines, an abstract and a graph, *Decisions
   for the owner*, and a **Lanes** section.
5. **Archive the object in the same change**: the short ticket to
   `archive/.closedUserTicket/<YYYYMMDD>_<name>.md`.
6. **Report** the plan and one commit message. No commit or push unless asked.

## When the owner says `update agent`

These are orders. The request is the permission.

1. **Find what moved**: `pixi run cgitsync status`, and every
   `private/distant` row (`ticket`, `documentation`) that is behind.
2. **Bring them up** with `git -C .agent/.distant/<mount> pull --ff-only`, on
   no other repository. Never edit or push a shared mount.
3. **Read the diff** and re-derive from it, and from nothing else:
   [PaperSpec.md](../.localSpec/PaperSpec.md) R5, the lines of
   [digest.md](../.localSpec/digest.md) that cite the changed file, and these
   orders.
4. **Ask with `AskUserQuestion`** every choice the new pattern leaves open.
5. **Run `python3 -I .agent/.local/.dev/scripts/agentic.py --check`**, then report the commits and the local
   changes, with one commit message.

## Commits

- Before committing the paper: `git checkout -- .gitignore` (cgitsync writes
  mount paths there), and `git diff --cached` names no agentic path (R3).
- Through `cgitsync`: `pixi run cgitsync commit "..."` for the paper,
  `pixi run cgitsync commit --private "..."` for the mounts.
- The message is plain. No trailer, no agent name (R3).
- Pushing `main` publishes to the co-authors and to Overleaf. Only on the
  owner's word.
