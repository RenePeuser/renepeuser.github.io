---
title: One worktree per task — the orchestrator behind the agent board
date: 2026-12-02
draft: false
authors: rene
tags: [ai, coding-agents, git, worktrees, dotnet, aspnetcore, backgroundservice]
excerpt: Several coding agents in parallel only work if they never step on each other's files and nothing gets lost when the process dies. How the developer agent board does that with one git worktree per task next to the clone, a small BackgroundService with slots, safe checkpoints between steps and a single writer that saves every run atomically.
---

:::note[Series]
Part two of the series [*Building a developer agent board*](/series/developer-agent-board/).
[Part one](/blog/2026-agent-board-many-agents-one-board/) was the tour. This part goes under the
hood: worktrees, slots and the state. Next up is
[Claude Code as a headless worker](/blog/2026-agent-board-claude-code-as-a-headless-worker/).
:::

The first version of my "run three agents at once" setup was three terminals in one clone. It lasted
about twenty minutes. Agent one ran `dotnet format`, agent two was halfway through a refactoring,
agent three ran the tests, and the test run compiled a mix of both. The result was a red build
nobody had caused and a `git status` nobody wanted to read.

Agents aren't the problem there. **Shared mutable state** is, and in this case the shared state is a
working directory. The fix is old and boring, and it works: give every task its own copy. Git has
had a cheap way to do that since 2015, `git worktree`.

This post shows how the board turns that into a small engine: where the worktrees live and why,
how the orchestrator hands out slots, why pause and feedback only happen *between* steps, and how a
run survives a crash without ever restarting on its own.

## One task, one branch, one worktree

A worktree is a second working directory for the same repository. It shares the object database and
the refs with the clone, so creating one costs a checkout, not a clone. Every task on the board gets
its own branch and its own worktree, and your own clone is never touched.

```mermaid
flowchart LR
    subgraph Disk["C:\src"]
      C["shop-api\<br/>your clone, untouched"]
      subgraph W["shop-api.worktrees\"]
        W1["128-f3ff\<br/>bug/128-patch-returns-415"]
        W2["129-a1b2\<br/>feature/129-api-deprecation"]
        W3["130-9c0d\<br/>coderule/130-isproduction-in-the-service"]
      end
    end
    C -. shares objects and refs .- W1
    C -. shares objects and refs .- W2
    C -. shares objects and refs .- W3
```

### Why next to the clone, not somewhere in a data folder

My first draft put all worktrees under the runner's own `data/worktrees/<runId>`. Technically fine,
practically annoying. A .NET repository rarely lives alone: `Directory.Build.props`, `global.json`,
`.editorconfig` and `CLAUDE.md` are often found by walking *up* the directory tree. A worktree in a
random data folder walks up into the wrong parents, picks up a different SDK version or misses a
build property, and suddenly the agent's build differs from yours.

So the default is a sibling folder of the clone, `<parent>/<repo>.worktrees`. It has the same
parent chain as the clone, so `Directory.Build.props`, `global.json`, `.editorconfig` and
`CLAUDE.md` apply just like in the original:

```text
C:\src\shop-api\                       ← your clone
C:\src\shop-api.worktrees\128-f3ff\    ← task #128
```

For a clone at `C:\src\shop-api`, task #128 ends up in `C:\src\shop-api.worktrees\128-f3ff`. The
folder name is the issue number plus the last four characters of the run ID: short, readable,
unique per run. Short paths matter more than you'd think on Windows, where a deep `node_modules` or
`obj` folder hits the path length limit sooner than anyone likes.

You can override the folder per project, with one rule: **never inside the repository**. A worktree
inside the repo would be picked up by the build, the IDE indexer and every `**/*.cs` glob. An
override keeps the repository name as a subfolder, so several projects can share one root.

