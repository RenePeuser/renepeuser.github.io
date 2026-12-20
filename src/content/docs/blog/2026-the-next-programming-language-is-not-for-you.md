---
title: "The next programming language is not for you"
date: 2026-12-20
draft: false
authors: rene
tags: [ai, rattle, formal-verification, tdd, coderules, architecture, dotnet]
excerpt: "What if tomorrow's source code is tests, contracts and executable domain knowledge, and the implementation is just a build artifact? Anthropic's Rattle research preview is a first hint. A look at what it proves, what it can't, and why the more non-deterministic our code generation gets, the more deterministic our verification has to be."
---

:::note[Series]
Latest chapter of the series [*From VB6 to self-defending codebases*](/series/from-vb6-to-self-defending-codebases/).
Previously: [Stop writing instructions, start writing rules](/blog/2026-stop-writing-instructions-start-writing-rules/).
:::

![A metallic snake eye reflecting a developer at his desk. Caption: Rattle by Anthropic, who still has to be able to read code?](/images/blog/rattle/who-still-has-to-read-code.png)

Picture the pull request of an AI agent:

> 🤖 "Implemented. I've attached the mathematical proof that my implementation satisfies the specification."

How great would that be? 🤯

That picture is what got me interested in **Rattle**, a research preview from Anthropic. This post isn't a review of Rattle. It's about the question that Rattle quietly asks: *who are we still designing programming languages for?*

## What Rattle is (and what it isn't yet)

Rattle is a Rust-like, dependently typed language aimed at end-to-end verified systems programming. In short:

- **Syntax, type system and standard library follow Rust**, including a borrow checker.
- **Functions carry contracts** (`requires` / `ensures`) written in *AnTT*, the project's type theory and proof assistant. Contracts become proof obligations.
- **The compiler backend is verified.** From the compiler's intermediate representation (MIR) down to x86-64 machine code, each step has to prove that it preserves the program's semantics.

