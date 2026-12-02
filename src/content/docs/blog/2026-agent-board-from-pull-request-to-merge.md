---
title: From pull request to merge — the part after "all green"
date: 2026-12-05
draft: false
authors: rene
tags: [ai, coding-agents, claude-code, git, github, dotnet, aspnetcore]
excerpt: A green pull request is where the real work starts. The base branch moves, CI turns red for no reason, reviewers leave comments and approvals get dismissed. How the developer agent board keeps watching every PR, rebases with the agent resolving conflicts, answers review comments thread by thread and merges only the commit it actually checked.
---

:::note[Series]
Part five of the series [*Building a developer agent board*](/series/developer-agent-board/).
The previous part covered [quality gates and how to test the whole thing](/blog/2026-agent-board-quality-gates-and-testing/).
The next part is about [the autopilot and the cockpit](/blog/2026-agent-board-autopilot-and-the-cockpit/).
:::

In the first version of the board, a task ended with a green row and a PR number. Done, I thought.
Then I looked at what actually happened to those pull requests over the next two days:

- Somebody merged into `main`, and three of my PRs were suddenly **four commits behind**. One of
  them would conflict.
- CI went red on one PR. I re-ran it by hand, it went green. Nothing in the code had changed.
- A reviewer left five comments. Two were real bugs, one was a question, two were a matter of
  taste. Answering them took longer than the original fix.
- After my rebase, the repo rule *dismiss stale approvals* removed an approval I had waited a day
  for.

None of this is hard. It's just a lot of small, boring steps, and they come at the worst possible
time. So the board learned to handle the part after "all green" too. This post walks through it:
real pull requests, a status poll, drift detection, rebases with conflict resolution, review
comments, flaky CI, and a merge that only happens on the exact commit that was checked.

## Real pull requests via the gh CLI

The board talks to GitHub through the same `IGitHubAdapter` interface as in
[part one](/blog/2026-agent-board-many-agents-one-board/). The simulated adapter keeps the demo
and the end-to-end test deterministic. The live adapter is a thin wrapper around the `gh` CLI, so
it works with GitHub and GitHub Enterprise alike, and it runs as whoever is signed in with
`gh auth`. No extra token, no app registration.

Creating a pull request is three steps, and the second one is the important one:

1. **Push the branch.** The worktree branch lives in the project repo, so it's a plain push to
   `origin`. When the branch history was rewritten (rebase, squash, undo), the push carries a
   `--force-with-lease` against the remote SHA the runner last saw.
2. **Look for an open PR for that branch first.** If there is one, the runner reuses it and only
   makes sure its metadata is right.
3. **Only otherwise create the PR**, against the project's base branch, with title and body, and as
   a draft if the project wants that.

