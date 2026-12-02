---
title: Claude Code as a headless worker — one session per task, structured answers, no git rights
date: 2026-12-03
draft: false
authors: rene
tags: [ai, coding-agents, claude-code, dotnet, aspnetcore, automation]
excerpt: Interactive coding agents are great company. A board that runs several of them unattended needs something else, an agent that answers in JSON, asks exactly one question when it has to, keeps its context across answers and fix rounds, and never touches git on its own. Here's how the developer agent board drives the Claude Code CLI as a headless worker.
---

:::note[Series]
Part three of the series [*Building a developer agent board*](/series/developer-agent-board/).
Previously: [worktrees and the orchestrator](/blog/2026-agent-board-worktrees-and-the-orchestrator/).
Next: [quality gates and how to test the whole thing](/blog/2026-agent-board-quality-gates-and-testing/).
:::

In a terminal, a coding agent is a conversation. It explains what it's about to do, asks "shall
I?", and you type "yes" or "no, not like that". That's lovely when you sit next to it.

The board doesn't sit next to it. It starts the agent in a worktree, goes off to run three other
tasks, and comes back later wanting a plain answer to three questions:

- **Did it work?** Not "here's a nice summary in Markdown", but something a program can branch on.
- **Does it need me?** If yes, with exactly one question and a few answer options a human can click.
- **What did it change?** As a commit the board controls, on the branch the board created.

And when the human answers an hour later, or the review finds a bug, the agent should continue
*with everything it already knows*, not start reading the repository from scratch.

The Claude Code CLI turned out to support all of that with a handful of flags. This post shows the
adapter that drives it: the interface the orchestrator talks to, what each kind of flag is for, the
shape of the answers, the permission rules and the small details that made it robust.

## The seam: `IAgentAdapter`

The orchestrator from [part two](/blog/2026-agent-board-worktrees-and-the-orchestrator/) doesn't
know which agent is behind a step. It talks to one interface, with one method per station:

```csharp
public interface IAgentAdapter
{
    string Name { get; }
    Task<AgentResult> Implement(AgentContext ctx, CancellationToken ct);
    Task<AgentResult> WriteAndRunTests(AgentContext ctx, CancellationToken ct);
    Task<AgentResult> ReviewDiff(AgentContext ctx, CancellationToken ct);
    Task<AgentResult> CheckCodeRules(AgentContext ctx, CancellationToken ct);
    Task<AgentResult> CheckOpenApi(AgentContext ctx, CancellationToken ct);
    Task<AgentResult> RunTests(AgentContext ctx, CancellationToken ct);
    // plus ResolveConflicts, AddressReview and AssessIssue, each with its own inputs
}
```

The three extra methods get what their job needs: the conflicting files and the upstream log for a
rebase conflict, the list of review comments (returning one decision per comment), and a backlog
issue for a quick assessment.

What goes in and what comes out is just as small:

```csharp
public sealed record AgentContext(RunState Run, Project Project, string Worktree,
    IReadOnlyList<string> Feedback, IReadOnlyList<Answer> NewAnswers, Action<string> Log);

public sealed record AgentQuestion(string Id, string Text, List<string> Options);

public sealed record AgentResult(bool Ok, string Summary, AgentQuestion? Question = null,
    double CostUsd = 0, bool SessionStarted = false, IReadOnlyList<string>? Models = null,
    bool Technical = false);
```

`Feedback` is the new feedback since the last stop, and `NewAnswers` holds only the answers the
agent hasn't seen yet. Three fields of the result carry most of the workflow logic:

- `Ok = false` is a **finding**. The orchestrator sends the task back to implementation for a fix
  round.
- `Question` set means **"needs me"**. The run goes to *Awaiting answer* and frees its slot.
- `Technical = true` means **"not the code's fault"**: a timeout, a crashed CLI, a missing test
  command. The run is blocked with a clear reason, and no fix round is wasted on it.

That last distinction came from experience. A test suite that times out after 15 minutes isn't a
bug the agent can fix by editing code, and letting it try twice just burns money.

There are two implementations, picked per project by name: a deterministic `DemoAgent` (more on it
at the end) under "demo", and `ClaudeCodeAgent` under "claude". The Claude one is configured with
the path to the CLI and its timeouts.

## One session per task

