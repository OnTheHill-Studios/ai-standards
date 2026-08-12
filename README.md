# AI Specs Pipeline

This folder is the single source of truth for all AI-driven development on any OTH package. It is designed to be **agent-agnostic**: any AI coding tool (Claude Code, Cursor, Roo Code, Copilot Workspace, etc.) can onboard from these files alone and pick up work mid-stream without needing prior session context.

## The Workflow

```
Spec-Writing AI (e.g. Claude via Cowork)     Implementing AI (e.g. Claude Code)
            │                                            │
            │  authors spec in ai-specs/specs/           │
            ├──────────────────────────────────────────►│
            │                                            │ reads spec + project rules
            │                                            │ generates C#/Java + tests
            │                                            │ fills Post-Implementation Notes
            │                                            │ updates index.md status
            │◄──────────────────────────────────────────┤
            │                                            │
```

The spec files are committed to git alongside the code. The git history is the living record of how this project evolved and which AI authored each piece.

## Folder Structure (per project)

```
ai-specs/
  standards/        ← this submodule (ai-standards)
    README.md       ← this file; pipeline description
    HANDOFF.md      ← agent handoff protocol
    template.md     ← copy this to author a new spec
    ABOUT.md        ← describes this submodule
    rules/          ← canonical coding and workflow standards
  index.md          ← project-specific: all specs, statuses, output files
  HANDOFF.md        ← project-specific: agent log for this repo
  REPO-STRUCTURE.md ← project-specific: submodule and repo map
  specs/            ← project-specific: implementation specs
    001-*.md
    002-*.md
    ...
```

## For Any Implementing AI — Start Here

**Before writing a single line of code, read the stack-agnostic files, then the table for whichever stack this project is built on.**

### Stack-Agnostic (read regardless of project type)

| File | What It Covers |
|------|----------------|
| `ai-specs/standards/rules/brand-standards.md` | OTH color palette — read before writing any UI or visual output |
| `ai-specs/standards/rules/excluded-paths.md` | Directories that must never be touched |
| `ai-specs/standards/rules/spec-workflow.md` | How to find, implement, and close out a spec |
| `ai-specs/standards/rules/faq-standards.md` | When and how to capture a recurring point of confusion as an FAQ entry |

### Unity / C# Projects

| File | What It Covers |
|------|----------------|
| `ai-specs/standards/rules/coding-standards.md` | C# naming, XML docs, formatting, test patterns |
| `ai-specs/standards/rules/unity-standards.md` | General Unity rules, asset safety, brand colors, samples, testing |
| `ai-specs/standards/rules/unity-package-standards.md` | UPM package layout, naming/namespace conventions, assembly separation, system groups, dependency pinning, semver |
| `ai-specs/standards/rules/unity-ecs-standards.md` | Unity ECS conventions: ISystem, IJobEntity, singletons, parallelization |
| `ai-specs/standards/rules/unity-ecs-testing-standards.md` | ECS test setup: `com.othstudios.ecs.testing` dependency scoping, fixture inheritance, `TGroup` matching |
| `ai-specs/standards/rules/unity-ui-toolkit-standards.md` | UI Toolkit (USS/UXML) styling rules |
| `ai-specs/standards/rules/shader-standards.md` | HLSL and `.shader` comment/documentation conventions |

### Java / Fabric (Minecraft Mod) Projects

| File | What It Covers |
|------|----------------|
| `ai-specs/standards/rules/java-coding-standards.md` | Java naming, Javadoc, formatting, performance, JUnit test patterns |
| `ai-specs/standards/rules/fabric-mod-standards.md` | Gradle/Loom project layout, package naming, entrypoints, registries, Mixins, datagen, networking, commands, resource safety, versioning |
| `ai-specs/standards/rules/minecraft-gui-standards.md` | Custom `Screen`/`ClickableWidget` UI conventions — layout, localization, tooltips/narration, scaling, performance |
| `ai-specs/standards/rules/minecraft-config-standards.md` | Config GUI is mandatory, GUI reachable via client command + Mod Menu soft dependency, which settings need a command/RCON path, and keeping GUI/CLI/JSON config surfaces in parity |

Then:

1. Read `ai-specs/index.md` — find the earliest spec with status `Ready`
2. Read that spec file in full
3. Read all files listed in the spec's `## Context` section

**After implementing:**

1. Fill in `## Post-Implementation Notes` in the spec file
2. Update `ai-specs/index.md` — change status to `Implemented`
3. Do not modify any other section of the spec

## Spec Status Values

| Status | Meaning |
|--------|---------|
| `Draft` | Spec author is still writing |
| `Ready` | Spec is complete; any implementing agent can pick it up |
| `In Progress` | An agent is currently implementing it |
| `Implemented` | Code written; Post-Implementation Notes filled in |
| `Verified` | Human-reviewed and accepted |

## For the Spec-Writing AI

- One spec per logical unit of work
- Number sequentially — the number reflects execution and dependency order
- Make specs self-contained: the implementing AI should not need to read the git history or chat logs
- Always include LaTeX formulas for simulation math (required by `.roo/rules-code/01-general.md`)
- Acceptance criteria must be binary (pass/fail), not subjective
- Do not name a specific implementing agent in the spec — use `[Unassigned]` until assigned

## Switching Agents

See `ai-specs/standards/HANDOFF.md` for the protocol when replacing or rotating the implementing AI.