Because step 2 reuses any open PR for the branch, the PR step is **idempotent**. A crash between
push and `gh pr create`, a retry, a PR I opened by hand: the runner picks up whatever is there and
only fixes the metadata (a missing `Closes #N`, a title that isn't a conventional commit).

That idempotency pays off in a second place. Projects often start in simulated mode and get
switched to live later. Finished runs from that time have a *simulated* PR, which helps nobody. On
startup and when a project is switched, the runner notices those runs and simply runs the PR step
again, without agent and without tests. The check results still apply to the same code, the
[ticket and commits gate](/blog/2026-agent-board-quality-gates-and-testing/) creates a real issue
if needed, and a real PR appears. No click.

The project option *Draft PR* adds `--draft`. I use it for anything that should get a last look
from me before a reviewer sees it. More on releasing drafts below.

## Watching the PR: one poll, many signals

Once a PR exists, the orchestrator keeps an eye on it. The main loop already ticks every 250 ms
for the job queue. Two more timers hang off it:

- **Every 15 seconds** the PR status poll runs in the background, and the autopilot runs right after
  it, so it always decides on fresh status. Pending rebase requests are picked up on the same tick.
- **Every 5 minutes** a drift check runs for all projects, also in the background, so neither timer
  ever holds up the job queue.

The 15 seconds are the tick, not the rate at which GitHub gets asked. `PollPrStatus` picks the
interval per PR: about 15 seconds while CI is running, 5 seconds while a flaky check is waiting for
its rerun, once a minute for a quiet open PR, and never again for PRs that are merged, closed or
haven't changed for three days. That keeps a board with twenty PRs well inside the API limits.

Each poll is one `gh pr view --json` call with everything the board needs:

```text
state, isDraft, url, statusCheckRollup, reviewDecision, latestReviews,
reviewRequests, mergeable, mergeStateStatus, headRefOid
```

`RefreshPrStatus` compares the new status with the previous one and turns every **change** into
an activity entry and an event: CI went green or red, the PR left draft, it was approved, changes
were requested, the approval was dismissed, the PR was merged. Merged or closed also removes the
worktree (the branch stays) and brings the next drift check forward, because the base just moved.

One detail cost me an evening. After every push the runner clears the cached CI status, so a fresh
one gets fetched. The first poll after that saw `APPROVED` and happily reported "PR approved" again.
The fix is a field on the run that survives the push: the last known review decision. The poll
compares against the cached status if there is one and falls back to that field otherwise. After a
push the CI status is empty, but the approval is not new, and now the board knows it.

On the board this shows up in two extra columns, **CI** and **Review**, to the right of the PR
column:

![Board with CI and Review columns after the pull requests](/images/blog/agent-board/16-board-changes-requested.png)
*The last three columns follow the pull request: "Changes" requested on one PR, approved on others, a flaky check marked, and "↓1" badges where `main` moved on.*

## Drift: knowing about conflicts before anyone rebases

Every five minutes, `CheckDrift` fetches each project once and asks two questions per open branch:
how far behind the base is it, and would a rebase conflict? The first is a `rev-list --count`. The
second used to need a scratch checkout. With `git merge-tree --write-tree` it doesn't.

`merge-tree` performs the merge purely in the object database. It touches neither a worktree nor
the index, so it can run against a branch while an agent is busy in its worktree. The drift record
per branch holds the commits behind, the base SHA it was checked against, a timestamp and the
conflict result, and the rules are simple:

- **Not behind at all:** no merge needed, no conflict, done.
- **Exit code 0:** behind, but the rebase would be clean.
- **Exit code 1:** conflicts, and the file names come for free in the output (after the tree ID).
  The board keeps up to 20 distinct names.
- **Anything else** (for example a git that is too old for `--write-tree`): the conflict state is
  *unknown*, not "clean". Better no badge than a wrong one.

The board shows the result as a small badge: `↓3` for "three commits behind", red with a tooltip
listing the files if it would conflict.

The result is only written to the run when something changed, so a quiet board doesn't rewrite
twenty `state.json` files every five minutes.

## Rebase, with the agent resolving conflicts

A click on *Rebase* (or the project-wide *Sync*, see below) puts the run back into the queue with
`Step.Rebase`. It waits for a slot like any other step, because it may need the agent.

```mermaid
flowchart LR
    F[fetch] --> B[backup ref<br/>refs/agentboard/backup/&lt;run&gt;]
    B --> R[git rebase base]
    R -- clean --> V[required checks<br/>verify mode]
    R -- conflict --> RR{rerere knows it?}
    RR -- yes --> R
    RR -- no --> A[agent resolves<br/>exactly these files]
    A -- markers left --> X[abort rebase<br/>blocked, branch unchanged]
    A -- resolved --> R
    V --> P[push with<br/>force-with-lease]
```

A few things make this safe enough to do without watching:

- **A backup ref first.** Before the rebase starts, the old head is stored under
  `refs/agentboard/backup/<runId>`. Whatever happens next, the old state is one `reset` away.
- **`rerere` is on.** `rerere.enabled=true` and `rerere.autoupdate=true` are passed per call. A
  conflict that was resolved once (in this rebase or an earlier one) is replayed by git, without
  the agent.
- **The agent gets a narrow job.** It is told which files conflict, sees the upstream commits it is
  taking in, and must "merge both intents, keep the base change as well as your change, do not
  silently discard anything". It may build, but `git add`, `commit`, `rebase`, `checkout` and
  `reset` are blocked. The runner stages and continues.
- **Trust, then verify.** After the agent says "done", the runner scans the files for leftover
  conflict markers itself. Any marker, or an agent that gives up, aborts the rebase. The branch is
  back where it was, the run is *blocked* with the file names, and *Try again* repeats the rebase
  (ideally after a hint from me).

After a successful rebase the required checks run again in verify mode: tests, CodeRules and
OpenAPI, without another implementation round. The review is the expensive one, so the runner
checks whether it can be carried over. The idea: if the branch's own diff is unchanged, the
reviewed change is the same change, just on a newer base. So the runner builds a key from the
branch's own diff before the rebase (old base to old head) and after it (new merge base to new
head), and compares the two.

