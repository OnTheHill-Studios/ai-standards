# AI Specs Pipeline

This folder is the single source of truth for all AI-driven development on any OTH package. It is designed to be **agent-agnostic**: any AI coding tool (Claude Code, Cursor, Roo Code, Copilot Workspace, etc.) can onboard from these files alone and pick up work mid-stream without needing prior session context.

## The Workflow

```
Spec-Writing AI (e.g. Claude via Cowork)     Implementing AI (e.g. Claude Code)
            │                                            │
            │  authors spec in ai-specs/specs/           │
            ├──────────────────────────────────────────►│
            │                                            │ reads spec + project rules
            │                                            │ generates C# + tests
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

**Before writing a single line of code:**

1. Read `ai-specs/index.md` — find the earliest spec with status `Ready`
2. Read that spec file in full
3. Read all files listed in the spec's `## Context` section
4. Read the project coding standards:
   - `.roo/rules-code/01-general.md` — C# naming, documentation, formatting, and test conventions
   - `.roo/rules-code/03-unity.md` — Unity/ECS rules, asset safety rules
   - `.roo/rules-code/05-ai-specs.md` — how to complete and close out a spec

> Note: The `.roo/rules-code/` files are the canonical coding standards for this project. They are named after Roo Code's convention but are plain markdown and apply to **all** implementing agents. If your tool has a different config format (e.g. `CLAUDE.md`, `.cursorrules`), those files point here.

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