The most valuable flag pair is `--session-id` and `--resume`. Every run gets a GUID when it's
created, stored in its `state.json`. The first Claude call of a run *creates* the session under
that ID, every later call *resumes* it:

```mermaid
sequenceDiagram
    participant O as Orchestrator
    participant C as claude -p
    participant H as Human
    O->>C: Implement · --session-id 7f3a…
    C-->>O: {"status":"question", "question":"…", "options":[…]}
    O->>H: question in the row, slot freed
    H-->>O: "Yes, including OpenAPI"
    O->>C: Implement · --resume 7f3a… · "User's answer: …"
    C-->>O: {"status":"done", "summary":"…"}
    O->>C: WriteAndRunTests · --resume 7f3a…
    C-->>O: {"status":"done"}
    Note over O: runner runs the test command itself
    O->>C: Implement (fix round 1) · --resume 7f3a… · "step 'tests' failed: …"
    C-->>O: {"status":"done"}
```

So the follow-up prompts can be short. After an answer, the prompt is literally the answer plus
"continue the task". After a red check, it's three things: which fix round this is out of how
many, the name and summary of the step that failed, and one sentence of instruction: fix the root
cause in the code, and don't weaken the check.

"Don't weaken the check" earns its place. Without it, a sufficiently motivated agent will
occasionally make a red test green by deleting the assertion.

The session ID also survives a runner restart, which created one fun edge case: if the runner
crashed *after* Claude created the session but *before* the board saved that fact, the next
`--session-id` call fails with "already in use". The adapter catches exactly that error, and only
when the run doesn't know yet that its session started, logs a short note and repeats the call with
`--resume` instead.

## The argument list

An implementation step is one CLI call. I won't reproduce the full argument list, but here's what
kind of options it uses and why:

| Option | Why it's there |
|---|---|
| Print mode with the prompt | One prompt in, one result out, no interactive UI. |
| Streamed JSON output | One JSON event per line while Claude works, so the board can show live progress and still find the final result. |
| `--json-schema` | The final answer must match a schema. It arrives as `structured_output` in the result event. |
| A permission mode that accepts edits | File edits in the worktree don't need confirmation. Nobody is there to confirm. |
| `--session-id` / `--resume` | One conversation per run, as above. |
| Model | Model per task, falling back to the project's default. |
| Allow and deny lists for tools | What Claude may do without asking, and what it may never do. |

## Answers a program can read

The schema for implementation and test steps is tiny on purpose: a `status` that's either `done`
or `question`, a one-to-two-sentence `summary` in English, and, only for questions, the `question`
itself plus two or three short suggested `options`. Only status and summary are required. A
question looks like this:

```json
{"status": "question",
 "summary": "Added the endpoint, not sure about the API description yet.",
 "question": "Should the OpenAPI document be updated as well?",
 "options": ["Yes, including OpenAPI", "No, code only"]}
```

It's paired with one rule in the initial prompt: if a requirement is so unclear that the agent
would have to guess, it asks exactly one question with a few answer options instead, and doesn't
change anything substantial until it gets an answer.

That's the whole "agent asks the human" feature. The adapter only treats a result as a question if
the status says so *and* the question text isn't empty. It drops empty options, keeps at most
four, and gives the question an ID bound to the run (run ID plus a running number), so an answer
can never land on the wrong task. Then the orchestrator does the rest.

"Exactly one" matters more than it looks. A list of seven questions is a requirements workshop,
not something you answer between two meetings. One question with two clickable options is.