The check is small: an empty override means "use the default" and is always fine. Otherwise both
paths are normalized to full paths with a trailing separator and compared case-insensitively (this
is Windows, after all). If the override starts with the repository path, it's refused with
"The worktree folder must not be inside the repository (it would be built and indexed)". The
trailing separator matters, by the way: without it, `C:\src\shop-api-tools` would count as "inside"
`C:\src\shop-api`.

### Branch names that pipelines understand

The branch name is `<type>/<issue>-<slug>`, for example `bug/128-patch-returns-415`. The type comes
from the task type, the slug from the title. The issue number is in there on purpose: many pipelines
have a "linked ticket" check that reads it from the branch name. For simulated issues (demo mode)
the number is left out, because it doesn't exist anywhere real.

### Creating the worktree, idempotently

`EnsureWorktree` is the only place that creates worktrees. It runs under a process-wide lock,
because two `git worktree add` calls on the same repository at the same moment fight over
`.git/worktrees` and the index lock. In rough steps, it does this:

```text
take the repo lock
base = origin/<base branch> if it exists, else the local <base branch>
worktree folder already a git checkout?  → return it
prune stale worktree entries
branch exists?  → add a worktree for it   else → add one with a new branch from base
release the lock, return path and base
```

The "already a checkout" test looks for a `.git` entry in the folder, and that can be either a
folder or a file: in a worktree, `.git` is a small file that points back to the main repository.
The prune step is there because git remembers worktrees whose folders are gone (more on that under
pitfalls). The base it used is returned together with the path, which is why the technical tab can
show what the branch was cut from.

Three details make this safe to call again and again:

- **The worktree already exists:** return it. That's the resume case after a restart.
- **The branch exists, the worktree doesn't:** attach a new worktree to the existing branch. That
  happens when a worktree was removed and the task is reworked later.
- **The base is `origin/<base>`** when a remote exists, not your local `main`, which might be three
  days old or carry an experiment of yours.

![Technical tab with repository, base branch, branch and worktree path](/images/blog/agent-board/10-detail-tech.png)
*The worktree lives next to the clone, in `demo-repo.worktrees` folder, `128-…`, on its own branch. The clone itself is never touched.*

## The orchestrator: a loop with slots

The orchestrator is a plain ASP.NET Core `BackgroundService`. No queue library, no scheduler, just
a loop that wakes up every 250 milliseconds. Each round it does a few things:

- **Claim runs** for as long as there's a free slot, and start each one in its own background task.
  The loop never waits for a run, it only hands them out.
- **Every 15 seconds**, poll the pull request status of open PRs and give the autopilot a tick
  (both in the background), and process pending rebase requests.
- **Every 5 minutes**, run a drift check.
- Shutdown is just the stopping token. The loop ends, and the running steps get cancelled.

The interesting part is "claim". It lives in the state store, picks the oldest queued run and
marks it as running, **in the same lock**. There's no window in which two loops could grab the same
run, and no window in which a slot is counted twice. Under that lock it:

1. counts the runs in status `Running` and gives up if the limit is reached (a limit of zero or
   less means unlimited),
2. picks the queued run that was queued first, with the creation time as a tie-breaker,
3. sets it to `Running`, logs either "Got a slot – run starting" for a fresh run or
   "Got a slot – resuming at '…'" with the current step for a resumed one,
4. persists the change and returns a copy.

A slot isn't an object. It's simply "a run in status `Running`". That keeps the bookkeeping honest:
there's nothing to leak, nothing to return, and the count after a restart is whatever the files say.

### From two slots to "the hardware is the limit"

The tour in part one ran with two slots. That made the queue visible, which was nice for a demo. In
daily use it was mostly in the way: an agent spends most of its time waiting for a model or a test
run, not burning CPU. So the default changed to unlimited. The setting is a plain configuration
value, `MaxParallel`, and `0` means "the hardware is the limit".

`--MaxParallel=2` still works, and it's still useful on a laptop on battery or when the test suite
starts its own containers.

