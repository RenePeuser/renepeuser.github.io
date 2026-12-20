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

![A metallic snake eye reflecting a developer at his desk. Caption: Rattle by Anthropic. Who still has to read code?](/images/blog/rattle/who-still-has-to-read-code.png)

Picture the pull request of an AI agent:

> 🤖 "Implemented. I've attached the mathematical proof that my implementation satisfies the specification."

How great would that be? 🤯

That picture is what got me interested in **Rattle**, a research preview from Anthropic: a Rust-like language with formal contracts, mathematical correctness proofs and a verified compiler backend that carries those guarantees, under defined assumptions, down to machine code.

This post isn't a review of Rattle. It's about the question that Rattle quietly asks: *what if the next programming language isn't developed for us at all?* And what if the source code of tomorrow consists of tests, contracts and executable domain knowledge, while the implementation is just a build artifact?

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
- It has **known holes** (in both AnTT and Rattle), has not been security audited, targets x86-64 Linux only, and Anthropic explicitly advises against production use.
- The guarantees for the machine code hold **inside a defined x86-64 Linux model** with defined assumptions. That model's match to real hardware is tested, not proved.

So this is not something you adopt on Monday. What I find remarkable is the **motivation**, and Anthropic says it plainly in the README:

> "We believe formal verification of programs is a critical technology for enabling the correct and secure development of software when LLMs write most code."

In other words: if LLMs write most of our code, formal verification becomes a key technology. That's where the bigger discussion starts for me.

## Who is syntax for?

For decades we've argued about readable code, Clean Code, abstractions and which language is better.

C# vs. Java. Rust vs. C++. Tabs vs. spaces. 😂

Now imagine most production code is written by agents. Who do we optimize the syntax for then?

- for **humans**?
- for **AI agents**?
- for **compilers**?
- for **mathematical verification**?

And one more: **would we design a programming language today the same way we did 20 years ago, if we knew that 99% of the code would be written by machines?**

If the priorities shifted, the questions for a new language might look different:

- How easily can the correctness of an implementation be *proven*?
- How unambiguously can we express business requirements?
- How efficiently can AI agents generate and correct code?
- How many errors can be ruled out at *compile time*?
- How much engineering knowledge can be expressed directly in the language?

> Human readability of the implementation might become one optimization target among several, not the only one.

I'm not saying it will. I'm saying it's a fair question to ask out loud.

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

What sits today in wikis, Confluence pages, architecture decision records, coding guidelines and the heads of our most experienced developers could become increasingly **machine-checkable**. An agent wouldn't have to re-interpret our architecture decisions for every new task. It would learn immediately when its implementation violates one, with a concrete reason, the violated rule, the affected location and ideally a hint how to fix it. I described that feedback loop in [Stop writing instructions, start writing rules](/blog/2026-stop-writing-instructions-start-writing-rules/).

How much of today's engineering knowledge might eventually become part of the language, or at least of its toolchain?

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

As a consumer, I don't care how the backend is built. I care whether:

- my requests are processed correctly,
- my data stays consistent,
- my permissions are respected,
- the agreed error cases occur,
- and the answer arrives within the expected time.

Interestingly, I'm experimenting with an engine that generates backend code from written tests. The longer I work on it, the more this question grabs me:

> **What if our tests eventually become the actual source code?**

And here Rattle opens a second door. **Tests check concrete scenarios. Formal verification can prove properties for all permissible inputs within a defined model.** Take a simple transfer between two bank accounts. A classic test checks that a transfer of 100 euros debits one account by 100 and credits the other by 100. A formal property is much more general:

> For a successful internal transfer without fees, the sum of both balances before and after the transaction must be identical.

Regardless of whether we transfer one cent, 100 euros or a million. Tests check concrete scenarios, formal verification proves properties for all permissible inputs, and CodeRules check that the implementation follows our engineering standards. What happens if we combine these three worlds?

And what could possibly still go wrong? 😁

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

This also changes what Clean Code means. Maybe we'll need **more** readable, understandable and maintainable code than today, just on a different level of abstraction:

- readable requirements
- understandable contracts
- business-comprehensible tests
- explicit architecture decisions
- verifiable business rules
- clearly stated invariants

That could be the code we humans mainly write, read, discuss and review in the future.