That key is the branch's own diff with zero context lines, blob IDs and line numbers stripped.
If upstream only moved our change a few lines down, the key is identical and the review result is
copied to the new commit, with a note saying so. If a conflict was resolved, the review always runs
again.

### Undo

Sometimes a rebase is correct and still unwanted, for example because it just cost an approval.
*Undo* resets the branch to the backup, and then does the part that makes it useful: it looks up
the last green check results whose **tree** matches the old head and puts them back on top. The PR
step pushes the old state again with `--force-with-lease`, and the run is exactly where it was
before, green checks included.

### Sync: rebase everything that's stale

*Sync* in the board header runs a drift check for the project and then rebases every finished run
that is behind, PRs first. Runs that are still active get a *rebase scheduled* flag and are rebased
as soon as they finish. Monday morning, one click, coffee.

## Review comments: fixed, explained or answered

Here is where an agent saves me the most time, and where I was most careful. A reviewer's comment
can be a real bug, a question, a misunderstanding or a matter of taste. An agent that just "applies
all feedback" makes the PR worse half the time.

The live adapter reads everything it needs with a single GraphQL query via `gh api graphql`: who
the signed-in user is, the PR's review threads (resolved or not, outdated or not, file and line,
and each comment with author, body, diff hunk and link), and the recent *changes requested*
reviews with their body.

A thread counts as open if it isn't resolved and **I wasn't the last one to write in it**. If the
last comment is mine, the ball is with the reviewer. The body of a *changes requested* review
without a thread counts too.

*Address review* sends those comments to the agent, each with its diff hunk and a key (`K1`,
`K2`, …), and asks for a decision per comment:

> Assess each comment critically and honestly, not to please:
> - **Valid** (bug, missing case, real improvement, violates the repo's conventions, task not fully
>   done): fix it in code → `fixed`, reply briefly what you changed.
> - **Not valid** (misunderstanding, contradicts the task or conventions, pure matter of taste, out
>   of scope): change nothing → `explained`, explain factually and politely why it stays, suggest a
>   separate ticket if appropriate.
> - **Pure question:** answer it → `answered`.

The answer comes back as structured JSON, one entry per key. The runner commits the fixes as one
conventional commit, and then the important rule kicks in: **no reply is posted before the checks
are green and the commit is pushed.** Only then does the runner walk through the decided,
not-yet-posted items and reply in each thread. A reply looks like this:

```text
✅ Fixed in `abc1234`: <what the agent changed>      (for "fixed")
💬 <explanation or answer>                           (for "explained" and "answered")
— <who> via Developer Agent Board                    (small signature line)
```

So a reviewer never reads "fixed" for a commit that then fails the tests, and every reply says which
commit to look at. If the agent changed nothing (only explanations and answers), the old check
results stay valid and the replies go out right away. Each posted reply is marked, so a retry never
answers the same thread twice. And every reply is signed: nobody should mistake an agent's
explanation for mine.

![Review round with one fixed, one explained and one answered comment](/images/blog/agent-board/17-detail-review-round.png)
*Fixed, explained, answered. The replies went out only after the checks were green for the fix commit, and the reviewer approved again.*

## Ready for review, optionally squashed

A draft PR gets released with *Ready for review*. The runner doesn't just flip the flag:

1. If the branch is behind, it **rebases first**, with the required checks, and releases afterwards.
2. With the project option *Squash commits*, the PR step squashes the branch into one conventional
   commit. The tree stays the same, so every check result stays valid, and the squash commit lists
   the original subjects in its body.
3. The ticket and commits gate checks the result, the push replaces the old commits with
   `--force-with-lease`, and only then is the PR marked ready.

