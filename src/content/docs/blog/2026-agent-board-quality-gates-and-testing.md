---
title: Quality gates for coding agents — and how to test the board itself
date: 2026-12-04
draft: false
authors: rene
tags: [ai, coding-agents, claude-code, git, testing, conventional-commits, dotnet]
excerpt: '"All tests pass" is a sentence, not a result. How the developer agent board turns an agent''s claims into exit codes, keeps a pull request tied to the exact commit that was checked, fixes commit messages and ticket links without spending a single agent round, and how the whole board is tested end to end with a deterministic demo agent and a simulated GitHub.'
---

:::note[Series]
Part four of the series [*Building a developer agent board*](/series/developer-agent-board/).
Previously: [Claude Code as a headless worker](/blog/2026-agent-board-claude-code-as-a-headless-worker/).
Next: [from pull request to merge](/blog/2026-agent-board-from-pull-request-to-merge/).
:::

Every coding agent I have worked with ends a task with a confident summary. "Implemented the
endpoint, added tests, all tests pass." Most of the time that's even true. The problem is the
other times, and that you can't tell them apart from the summary.

Did the agent run the whole suite or just the one test it wrote? Did it run it before or after
its last edit? And the classic one: the code is fine, but the pipeline goes red anyway, because
the commit message says `Tests: Fix stuff.` and the repo enforces Conventional Commits.

The board's answer is simple: **the agent never decides whether something is green.** The runner
runs the commands itself, the exit code decides, and every result is stored together with the
commit it was run against. This part is about that chain of gates, the one gate that runs
without any agent at all, and how I test the board itself without burning AI credits.

## The chain

From the [tour](/blog/2026-agent-board-many-agents-one-board/) you know the stations. Here they
are with what decides each one:

```mermaid
flowchart LR
    U[Implementation<br/>agent] --> T[Tests<br/>exit code]
    T --> R[Review<br/>separate read-only call]
    R --> C1[CodeRules<br/>exit code]
    C1 --> C2[OpenAPI tests<br/>exit code]
    C2 --> G[Ticket & commits<br/>no agent]
    G --> PR[Pull request]
    T -. red .-> U
    R -. finding .-> U
    C1 -. red .-> U
    C2 -. red .-> U
    U -. after 2 fix rounds .-> B[Blocked<br/>with finding]
```

Each station is one call to the same small method, `Check`. It takes three things: the name of
the check, the step that comes next if it's green, and the action to run.

```text
Tests     → Check("tests",     next: Review,  action: write and run tests)
CodeRules → Check("codeRules", next: OpenApi, action: run the CodeRules check)
OpenApi   → Check("openApi",   next: Pr,      action: run the OpenAPI tests)
```

The only variation is in the tests station: a verify-only run doesn't let the agent write new
tests, it just runs the existing ones. Everything else about pass, fail and retry lives in one
place.

### The exit code decides

With Claude Code as the agent, "tests" means two things. Claude writes the tests in its session,
and then the runner runs the project's test command in the worktree, in a plain shell, with a
timeout. Every output line goes into the run's log, prefixed with the check's name, and the
result is one of exactly three things:

| Outcome | Result | Summary |
|---|---|---|
| Exit code 0 | green | "tests passed", plus the command |
| Any other exit code | red | exit code, command and the last 15 lines of output |
| Timeout | technical | "timed out after N min", not a finding about the code |

In the log that looks like this:

```text
[tests] $ dotnet test
[tests] ...
tests failed (exit 1, `dotnet test`):
<last 15 lines of the output>
```

That summary, tail included, is exactly what the agent gets to see if the check sends it back.

The prompt even tells Claude so: *"Afterwards the runner runs `dotnet test` and judges the exit
code. You may run it yourself beforehand and fix failures."* The agent is welcome to check its
own work. It just doesn't get the last word.