> Maybe Clean Code moves from the implementation to the specification.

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

The choice stops being a religious war and becomes an **engineering measurement**: the fastest, the cheapest, the one with the lowest memory footprint, the one with the strongest correctness guarantees. Cost efficiency, hosting, startup time, energy and operations all become inputs. Maybe the choice of implementation language becomes an optimization decision inside our build pipeline. And since the tests talk HTTP, we could even change our mind next year and regenerate, without touching a single consumer.

Maybe a pull request discussion will be about three lines of specification while 50,000 lines are regenerated and verified in the background. Maybe the implementation becomes an **exchangeable build artifact**, as self-evident as machine code is to us today.

(The table is a daydream, not a benchmark. Every language here can do much more than one line suggests.)

Sounds pretty great, doesn't it? 😁

## It's 2 a.m. Production is down 🔥

![A tired developer in front of red production dashboards at 2 a.m., while five AI agents hover above him arguing. Caption: AI writes your code. Who fixes it at 2 a.m.?](/images/blog/rattle/who-fixes-it-at-2-am.png)

Now let me argue against my own vision.

The phone rings. A critical production system is down. Thousands of customers are affected, and every minute costs money. You open the repository.

50,000 lines of generated code, written in a language you may not even speak anymore. An AI agent generated and optimized it, and another AI agent reviewed it. All tests were green, all CodeRules passed, all defined properties were proven.

And production is still down. Who can answer *right now* what the problem is?

- 🤖 Agent 1 analyzes the logs.
- 🤖 Agent 2 checks the implementation.
- 🤖 Agent 3 questions the specification.
- 🤖 Agent 4 suspects an infrastructure problem.
- 🤖 Agent 5 disagrees with Agent 2.

Meanwhile the customer asks when the system will be back.

*"We're waiting for our AI agents to agree."* 😂

Seriously, is that the future we picture? Who understands the implementation well enough to write a hotfix themselves? Who can judge whether the agent's root-cause analysis is even correct? And what happens if the very AI service our whole development environment depends on is unavailable at that moment?

> Everyone loves AI-generated code. Until production goes down at 2 a.m.

### Time to market vs. mean time to recovery

We talk a lot about how fast we can build software with AI. But **how fast can we repair it?** What good is an implementation that's ten times faster if the root-cause analysis takes ten times longer? Maybe we're optimizing the wrong metric: *time to market* versus *mean time to recovery*.

Formal verification reaches its limits here too. A proof guarantees properties inside a defined model. What happens when reality differs from the model?

- an external service behaves differently than specified,
- a data migration leaves inconsistent states behind,
- an unknown race condition appears in the interplay of several systems,
- an infrastructure component hits its resource limit,
- a business assumption turns out to be wrong.

Even formally verified software eventually runs in a rather imperfect world.

### Maybe we need a new kind of debugging

If the implementation really becomes an exchangeable build artifact, our debugging has to change with it. What if we could debug at the level of the **specification**? What if a production failure showed us directly:

- which business invariant was violated,
- which assumption no longer holds at runtime,
- which contract was broken,
- which architecture decision is affected,
- which test case is missing from our specification,
- and which input data reproduces the failure?

Then maybe we wouldn't open 50,000 lines of generated code at all. We'd open **one violated business rule**, add a reproducible test case, fix the specification, and let the implementation be generated and verified again.

I find that at least as exciting as the code generation itself. A programming language of the future would also have to help us **understand, diagnose and repair** the systems it creates. Observability, explainability, debuggability and recoverability might become central design goals of a new generation of languages, as self-evident as type safety, performance and memory safety are today.

And until we get there, there's an uncomfortable question:

> If nobody understands the generated code anymore, do we still own our own software?

## Open question: what happens to experience if we can't read the code?

The 2 a.m. story leads to the part I can't answer yet, and I think it's the most important one.

A developer with 20+ years in a language carries a huge amount of **tacit knowledge**. They know the pitfalls: `DateTime` and time zones, floating-point rounding, string encodings, async deadlocks, the lazy `IEnumerable` that gets enumerated twice, the `null` that arrives from somewhere it "can't". Nobody wrote most of that down. It lives in review comments, in gut feelings ("this looks suspicious") and in old production incidents.

What happens to that knowledge if the language of the future is optimized for agents, compilers and provers, and not for us?