The reviewer gets an up-to-date branch with one clean commit, and I don't have to remember which of
those three things I forgot.

## Merge: only the commit that was checked

Merging is the one step with a real external effect, so it has the most checks. The board computes
a **merge blocker** for every finished run and shows it as a plain sentence instead of a disabled
button. The checks run in a fixed order, and the first one that hits wins:

| # | Condition | Sentence on the board |
|---|---|---|
| 1 | the task isn't done and finished yet | "Task still running" |
| 2 | no PR or no PR status yet | "Fetching PR status" |
| – | the PR is no longer open (merged or closed) | no blocker, nothing to merge |
| 3 | the PR is a draft | "still a draft" |
| 4 | review decision is *changes requested* | "Changes requested" |
| 5 | review decision is *review required* | "Approval missing" |
| 6 | CI failed | "CI red" |
| 7 | CI still pending | "CI running" |
| 8 | the drift check says the branch is behind | "↓3 – rebase first" |
| 9 | GitHub's merge state is *dirty* | "Conflicts" |
| 10 | GitHub's merge state is *blocked* | "Blocked by GitHub (branch rules)" |
| 11 | GitHub's merge state is *behind* | "Branch not up to date" |

The order matters: the first blocker is the one to act on. "Approval missing" is more useful than
"Blocked by GitHub", even though both are true.

The runner repeats the same checks on the server side, with a fresh status and a fresh fetch,
because the UI may be two seconds old. "Behind the base" is a team rule on top of GitHub: even if
the repo doesn't require an up-to-date branch, I don't want to merge something that was never tested
together with the current `main`. Then it compares the PR head on GitHub with the local head of
the worktree. If they differ, it stops with a plain message ("the PR is at X, the local branch at
Y – update the PR first"). Only if they match does it merge, passing the local head along:

```text
gh pr merge <n> --squash|--rebase|--merge --match-head-commit <head>
```

If someone pushes to the branch between my click and the merge, GitHub refuses. The merge method
comes from the repo: the allowed methods from the repo settings, intersected with the rulesets for
the base branch (linear history rules out merge commits). Squash is preferred, then rebase, then a
merge commit. The board never picks a method the repo would reject.

### Dismissed approvals

Many repos dismiss stale approvals on every push. That turns "rebase, then merge" into "rebase,
wait a day for a new approval, then merge". The board can't change that rule, but it can be honest
about it:

- The drift blocker says `↓3 – rebase first`, and the merge error adds *"(per repo rule this
  dismisses the approval)"* when GitHub reports that rule.
- When an approval disappears, the poll reports *Approval dismissed – review needed again* as an
  event, so it doesn't go unnoticed.
- The autopilot (next part) knows the trade-off: it doesn't rebase an approved PR just because the
  base moved, unless merging would otherwise be blocked.

## Flaky CI: one rerun before anyone gets blamed

Red CI used to cost an agent round: the board fetched the failed log, sent it to the agent, the
agent "fixed" something, the next run was green. Sometimes the fix was real. Often the test was just
flaky, and the agent had committed a harmless but pointless change.

Now a red PR gets **one automatic rerun per head commit** first:

```mermaid
sequenceDiagram
    participant B as Board (poll)
    participant G as GitHub Actions
    B->>G: status: unit-tests failed (head abc1234)
    B->>G: gh run rerun <run> --failed
    Note over B: CiRerun { HeadSha = abc1234, State = running }
    B->>G: poll every 5 s
    alt green
        B->>B: flaky.json += unit-tests, event ci.flaky
    else still red
        B->>B: event ci.failed, offer "Fix CI failure"
    end
```

The run ID comes from the check URL (`…/actions/runs/<run>/job/<job>`), and `gh run rerun <run>
--failed` repeats only the failed jobs. Checks that only verify metadata (commitlint, linked ticket,
PR title) are never rerun, a rerun can't fix a commit message. If the CI isn't GitHub Actions and
can't be rerun this way, the red status counts as a real failure right away.

The tricky part is knowing when the rerun has a result. The first poll after `gh run rerun` often
still sees the **old** red. Treating that as "still red after retry" would defeat the whole idea. So
red only counts as the rerun's result if the new attempt is recognisable. When it starts a rerun,
the runner remembers the head commit, the time and the URLs of the failed jobs. Then, on every
poll:

- **Pending** is noted: the checks were seen running, so the next result is the new one.
- **Green** is always a result. The rerun worked.
- **Red** only counts if there is evidence of the new attempt: the poll saw the checks running in
  between, or a failed job has a **new job URL** (a rerun gets new job IDs), or three minutes have
  passed. Whichever comes first.

Green after the rerun means flaky: an entry in `flaky.json` per check, with project, PR and head
commit, and an `ci.flaky` event. No agent, no commit. The project dialog shows the list sorted by
frequency, which turns "I think that test is flaky" into "that test was flaky eleven times this
month", a much better ticket.

![A board row with a red CI run being retried once](/images/blog/agent-board/18-board-ci-retried.png)
*"Re-running": the red check gets one retry for this head commit before anyone calls it a failure.*

![Flaky tests list in the project settings](/images/blog/agent-board/24-project-flaky.png)
*It turned green, so it's recorded as flaky in the project settings instead of costing an agent round.*

The option *Automatically retry red CI once* is on by default. It doesn't touch code, so it's one
of the few automations I'm happy to have on without asking.

## The board vs. doing it by hand

| | By hand | Agent board |
|---|---|---|
| Knowing a PR is behind | when the merge button says so | `↓3` badge, conflict files before you rebase |
| Rebase with conflicts | you, in a terminal | agent resolves, runner verifies no markers, checks rerun |
| Rebase gone wrong | reflog archaeology | *Undo*, old green results restored |
| Review comments | read, fix, reply, push, in some order | per-thread decision, replies after green push |
| "Fixed" replies | sometimes before the push | always with the pushed commit hash |
| Flaky CI | re-run, shrug, forget | one rerun per commit, recorded in `flaky.json` |
| Merge | button, hope | blocker sentence, same checks server side, `--match-head-commit` |

To be fair to the manual way: for a single PR with one reviewer, the GitHub UI is perfectly fine,
and GitHub's own auto-merge does a good job of waiting for green checks. The board earns its keep
when there are many PRs at once and the boring steps start piling up.

## Pitfalls I ran into

- **Old red looks like new red.** The rerun detection above exists because the first version
  reported "still red after rerun" five seconds after starting the rerun. Always wait for evidence
  of the new attempt.
- **A cleared cache is not a change.** Clearing the CI status after a push made every approval look
  new. Keep the last known review decision outside the cache.
- **"Fixed" before the checks is a lie waiting to happen.** Post replies only after the commit is
  pushed and green, and include the hash.
- **"Unknown" is not "clean".** When `merge-tree` fails for another reason than a conflict, the
  board shows no conflict state instead of a green one. A wrong all-clear is worse than none.
- **Force push needs a lease.** Rebases, squashes and undos rewrite history. Every push of rewritten
  history uses `--force-with-lease` against the remote SHA the runner last saw, so a colleague's push
  to the same branch is never overwritten.
- **Don't let the agent run git.** Conflict resolution and review fixes are file edits. Staging,
  committing, rebasing and pushing stay with the runner, so the history is always the one the runner
  checked.
- **Merge the commit you tested.** `--match-head-commit` is one flag and closes a whole class of
  race conditions.

## Summary

- A green PR is the start, not the end. The board **polls every PR** at an adaptive rate and turns
  each change in CI, review or state into an activity entry and an event.
- **`git merge-tree --write-tree`** tells you how far a branch is behind and which files would
  conflict, without touching a worktree.
- **Rebases** run with a backup ref, `rerere`, an agent that resolves exactly the conflicting files
  and a runner that verifies the result. *Undo* restores the old state and its green checks.
- **Review comments** get one decision each: fixed, explained or answered. Replies are posted only
  after the checks are green and the commit is pushed.
- **Merges** only happen when the blocker list is empty, on exactly the checked head commit, with
  the method the repo allows.
- **Flaky CI** gets one rerun per head commit before anyone, human or agent, starts fixing.

[Next up](/blog/2026-agent-board-autopilot-and-the-cockpit/): chaining all of this together. The
autopilot releases, rebases, answers reviews and merges on its own, and the cockpit makes sure I
only hear about the things that need me.