The review is the one station without an exit code. It's a separate, read-only Claude call that
only sees `git diff <base>...HEAD`, and style nitpicks don't count as findings. More on that in
[part three](/blog/2026-agent-board-claude-code-as-a-headless-worker/).

### Red means: back to the agent, at most twice

What happens with the result is the same for every station. In short, `Check` does this:

```text
run the action, then read the current HEAD commit
store the result: check name, commit, green or red, summary, fix round
green → move on to the next station
red   → remember the finding
        fix round already at 2? → block: "Still failing after 2 fix rounds: <finding>"
        otherwise               → fix round + 1, back to implementation
```

The log line for a fix round reads like *"… → back to implementation (fix round 1/2)"*, so
you can follow the loop without opening anything.

Three details matter here:

- **Every result carries the commit.** Storing the HEAD commit with each result is what makes rule
  three from the tour possible: a PR only when everything is green *for the same commit*.
- **The finding becomes the next input.** The last finding goes into the next implementation
  prompt, so the agent gets the failing test output or the review comment, not a vague "try
  again".
- **After a fix, everything runs again.** A fix for the review finding can break a test, so the
  stations after implementation are reset to pending. No green result is carried over to a new
  commit.

Two rounds is a deliberate limit. In my experience, an agent that couldn't fix a red check in two
attempts with the real error output in front of it is usually stuck on something a human should
look at: an unclear requirement, a flaky environment, a test that's wrong. The run stops with the
finding in the row, and "Try again" buys exactly one more round, ideally with a line of feedback.

![Detail panel of a task blocked after two fix rounds](/images/blog/agent-board/13-detail-blocked.png)
*Blocked with the finding, no pull request. "Try again" buys exactly one more fix round.*

### A timeout is not a finding

One case looked like a red check at first and turned out to be something else entirely: a check
that runs into its timeout (`CheckTimeoutMin`, 15 minutes by default). Sending that back to the
agent would be a waste. The agent can't make a 40-minute suite faster by editing the code, and it
would happily try.

So a timeout comes back flagged as *technical*, and `Check` handles that before anything else.
A technical result is not a finding about the code, so:

- the run is blocked right away and marked as technically blocked,
- the reason starts with *"Technical error:"*, followed by the summary,
- there's no fix round, and no Claude call is spent on it,
- "Retry" repeats only this one step, not the whole chain.

The message points at the real fix: check the test command or the test scope in the project
settings. Which brings us to the test scope.

## Required checks per project

The board doesn't know how your repository is tested. Each project has three commands, set in the
project dialog or, nicer, checked into the repo as `.agentboard.yml`:

```yaml
# .agentboard.yml (optional, in the target repo)
baseBranch: main
test: dotnet test
codeRules: dotnet test --filter "TestCategory=CodeRules"
openApi: dotnet test --filter "TestCategory=OpenApi"
```

When you open a project, the runner reads that file and otherwise suggests commands for .NET or
npm. A missing CodeRules or OpenAPI command means the check is skipped and counts as green, and
the project dialog shows a warning, because a silently skipped gate is worse than no gate.

### Only the tests the task touched

The first real project I pointed the board at had a test suite that runs for a good while. Running
all of it after every fix round made each task slow and the timeout a regular guest. But the full
suite runs in the pipeline anyway. What the board has to guarantee is narrower: CodeRules and
OpenAPI are green, and **the tests this task wrote or changed** pass.

That's `testScope: changed`:

```yaml
testScope: changed
codeRules: dotnet test --filter "TestCategory=CodeRules"
openApi: dotnet test --filter "TestCategory=OpenApi"
```

`ChangedTests` works in three steps:

1. **Which files?** The diff from the base to `HEAD`, names only, and only added or modified
   files. Deleted files have no tests left to run. Git is told not to quote paths, so file names
   with non-ASCII characters survive the trip.
2. **Which classes?** In every changed `.cs` file it looks for MSTest classes: a `[TestClass]`
   attribute, possibly with other attributes before or after it, then any modifiers and the class
   name.
