---
title: Many coding agents, one board — why I built a developer agent board
date: 2026-11-30
lastUpdated: 2026-12-01
draft: false
authors: rene
tags: [ai, coding-agents, claude-code, git, dotnet, aspnetcore, react]
excerpt: One coding agent in a terminal is a joy. Three of them in parallel means three terminals, one shared checkout, questions buried in scrollback and pull requests nobody really checked. A tour of the developer agent board I built against that, with one branch and one git worktree per task, a fixed workflow with quality gates, an autopilot that carries a pull request all the way to the merge, and a human who only gets pulled in when it matters.
---

:::note[Series]
Part one of the series [*Building a developer agent board*](/series/developer-agent-board/). This
part is the tour. The next parts go under the hood:
[worktrees and the orchestrator](/blog/2026-agent-board-worktrees-and-the-orchestrator/),
[Claude Code as a headless worker](/blog/2026-agent-board-claude-code-as-a-headless-worker/),
[quality gates and how to test the whole thing](/blog/2026-agent-board-quality-gates-and-testing/),
[from pull request to merge](/blog/2026-agent-board-from-pull-request-to-merge/) and
[the autopilot and the cockpit](/blog/2026-agent-board-autopilot-and-the-cockpit/).

*Updated on December 1, 2026:* the board got a new cockpit look and an English UI, so all
screenshots are new. It has also learned a lot since the first version: review comments, rebase
and merge, flaky CI detection, notifications, a backlog and an autopilot.
:::

The first time a coding agent fixed a bug for me while I was reading the issue, it felt like
cheating. The second week it felt normal. By the third week I wanted more of it: one agent on the
bug, one on the small feature, one adding the tests that had been on the backlog forever.

That's where the trouble starts. Running several agents in parallel by hand looks like this:

- **Three terminals, one checkout.** Two agents editing the same working directory overwrite each
  other's files, and `git stash` turns into a lottery.
- **Questions get lost.** An agent asks "should the deprecation also show up in the OpenAPI
  document?", and the question scrolls out of view while you're busy in another window. The agent
  waits for an hour and nobody notices.
- **"Done" means nothing.** An agent says "all tests pass". Did it run them? On which commit? Did
  anyone look at the diff before the pull request went up?
- **The pull request is only half the way.** Then come the review comments, the rebase because
  `main` moved on, the red CI run that turns green on the second try, and finally the merge. Each of
  those is a small chore, and together they eat the afternoon.
- **No overview.** Which task is running, which one waits for me, which one is ready to merge?
  You end up keeping that list in your head.

None of this is a problem with the agents. It's a missing **workflow** around them. So I built
one: the **Developer Agent Board**, a small local web app that runs several coding tasks in
parallel, each in its own branch and git worktree, through a fixed chain of steps that ends in a
pull request only when everything is green, and then, if I want it to, takes that pull request
all the way to the merge.

This post is the tour. It's a proof of concept with .NET 10 and React. It started out as a few
evenings of work and has kept growing ever since, because it's been more useful than I expected.

There's a second reason, and it's not about my terminals. Since agents have arrived, expectations
have moved: customers and stakeholders have seen what's possible, and "more, faster, and still
solid" has become the new normal. You can't meet that with a few terminal windows and clever
prompts. Prompting is a craft, but it doesn't scale like a process does. What it takes is something
closer to a **smart software factory**: a line where work flows through defined stations, agents
do the heavy lifting at each one, gates catch what's not good enough, and people are there to
steer, decide and sign off.

The goal behind all of it is simple to say and hard to do: take the development process that
already works for a careful developer (issue, implementation, tests, review, pull request, CI,
merge) and hand as much of it to agents as possible, step by step. Not to cut corners, quite the
opposite: more tasks done in parallel *and* every single one held to the same bar. Quantity *and*
quality, not quantity instead of quality. The agents do the work, the process makes sure the work
is good, and I only step in where a human decision is really needed.

## What I wanted

Before writing any code I wrote down five rules. They shaped every design decision later:

1. **One task, one branch, one worktree.** Agents never share a working directory, and my own
   clone stays untouched.
2. **A fixed workflow.** Every task goes through the same stations: issue, implementation, tests,
   review, mandatory checks, pull request. No shortcuts.
3. **A pull request only when everything is green, for the same commit.** Tests, review and all
   mandatory checks must have passed for exactly the commit the PR points to.
4. **A question frees the slot.** An agent that waits for me must not block the others.
5. **Nothing is lost on a restart.** Tasks, questions, answers and logs survive a crash. An
   interrupted run can be resumed, but never restarts on its own.