## Safe checkpoints: nothing happens in the middle of a step

Every run is executed by one `Execute` loop, one step at a time. Before each step there's a
**safe checkpoint**, and that's the only place where outside wishes take effect. It's a single
atomic update on the run, and it checks three things in this order:

- **Pause requested?** Clear the flag, set the status to `Paused`, log
  "Paused before step '…' – slot released" and stop. The step doesn't start.
- **Feedback not applied yet?** Mark each entry as applied with a timestamp, collect the text for
  the step and log "Feedback applied before step '…'" with the text.
- **Answers not delivered yet?** Mark them as delivered and collect them for the step.

If nothing stopped the run, the current station on the board turns to "running" in that same
update, and the step starts with the collected feedback and answers. Because applied feedback and
delivered answers are marked as such, a step never gets the same note twice.

Why not pause immediately? Because "immediately" means killing an agent halfway through editing
five files, or a test run halfway through writing its results. The worktree would be in a state no
step produced, and the next step would have to guess what happened. Between two steps, the state is
always one the workflow knows: "implementation done, commit `ee07761`, tests not run yet".

So pressing pause on a running task only sets a flag. The activity says
"Pause requested – takes effect at the next safe checkpoint", and a second click on resume before
that just withdraws the request. A queued task pauses right away, since it isn't doing anything yet.

Feedback works the same way. You can type it at any time, it's stored on the run, and the next
step picks it up and passes it to the agent. With Claude Code, that lands in the same session, so
the agent gets "also log the rejected requests" with everything it already knows.

```mermaid
sequenceDiagram
    participant You
    participant Store as StateStore
    participant Run as Execute loop
    You->>Store: Pause / feedback / answer
    Note over Store: stored on the run,<br/>nothing interrupted
    Run->>Store: safe checkpoint (Update)
    Store-->>Run: pause? new feedback? new answers?
    alt pause requested
        Run->>Store: status Paused, slot released
    else
        Run->>Run: RunStep(feedback, answers)
        Run->>Store: step result, next step
    end
```

## A question frees the slot

When the agent asks a question, the run doesn't sit in its slot and wait. The implementation step
stores the question, sets the status to `Waiting` and tells the `Execute` loop to stop. The stored
question has its own ID, the text, the answer options the agent offered, the step it came from and
a timestamp. The implement station on the board switches to "question", and the activity gets the
agent's summary plus "– slot released".

Since a slot is just "status `Running`", the next claim sees a free one and the queue moves
up. Branch, worktree and `CurrentStep` stay as they are.

The answer checks two IDs before it does anything. It must belong to *this* run, and to *this*
question. An answer you typed for an older question, maybe in a second browser tab, is refused
instead of confusing the agent:

| Check | Refused with |
|---|---|
| The run is `Waiting` and has an open question | "This run has no open question" |
| The answer's question ID matches the open one | "The answer belongs to a different question" |
| The text isn't blank | "Answer is empty" |

If all three pass, the trimmed answer is stored with its question ID and a timestamp, the open
question is cleared, the implement station goes back to "pending", and the run is requeued with
`Answer received: "…" – run requeued` in the activity. All of that happens in one update, so
either everything is applied or nothing is.

Requeueing only sets the status back to `Queued`. The run gets the next free slot, the safe
checkpoint hands the new answer to the step, and the implementation continues in the same worktree.

![The board with one task waiting for an answer and the next task running](/images/blog/agent-board/02-board-question.png)
*"API deprecation" waits for an answer and has given up its slot. "IsProduction() in the service" took it over right away.*

## The state store: one writer, atomic files

All of this only works if the state is never half-written. The board has exactly one class that
writes run data, `StateStore`. Every change goes through `Update` or `TryUpdate`, runs under a lock
and is persisted before the lock is released. The shape of it is simple:

```text
lock
  find the run (unknown ID → nothing happens)
  remember the old status, apply the change, persist, take a copy
unlock
raise status events and notifications, then return the copy
```