- **Code review changes.** If I can't read the implementation, I can't spot the suspicious line. I can only review what I *do* understand: the specification, the tests, the rules.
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

## Why should today's abstraction level be the last?

When did you last manually review the machine code of your application? When did you complain in a pull request that the compiler picked the wrong register? 😂

We already trust compilers to translate our implementations into executable machine code. For decades we've raised the level of abstraction, from machine code to assembler, to high-level languages, frameworks and declarative models.

> Why should our current abstraction level be the last one?

Maybe one day we'll trust a combination of code generation, executable specifications, deterministic rules and mathematical proofs so much that the generated implementation itself becomes exchangeable, as self-evidently as machine code is today. The 2 a.m. story is the price tag on that trust: a compiler is a tool with a specification, and an agent still isn't. Until the verification chain earns the same confidence, we should keep the ability to look inside.

Maybe we'll spend much less time writing implementations and much more time sharpening requirements, modeling business rules, proving properties and keeping our systems **controllable**. Maybe the ability to *specify* software will one day matter more than the ability to *implement* it.

And one last question: **how much control are we willing to give up in order to build software faster?**

## Pitfalls of this daydream

- **Rattle isn't production-ready.** It's a research preview, not maintained, with a trusted source-to-MIR step. Use it as a signal, not as a tool.
- **Proofs don't validate requirements.** See the payout example. A correct proof of a wrong spec is still wrong.
- **Specifications are code too.** They need review, tests and ownership, otherwise they rot like any other code.
- **Not everything is provable.** Performance, usability and "does this feel right" stay with humans and measurements.
- **Verified software still runs in an imperfect world.** Models differ from reality. Plan for observability and recovery, not only for proofs.
- **Tacit knowledge doesn't transfer by itself.** Pitfalls that only live in experienced heads must be written down as rules, tests or properties before the code becomes unreadable to us.
- **Behavior tests remain the portable layer.** They are the part that survives a language change, so invest in them first.

## Summary

- Rattle combines Rust-like systems programming with formal contracts, proofs and a verified compiler backend, and it's explicitly motivated by AI-generated code. Today it's a research preview.
- If agents write most of the code, readability for humans becomes one optimization target among several.
- Proofs cover the implementation against the specification. **Architecture, conventions and team knowledge** still need executable rules like our CodeRules 🐕.
- Behavior-focused tests (TDD's old advice) survive a change of backend language, because we talk over HTTP, not over C#.
- Nobody automatically checks the specification against the real intent. **The less we implement ourselves, the better we have to specify.**
- If we can't read the syntax anymore, review, debugging and pitfall knowledge have to move into specifications, rules and observability. Experience shifts from language pitfalls to domain pitfalls.
- Production at 2 a.m. is the counter-argument to the whole vision: time to market is not the only metric, *mean time to recovery* matters just as much. Observability, explainability, debuggability and recoverability should be design goals of any language for the AI era.
- Maybe Clean Code moves from the implementation to the specification.
- Maybe we don't need better agents for today's languages, but **better languages for a world full of agents**.

If you could design a programming language from scratch today, what would it look like? 🚀

## Sources and further reading

- Anthropic, Rattle research preview: [github.com/anthropics/rattle](https://github.com/anthropics/rattle) (status, limitations and the quote above)
- Rattle, language, compiler and contracts: [Rattle README](https://github.com/anthropics/rattle/blob/main/rattle/README.md) and [Guide](https://github.com/anthropics/rattle/blob/main/rattle/docs/GUIDE.md)
- AnTT, the type theory and proof assistant: [AnTT README](https://github.com/anthropics/rattle/blob/main/antt/README.md)
- A verified compiler example: [exprc](https://github.com/anthropics/rattle/blob/main/rattle/examples/exprc/README.md)
- The formal x86 model: [x86-model](https://github.com/anthropics/rattle/blob/main/x86-model/README.md)
- The Rust Book, [Understanding Ownership](https://doc.rust-lang.org/book/ch04-00-understanding-ownership.html)

**Technical note:** Rattle is a research preview. The verified compiler backend begins at the MIR intermediate representation. The translation from source code into MIR is currently still a trusted assumption, and the guarantees for machine code hold inside a defined x86-64 Linux model with documented assumptions.