![Detail panel with the agent's question and two answer options](/images/blog/agent-board/03-detail-question.png)
*The question and both answer options come straight from the structured result. A click fills in the answer.*

## Reading the stream

The streamed output gives one event per line. The adapter reads them as they arrive and writes the
interesting ones into the run's `output.log`:

- **Assistant text** is logged, shortened, so you can follow along.
- **Tool calls** are logged with the tool name and a shortened version of its input.
- **Lines that aren't JSON** are logged as they are, so CLI errors don't vanish.
- **The final `result` event** is kept.

The child process also gets a marker in its environment, so the CLI knows it's being driven by
the board and not by a person.

The result event carries everything the board wants to remember: `structured_output`, the cost in
`total_cost_usd`, the models in `modelUsage`, the number of turns, and `permission_denials`. The
adapter logs one summary line per call:

```text
[claude:agent] done · <model> · 23 turns · 0.412 USD · 1 denied tool calls
```

A denied tool call is a useful hint. It usually means the agent wanted to run a command the allow
list doesn't cover, and that's often a command the project should have configured anyway.

## Two timeouts, not one

A single timeout for a coding step is either too short for a big task or too long for a stuck one.
So there are two:

- **Step timeout** (default 120 minutes): the hard upper limit per Claude call.
- **Idle timeout** (default 20 minutes): abort if Claude produces *no output at all* for that long.
  Every output line pushes the deadline back.

There's one subtlety. While Claude runs `dotnet test` itself, there's no output until the command
finishes. So the idle timeout is forced to be at least the check timeout plus five minutes, no
matter what the configuration says.

Both timeouts end as `Technical`, with a message that says what to do. Progress isn't lost:
whatever Claude changed is still in the worktree, and "Try again" continues from there.

## A clean environment for every child process

This one cost me an evening. When you start the runner with `dotnet run`, the runner process
inherits a bunch of MSBuild variables from the SDK that launched it. Pass those on to a
`dotnet build` in the worktree, and the build quietly uses parts of the *runner's* SDK, whatever
the repository's `global.json` says.

So every child process gets a scrubbed environment:

- **Removed:** everything MSBuild-related, the host path and launch profile variables of the
  `dotnet` CLI, and the ASP.NET Core and VSTest variables of the runner itself.
- **Switched off:** MSBuild node reuse, the MSBuild server and shared compilation, so no build
  process outlives the run.
- **Opted out:** CLI telemetry.

Switching off the build servers solves a second problem: reused MSBuild nodes and build servers
keep the output pipe open after the process exits, and the board would wait for "end of output"
forever. On top of that, the process runner waits at most three seconds for remaining output after
exit, and kills the whole process tree on timeout.

## Allowed to code, not allowed to git

The permission lists are the heart of "headless but safe". Claude may read, edit, build and run
tests in its worktree. It may look at git. It may not *change* git:

| Allowed | Never allowed |
|---|---|
| Reading, searching and editing files, a todo list | Committing and pushing |
| Build, restore, test and format with `dotnet` | Checkout, switch, reset, rebase, merge |
| Running tests and scripts with `npm`/`npx` | Managing worktrees |
| Looking at git: status, diff, log, show | The GitHub CLI, in any form |
| Listing directories | |

Why so strict? Because the board's guarantees all hang on git state it controls:

- "A pull request only for the commit that passed all checks" breaks the moment the agent pushes
  on its own.
- "One branch per task" breaks with one `git checkout`.
- "Nothing with external effect without a click" breaks with one `gh pr comment`.

The prompts say the same thing in words (no commit, push, checkout or branch switch, the runner
commits after each step), and the deny list makes sure it holds even when a prompt is forgotten.
Belt and braces.

The project's own check commands are added to the allow list dynamically. If a project's CodeRules
check is `dotnet test --filter "TestCategory=CodeRules"`, Claude may run exactly that before the
runner does, and fix what it finds without a full extra round.

## The runner commits, in your name

After every step, the runner commits whatever changed. The message follows Conventional Commits:

- The **type** comes from the task type: Bug becomes `fix`, Feature becomes `feat`, Testing becomes
  `test`.
- The **subject** is the task title.
- The **body** is the agent's summary, plus a note about the fix round if there was one.
- A **footer** like `Refs #42` is added when the task comes from a real issue.
- If the repository has its own commitlint rules, the message respects them.

The runner commits with the identity from your own `git config` and appends a co-author trailer,
so the history is honest about who did what. For a bug task titled "Order list ignores the page
size", fixed in the second round, the commit looks like this:

```text
fix: order list ignores the page size

GET /orders now passes pageSize to the query and caps it at 100.

Fix round 1

Refs #42

Co-Authored-By: Claude <noreply@anthropic.com>
```

If `user.name` or `user.email` is missing, the step stops early with a clear message instead of
producing commits by "unknown". Only the demo project commits as "Demo Agent".

A nice side effect: if Claude didn't change anything at all, the runner notices
(`git diff --stat base...HEAD` is empty) and treats that as a failed step. "I implemented it" with
an empty diff is a classic.

## The review: a second, read-only pair of eyes

The review step deliberately does **not** resume the session. The implementing conversation has
seen every shortcut it took and finds them all perfectly reasonable. The reviewer gets a fresh
context, the task, and the diff:

- The prompt casts it as a strict but pragmatic reviewer, tells it to look at the branch's diff and
  log against the base, and not to modify any files.
- It gets the task type, title and description, so it can check whether the task is actually done.
- It may only report **blocking** problems: bugs, task not fulfilled, security issues, missing tests
  for the core logic, obvious violations of the repository's conventions. Style and matters of
  taste are explicitly *not* findings.
- It runs with the normal permission mode, a read-only tool list (reading, searching, looking at
  git), and editing and writing on the deny list, together with all the git rules from above.

Its answer is a verdict plus findings, `ok` is false only for real, blocking problems, and each
finding names the file:

```json
{"ok": false,
 "summary": "The page size is passed on, but not capped.",
 "findings": ["OrderQuery.cs: pageSize is not limited, the task asks for a maximum of 100"]}
```

The rule about taste is the most important sentence in that prompt. Without it, every review finds
*something*, and every task does two pointless fix rounds about variable names. With it, findings
are rare, and when one shows up it's usually worth reading.

A project can set its own **review model**. A different model than the one that wrote the code is
a cheap way to get a slightly different perspective.

## Review comments from humans: fix or explain

Once a pull request is open, real reviewers leave comments. The board collects them and hands them
to the agent, resuming the run's session, so it knows why the code looks the way it does. Each
comment gets a key, the file and line, and the diff hunk. Then the rules, and the first one is to
assess each comment critically and honestly, *not to please*:

| Comment is… | What the agent does | Decision |
|---|---|---|
| Valid: a bug, a missing case, a real improvement, against the repo's conventions or `CLAUDE.md`, task not fully done | fixes it, replies briefly what it changed | `fixed` |
| Not valid: a misunderstanding, contradicts the task or conventions, pure taste, out of scope, would make things worse | changes nothing, explains factually and politely why it stays, with a concrete reference, maybe suggests a separate ticket | `explained` |
| A pure question | answers it, and only changes code if the question reveals a real bug (then it's `fixed`) | `answered` |

"Not to please" is there because language models are, by nature, very agreeable. Without that line
the agent "fixes" every comment, including the ones that would make the code worse. With it, you
get an honest mix of fixes and polite, reasoned replies, and that's what a good colleague does too.

The schema returns one decision per key, and the adapter is suspicious of it. It throws away
anything whose key doesn't match a real comment, any decision other than the three above, and any
empty reply. If the agent answers the same comment twice, only the first answer counts.

The replies are only posted after the fixes passed all checks again. How that round works on the
pull request side is part of [part five](/blog/2026-agent-board-from-pull-request-to-merge/).


## Models and money

The model can be set in three places, and the most specific wins:

| Where | Used for |
|---|---|
| Task (`Task.Model`) | Implementation, tests, fix rounds of that task |
| Project (`Project.Model`) | Default for all tasks of the project |
| Project review model (`Project.ReviewModel`) | The read-only review, falling back to task, then project |
| Fixed `haiku` | Backlog issue assessment |

Every agent result carries its cost and the models used. The orchestrator adds the cost to the
run, remembers whether the session has started, and collects the models without duplicates. Then
it adds the cost to a per-project daily total. When that total reaches the project's daily cost
limit, the board sends a "cost threshold exceeded" notification, once per day and project, not on
every following call.

The cost per run shows up in the Technical tab. Seeing "this bug fix cost 0.40 and that refactoring
cost 6.80" changes how you write task descriptions surprisingly fast.

## A cheap, read-only look at the backlog

Not every Claude call needs a worktree. The backlog sidebar (more in
[part six](/blog/2026-agent-board-autopilot-and-the-cockpit/)) asks for a quick assessment of an
issue before anyone turns it into a task: is it a good fit for one agent run, is it unclear, is it
too big?

A small model (`haiku`), no session, eight turns at most, and no write access: reading and
searching are allowed, editing, writing and the git rules from above are denied. The schema asks
for `fit` (`good`, `unclear`, `tooBig`), an estimate in minutes, open questions for unclear issues
and a split proposal for big ones. The prompt asks for honesty: missing acceptance criteria means
unclear, several independent changes or more than about two hours of agent work means too big. The
result is cached for a day and recomputed only when the issue text changes.

## The demo agent: same interface, no AI

The second implementation of `IAgentAdapter` is completely deterministic. It writes real files and
real commits into the worktree, but its behavior comes from the scenario or from markers in the task
description:

| Marker | Behavior |
|---|---|
| `#frage` | asks a question during implementation |
| `#finding` | review finding in the first round |
| `#check-rot` | the OpenAPI check always fails, the task blocks without a PR |
| `#check-rot-1` | the OpenAPI check fails only once |
| `#check-timeout` | a check times out, a technical block |
| `#rebase-konflikt-fail` | the agent can't resolve rebase conflicts |
| `#unclear`, `#too-big` | backlog assessment results |

Review comments work the same way: comments ending in "?" are answered, comments containing "#ok"
or "taste" are politely declined, everything else is "fixed".

This is why the tour in [part one](/blog/2026-agent-board-many-agents-one-board/) looks the same
every time, why the board runs without a subscription, and why the end-to-end test in
[part four](/blog/2026-agent-board-quality-gates-and-testing/) runs through every workflow branch in
well under a minute. The orchestrator can't tell the difference, and that's the whole point of the
interface.

## Headless agent vs. the alternatives

| | Interactive agent in a terminal | Headless, free text output | Headless with session + schema (this board) |
|---|---|---|---|
| Result | read by a human | parsed with regex and hope | `structured_output`, validated against a schema |
| Questions | anytime, in the conversation | lost, or the agent guesses | exactly one, with options, frees the slot |
| Context across rounds | the conversation | gone, every call starts over | `--resume`, full context |
| Git | whatever the agent decides | whatever the agent decides | read-only for the agent, the runner commits |
| Tests "pass" | the agent says so | the agent says so | the runner runs the command, exit code decides |
| Stuck agent | you notice | hangs until a global timeout | idle timeout, technical block, resumable |
| Cost visible | per session | not really | per run, per day, with a threshold |

To be fair to the interactive mode: for exploring an unfamiliar codebase or a design discussion,
nothing beats it. A schema-bound worker can't brainstorm with you. It's built to finish a well-defined
task and report back, and that's a different job.

## Pitfalls

- **Prompts aren't permissions.** "Don't push" in a prompt is a wish. A deny list is a rule.
  Use both.
- **Don't let the agent judge its own tests.** The runner runs the test and check commands itself;
  the agent's "all green" is a note, not a result.
- **Free text breaks.** A summary in Markdown with a nice table is unparseable the day the model
  phrases it differently. The schema costs nothing and removes that whole class of bugs.
- **Trust the schema, not the content.** Even a valid answer can contain an empty question, an
  unknown comment key or the same decision twice. Filter before you act on it.
- **Reviewing in the same session isn't a review.** Give the reviewer a fresh context and no write
  access.
- **Inherited environment variables.** A runner started via `dotnet run` leaks its SDK settings into
  every child build. Scrub them, and switch off build servers that keep the output pipe open.
- **One timeout is the wrong number.** You need a hard limit and an idle limit, and the idle limit
  must be longer than your longest silent command.
- **Not every failure is a finding.** Timeouts and crashed tools are technical blocks. A fix round
  can't repair them, it only costs money.
- **Agreeable models fix everything.** If you want honest replies to review comments, ask for them
  explicitly.

## Summary

- The board talks to agents through one small interface, **`IAgentAdapter`**, with a result that
  separates *finding*, *question* and *technical error*.
- **One Claude session per task** (`--session-id`, then `--resume`) keeps the full context across
  answers, fix rounds and review comments.
- **`--json-schema`** turns every step into an answer a program can branch on, including
  "I have exactly one question, here are two options".
- **Allow and deny lists** let Claude code, build and test, but never commit, push, switch branches
  or call `gh`. The runner commits with Conventional Commits, in your name, with a co-author trailer.
- **Review is separate and read-only**, ideally with its own model, and ignores matters of taste.
- **Two timeouts, a scrubbed environment and cost tracking** make it robust enough to leave alone.
- A **deterministic demo agent** behind the same interface makes the demo repeatable and the tests
  fast.

[Next up](/blog/2026-agent-board-quality-gates-and-testing/): the quality gates between "the agent is
done" and "there's a pull request", and how one end-to-end script tests the whole board.