Events and notifications go out *after* the lock, on purpose. A slow listener, or one that calls
back into the store, must never hold up every other writer.

Callers always get a **copy**. Nobody outside the store can hold a reference to the live object and
change it behind the lock's back. `TryUpdate` is the same with a veto: the mutation returns an error
text, and nothing is written. That's how "this run has no open question" turns into a clean
`409 Conflict` in the API instead of a half-applied answer.

Writing is the classic temp-file-and-rename. Every save bumps an update timestamp and a version
number, writes the whole run as JSON to a uniquely named temp file in the run's folder, and then
moves that file over `state.json`. The temp file sits in the same folder on purpose: only a move
on the same volume is an atomic replace.

If the process dies while the temp file is being written, the old `state.json` is still there and
intact. A rename on the same volume either happened or didn't. The log goes to a separate
`output.log` that is only ever appended to, so a big log never slows down a status change.

```text
data/
  runs/
    20261201-180532-f3ffb5/
      state.json     ← one run, written atomically
      output.log     ← append-only, timestamped
  projects.json
  events.jsonl
```

One JSON file per run is easy to read, easy to diff and easy to back up. It's also a
lot easier to debug than a database when the thing you're building is a proof of concept.

## Resumable, but never restarted on its own

When the runner starts, it loads all runs. Anything that was `Running` at the time must have been
interrupted, so it becomes `Resumable`, gets saved right away, and the activity says why:

```text
Runner restart: run interrupted at step 'Implement' – resumable.
```

The interrupted step counts as not completed and runs again on resume.

The run does **not** go back into the queue. That's deliberate. A restart often has a reason: the
machine rebooted for updates, you killed the runner because an agent did something odd, or you
changed the project's test command. Restarting five runs automatically at that moment is the last thing you
want. "Resume", or `POST /resume`, puts the run back into the queue, and only the interrupted step
runs again. Completed steps stay completed, because `CurrentStep` was only advanced after each step
had finished.

The same goes for a shutdown. When the runner stops, the cancellation token ends the steps, the
`Execute` loop catches the `OperationCanceledException` and leaves the status alone, and the next
start marks the run resumable.

### Idempotent side effects

Repeating a step is only safe if its side effects can be repeated. Two of them are visible to other
people, so both are idempotent:

- **The issue** is stored on the run as soon as it's created or imported. The issue step only
  creates one when the run has no issue yet.