3. **Which project?** Each file is mapped to its nearest `.csproj`, and the classes are grouped
   per test project.

From the groups it builds one command per test project, from a template with two placeholders:

```text
dotnet test {project} --filter "{filter}" --logger "console;verbosity=minimal"
```

becomes, for example:

```text
dotnet test tests/Orders.Tests/Orders.Tests.csproj --filter "ClassName~OrderExportTests|ClassName~PatchOrderTests" --logger "console;verbosity=minimal"
```

A `.runsettings` file is only passed if the repo has one, and classes are batched 25 at a time so
the command line stays short. Two safety rules came out of real use:

- **No new test classes in the diff means nothing runs, and the step is green.** The log says why:
  *"no new or changed test classes in the diff – nothing to run (the full suite runs in the
  pipeline)"*.
- **A custom `test:` command without `{project}` and `{filter}` aborts the step** instead of
  quietly running the whole suite. If you asked for "changed only", you get "changed only" or a
  clear error.

## A pull request only for the code that was checked

All green results are stored with their commit. The PR step then asks one question: is there a
green result for tests, review, CodeRules and OpenAPI *for the code we're about to push*?

For each of the four required checks, the step takes the **latest** result with that name. It
counts only if it's green and if its commit has the same tree as the current `HEAD`. An older
green result doesn't rescue a newer red one, and a commit that no longer exists in the worktree
simply doesn't count. If anything is missing, there's no PR, and the log says exactly what:

```text
PR refused: commit 3f9c2a1 lacks a green result for review, openApi
```

Note the comparison: not "same commit hash" but **same tree**. A git tree hash is the fingerprint
of the content. Two commits with different messages, authors or parents but identical files have
the same tree. That distinction becomes important in the next gate, which rewrites commits on
purpose.

## The gate without an agent: ticket & commits

The first real PR the board opened went red in the pipeline within seconds. Not the build, not the
tests: *commitlint* and a *linked ticket* check. The code was fine. The commit messages weren't,
and the PR didn't reference an issue the way the pipeline expected.

My first instinct was another fix round: tell the agent "the commit messages are wrong". Then I
realised how silly that is. Commit messages and ticket links are pure **metadata**. They follow a
precise, published rule set, and they don't touch a single line of code. That's not a job for a
language model, it's a job for a few dozen lines of deterministic C#. So the last gate before the
PR, "Ticket & commits", runs without any agent.

```mermaid
flowchart TB
    S[PR step] --> T{Ticket real<br/>and in this repo?}
    T -- no --> CI[Create issue,<br/>link it] --> L
    T -- yes --> L{All commits base..HEAD<br/>commitlint-compliant?}
    L -- yes --> P[Push + PR]
    L -- no --> RW[Reword each commit<br/>same tree, author, date]
    RW --> L2{Compliant now?}
    L2 -- yes --> P
    L2 -- no --> SQ[Squash into one<br/>compliant commit] --> L3{Compliant now?}
    L3 -- yes --> P
    L3 -- no --> B[Blocked: repo rules<br/>beyond what the runner knows]
```

### Linting like commitlint

`ConventionalCommit.Lint` checks a message the way commitlint with
`@commitlint/config-conventional` does, error-level rules only: type present and allowed,
lower-case type, subject present, no trailing period, no upper-case start, header and body lines at
most 100 characters. Merge, revert and `fixup!` commits are ignored, just like commitlint's default
ignores.

The header is parsed as `type(scope)!: subject`, and every error is reported under its
commitlint rule name (`type-empty`, `type-case`, `type-enum`, `subject-empty`,
`subject-full-stop`, `subject-case`, `header-max-length`, …), so the log reads like the pipeline
would. For `feat: Export orders.` that's:

```text
subject-full-stop: description ends with a period
subject-case: description starts with an upper-case letter
```

