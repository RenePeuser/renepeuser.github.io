---
title: "You ship a NuGet package. Why not ship the agent skill with it?"
date: 2026-12-09
draft: true
authors: rene
tags: [dotnet, nuget, ai, claude-code, testing]
excerpt: "Many SDK authors already ship Roslyn analyzers and CodeRules through NuGet. The same package can carry the instructions a coding agent needs before it writes its first test. Here’s how I do it for my ASP.NET Core test SDK."
---

:::note[Series]
Part of the series [*AspNetCore.Simple.MsTest.Sdk*](/series/aspnetcore-simple-mstest-sdk/).
:::

Many of us already ship more than a DLL in a NuGet package. We include Roslyn analyzers so a developer gets a warning right in the editor. We publish CodeRules so a team can check our conventions on every pull request. **What do we ship for the coding agent that writes the first draft of that pull request?**

An agent skill could travel in that very same package. To decide what belongs in it, start with a review comment you’ve written more than once. Here’s mine.

> Where does this send the request?

With my ASP.NET Core test SDK, a test can configure the request, specify the expected response, compile, and go green. Delete the final `await … .ExecuteAsync()` and you can get that same green checkmark with the API offline. The endpoint never ran.

**So why is the coding agent using your package still learning how it works from the test in the next folder?**

Sometimes the trail leads well beyond the next folder. Ask an agent to add a response snapshot and watch what happens when the neighboring tests only show how to *compare* one. The agent starts pulling SDK source through Source Link. If it can’t get the source, it may open the package DLL in a decompiler and trace the code that writes the file. All that digging to answer a question I could have answered in one line.

**Run the test once with `writeResponse: true`, review the generated JSON, then remove the flag.** Ship that line with the SDK and the agent can go straight from the task to the first test run. The next team on the same package version gets to skip the same investigation.

An *existing* snapshot mismatch calls for a different decision. A check can tell you exactly which JSON property changed. The interesting review question comes *after* that finding. Did we intend to change the public contract? An agent asked to “fix the failing test” can update the expected JSON and produce a beautifully green build. The instruction I want it to have at that moment is the one I’d give a teammate: “Show me what changed in the response before you touch the snapshot.”

That sentence fits in a Markdown file. The file fits in the package I’m already shipping. And the team pinned to last month’s SDK gets last month’s instructions. That’s what I built for `AspNetCore.Simple.MsTest.Sdk`.

## What goes in the package?

