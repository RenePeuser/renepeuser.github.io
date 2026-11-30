---
title: Many coding agents, one board — why I built a developer agent board
date: 2026-11-30
draft: false
authors: rene
tags: [ai, coding-agents, claude-code, git, dotnet, aspnetcore, react]
excerpt: One coding agent in a terminal is a joy. Three of them in parallel means three terminals, one shared checkout, questions buried in scrollback and pull requests nobody really checked. A tour of the developer agent board I built against that, with one branch and one git worktree per task, a fixed workflow with quality gates, and a human who only gets pulled in when it matters.
---

:::note[Series]
Part one of the series [*Building a developer agent board*](/series/developer-agent-board/). This
part is the tour. The next parts cover [worktrees and the orchestrator](/blog/2026-agent-board-worktrees-and-the-orchestrator/),
[Claude Code as a headless worker](/blog/2026-agent-board-claude-code-as-a-headless-worker/) and
[quality gates and how to test the whole thing](/blog/2026-agent-board-quality-gates-and-testing/).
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
- **No overview.** Which task is running, which one waits for me, which one is ready for review?
  You end up keeping that list in your head.

None of this is a problem with the agents. It's a missing **workflow** around them. So I built
one: the **Developer Agent Board**, a small local web app that runs several coding tasks in
parallel, each in its own branch and git worktree, through a fixed chain of steps that ends in a
pull request only when everything is green.

This post is the tour. It's a proof of concept, built in a few evenings with .NET 10 and React,
and it's been more useful than I expected.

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

## The board

Here's the board right after starting it in demo mode. There are four prepared tasks and two
slots, so two tasks run and two wait in the queue:

![The board with two running tasks and two queued tasks](/images/blog/agent-board/01-board-two-running.png)
*Each row is one task, each column one station of the workflow. The UI is in German: "Läuft" is
running, "Warteschlange" is queue, "Umsetzung" is implementation, "Pflichtchecks" are the mandatory
checks.*

Each row shows the task type and the issue number, the current status and a pause button. The
columns are the stations, and the highlighted cell is where the task currently is. The footer says
it plainly: one branch and one worktree per task, at most two runs in parallel.

### A question doesn't block anyone

A few seconds later the feature task "API-Deprecation" has a question. It's unclear whether the
deprecation should only be sent as an HTTP header or also be visible in the OpenAPI document, and
the agent would have to guess. So it asks instead:

![The board with one task waiting for an answer](/images/blog/agent-board/02-board-question.png)
*The question shows up in the row, the "needs me" filter ("Braucht mich") counts it, and the third
task has already taken over the freed slot.*

That last part matters. The waiting task gives up its slot right away, and "IsProduction() im
Service" moves up. Branch, worktree and the current step of the waiting task stay where they are.

Clicking the row opens the details. The answer options come from the agent, and one click fills
in the answer:

![Detail panel with the agent's question and two answer options](/images/blog/agent-board/04-answer-picked.png)
*The answer is tied to the run ID and the question ID, so it can never end up with the wrong task.*

After "Antwort senden" (send answer), the task is queued again and continues **in the same run,
the same branch and the same worktree**. With Claude Code as the agent, it even continues in the
same session, so the agent still knows everything it read before it asked.

### Review findings go back to the agent, not to me

The third task is a code rule violation. The service switches caching on with
`env.IsProduction()`, and the team rule says environment checks don't belong in services. The
agent's first attempt still uses `IsProduction()`, the review catches it, and the task goes back
to implementation on its own:

![The board showing a review finding and the first fix round](/images/blog/agent-board/05-board-fix-round.png)
*"Finding" in the review column and "Nachbesserung 1/2", fix round 1 of 2, with the finding right
in the row.*

I don't have to do anything here. The finding is passed to the agent as input for the next round,
the agent fixes it, and the whole chain of checks runs again for the new commit. Only if two fix
rounds don't help does the task stop and ask for a human.

### My own tasks

New tasks come from a GitHub issue URL or from a title and a description:

![Dialog for creating a new task](/images/blog/agent-board/06-create-dialog.png)
*Type, project, title, description, then "Anlegen & starten" (create and start) or "Für später
speichern" (save for later).*

The `#check-rot` in the description is a marker for the deterministic demo agent: it makes the
OpenAPI check fail on every attempt. I use it here to show what happens when an agent can't get a
check green.

### The end of the line: pull requests, or a clear blocker

A few minutes later, the four prepared tasks have their pull requests. My own task with the
always-red check is blocked:

![The board with four pull requests and one blocked task](/images/blog/agent-board/12-board-blocked.png)
*Four green rows with PR numbers, and one task blocked after two fix rounds, with the reason in
the row.*

The blocked task didn't create a pull request, and that's the point. The reason is right there:
after two fix rounds the OpenAPI test is still red. From here I can give feedback and press
"Erneut versuchen" (try again), which buys exactly one more fix round.

:::tip[About the badge in the top bar]
"GitHub live" in the top bar is the runner's global GitHub mode. The demo project always uses the
GitHub simulator, so its issues and pull requests carry a *simuliert* (simulated) tag in the
details. More on that in [the last part](/blog/2026-agent-board-quality-gates-and-testing/).
:::

### Every run explains itself

The detail panel has three tabs. "Verlauf" (history) shows the activity and the raw
`output.log` of the run:

![History tab with the activity list and output.log](/images/blog/agent-board/09-detail-history.png)
*Every step with timestamp and commit hash. The log shows the worktree path, the branch, the diff
statistics and every check result.*

"Technik" (technical details) shows where everything lives: the repository, the base branch, the
branch, the worktree, the commit and the pull request. Below that are the check results, each one
with the commit it was run against:

![Technical tab with repository, branch, worktree and check results](/images/blog/agent-board/10-detail-tech.png)
*All four check results point to commit `ee07761`, and so does PR #142. That's rule 3 from above,
made visible.*

## The workflow

Every task goes through the same chain. The interesting part is the loop back:

```mermaid
flowchart LR
    I[Issue<br/>take over or create] --> W[Branch +<br/>worktree]
    W --> U[Implementation]
    U --> T[Tests]
    T --> R[Review]
    R --> C1[Mandatory check<br/>CodeRules]
    C1 --> C2[Mandatory check<br/>OpenAPI tests]
    C2 --> PR[Pull request]
    U -. question .-> Q[Waiting for answer<br/>slot freed]
    Q -. answer .-> U
    T -. red .-> U
    R -. finding .-> U
    C1 -. red .-> U
    C2 -. red .-> U
    U -. after 2 fix rounds .-> B[Blocked<br/>with finding]
```

A red check or a review finding sends the task back to implementation, and from there the whole
chain runs again. A fix for the review finding might break a test, so every check has to pass
again for the new commit.

## Under the hood

The board is deliberately boring technology:

```mermaid
flowchart TB
    subgraph Browser
      UI[React + Vite<br/>one page, plain CSS]
    end
    subgraph Runner[Runner · ASP.NET Core .NET 10]
      API[HTTP API<br/>/api/runs, /api/projects]
      O[Orchestrator<br/>slots, workflow, safe breakpoints]
      S[StateStore<br/>single writer]
      G[Git<br/>worktrees]
      A[IAgentAdapter<br/>Demo agent · Claude Code]
      H[IGitHubAdapter<br/>simulated · gh CLI]
    end
    FS[(data/runs/&lt;id&gt;/<br/>state.json + output.log)]
    Repo[(Project clone +<br/>Clone.worktrees/)]
    UI -- polls every 2 s --> API
    API --> O
    O --> S --> FS
    O --> G --> Repo
    O --> A
    O --> H
```

| Piece | What it does |
|---|---|
| **Runner** | One ASP.NET Core process. It serves the HTTP API and the built frontend. |
| **Orchestrator** | A `BackgroundService` with the job queue. It hands out the slots, runs the steps and handles pause, feedback and fix rounds at safe breakpoints between two steps. |
| **StateStore** | The only class that writes run data. It writes one `state.json` per run, atomically. |
| **Git** | A thin wrapper around the git CLI. It creates and removes worktrees next to the project clone. |
| **`IAgentAdapter`** | The agent interface, one method per step. There are two implementations: a deterministic demo agent and Claude Code. |
| **`IGitHubAdapter`** | Issues and pull requests. There's a simulator and an adapter for the `gh` CLI. |
| **Frontend** | React, TypeScript and Vite on a single page. It reads the status over HTTP every two seconds. |

There's no database, no message broker and no WebSockets. One JSON file per run is easy to read,
easy to back up and survives a crash. Polling every two seconds is plenty for tasks that take
minutes. Each of those choices removes a whole class of problems I'd otherwise have to debug in a
proof of concept.

The two adapter interfaces matter most. The orchestrator doesn't know whether a deterministic
script or Claude Code writes the code, and it doesn't know whether the pull request is real.
That's why the board runs in demo mode without a GitHub token and without an AI subscription, and
it's why the end-to-end test is fast and repeatable.

## Board vs. the alternatives

| | One agent in a terminal | Several agents, several terminals | Agent board |
|---|---|---|---|
| Parallel tasks | no | yes | yes, limited by slots |
| Isolation | your checkout | shared checkout, or worktrees by hand | one worktree per task, automatic |
| Questions | in the scrollback | in one of several scrollbacks | in the row, "needs me" filter, slot freed |
| "Tests pass" | the agent says so | the agent says so | the runner runs the command, the exit code decides |
| Review | you, maybe | you, maybe | a separate read-only review, then you |
| PR only when green | discipline | discipline | enforced for the same commit |
| Crash or restart | context lost | context lost | runs resumable, logs kept |
| Setup effort | none | low | a local web app |

For one quick task, the terminal wins. Nothing beats typing a sentence and watching the agent work.
The board starts to pay off at the second parallel task, and a lot at the third.

## What it isn't

Honesty first, it's a proof of concept:

- **It runs locally.** It's a tool for one developer and their machine, not a shared service.
- **It doesn't replace CI.** The checks on the board are a filter before the pull request. Your
  CI pipeline still runs on the PR, and the board can show its status.
- **The demo is simulated on purpose.** The demo agent and the GitHub simulator are deterministic,
  so the tour above looks the same every time. With a real project, Claude Code writes the code
  and the project's own commands run the checks.

## Summary

- Coding agents are good at tasks. What's missing when you run several is the **workflow**
  around them.
- **One branch and one worktree per task** removes the biggest source of chaos, shared working
  directories.
- **A question frees the slot**, so a waiting agent never blocks the others, and the answer goes
  back to exactly the right run.
- **A pull request only when tests, review and all mandatory checks are green for the same commit.**
  Findings and red checks go back to the agent automatically, at most twice.
- **Boring technology** keeps it small: one ASP.NET Core process, JSON files, HTTP polling and two
  adapter interfaces that make demo mode and testing easy.

[Next up](/blog/2026-agent-board-worktrees-and-the-orchestrator/): how the worktrees, the slots and
the safe breakpoints work, and why a crashed run is resumable but never restarts on its own.