Repositories have opinions, so `CommitRules.Load` looks for `commitlint.config.*` or
`.commitlintrc*` in the worktree and applies the overrides it understands: lengths,
`subject-case`, `type-case` and `type-enum`. A rule at level 1 is only a warning in commitlint and
keeps CI green, so the runner treats it as off.

The runner writes its own commit messages by the same rules, so a run nobody touched usually passes
the gate unchanged. The gate earns its keep when someone pushed a commit by hand into the branch,
or when a repo introduced commitlint after the run started.

### Rewording without touching the code

When a message fails, `Repair` turns it into a compliant one without losing content.
`Tests: Fix flaky export test.` becomes `test: fix flaky export test`, `Bugfix: …` becomes
`fix: …`, and anything unrecognisable gets the type of the task. Then `Git.Reword` rebuilds the
commits with git plumbing, one `commit-tree` per commit, no checkout, no rebase:

```text
for each commit from base to HEAD:
    new message = repair(old message)
    nothing rewritten yet and message unchanged? → keep the commit as it is
    otherwise → new commit: original tree, original author and date, new message,
                on top of the previous (new) commit
move the branch to the last new commit, only if it still points at the old HEAD
```

The leading commits that are already fine stay untouched, hashes and all. Rewriting starts at the
first message that needs a fix, because from there on every commit needs a new parent.

Each new commit reuses the **original tree** (`sha^{tree}`), the original author and the original
date. Only the message changes. Because the new `HEAD` has the same tree as the old one, the "same
tree" check above still finds every green result. No tests run again, no review, no agent. The log
says it plainly: *"2 commit message(s) corrected – code unchanged"*.

`update-ref` with the old value as the last argument is a compare-and-swap: if anything moved the
branch in the meantime, git refuses, and nothing is lost.

### Pushing rewritten history, carefully

If the old commits were already pushed, the new ones can't simply go on top. The runner remembers
the SHA of the remote branch and pushes with `--force-with-lease` against exactly that SHA. If
someone else pushed to the branch in the meantime, the lease fails and the push is refused.
Overwriting a colleague's commit to fix a commit message would be a terrible trade.

### Squash as the fallback, a blocker as the last resort

Rewording one by one doesn't work for every history. A merge commit has two parents, and the simple
loop above steps aside. Then the gate squashes the whole branch into one compliant commit, again
with the same tree, and lists the original subjects in the body:

```text
feat: export orders as csv

Squashed from:
- Merging side
- docs: describe the export format
- WIP export
```

If the repo doesn't allow the type the runner wants (say `feat` isn't in `type-enum`), it takes
`chore` if allowed, otherwise the first allowed type.

The gate only blocks if the repo demands more than the runner knows, for example a custom
commitlint plugin. The run then stops with the exact commits and errors, and "Try again" re-checks
only the gate. It never starts a fix round, because there's nothing for an agent to fix.

### The ticket half

The other half makes sure the PR closes a real issue in this repository. If the project is live
but the run's issue came from the simulator (the project went live later), or the issue doesn't
exist in the repo, the gate creates a real issue, assigns it and links it. The PR body carries
`Closes #N`, and branch names follow `<type>/<N>-…`, so a linked-ticket check finds it either way.
An existing PR, even one opened by hand, gets a missing `Closes #N` line and a compliant title. The
title is linted too, because with squash merge it becomes the commit message on `main`.

![Technical tab with five check results on the same commit](/images/blog/agent-board/10-detail-tech.png)
*Five results, one commit. "Ticket & commits" confirms the linked issue and that every commit message is commitlint-compliant.*

## Gates compared

| | Agent self-check | Fix round via agent | Deterministic gate |
|---|---|---|---|
| Cost | part of the session | a full agent round | none |
| Who decides | the agent | the exit code | rules in code |
| Good for | catching obvious failures early | red tests, review findings | commits, ticket, PR title |
| Changes code | yes | yes | never, same tree |
| Re-runs checks | maybe | always | not needed |
| When it gives up | "all tests pass" | blocked after 2 rounds | only for rules it doesn't know |