A contract looks like this (taken from the project's own example of a bounds-check-free `Vec::at`):

```rust
pub fn at(&self, index: usize) -> &T
    requires { index < length self.now }
    ensures  { specs.IsAt self.now index result.now }
```

The caller proves that the index is in range, so the function doesn't need a runtime check. The specification is part of the code, and the compiler holds you to it.

Now the honest part, because the project is upfront about it:

- It is a **research preview** and, according to Anthropic, the published repository is currently **not maintained**.
- The verified backend **starts at MIR**. The translation from source code to MIR is still a **trusted assumption**.
- It targets x86-64 Linux only and is not meant for production.

So this is not something you adopt on Monday. What I find remarkable is the **motivation**: the assumption that formal verification will matter a lot once LLMs write most of our code.

## Who is syntax for?

For decades we've argued about readable code, Clean Code, abstractions and which language is better.

C# vs. Java. Rust vs. C++. Tabs vs. spaces. 😂

Now imagine most production code is written by agents. Who do we optimize the syntax for then?

- for **humans**?
- for **AI agents**?
- for **compilers**?
- for **mathematical verification**?

Human readability might become one optimization target among several, not the only one. I'm not saying it will, I'm saying it's a fair question to ask out loud.

## What can we check automatically today?

For fun (and with some help from GPT) I put four setups side by side: plain C#, C# with our CodeRules 🐕, Rust and Rattle. The question wasn't "which language is best". It was: **which knowledge can we already verify automatically and deterministically?**

Legend: ✅ checked · 🟡 partly or by convention · ❌ not covered.

| Area | C# | C# + CodeRules 🐕 | Rust | Rattle |
|---|:---:|:---:|:---:|:---:|
| **Language & safety** | | | | |
| Type safety | ✅ | ✅ | ✅ | ✅ |
| Memory safety | ✅ | ✅ | ✅ | ✅ |
| Data-race safety | 🟡 | 🟡 | ✅ | 🟡 |
| **Architecture & design** | | | | |
| Architecture rules | 🟡 | ✅ | 🟡 | 🟡 |
| Dependency rules | 🟡 | ✅ | 🟡 | 🟡 |
| Design patterns | 🟡 | ✅ | 🟡 | 🟡 |
| Anti-patterns | 🟡 | ✅ | 🟡 | 🟡 |
| Project and solution structure | ❌ | ✅ | ❌ | ❌ |
| **Engineering standards** | | | | |
| Team conventions | ❌ | ✅ | ❌ | ❌ |
| Naming conventions | 🟡 | ✅ | 🟡 | 🟡 |
| Best practices | 🟡 | ✅ | 🟡 | 🟡 |
| Lessons learned | ❌ | ✅ | ❌ | ❌ |
| **API & security** | | | | |
| API conventions | 🟡 | ✅ | 🟡 | 🟡 |
| OpenAPI consistency | ❌ | ✅ | ❌ | ❌ |
| Security conventions | 🟡 | ✅ | 🟡 | 🟡 |
| Validation rules | 🟡 | ✅ | 🟡 | 🟡 |
| Error-handling conventions | 🟡 | ✅ | 🟡 | 🟡 |
| **Domain & business** | | | | |
| Domain knowledge | 🟡 | ✅ | 🟡 | 🟡 |
| Business rules | 🟡 | ✅ | 🟡 | ✅ |
| Domain invariants | 🟡 | ✅ | 🟡 | ✅ |
| Completeness of the requirements | ❌ | ❌ | ❌ | ❌ |
| **Testing & delivery** | | | | |
| Test conventions | ❌ | ✅ | ❌ | ❌ |
| CI/CD conventions | ❌ | ✅ | ❌ | ❌ |
| Package management | 🟡 | ✅ | 🟡 | ❌ |
| **Verification** | | | | |
| Deterministic feedback | ✅ | ✅ | ✅ | ✅ |
| Formal correctness proofs | ❌ | ❌ | ❌ | ✅ |
| Verified compiler backend | ❌ | ❌ | ❌ | ✅ |

Two honest remarks about this table. First, it's a **subjective classification**, not a benchmark. The 🟡 for Rust and Rattle in the "conventions" rows means "you can build this, but the language doesn't give it to you". Second, I'm comparing a *language* with a *language plus our own rules*, which is not entirely fair to Rust, and Rust of course has plenty of tooling (Clippy, for example) that I haven't credited here.

Still, the picture is interesting. The two columns on the right are strong where the left ones are weak, and the other way round. Rattle is aiming at **proving that an implementation satisfies its properties**. It says nothing about whether the agent respected **our architecture, our dependency rules and our project structure**.

## Where does our engineering knowledge go?

If you read [Self-defending codebases](/blog/2026-self-defending-codebases/), you know how much knowledge ends up in executable rules over time: architecture decisions, code review findings, security findings, lessons learned and the classic "that is not going to happen to us a second time!" 😂 By now our CodeRules even watch our CodeRules.

| Kind of knowledge | Where it used to live | Where it can live |
|---|---|---|
| Architecture decisions | Wiki, heads | A rule in the repository |
| Review feedback | Pull request comments | A rule in the repository |
| Security findings | Pentest report | A rule in the repository |
| Lessons learned | Retro notes | A rule in the repository |
| Naming and structure | Style guide | A rule in the repository |

Now imagine combining that with Rattle's ideas: a language where, next to types, functions and contracts, you could also express architecture decisions, security requirements, API conventions and project-specific knowledge.

How much of today's engineering knowledge might eventually become part of the language itself?

## Was TDD 30 years ahead of its time?

Since the test-first days we've preached: **test the behavior, not the implementation**. Why? Because implementation details can change at any time.

Now push that thought to the extreme. We write beautiful, readable, domain-oriented API tests in C#. An AI agent generates the backend:

- today in C#
- tomorrow in Rust
- the day after tomorrow in Rattle

And the tests? **They stay the same**, as long as the agreed API contract and the observable behavior stay the same.

Especially with web APIs we sometimes forget something fundamental: we talk over **HTTP**. Not over C#, not over Rust, not over Python. And not over Rattle. 😉 Why should a consumer care which language the backend is written in?

A test written with the [AspNetCore.Simple.MsTest.Sdk](/blog/2021-aspnetcore-simple-mstest-sdk/) doesn't mention the backend language at all:

```csharp
[TestMethod]
public async Task Payout_Needs_Two_Approvals_From_Different_People()
{
    var payout = await Client.AssertPostAsync<PayoutDto>("/payouts", new CreatePayout(Amount: 500m));

    await ClientAlice.AssertPostAsync($"/payouts/{payout.Id}/approvals");
    await ClientAlice.AssertPostAsync($"/payouts/{payout.Id}/approvals");   // same person again

    var state = await Client.AssertGetAsync<PayoutDto>($"/payouts/{payout.Id}");
    Assert.AreEqual(PayoutStatus.PendingApproval, state.Status);
}
```

Swap the backend, keep the test. It's the one thing that survives every rewrite.

And here Rattle opens a second door. **Tests check concrete scenarios. Formal verification can prove properties for all permissible inputs within a defined model.** What happens if we combine both worlds: executable tests for the scenarios we care about, proofs for the properties that must hold for every input?

## Mathematically correct. Functionally wrong.

Now the part that keeps me humble. Take the four-eyes principle. The requirement says:

> "A payout needs at least two approvals."

🤖 The agent implements it.
✅ All tests are green.
✅ All CodeRules pass.
✅ The mathematical proof checks out.

I click "Approve" twice. 💸 The money is gone. 😂

Where did it say that the two approvals have to come from **different people**?

We just proved, mathematically, that we correctly implemented the **wrong requirement**. A proof is always bound to the specification as written and to the assumptions underneath it. No language, Rattle included, can take that responsibility away from us.

```mermaid
flowchart LR
    A["Intent<br/>what we really want"] -->|human| B["Specification<br/>tests · contracts · rules"]
    B -->|agent| C["Implementation"]
    C --> D["Verification<br/>tests · CodeRules · proofs"]
    D -->|checks C against B| B
    D -.->|nobody checks B against A| A
```

Everything on the right of the specification can be automated. The dotted line, **checking the specification against the real intent**, can't. That's where humans stay in the loop, and it might be where we spend most of our time in the coming years.

## The less we implement, the better we must specify

An agent can generate thousands of lines in minutes. Can we verify at the same speed that this code does what the business needs?

And is it enough to let a second non-deterministic agent discuss whether the first non-deterministic agent got everything right? 😂

I'd put it like this:

> **The more non-deterministic our code generation becomes, the more deterministic our verification needs to be.**

That means moving a lot more knowledge into rules that can be checked mechanically: executable specifications, executable domain knowledge, executable standards. It also means we should write the requirement that nobody wrote down, the "different people" in the example above, as an explicit test before an agent can implement it incorrectly. It's the same lesson I took from [Stop writing instructions, start writing rules](/blog/2026-stop-writing-instructions-start-writing-rules/): freedom for the implementation, enforcement for the outcome.

## Open question: what if we no longer understand the syntax?

This is the part I can't answer yet, and I think it's the most important one.

A developer with 20+ years in a language carries a huge amount of **tacit knowledge**. They know the pitfalls: `DateTime` and time zones, floating-point rounding, string encodings, async deadlocks, the lazy `IEnumerable` that gets enumerated twice, the `null` that arrives from somewhere it "can't". Nobody wrote most of that down. It lives in review comments, in gut feelings ("this looks suspicious") and in old production incidents.

What happens to that knowledge if the language of the future is optimized for agents, compilers and provers, and not for us?

- **Code review changes.** If I can't read the implementation, I can't spot the suspicious line. I can only review what I *do* understand: the specification, the tests, the rules.
- **Debugging at 3 a.m. changes.** Somebody still has to find out why production behaves strangely. Without readable code, we depend on observability, traces and an agent that explains the system to us. And an explanation from a non-deterministic agent is not a proof either.
- **Pitfall knowledge has to move.** Each lesson that today lives in a senior's head becomes either a **CodeRule**, a **property in the specification** or a **test**. Lessons learned that stay unwritten are lost once nobody reads the code anymore.
- **Skills fade.** We don't read assembly today and nobody minds, because compilers are deterministic and widely trusted. The difference is that a compiler is a *tool with a spec*, while an agent is a *colleague with moods*. We'd need the same level of trust in the verification chain that we have in the compiler.
- **New pitfalls appear.** They just move up a level: ambiguous requirements, missing invariants (the "different people" again) and wrong assumptions about the model underneath. Even Rattle's proofs end at a formal x86 model whose match to real hardware is *tested, not proved*. Somebody has to know such boundaries exist.

I like the optimistic reading: **experience moves from language pitfalls to domain and specification pitfalls.** The 20-year veteran stops being the person who knows what `ConfigureAwait` does and becomes the person who asks, "wait, who says the second approval comes from someone else?"

But that's a skill we have to deliberately build, because we'd no longer get it for free as a side effect of writing code every day. Some questions I keep coming back to:

1. How do juniors build intuition if they never write or read the implementation?
2. Who is accountable when a verified-but-wrongly-specified system causes damage?
3. How do we keep a readable *view* of the system (for audits, incidents, onboarding) even when the source of truth isn't human-readable?
4. How do we test that our specification is complete, and not just that it's satisfied?

I don't have answers. I'd rather ask them early than discover them during an incident.

## What might come after Rattle?

What if we merged all of these concepts?

| | Ingredient | What it contributes |
|---|---|---|
| 📝 | Executable specifications | What the system must do |
| 🧠 | Executable domain knowledge | Why, and in which terms |
| 🧪 | Test-driven code generation | Concrete scenarios as the target |
| 🐕 | Executable engineering standards | How we build things here |
| 🧮 | Formal verification | Properties for all inputs |
| 🤖 | Agentic software development | The fast, tireless implementer |
| ⚙️ | Verified compilation | Trust down to machine code |

```mermaid
flowchart TD
    S["Human-readable specification<br/>tests, requirements, rules"] --> G["Agents generate<br/>the backend"]
    G --> C1["C#"]
    G --> C2["Go"]
    G --> C3["Rust"]
    G --> C4["Rattle"]
    G --> C5["AI-native<br/>language"]
    C1 --> V["Same tests, CodeRules<br/>and proofs for everyone"]
    C2 --> V
    C3 --> V
    C4 --> V
    C5 --> V
    V --> M["Measure<br/>cost, latency, memory, hosting"]
    M --> P["Pick the best fit<br/>for this use case"]
```

Here's the vision I like best. We write only **human-readable tests and requirements**. Agents generate the backend in C#, Go, Rust, Rattle or whatever AI-native language exists by then. The same tests, CodeRules and proofs run against every candidate, and then we **choose by use case**:

| Question | What decides |
|---|---|
| Is this a latency-critical hot path? | Rust or Rattle might win |
| Is it a classic CRUD service with a big team around it? | C# might be the cheapest to operate |
| Do we run on tiny containers or serverless? | Go's small footprint might fit best |
| Does it need proofs for every input? | A verified language |
| What does it cost per million requests? | Measure it, don't guess |

The choice stops being a religious war and becomes an **engineering measurement**: cost efficiency, hosting, startup time, memory, energy and operations. And since the tests talk HTTP, we could even change our mind next year and regenerate, without touching a single consumer.

Maybe a pull request discussion will be about three lines of specification while 50,000 lines are regenerated and verified in the background. Maybe the implementation becomes an **exchangeable build artifact**, as self-evident as machine code is to us today.

(The table is a daydream, not a benchmark. Every language here can do much more than one line suggests.)

## Pitfalls of this daydream

- **Rattle isn't production-ready.** It's a research preview, not maintained, with a trusted source-to-MIR step. Use it as a signal, not as a tool.
- **Proofs don't validate requirements.** See the payout example. A correct proof of a wrong spec is still wrong.
- **Specifications are code too.** They need review, tests and ownership, otherwise they rot like any other code.
- **Not everything is provable.** Performance, usability and "does this feel right" stay with humans and measurements.
- **Tacit knowledge doesn't transfer by itself.** Pitfalls that only live in experienced heads must be written down as rules, tests or properties before the code becomes unreadable to us.
- **Behavior tests remain the portable layer.** They are the part that survives a language change, so invest in them first.

## Summary

- Rattle combines Rust-like systems programming with formal contracts, proofs and a verified compiler backend, and it's explicitly motivated by AI-generated code. Today it's a research preview.
- If agents write most of the code, readability for humans becomes one optimization target among several.
- Proofs cover the implementation against the specification. **Architecture, conventions and team knowledge** still need executable rules like our CodeRules 🐕.
- Behavior-focused tests (TDD's old advice) survive a change of backend language, because we talk over HTTP, not over C#.
- Nobody automatically checks the specification against the real intent. **The less we implement ourselves, the better we have to specify.**
- If we can't read the syntax anymore, review, debugging and pitfall knowledge have to move into specifications, rules and observability. Experience shifts from language pitfalls to domain pitfalls.
- Maybe we don't need better agents for today's languages, but **better languages for a world full of agents**.

What does your programming language of the future look like? 🚀

## Sources and further reading

- Anthropic's Rattle repository: [github.com/anthropics/rattle](https://github.com/anthropics/rattle) (compiler, contracts, examples, status)
- AnTT, the dependent type theory and proof assistant used for Rattle's contracts (part of the same repository)
- The Rust Book, [Understanding Ownership](https://doc.rust-lang.org/book/ch04-00-understanding-ownership.html)

**Technical note:** Rattle is a research preview. The verified compiler backend begins at the MIR intermediate representation. The translation from source code into MIR is currently still a trusted assumption.
