---
title: From board to cockpit — autopilot, notifications and a backlog that assesses itself
date: 2026-12-06
draft: false
authors: rene
tags: [ai, coding-agents, claude-code, github, automation, dotnet, aspnetcore, react]
excerpt: A board shows you what's going on. A cockpit also does the routine work and only calls you when something actually needs a decision. The last part of the series covers the event journal, browser and webhook notifications, an autopilot that takes a pull request from draft to merge one careful step at a time, and a backlog sidebar that tells you which issues an agent can handle.
---

:::note[Series]
Part six, and the last part, of the series [*Building a developer agent board*](/series/developer-agent-board/).
The [previous part](/blog/2026-agent-board-from-pull-request-to-merge/) covered the buttons between a
finished task and a merged pull request. If you're new here, [start with the tour](/blog/2026-agent-board-many-agents-one-board/).
:::

After the last part the board could do everything between "PR created" and "PR merged": rebase,
ready for review, address review comments, fix CI, merge. Every one of those was a button, and after
a week I noticed what my day looked like. I opened the board, clicked "Rebase" on three tasks, waited,
clicked "Ready for review", went to get coffee, came back, clicked "Address review comments" on the
one task that had some, and checked whether CI was green yet.

None of those clicks needed me. The board already knew everything it needed to decide them. I was
the slowest part of a loop that should run on its own.

At the same time the opposite problem showed up. With more tasks running, the important things got
quieter. An agent asking a question looked exactly like nine tasks that were simply busy, unless I
happened to look at the board at the right moment.

So this part is about two things that belong together:

- **Do the routine work yourself.** An autopilot that chains the steps a human would click anyway.
- **Tell me only what matters.** An event journal and notifications for the moments that really need
  a person.

And because a cockpit also needs fuel, a **backlog sidebar** that brings in new work and says how
well each issue fits an agent run.

## One rule above everything

Before any of the automation, I wrote one sentence into the plan and stuck to it:

> **Nothing with an external effect happens without a click or an explicit option. New automations
> default to off.**

Merging, posting review replies, calling a webhook: all of that is visible to other people. The board
may prepare it, but either I press the button, or I switched on an option that says, in plain words,
"you may do this for me". That rule shows up in every section below.

## The event journal

Notifications, the autopilot and a future morning briefing all need the same thing: a reliable list
of what happened. So the first building block is boring on purpose, an append-only file with one JSON
line per event.

```csharp
public sealed record BoardEvent(
    long Id,                        // sequential, for "since last poll"
    DateTimeOffset At,
    string? RunId, string ProjectId,
    string Type,                    // e.g. pr.created, review.approved, run.question
    string Title, string? Detail, string? Url,
    string Severity,                // info | action | problem
    bool Notify);                   // per project settings
```

`EventLog` appends each event to `<DataDir>/events.jsonl` under a lock and keeps the list in memory
for queries. On startup it reads the file back line by line. Empty lines are skipped, and so is a
line that doesn't parse, which in practice is a half-written last line. A crash in the middle of a
write is exactly the moment you don't want the whole journal to fail.

The event types are a small catalog: `pr.created`, `pr.ready`, `pr.merged`, `review.approved`,
`review.changesRequested`, `review.approvalDismissed`, `ci.failed`, `ci.passed`, `ci.flaky`,
`run.question`, `run.blocked`, `run.done`, `rebase.done`, `rebase.conflictUnresolved`, `reviewfix.done`, `cost.threshold` and two
autopilot events. Each one carries a severity: **info** (nice to know), **action** (you can or
should do something) and **problem** (something is stuck).

### Questions and blockers come from many places

Most events are emitted right where the activity log already wrote a line: the PR poll, the PR step,
the rebase. Questions and blockers were trickier. A task can become blocked in a dozen places, a red
check after two fix rounds, a timeout, an unresolved conflict, a technical error. Adding an `Emit`
call to each of them is a guaranteed way to forget one.

So those two come from a single place instead, the status change in the `StateStore`. Whenever a
task's status changes, one hook looks at the new status:

| New status | Event | Severity | Detail |
|---|---|---|---|
| Waiting, with an open question | `run.question` | action | the question text |
| Blocked, after a failed rebase | `rebase.conflictUnresolved` | problem | the blocked reason |
| Blocked, any other reason | `run.blocked` | problem | the blocked reason |