A [Claude Code skill](https://code.claude.com/docs/en/skills) is a directory containing a `SKILL.md`. Its description helps Claude decide when to load the instructions. Here's a shortened version of mine.

```markdown
---
name: aspnetcore-simple-mstest-sdk
description: Use when writing, reviewing or debugging ASP.NET Core API snapshot
  tests in projects that reference AspNetCore.Simple.MsTest.Sdk.
---

1. End the fluent request chain with an awaited ExecuteAsync() call.
2. To create a response snapshot, run the test with writeResponse: true.
   Inspect the generated file in the diff, then remove the flag.
3. When an existing snapshot fails, identify what changed in the response.
   Update the expected JSON only after confirming the new behavior is intended.
4. Configure volatile values to be ignored during comparison.
```

Creating a snapshot and investigating a mismatch both involve the same JSON file. They call for different decisions. That's why I spend space on them in the skill. The list of assertion methods, settings and failure types can live in an adjacent `REFERENCE.md` for tasks that need it.

### What the agent sees

Imagine handing Claude Code one sentence: “Fix the failing orders API test.” The project already references the SDK. Here’s where the instructions enter that conversation.

```mermaid
flowchart TD
    P["SDK package contains the skill"] -->|Project build| S["SKILL.md in the consumer repository"]
    S --> D["Claude can discover the skill description"]
    T["Task: fix the failing API snapshot test"] --> M{"Does the description match the task?"}
    D --> M
    M -->|Yes| R["Load the SDK instructions"]
    M -->|No| N["Continue without this skill"]
    R --> I["Inspect the response diff"]
    I --> Q{"Was the contract change intended?"}
    Q -->|Confirmed| U["Review and update the snapshot"]
    Q -->|Unclear| A["Keep the snapshot and ask about intent"]
    Q -->|Regression| F["Investigate the endpoint"]
```

With those instructions, the agent has a much better first question available: “The expected response includes an order ID. The actual response omits it. Was that intentional?” That’s an example of the behavior the skill asks for. The package supplies the context. The team still owns the contract.

Keeping the skill in the SDK repository lets me use it while developing the library. Putting it in the package solves a different problem. A team still on version X gets the instructions I released with X, even after the README on `main` moves on. I still have to update the instructions when I change the API. I can now review both changes in one pull request.

## From the SDK repository to the first consumer build

There are three copies of the skill and one place to edit it.

| Location | How it gets there |
|---|---|
| SDK repository · `.claude/skills/<name>/` | I author and use the skill here. |
| NuGet package · `claude-skills/<name>/` | The SDK’s pack targets include the skill and the MSBuild targets that deliver it. |
| Consumer repository · `.claude/skills/<name>/` | A build of a project importing those targets copies the skill from the restored package. |

On the **package side**, I register the folder in the project file.

```xml
<ItemGroup>
  <ClaudeSkill Include="aspnetcore-simple-mstest-sdk" />
</ItemGroup>
```

`ClaudeSkill` is an item understood by **my pack targets**. If you're adding this to your own package, that XML line needs build logic behind it. In my SDK, `dotnet pack` includes the skill files and supplies `build/<PackageId>.targets` and `buildTransitive/<PackageId>.targets`. The imported targets do the copying on the consumer's build.

On the **consumer side**, the build needs a destination. I set it once in the repository’s root `Directory.Build.props`, so building a single test project works too.

```xml
<Project>
  <PropertyGroup>
    <ClaudeSkillsRoot>$(MSBuildThisFileDirectory)</ClaudeSkillsRoot>
  </PropertyGroup>
</Project>
```

Build a test project that references the SDK. You should now find `.claude/skills/aspnetcore-simple-mstest-sdk/SKILL.md` at the repository root. After a package upgrade, the next build refreshes that directory and removes files the new version dropped. I reserve the prefix for package-owned folders and ignore those copies in Git.

```gitignore
# Materialized from AspNetCore.Simple.* packages during build
.claude/skills/aspnetcore-simple-*/
```

## What the first real build caught

I packed a prerelease into a local feed and opened a separate Git worktree of a large consumer solution. In that checkout I pointed NuGet at the feed for this package, bumped its version in `Directory.Packages.props`, and built one test project. The acceptance check was simple enough to do byte for byte. Did the files under the consumer’s `.claude/skills/` match the source?

Two details made the exercise worth doing.

**A successful restore can still give you yesterday’s experiment.** Repacking the same prerelease version left NuGet using its cached copy. That copy predated the skill. When iterating, give each pack a fresh prerelease version, or remove that specific package/version from the global packages cache before restoring again.

**Fourteen files needed a fix I hadn't been testing for.** The new SDK version also imported a namespace for consumers. Existing `using` directives became redundant, and this solution treated `IDE0005` as an error. Running `dotnet format style --diagnostics IDE0005` fixed the 14 affected files. The project then built with the style check enabled.

One test still failed. I opened a second worktree on unchanged `main` and ran it with the old package. Same failure. That comparison gave me a baseline for the release, and the file comparison confirmed the skill arrived intact.

:::note[What the experiment established]
I verified delivery through a real consumer build. Whether Claude writes better tests with the skill is a separate experiment. I'd start by giving it the same snapshot mismatch with and without the skill, then checking whether it investigates the changed response before touching the expectation.
:::

## A few decisions that keep this maintainable

| Decision | Why I made it |
|---|---|
| Use one flat folder per skill. | Claude can discover `.claude/skills/<name>/SKILL.md`. I keep the folder name and frontmatter name identical. |
| Validate the package layout during pack. | A missing `SKILL.md`, an invalid prefix or a conflicting hand-written `build/<PackageId>.targets` should fail in the SDK repository, while the author can fix it. |
| Keep reference files inside the skill folder. | A link to `src/…` in my checkout leads nowhere in the consumer's repository. |
| Reserve `aspnetcore-simple-*` for generated skills. | An update can replace or remove files under the package-owned skill path. Teams keep their own skills under a different name. |
| Leave skills in place on `dotnet clean`. | A running Claude session can keep using them. After removing the package, delete its specific skill directory manually. |

A consumer doesn't need to maintain an `INDEX.md` for discovery. If you have a human-readable index, one sentence about the first build is enough. On a fresh checkout, the generated folders appear after that build. If the folder is still missing, check the build message and whether the project picked up `ClaudeSkillsRoot`.

## What would you ship with your next release?

Open the last three pull requests that used your SDK. Find one comment you remember writing twice. If it says “always call this method,” you may already have the beginnings of an analyzer. If it says “when this check fails, here’s what to look at before you fix it,” try putting those words in a skill. The same incident can give you both.

For my SDK, I’d start with a single question: *Did the response change on purpose?* Six words, available to the agent before it edits the very file that would tell us.

Which six words are still sitting in your pull request history?