A sixth rule came later, when the board started to act on GitHub by itself: **nothing with an
external effect happens without a click or an explicit opt-in.** Merging, posting review replies
and calling webhooks are all off until I switch them on.

## The board

Here's the board right after starting it in demo mode. There are four prepared tasks, and the demo
runs with two slots, so two tasks run and two wait in the queue:

![The board with two running tasks and two queued tasks](/images/blog/agent-board/01-board-two-running.png)
*Each row is one task, each column one station of the workflow. The last three columns, PR, CI and
Review, track the pull request once it exists.*

Each row shows the project, the task type and the issue number, the current status and a pause
button. The columns are the stations, and the highlighted cell is where the task currently is. The
footer says it plainly: one branch and one worktree per task, at most two runs in parallel.

The two slots are a demo setting so the queue is visible. By default the board runs without a
limit, because a waiting agent mostly waits for a model or a test run and hardly costs anything
locally. You can still set a limit if your machine or your budget prefers one.

### A question doesn't block anyone

A few seconds later the feature task "API deprecation" has a question. It's unclear whether the
deprecation should only be sent as an HTTP header or also be visible in the OpenAPI document, and
the agent would have to guess. So it asks instead:

![The board with one task waiting for an answer](/images/blog/agent-board/02-board-question.png)
*The question shows up in the row, the "Needs me" filter counts it, and the third task has already
taken over the freed slot.*

That last part matters. The waiting task gives up its slot right away, and "IsProduction() in the
service" moves up. Branch, worktree and the current step of the waiting task stay where they are.

Clicking the row opens the details. The answer options come from the agent, and one click fills
in the answer:

