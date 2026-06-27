# ai-specs/standards

This directory holds the canonical, agent-agnostic development standards that apply to this project. Rules files live in `rules/`.

---

## Intended Repository Structure

This directory is designed to eventually become a git submodule pointing to an `ai-standards` GitHub repository maintained by OnTheHill Studios. That repo will be the single source of truth for development standards shared across all OTH projects.

When the submodule is set up:
```
git submodule add git@github.com:OnTheHill-Studios/ai-standards.git ai-specs/standards
```

Until then, the rule files in `rules/` are maintained directly in this project and should be manually synced with any other projects sharing the same standards.

---

## Contents

| File | Purpose |
|------|---------|
| `README.md` | AI pipeline description; implementing agent start-here guide |
| `HANDOFF.md` | Agent handoff protocol (Steps 1–5 + checklist) |
| `template.md` | Spec template — copy this to author a new spec |
| `rules/coding-standards.md` | C# naming, XML docs, formatting, AAA test patterns |
| `rules/unity-standards.md` | Unity/ECS conventions, asset safety, test coverage |
| `rules/excluded-paths.md` | Directories that must never be touched by any agent |
| `rules/spec-workflow.md` | How to find, implement, and close out a spec |

---

## Agent Pointers

Each agent config in this project points here instead of maintaining its own copy of rules:

- `CLAUDE.md` — Claude Code's onboarding file; reads `ai-specs/standards/rules/`
- `.roo/rules-code/` — Roo Code wrappers; each file references `ai-specs/standards/rules/`

If you are adding a new agent, add a thin wrapper in its config folder that reads the appropriate files from `ai-specs/standards/rules/`.