- **The pull request** is looked up by branch before one is created. The GitHub adapter interface
  says so in its contract ("must be idempotent: if a PR already exists for the branch, it is
  returned"), and the `gh` implementation does exactly that. It asks for an *open* PR whose head is
  the task branch. If there is one, it brings that PR's metadata up to date and returns it, marked
  as existing, together with the current commit. Only if there's none does it create a new one.

A crash between "PR created" and "PR number saved" therefore never leads to a second pull request.

## Cleaning up after the merge

Worktrees are cheap, but not free. A built .NET solution with `bin` and `obj` folders easily takes a
few hundred megabytes. So when the board sees that a pull request was merged or closed, it removes
the worktree, and keeps the branch. The PR status poll does that as soon as a PR reports `MERGED`
or `CLOSED`, and the activity records which of the two it was.

The removal itself is careful:

- it refuses while the run is active, so it never pulls the floor out from under an agent,
- it asks git to remove the worktree, forced, with a fallback delete for the read-only git object
  files Windows likes to leave behind,
- it prunes the worktree list, so git forgets the entry too,
- and it even deletes the `shop-api.worktrees` folder when it's empty.

There's also a manual "Remove worktree" button in the technical tab for the tasks you abandon.

## Several projects, one board

Every run belongs to a **project**: a local clone you open once on the board. "Open project" takes a
path and inspects the repository: the `origin` remote (https and SSH, so host, owner and repo), the
base branch from `origin/HEAD`, whether `gh` is logged in for that host, and the commands for tests
and mandatory checks.

Those commands can live in the repository itself, in an optional `.agentboard.yml`:

```yaml
# .agentboard.yml (optional, in the target repo)
baseBranch: main
codeRules: dotnet test --filter "TestCategory=CodeRules"
openApi: dotnet test --filter "TestCategory=OpenApi"
testScope: changed
```

Without the file, the board suggests commands for .NET or npm projects, and you can edit them in the
project dialog. A task created from an issue URL picks its project automatically by host, owner and
repo. An issue from a repository you haven't opened is refused, because there would be no clone to
create a worktree from.

![Open project dialog after inspecting a local clone](/images/blog/agent-board/26-open-project.png)
*After "Inspect": remote, `gh` login and the check commands from `.agentboard.yml` are detected. The worktree folder defaults to a sibling of the clone.*

## Worktrees vs. the alternatives

| | One clone, several agents | One full clone per task | Containers per task | Worktree per task |
|---|---|---|---|---|
| Isolation of files | none | full | full | full |
| Setup cost per task | none | a full clone, minutes for big repos | image build or pull | one checkout, seconds |
| Disk usage | lowest | highest | high | working tree only, objects shared |
| Same build config as your clone | yes | only if cloned to the same parent | only if you mirror it | yes, sibling folder |
| Branches visible in your clone | yes | no, push needed | no, push needed | yes, immediately |
| Isolation of processes and ports | none | none | full | none |

Containers win on one thing: process isolation. Two test suites that both want port 5000 or the same
local database still collide in worktrees. For the API projects I run on the board that hasn't been
a problem yet, because the integration tests use in-memory hosts. If yours start real
infrastructure, a container per task is the honest answer, and the worktree can still be what you
mount into it.

## Pitfalls I ran into

- **Worktrees inside the repo.** The first override I tried was `.\.worktrees`. The IDE indexed
  every task twice and `dotnet build` at the root found five copies of every project. Hence the
  validation.
- **Parallel `git worktree add`.** Two tasks starting in the same second produced
  `fatal: Unable to create '.git/index.lock'`. One process-wide lock around all worktree management
  fixed it for good. Creating and removing worktrees is rare and fast, so serializing it costs
  nothing noticeable.
- **Stale worktree entries.** If someone deletes a worktree folder in Explorer, git still thinks it
  exists and refuses to check out the branch again. A `git worktree prune` before every `add` makes
  that a non-event.
- **Pausing in the middle of a step.** My first pause killed the agent process right away. The next
  step then found uncommitted half-edits and had no idea where they came from. Safe checkpoints
  removed that whole class of bugs.
- **Auto-resume after a restart.** It sounds friendly. It's not, when the restart happened because
  something was wrong.

## Summary

- **One branch and one worktree per task**, created next to the clone in `<clone>.worktrees\`, so
  the build sees the same `Directory.Build.props`, `global.json` and `CLAUDE.md` as you do.
- **Branch names `<type>/<issue>-<slug>`** keep pipeline checks like "linked ticket" happy.
- The **orchestrator is a small `BackgroundService`**. A slot is simply a run in status `Running`,
  claimed under the same lock that changes the status. The default is unlimited.
- **Pause, feedback and answers only take effect at safe checkpoints** between two steps, so the
  worktree is always in a state the workflow knows.
- **A question frees the slot**, and the answer is matched by run ID and question ID.
- **One writer, atomic `state.json` per run**, copies for everyone else. A crash never leaves a half
  written state.
- **Interrupted runs become resumable and never restart on their own.** Issue and PR creation are
  idempotent, so repeating a step is safe.
- **After merge or close, the worktree goes away**, the branch stays.

[Next up](/blog/2026-agent-board-claude-code-as-a-headless-worker/): how Claude Code runs as a
headless worker inside those worktrees, with one session per task, structured results and a short
list of things it's not allowed to do.
