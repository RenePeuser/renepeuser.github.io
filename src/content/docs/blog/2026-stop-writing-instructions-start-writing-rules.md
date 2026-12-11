---
title: "Stop writing instructions, start writing rules"
date: 2026-12-11
draft: true
authors: rene
tags: [ai, coding-agents, testing, roslyn, dotnet, claude-code]
excerpt: "A new paper argues that the better the model, the less harness it needs. If the harness gets thinner, who guards the result? A hypothesis about CodeRules, skills and why the smarter the agent, the more the codebase has to defend itself."
---

:::note[Series]
Latest chapter of the series [*From VB6 to self-defending codebases*](/series/from-vb6-to-self-defending-codebases/).
Previously: [Self-defending codebases](/blog/2026-self-defending-codebases/).
:::

A paper landed in my feed recently that made me grin at my own architecture diagram. [*Freehand: The Bitter Lesson Comes to Agent Harnesses*](https://arxiv.org/abs/2612.02442) (arXiv, 1 December 2026, with code at [microsoft/FreeHand](https://github.com/microsoft/FreeHand)) has a nicely provocative framing. The summary is short: with today's strong models, **less harness is more**.

I haven't built anything new for this post. I've only changed how I read something I've been building for a while: the agent board, the skills, and the CodeRules. So treat what follows as a **hypothesis**, not a result. The paper doesn't study CodeRules. Any combination of the two is my own inference.

## What the paper takes out of the harness

The authors' starting point is that mainstream harnesses preset many choices before the model has even seen the task: how to approach it (prompts), how to act (tool suites, timeouts) and what to keep (threshold-based compaction). Those presets help weaker models, but they can hold back frontier ones. Freehand reduces the harness to three things:

| Part | Job |
|---|---|
| **Shell** | Run tools and create new ones |
| **Memory** | Manage and clean up its own context |
| **Meter** | Know the resources used and the budget left |

Add a system prompt of roughly 200 words. That's it. The model decides how to attack a task, which tools it needs, which timeouts make sense and what stays in context.

The reported numbers, measured against the vendors' own harnesses (Codex, Claude Code, Gemini CLI) across five domains and three frontier model families:

- better results in all 11 settings, on average +5.1 points
- about 45% lower cost on average
- fastest on average; in a controlled side-by-side rerun the others needed 17–62% more runtime

There's an honest footnote, and I like it: **with weaker models, the vendor harnesses were ahead again.** The thin harness is a bet on model strength, not a free lunch.

The sentence that stuck with me:

> As models grow stronger, the best harness is the one that decides the least.

## The question I immediately asked

If the harness decides less, **who decides whether the result is right?**

Fixed steps, mandatory roles and rigid phases are also a kind of quality control. They narrow *how* the agent works, and I hoped that a narrower path produces better code. If the path gets wider, that hope has to go somewhere else.

My answer has been sitting in the repository for a while. Don't constrain the way. **Verify the destination.**

```mermaid
flowchart TD
    A["Wish board"] --> B["Feature · Bugfix · Infra sync"]
    B --> C["Autonomous agent"]
    C --> D["Shell"]
    C --> E["Memory"]
    C --> F["Budget"]
    D --> G["Codebase"]
    G --> H["Build · Tests · CodeRules · Analyzers"]
    H -->|Findings| C
    H -->|Success| I["Pull request"]
```

The agent gets a shell, memory and a budget. It can write the tests first, analyze the architecture first, run the CodeRules ten times along the way, or call in a second agent. I don't care about the order. The codebase answers one question at the end of every attempt: *does this meet our requirements?* A finding sends the agent around the loop again. Green builds a pull request.

## What changes in the agent board

Reading the paper, I went through the board part by part and sorted it into "keep", "question" and "leave to the model".

| Part of the board | Verdict |
|---|---|
| Worktree and session management | Keep |
| Parallelism | Keep |
| Budget management and observability | Keep |
| CodeRules, Roslyn analyzers, tests, quality gates | Keep |
| Prescribed implementation steps | Reduce |
| Mandatory agent roles | Question |
| Rigid workflow order | Question |
| Automatic context compression | Leave to the model |

Everything on the "keep" list is either **isolation** (worktrees, sessions), **resource control** (budget, parallelism) or **verification** (gates). None of it tells the agent *how to think*. That's a useful test for any harness feature: does it protect something, or does it micromanage?

The swimlanes on the board follow. They stop being a *workflow the agent must walk* and become a *visualization of what the agent actually did*. The board observes, shows and allows intervention. The binding checks stay in front of the merge.

## Instructions versus rules

Now to the part I care about most. Look at what we put into `SKILL.md`, `AGENTS.md` and system prompts:

- Use minimal APIs only.
- Every endpoint needs an authorization policy.
- Use central package management.
- Every public API needs integration tests.
- Use our standard error handling.

It costs context. Somebody has to maintain it. And it comes with **no guarantee** that the agent follows it. The model might. On a long task with a full context window, it might not.

The same requirement as a CodeRule is a test in the repository:

```csharp
[TestClass]
public class ENDPOINTS_RULE_001 : CodeRuleTestBase
{
    [TestMethod]
    public void Every_Endpoint_Requires_An_Explicit_Authorization_Policy()
    {
        var findings = from endpoint in Solution.Endpoints
                       where !endpoint.HasAuthorizationPolicy
                       select new CodeRuleFinding
                       {
                           What = $"{endpoint.Name} has no authorization policy",
                           Where = endpoint.Location,
                           Current = "No authorization policy defined.",
                           HowToFix = "Call RequireAuthorization(\"<policy>\") on the endpoint " +
                                      "or on its route group.",
                       };

        findings.AssertNoFindings();
    }
}
```

The agent doesn't see this rule before it starts. It implements the endpoint, runs the checks, and gets something like this back:

```text
ENDPOINTS_RULE_001 – Missing authorization policy

Where:    CreateOrderEndpoint.cs:42
Current:  No authorization policy defined.
Expected: Every endpoint requires an explicit authorization policy.
Fix:      Call RequireAuthorization("<policy>") on the endpoint or its route group.
Verify:   dotnet test --filter "FullyQualifiedName~ENDPOINTS_RULE_001"
```

The agent understands the problem, fixes it and runs the check again. The information arrived **exactly when it was relevant**, and it cost context only because the rule was actually violated.

| Classic approach | Self-defending codebase |
|---|---|
| Rules in the prompt | Rules in the repository |
| Proactive instructions | Feedback on demand |
| Context spent before the task | Context spent on findings |
| Compliance depends on the model | Compliance is verifiable |
| Wired to one agent | Works with any agent |
| Acts on the agent | Acts on humans *and* agents |
| Natural-language rules | Executable rules |

The row I like best is "humans *and* agents". A rule in a prompt helps one tool on one day. A rule in the repository also stops the new colleague, the contractor and the tired me on Friday afternoon.

## Skills still have a job

I'm not arguing for deleting your skills. A rule can say *"this is wrong"*. It can't explain how our internal SDK works or why the invoice domain has three kinds of "customer".

| Need | Skill | CodeRule |
|---|:-:|:-:|
| Follow architecture conventions | | ✅ |
| Naming conventions | | ✅ |
| Dependency restrictions | | ✅ |
| Project configuration | | ✅ |
| API conventions | | ✅ |
| Forbidden implementations | | ✅ |
| How does our internal SDK work? | ✅ | |
| How do I run an infrastructure sync? | ✅ | |
| How do I create a new service? | ✅ | |
| Domain background knowledge | ✅ | |

**Skills convey knowledge. CodeRules check requirements.** They complement each other, and a skill can even point at the rule that will catch a mistake. I wrote about shipping a skill with an SDK in [You ship a NuGet package. Why not ship the agent skill with it?](/blog/2026-ship-the-ai-skill-inside-your-nuget-package/).

There's also a fair counterpoint to my own thesis: an early hint in a skill can prevent a wasted attempt, and a wasted attempt costs tokens and time. Whether the skill saves more than it costs is something I should measure, not assume.

## How I'd measure it

The nice thing about a hypothesis is that you can test it. With the engine I already have, I'd run the same set of tasks in three setups:

| Setup | Contents |
|---|---|
| **A** | Extensive skills and `AGENTS.md` |
| **B** | Minimal prompt plus CodeRules |
| **C** | Minimal prompt plus CodeRules plus a few targeted skills |

And compare:

- token consumption and cost
- runtime
- number of correction loops
- rule violations **in the final result**, counted by the rules themselves

I'd expect B to be cheap and C to be the sweet spot. But I expected a lot of things about agents that turned out differently, so I'm curious rather than confident. If you run something like this first, please tell me what you found. I'd happily be wrong in public.

## Pitfalls

- **Rules need good findings.** A rule that only says "failed" turns the agent into a guesser. What, where, why, how to fix, how to verify: that's the contract.
- **Don't rule what you can't state.** "Write readable code" isn't executable. Keep taste in review and skills, and keep the invariants in rules.
- **Rules need to be fast.** If the loop takes ten minutes, the agent (and you) will run it less often.
- **Thin harness, strong model.** The paper's own footnote applies here too: with weaker models you may want the guard rails back in the harness.
- **A green rule set isn't a correct product.** Rules guard conventions and invariants. Behavior still needs tests, and intent still needs a human.

## Summary

- A recent paper reports that with strong models, a harness of shell, memory and meter plus a tiny prompt can beat the vendor harnesses on result, cost and runtime.
- A thinner harness means fewer enforced steps. Something else has to guard the outcome.
- **Give agents freedom in the implementation. Enforce correctness through executable rules.**
- CodeRules move requirements from the prompt into the repository: checked deterministically, delivered as findings only when needed, useful for humans and agents alike.
- Skills still carry knowledge that a rule can't express.
- The smarter the agent, the thinner the harness. The more autonomous the agent, the more the codebase has to defend itself.

*Stop writing instructions. Start writing rules.*