![Detail panel with the agent's question and two answer options](/images/blog/agent-board/04-answer-picked.png)
*The answer is tied to the run ID and the question ID, so it can never end up with the wrong task.*

After "Send answer", the task is queued again and continues **in the same run, the same branch and
the same worktree**. With Claude Code as the agent, it even continues in the same session, so the
agent still knows everything it read before it asked.

### Review findings go back to the agent, not to me

The third task is a code rule violation. The service switches caching on with
`env.IsProduction()`, and the team rule says environment checks don't belong in services. The
agent's first attempt still uses `IsProduction()`, the review catches it, and the task goes back
to implementation on its own:

![The board showing a review finding and the first fix round](/images/blog/agent-board/05-board-fix-round.png)
*"Finding" in the review column and "Fix round 1/2" in the row, with the finding right below the
title.*

I don't have to do anything here. The finding is passed to the agent as input for the next round,
the agent fixes it, and the whole chain of checks runs again for the new commit. Only if two fix
rounds don't help does the task stop and ask for a human.

### My own tasks

New tasks come from a GitHub issue URL or from a title and a description:

![Dialog for creating a new task](/images/blog/agent-board/06-create-dialog.png)
*Type, project, title and description, an optional autopilot, then "Create & start" or "Save for
later".*

The `#check-rot` in the description is a marker for the deterministic demo agent: it makes the
OpenAPI check fail on every attempt. I use it here to show what happens when an agent can't get a
check green.

### The end of the first line: pull requests, or a clear blocker

A few minutes later, the four prepared tasks have their pull requests. My own task with the
always-red check is blocked:

![The board with four pull requests and one blocked task](/images/blog/agent-board/12-board-blocked.png)
*Four rows with PR numbers, and one task blocked after two fix rounds, with the reason in the row.*

The blocked task didn't create a pull request, and that's the point. The reason is right there:
after two fix rounds the OpenAPI test is still red. From here I can give feedback and press
"Try again", which buys exactly one more fix round.

:::tip[About the SIM tags]
The demo project always uses the GitHub simulator, so its issues and pull requests carry a
*SIM* or *simulated* tag. A real project with a GitHub remote and a `gh` login works against
the real thing: it takes over issues, pushes branches and opens draft pull requests. More on the
simulator in [the quality gates part](/blog/2026-agent-board-quality-gates-and-testing/).
:::

### Every run explains itself

The detail panel has three tabs. "History" shows the activity and the raw `output.log` of the run:

![History tab with the activity list and output.log](/images/blog/agent-board/09-detail-history.png)
*Every step with timestamp and commit hash. The log shows the worktree path, the branch, the diff
statistics and every check result.*

"Technical" shows where everything lives: the repository, the base branch, the branch, the
worktree, the commit and the pull request. Below that are the check results, each one with the
commit it was run against:

![Technical tab with repository, branch, worktree and check results](/images/blog/agent-board/10-detail-tech.png)
*All five check results point to the same commit, and so does the PR. That's rule 3 from above,
made visible.*

The fifth result, "Ticket & commits", is a gate the first version didn't have. Right before the
pull request it checks that the task is linked to a real issue and that every commit message
follows Conventional Commits, the way a commitlint step in the pipeline would. If a message is off,
the gate rewrites it itself, without an agent and without touching the code.

## After the pull request

A green pull request used to be where the board stopped. In practice that's where the next round
of small chores starts, so the board now follows the pull request too. The CI and Review columns
show its state, and the detail panel has the buttons: "Ready for review", "Rebase", "Address review
comments" and "Merge".

When a reviewer leaves comments, the agent goes through them one by one. It fixes the ones that are
right and explains why it kept the others, and it answers questions. The replies are only posted
after the required checks are green again for the fix commit:

![Review round with one fixed, one explained and one answered comment](/images/blog/agent-board/17-detail-review-round.png)
*A matter-of-taste rename request gets a polite explanation instead of a change. The fix commit and
the approval show up right below.*

Red CI gets one automatic rerun first. If it turns green on the second try, the board records the
check as flaky instead of waking up an agent to "fix" a test that wasn't broken:

![A board row with a CI run that is being retried once](/images/blog/agent-board/18-board-ci-retried.png)
*"Re-running" in the CI column: the red check gets exactly one retry per commit before anybody
calls it a failure.*

And when I'm happy to let go, the **autopilot** chains all of that on its own: ready for review,
review comments, rebase, CI failures and, only if the project allows auto-merge, the merge itself.
Every decision is written down:

![Detail panel with the autopilot's decision history up to the merge](/images/blog/agent-board/20-detail-autopilot-merged.png)
*From draft to merged without a click, including a review comment and a rebase onto a new commit on
`main`.*

The details are in [from pull request to merge](/blog/2026-agent-board-from-pull-request-to-merge/)
and [the autopilot and the cockpit](/blog/2026-agent-board-autopilot-and-the-cockpit/).

### Feeding the board

The last piece is new work. The backlog sidebar lists the open issues that are assigned to me or
carry an `agent-ready` label and don't have a task yet. A cheap, read-only model assesses each one,
and a click (or a drag onto the task list) turns an issue into a task, optionally with the
autopilot on:

![Backlog sidebar with good fit, unclear and too big assessments](/images/blog/agent-board/14-backlog.png)
*"Good fit ~15 min", "unclear · 2 questions" and "too big → 3 parts", with a suggested split for the
big one.*

## The workflow

Every task goes through the same chain. The interesting parts are the loops back:

```mermaid
flowchart LR
    I[Issue<br/>take over or create] --> W[Branch +<br/>worktree]
    W --> U[Implementation]
    U --> T[Tests]
    T --> R[Review]
    R --> C1[Mandatory check<br/>CodeRules]
    C1 --> C2[Mandatory check<br/>OpenAPI tests]
    C2 --> G[Gate<br/>ticket & commits]
    G --> PR[Pull request]
    PR --> RR[Ready for review]
    RR --> M[Merge]
    U -. question .-> Q[Waiting for answer<br/>slot freed]
    Q -. answer .-> U
    T -. red .-> U
    R -. finding .-> U
    C1 -. red .-> U
    C2 -. red .-> U
    U -. after 2 fix rounds .-> B[Blocked<br/>with finding]
    RR -. review comments .-> RC[Fix or explain<br/>checks, then reply]
    RC -.-> RR
    RR -. main moved on .-> RB[Rebase]
    RB -.-> RR
```

A red check or a review finding sends the task back to implementation, and from there the whole
chain runs again. A fix for the review finding might break a test, so every check has to pass
again for the new commit. After the pull request, review comments and rebases loop back the same
way, and the required checks run again before anything is pushed.

## Under the hood

The board is deliberately boring technology:

```mermaid
flowchart TB
    subgraph Browser
      UI[React + Vite<br/>one page, plain CSS]
    end
    subgraph Runner[Runner · ASP.NET Core .NET 10]
      API[HTTP API<br/>/api/runs, /api/projects, /api/events]
      O[Orchestrator<br/>slots, workflow, safe breakpoints]
      AP[Autopilot<br/>one decision per tick]
      S[StateStore<br/>single writer]
      E[Event journal<br/>notifications]
      G[Git<br/>worktrees, rebase]
      A[IAgentAdapter<br/>Demo agent · Claude Code]
      H[IGitHubAdapter<br/>simulated · gh CLI]
    end
    FS[(data/runs/&lt;id&gt;/<br/>state.json + output.log<br/>events.jsonl)]
    Repo[(Project clone +<br/>Clone.worktrees/)]
    UI -- polls every 2 s --> API
    API --> O
    O --> AP
    O --> S --> FS
    O --> E --> FS
    O --> G --> Repo
    O --> A
    O --> H
```

| Piece | What it does |
|---|---|
| **Runner** | One ASP.NET Core process. It serves the HTTP API and the built frontend. |
| **Orchestrator** | A `BackgroundService` with the job queue. It hands out the slots, runs the steps and handles pause, feedback and fix rounds at safe breakpoints between two steps. Every 15 seconds it refreshes the pull request status, and every few minutes it checks how far each branch is behind `main`. |
| **Autopilot** | Looks at each finished task once per tick and takes at most one action: ready for review, address review comments, rebase, fix CI or merge. |
| **StateStore** | The only class that writes run data. It writes one `state.json` per run, atomically. |
| **Event journal** | Appends every important event to `events.jsonl`. Browser notifications and webhooks read from it. |
| **Git** | A thin wrapper around the git CLI. It creates and removes worktrees next to the project clone and does the rebase work. |
| **`IAgentAdapter`** | The agent interface. There are two implementations: a deterministic demo agent and Claude Code. |
| **`IGitHubAdapter`** | Issues, pull requests, reviews and CI. There's a simulator and an adapter for the `gh` CLI. |
| **Frontend** | React, TypeScript and Vite on a single page. It reads the status over HTTP every two seconds. |

There's no database, no message broker and no WebSockets. One JSON file per run is easy to read,
easy to back up and survives a crash. Polling every two seconds is plenty for tasks that take
minutes. Each of those choices removes a whole class of problems I'd otherwise have to debug in a
proof of concept.

The two adapter interfaces matter most. The orchestrator doesn't know whether a deterministic
script or Claude Code writes the code, and it doesn't know whether the pull request is real.
That's why the board runs in demo mode without a GitHub token and without an AI subscription, and
it's why the end-to-end test is fast and repeatable. Every new GitHub feature, from review threads
to flaky reruns, got its simulated twin first.

## Board vs. the alternatives

| | One agent in a terminal | Several agents, several terminals | Agent board |
|---|---|---|---|
| Parallel tasks | no | yes | yes, unlimited or limited by slots |
| Isolation | your checkout | shared checkout, or worktrees by hand | one worktree per task, automatic |
| Questions | in the scrollback | in one of several scrollbacks | in the row, "Needs me" filter, slot freed, optional notification |
| "Tests pass" | the agent says so | the agent says so | the runner runs the command, the exit code decides |
| Review | you, maybe | you, maybe | a separate read-only review, then you |
| PR only when green | discipline | discipline | enforced for the same commit |
| After the PR | by hand | by hand | review comments, rebase, flaky reruns and merge on a click, or by the autopilot |
| Crash or restart | context lost | context lost | runs resumable, logs kept |
| Setup effort | none | low | a local web app |

For one quick task, the terminal wins. Nothing beats typing a sentence and watching the agent work.
The board starts to pay off at the second parallel task, and a lot at the third.

## What it isn't

Honesty first, it's a proof of concept:

- **It runs locally.** It's a tool for one developer and their machine, not a shared service.
- **It doesn't replace CI.** The checks on the board are a filter before the pull request. Your
  CI pipeline still runs on the PR, and the board shows its status.
- **It doesn't merge behind your back.** Auto-merge is a project option, off by default, and even
  then it only merges what GitHub itself would let you merge.
- **The demo is simulated on purpose.** The demo agent and the GitHub simulator are deterministic,
  so the tour above looks the same every time. With a real project, Claude Code writes the code
  and the project's own commands run the checks.

## Summary

- The goal: **agentify the whole development process**, not just the coding step, to get more done
  in parallel without lowering the bar. Quantity and quality, not one instead of the other.
- Expectations rise with every agent release. Terminals and prompting don't scale to that, a
  **smart software factory** with defined stations, gates and humans who steer does.
- Coding agents are good at tasks. What's missing when you run several is the **workflow**
  around them.
- **One branch and one worktree per task** removes the biggest source of chaos, shared working
  directories.
- **A question frees the slot**, so a waiting agent never blocks the others, and the answer goes
  back to exactly the right run.
- **A pull request only when tests, review and all mandatory checks are green for the same commit.**
  Findings and red checks go back to the agent automatically, at most twice.
- **The pull request isn't the finish line.** Review comments, rebases, flaky CI and the merge are
  on the board too, and the autopilot can chain them, with merging strictly opt-in.
- **Boring technology** keeps it small: one ASP.NET Core process, JSON files, HTTP polling and two
  adapter interfaces that make demo mode and testing easy.

[Next up](/blog/2026-agent-board-worktrees-and-the-orchestrator/): how the worktrees, the slots and
the safe breakpoints work, and why a crashed run is resumable but never restarts on its own.