The event title is the prefix plus the task title ("Question: …", "Blocked: …", "Rebase conflict
unresolved: …"), so a notification makes sense without opening anything. Whoever sets `Status = Blocked`, the event follows. New blocker reasons get their notification for free.

The journal is readable over HTTP, `GET /api/events?after=<id>&projectId=…&types=…`, and returns
`{ lastId, events }`. The sequential `Id` is what makes polling cheap: "give me everything after 4711".

## Notifications

With the journal in place, notifications are mostly a question of *which* events and *where*.

### Which events: a catalog with honest defaults

Not every event deserves to interrupt you. The catalog groups event types under keys, each with a
short "why it needs you", and a default:

| Entry | Why it needs you | Event types | Default |
|---|---|---|---|
| Agent question | task waits until you answer | `run.question` | on |
| Blocker | red after all rounds, unresolved conflict, technical error, autopilot stopped | `run.blocked`, `rebase.conflictUnresolved`, `autopilot.stopped` | on |
| PR approved & ready to merge | you can merge | `review.approved`, `autopilot.mergeReady` | on |
| Changes requested | start a review round | `review.changesRequested` | on |
| CI failed | failures on the PR | `ci.failed` | on |
| Approval dismissed | re-request review | `review.approvalDismissed` | on |
| PR merged | info | `pr.merged` | off |
| Task done / PR created | info | `pr.created`, `pr.ready`, `run.done`, `rebase.done`, `reviewfix.done` | off |
| Daily cost threshold exceeded | budget | `cost.threshold` | off |

The rule of thumb for the defaults: **on** if a task is waiting for you, **off** if it's just good
news. "PR merged" is pleasant, but it doesn't need a pop-up while you're in the middle of something.

`ci.failed` is only emitted *after* the flaky-test retry from the previous part. A red check that
turns green on the second attempt is recorded as flaky and never wakes you up.

Each project can override the selection in its settings, and set a daily cost limit that triggers
`cost.threshold` once per day.

![Notification settings with event checkboxes, webhook URL and daily cost threshold](/images/blog/agent-board/23-project-notifications.png)
*Everything lands in the journal, only the checked events notify. The webhook URL is stored locally and never shown again.*

### Where: the browser and an optional webhook

The first channel needs no setup at all. The board already polls the server every two seconds, so a
small hook polls the journal as well and hands new events to the browser's Notification API. Each
poll asks for everything after the last known `Id`, moves that position forward, and shows only the
events flagged `notify`, and only if notifications are enabled in the browser.

Two small details made it pleasant to use. On start the hook only fetches the current position and
reports nothing, so opening the board in the morning doesn't fire yesterday's 30 events at you. And a
click on a notification opens the task, through a `?run=<id>` link that also works in webhook
messages.

The limitation is obvious: browser notifications only work while a board tab is open. That's why the
second channel is a **webhook per project**. Paste an incoming webhook URL, and the runner posts each
notified event there. It detects the format from the URL: if it contains "slack", it sends a Slack
Block Kit message, otherwise a Teams Adaptive Card. That's simple and a bit cheeky, and it's been
right every time so far. The message carries the project, the event and a link back to the board.

A webhook URL is a secret, because whoever has it can post into your channel. So it never appears in
a log line or an error message, and the API never returns it in full. If the post fails, the error
is built from the HTTP status code alone, never from the exception text, which may contain the URL.
The UI only sees a masked version: scheme and host, then an ellipsis and the last four characters,
like `https://<host>/…<last 4>`. An empty setting shows nothing, and a value that isn't a valid URL
shows just "…".

Delivery runs in the background, so a slow webhook never holds up the workflow. If it fails, the run's
log gets one line with the exception type and status code, and nothing else.

## The autopilot

Now the part that removed most of my clicks. The autopilot is a per-task switch. Turn it on when you
create a task, or later on the card or in the detail panel, and once the task has a pull request it
takes care of the rest.

![Detail panel with the autopilot on, rebasing before ready for review](/images/blog/agent-board/19-detail-autopilot-running.png)
*The autopilot at work: the draft is one commit behind `main`, so it rebases first, runs the checks and then marks the PR ready.*

![Autopilot project settings with auto-merge, max rounds and cost limit](/images/blog/agent-board/22-project-autopilot.png)
*Auto-merge is a per-project opt-in, next to the round and cost limits.*

### Five rules in a fixed order

Every 15 seconds, right after the PR status poll, `AutopilotTick` looks at every finished task with
the autopilot on. For each one it makes **at most one decision**, checked in a fixed order:

```mermaid
flowchart TD
    S[Tick for one task] --> M{PR merged<br/>or closed?}
    M -- yes --> STOP[Stop]
    M -- no --> L{Cost limit<br/>reached?}
    L -- yes --> STOP
    L -- no --> D{1 · Draft?}
    D -- yes --> RFR[Ready for review]
    D -- no --> RC{2 · Changes requested<br/>or open threads?}
    RC -- yes --> AR[Address review comments]
    RC -- no --> W{CI running or<br/>flaky retry?}
    W -- yes --> WAIT[Wait for next tick]
    W -- no --> B{3 · Behind base?}
    B -- yes --> RB[Rebase]
    B -- no --> CI{4 · CI red?}
    CI -- yes --> FIX[Fix CI failures]
    CI -- no --> MB{5 · Mergeable?}
    MB -- no --> WAIT
    MB -- yes --> AM{Auto-merge on?}
    AM -- yes --> MERGE[Merge]
    AM -- no --> READY[Notify 'ready to merge'<br/>and stop]
```

Every rule follows the same pattern: record the decision with a reason, run the same action the
button would run, and end the tick. Spelled out:

1. **Draft → ready for review.** If the PR is still a draft, the autopilot calls "Ready for review",
   which already does the rebase and squash from the previous part. If that isn't possible, the
   autopilot stops and notifies you with the reason.
2. **Changes requested or open review threads → address review comments.** Either a "changes
   requested" review decision or unresolved threads trigger a review round. The round is counted
   first; if the round limit is used up, the autopilot doesn't start it. If the agent can't address
   the comments, the autopilot stops and notifies you.
3. **Behind the base → rebase**, with one exception for approved PRs (see below).
4. **CI red → fix CI failures.** "Red" here means red after the flaky check, not on first sight.
5. **Mergeable → merge**, but only with auto-merge on. Otherwise it notifies "ready to merge" and
   stops.

Between rules 2 and 3 sits the waiting step: while CI is still pending or a flaky rerun is running,
the tick ends without doing anything, because that result decides what comes next.

Why one decision per tick, and why this order?

- **One action at a time** means every action sees the result of the previous one. After a rebase,
  CI runs again, and the autopilot waits for it instead of merging on yesterday's green.
- **Review before rebase**, because addressing review comments creates a new commit anyway. Rebasing
  first would just mean doing it twice.
- **Waiting is a decision too.** While CI runs or the flaky retry hasn't finished, the autopilot does
  nothing. Its whole value is that it acts on *fresh* information.

### The rebase that would cost an approval

Rule 3 has one careful exception. Many repositories dismiss approvals when new commits are pushed.
If a PR is approved and only a few commits behind, a rebase would throw away a colleague's approval,
just to be up to date. That's a trade-off a human should make.

So when three things are true at once, the PR is approved, the repository dismisses stale reviews on
new commits, and auto-merge is off, the autopilot doesn't rebase. It stops and notifies you with a
message that says how far the branch is behind which base, that a rebase would dismiss the approval
per repo rule, and that rebase and merge are your call.

With auto-merge on, the autopilot does rebase, remembers who had approved and re-requests their review
afterwards. Without it, the autopilot stops and tells you why.

### Auto-merge is a project option, and it's off

Rule 5 is where the "external effect" rule matters most. Merging is the one action you can't take back
quietly. So the autopilot may only merge if the **project** has the option "Auto-merge" switched on,
and that option defaults to off. Without it, the autopilot ends at "ready to merge", emits
`autopilot.mergeReady` and leaves the button for you.

It also never merges past GitHub's own rules. If the repository requires an approval, there's no
approval, and branch protection says no, the merge blocker stays and the autopilot waits.

### Limits, pauses and stops

An autopilot without limits is just an expensive loop. Three things keep it in check:

| Limit | Default | What happens |
|---|---|---|
| Rounds per task | 5 | Review, rebase and CI rounds count. "Ready for review" and merge don't. At the limit: stop, notify. |
| Cost per task | none (project option) | Measured since the autopilot was switched on. At the limit: stop, notify. |
| Blocker | — | A blocked task stops the autopilot. `run.blocked` already notifies, so no second message. |

And one deliberate difference: **a question only pauses the autopilot**. If the agent asks something
while addressing review comments, the task waits for your answer, and afterwards the autopilot simply
continues. A blocker, on the other hand, means something went wrong that a human should look at first,
so it switches the autopilot off.

Every decision lands in a short history on the task, with a reason:

```text
🤖 Autopilot: On – taking over now
🤖 Autopilot: Ready for review – PR #142 is still a draft
🤖 Autopilot: Address review comments – changes requested
🤖 Autopilot: Rebase – Branch is ↓3 behind main
🤖 Autopilot: Done – PR #142 is ready to merge – auto-merge is off, please merge yourself
```

That history turned out to be the most important part of the feature. An automation that does the
right thing but can't say why feels unsafe. One that leaves a sentence for every step feels like a
colleague who writes good commit messages.

## The backlog sidebar

An autopilot that finishes work quickly needs a steady supply of new work. The backlog sidebar brings
it onto the board.

![Backlog sidebar with assessed issues](/images/blog/agent-board/14-backlog.png)
*Three assessments, three chips. The "too big" issue comes with a suggested split.*

### What counts as backlog

The source is deliberately small: open issues **assigned to you**, plus open issues with a label,
`agent-ready` by default (configurable per project, empty means "assigned only"). Issues that already
have a task on the board, in any status, are filtered out by their URL. The list is cached for 60
seconds, so opening and closing the sidebar doesn't hit the GitHub API every time.

### Assessing an issue before an agent starts

The interesting part is the assessment. Before you hand an issue to an agent, it's worth knowing
whether it even fits: is it clear enough, and small enough for one run? That's a cheap question to
ask a small model, so the runner does exactly that, **read-only**. It's a headless Claude Code call
like in part three, just on a much shorter leash:

- a small, cheap model and at most eight turns,
- reading tools only (`Read`, `Glob`, `Grep`), with `Edit` and `Write` explicitly disallowed,
- the default permission mode, not one that skips permission checks,
- a JSON schema for the answer, so the result is structured instead of prose.

The model may glance at the code to judge the scope, but it can't change anything. The prompt asks it to be honest: missing acceptance criteria means `unclear`, several
independent changes or more than about two hours of agent work means `tooBig`. The answer comes back
as JSON:

```json
{
  "fit": "tooBig",
  "estimateMin": 480,
  "questions": [],
  "splitProposal": [
    "Introduce the event store behind the existing repository interface",
    "Build projections for the read side",
    "Migrate existing data and switch over"
  ]
}
```

On the sidebar that becomes a chip: "good fit ~15 min", "unclear · 2 questions" or "too big → 3 parts".

### A 24-hour cache that notices edits

Assessments cost money and a few seconds, so they're cached in `backlog-assessments.json` for 24
hours. A plain time-based cache has one annoying flaw, though: you edit the issue to answer the
model's questions, and the sidebar still says "unclear" until tomorrow. So each assessment stores a
hash of title and body (a shortened SHA-256). Entries are keyed by project and issue number, and a
cached entry only counts if two things hold: the issue's current hash still matches the stored one,
and the assessment is younger than 24 hours.

Edit the issue, and the next assessment runs fresh. Concurrent requests for the same issue share one
running assessment, so double-clicking doesn't pay twice.

### From issue to task

"Create task" turns the issue into a normal board task: title and body from the issue, linked via the
issue URL, the type guessed from the labels (bug, test, otherwise feature). Optionally with the
autopilot switched on right away, or saved for later. You can also drag an issue onto the task list.

What I didn't build is "one task per split part". Three tasks closing the same issue would fight each
other at the "Ticket & commits" gate. Splitting an issue is a decision for the issue tracker, so the
sidebar shows the proposal and leaves the split to you.

## No more slots

One small change with a big effect: the number of parallel runs is now **unlimited by default**
(`MaxParallel = 0`). In the first part, two slots were a safety net while I learned how the agents
behaved. With the autopilot handling the PR side and notifications telling me when something needs
me, the real limit is the machine, not my attention. You can still set a limit if your laptop
disagrees.

## Board vs. cockpit

| | Board (parts 1–5) | Cockpit (this part) |
|---|---|---|
| After the PR | buttons for rebase, review, merge | autopilot chains them, one decision per tick |
| Merge | always a click | a click, or auto-merge if the project allows it |
| Knowing what needs you | look at the board | browser notification or webhook, only for "action" and "problem" |
| History | activity log per task | plus a journal across all tasks, plus autopilot decisions with reasons |
| New work | paste an issue URL | backlog sidebar with assessment |
| Parallel runs | 2 slots | unlimited by default |

The board isn't worse. For a single task I still often just click through it myself, because watching
it is half the fun. The cockpit pays off when there are more tasks than attention.

## Pitfalls I ran into

- **"Red after retry" too early.** After restarting a red CI job, the next poll still saw the old red
  result and reported a real failure. The fix: only treat it as red again once the new attempt is
  recognizable, it was pending in between, has a new job URL, or three minutes have passed.
- **Old notifications on start.** The first version reported every event since the beginning of time
  when you enabled notifications. Remember the position first, then report.
- **Events per call site.** Blockers are emitted from the status change, not from each place that
  can block. Otherwise the next new blocker reason would be silent.
- **Secrets in error messages.** `HttpClient` exceptions can contain the request URL. The webhook
  notifier builds its own message from the status code, never from the exception text.
- **Up to date at the cost of an approval.** A rebase looks harmless, but in a repository that
  dismisses stale reviews it throws away a colleague's approval. Without auto-merge, the autopilot
  stops and asks instead of rebasing.
- **Caches that only know time.** A 24-hour cache kept saying "unclear" after I had edited the issue
  to answer the questions. Keying the cache on a hash of the content fixed it.
- **Automations that are on by default.** Every time I was tempted, I imagined an autopilot merging
  on a Friday evening in a repository someone had just added to the board. Off by default, on by
  decision.

## What's next

The cockpit started as a plan with ten stages. Four are done: event journal and notifications, flaky
test detection, autopilot with auto-merge, and the backlog sidebar. The **weekly summary** is next:
merged PRs, average time from task to merge, fix rounds per task, review comments fixed vs. explained,
flaky rate, cost per project and model, and how much of it the autopilot did.

The rest is deferred for now, honestly because the ones above already changed my day more than I
expected:

- **Morning briefing** with a scheduled morning sync: everything that changed overnight, each line
  with an action button.
- **Collision warning** when two tasks in the same project touch the same files.
- **Dependent tasks**: task B builds on task A's branch and is re-parented onto main when A is merged.
- **Diff preview with rationale**: a "Changes" tab with one "why" sentence per changed file.
- **Second opinion**: a second review with a different model, and a visible hint when they disagree.

## Wrapping up the series

Six parts ago this started with three terminals and a shared checkout. Looking back, the most
valuable ideas weren't the clever ones:

- **One task, one branch, one worktree** removed most of the chaos on day one.
- **A fixed workflow with gates** made "done" mean something: tests, review and mandatory checks,
  green for the same commit, before any pull request.
- **The runner decides, the agent proposes.** Exit codes, not claims. Deterministic gates for
  conventions, an agent only where judgment is needed.
- **Boring technology** (one process, JSON files, polling) kept a proof of concept small enough to
  keep changing.
- **Automation with a paper trail.** Every automatic step leaves a reason, and everything visible to
  others needs a click or an explicit option.

And the goal from the first part still holds: take the process a careful developer follows anyway
and hand as much of it to agents as possible. Agentifying the process, not just the coding step, is
what made it scale without getting sloppy. More tasks per day, and each of them held to the same bar.
Terminals and prompts got me started; a small **software factory** is what keeps up with what people
expect now.

## Summary

- An **event journal** (`events.jsonl`, sequential IDs, severity) is the foundation for everything
  that reacts to what happened. Questions and blockers come from the status change, so none is missed.
- **Notifications** use a catalog with honest defaults: on when a task waits for you, off for good
  news. Browser notifications need no setup, a **webhook per project** reaches Teams or Slack, and its
  URL is treated as a secret.
- The **autopilot** makes at most one decision per task and tick, in a fixed order: ready for review,
  review comments, rebase, CI fixes, merge. It waits for fresh CI and flaky retries, has round and cost
  limits, pauses on questions and stops on blockers, with a reason for every step.
- **Auto-merge** is a project option and off by default. Without it the autopilot stops at "ready to
  merge" and tells you.
- The **backlog sidebar** brings assigned and `agent-ready` issues onto the board, assesses them
  read-only with a small model, caches the result for 24 hours keyed on the issue content, and turns
  an issue into a task, with the autopilot if you want.