The agent's self-check is genuinely useful. It catches most failures before the runner ever sees
them. It just isn't the thing that decides.

## Testing the board itself

A board that enforces quality gates had better be tested itself. But an end-to-end test that calls
a real coding agent is slow, costs money and never gives the same answer twice. And one that opens
real pull requests on GitHub is something you run exactly once before your colleagues ask
questions.

The two adapter interfaces from the tour solve both problems. The orchestrator only knows
`IAgentAdapter` and `IGitHubAdapter`, so the tests swap in two deterministic implementations.

### A demo agent that does real work, predictably

`DemoAgent` isn't a mock that returns `true`. It writes real files into the real worktree, commits
them and lets the real runner check them. The CodeRules check, for instance, actually reads every
`*Service.cs` file under `src` in the worktree and goes red if one of them calls `IsProduction()`,
with the file name in the finding: *"CodeRule violated: IsProduction() in OrderService.cs"*.

In round 0 the demo agent writes `env.IsProduction()` into `OrderService.cs`, the review flags it,
and in round 1 it writes an options-based version. The fix loop runs for real, only the "thinking"
is scripted.

Everything else is driven by markers in the task description. That's how the tour produced a
question, a review finding and a check that never turns green:

| Marker | Effect |
|---|---|
| `#frage` | asks a question during implementation |
| `#finding` | review finding in round 0 |
| `#check-rot` | OpenAPI check always red, run blocks without a PR |
| `#check-rot-1` | OpenAPI check red only in round 0 |
| `#check-timeout` | OpenAPI check times out, technical block |
| `#ci-flaky` / `#ci-rot` | simulated CI on the PR: red then green, or red for good |
| `#unclear` / `#too-big` | backlog assessment results |

(Yes, some markers are German. They're from the very first evening, and by now they're the most
stable API in the project.)

### A GitHub that lives in a JSON file

`SimulatedGitHubAdapter` hands out issue and PR numbers, keeps them in `github-sim.json` and knows
drafts, "ready for review", approvals, review threads, merges and CI runs. Everything it does shows
up with a *simulated* tag in the UI, so nobody mistakes a simulated PR for a real one. For the
review features there's even a simulated reviewer: `POST /api/sim/runs/{id}/review-comments`
drops comments on a PR, and the board has to deal with them like with real ones.

The rule I kept to: **every new GitHub feature gets its simulation in the same commit.** That's
what keeps the demo and the end-to-end test working without a token.

### One script, one real runner process

`scripts/e2e.mjs` is plain Node, no test framework. It builds the runner into its own output folder
(so a runner I have open doesn't lock the binaries), starts it as a real process with a temporary
data directory and talks to it only over HTTP. The runner gets a handful of switches: its own
data directory and port, demo mode on, at most two runs in parallel, and `--StepMs=150`. The
script considers it started as soon as the config endpoint answers.

`--StepMs=150` makes each demo step take 150 ms instead of 2.5 seconds, so a full run through all
stations takes about a second. The checks read like the requirements they test. Section four, for
example, creates a task with `#check-rot` in its description, waits until the run is blocked and
then asserts four things: no PR exists, the PR station is still pending, the fix round counter is
at 2, and the blocked reason mentions OpenAPI. You'll see its output further down.

The gate test is my favourite. It commits a badly formatted message straight into the worktree,
the way a human would, asks for a rework with one line of feedback, waits until the run is done
again and then reads subject and author of every commit since the base:

```text
committed by hand:  Tests: Manual tweak for the review.
expected after:     test: manual tweak for the review   (author still "e2e")
```

The check's own wording says it best: *"commit message fixed without agent, author preserved"*.

A second variant merges a side branch with a free-form merge message and expects exactly one
squashed, compliant commit afterwards, with the side branch's file still there.

### Pulling the plug

Rule five from the tour says nothing gets lost on a restart. The only honest way to test that is to
kill the process the hard way, in the middle of a step:

```js
proc.kill("SIGKILL"); // hard kill, like a crash
```

No shutdown hook, no chance to save anything. Then the script starts a fresh runner on the same
data directory and checks:

- every task that was there before the kill is visible again,
- a task waiting for an answer still has its open question,
- the run that was interrupted mid-step is *resumable*, and is **not** restarted automatically.

After resuming, the test checks that the run continued in the same worktree and that the issue
wasn't created twice, because issue and PR creation have to be idempotent for a resume to be safe.

### A fake webhook endpoint

Notifications (more in [part six](/blog/2026-agent-board-autopilot-and-the-cockpit/)) go to a
webhook. The test doesn't need a chat tool for that, just a tiny HTTP listener built into the
script. It listens on localhost on a random free port, writes down the path and the JSON body of
every request it gets, and answers each one with a plain 200.

The checks then wait for a question to show up as an Adaptive Card, a Slack-style URL to get a
Block Kit message, and make sure the secret part of the webhook URL never appears in the API
response or the log.

### What a run looks like

Today the script has sixteen sections, from the prepared demo tasks through rebase, review
comments, flaky CI and autopilot to the backlog. The last run before writing this:

```text
4) Red required check prevents the PR
  ✓ no PR created
  ✓ blocked with a finding after 2 fix rounds

4b) Check timeout blocks technically, without a fix round
  ✓ technically blocked, no fix round
  ✓ reason: timed out, no PR
...
16) Backlog: sim issues, assessment, take over as task, label option
  ✓ empty label → only assigned issues (#902)

All checks passed
```

169 checks, a few minutes, no token, no AI credits, and the same result every time. Every new
feature gets a new section before it's called done.

## Pitfalls

- **"Green" without a commit is meaningless.** Store every result with the commit it ran against,
  and compare trees, not hashes, if you ever rewrite history.
- **Don't let the agent fix what isn't code.** Timeouts, commit messages and ticket links don't
  get better with another agent round. Classify them as technical or fix them deterministically.
- **A skipped check must be visible.** "No command configured" counts as green, but the board
  says so, in the result and in the project dialog.
- **"Changed tests only" must fail loudly.** A template without placeholders aborts instead of
  running the whole suite behind your back.
- **Rewritten history needs a lease.** `--force-with-lease` against the remembered SHA, and
  `update-ref` with the old value, so a concurrent push is never silently overwritten.
- **Resume means idempotent.** If issue and PR creation aren't safe to repeat, a restart in the
  wrong second gives you two issues. Test it with a hard kill, not a polite shutdown.
- **Every external feature needs its simulation.** Added in the same commit, otherwise the
  end-to-end test quietly stops covering it, or starts needing a token.
- **Fast-forward your tests, not your logic.** `--StepMs=150` speeds up the demo agent, but the
  orchestrator, git and the gates run exactly as in production.

## Summary

- The agent may check its own work, but **the runner runs the commands and the exit code
  decides.**
- A red check or review finding goes back to the agent with the real output, **at most twice**,
  then the run blocks with the finding. A **timeout blocks technically**, without a fix round.
- **A PR only when tests, review and all required checks are green for the same tree.**
- Required checks live **per project**, ideally in `.agentboard.yml`, and `testScope: changed`
  runs only the MSTest classes the task added or changed.
- The **"Ticket & commits" gate** runs without an agent: it lints like commitlint, rewords commits
  with the same tree, author and date, pushes with a lease, squashes as a fallback and only blocks
  for rules it doesn't know.
- The board is tested **end to end against a real runner process**, with a deterministic demo
  agent, a simulated GitHub, a hard kill and a fake webhook endpoint.

[Next up](/blog/2026-agent-board-from-pull-request-to-merge/): what happens after the PR is
open. Rebasing onto a moving `main`, review comments the agent fixes or answers, and merging only
when GitHub agrees.
