# ai-specs/standards

This directory holds the canonical, agent-agnostic development standards that apply to this project. Rules files live in `rules/`.

---

## Repository Structure

This directory is a git submodule pointing to the `ai-standards` GitHub repository maintained by OnTheHill Studios, the single source of truth for development standards shared across all OTH projects.

```
git submodule add git@github.com:OnTheHill-Studios/ai-standards.git ai-specs/standards
```

---

## Contents

| File | Purpose |
|------|---------|
| `README.md` | AI pipeline description; implementing agent start-here guide |
| `HANDOFF.md` | Agent handoff protocol (Steps 1–5 + checklist) |
| `template.md` | Spec template — copy this to author a new spec |
| `rules/brand-standards.md` | OTH color palette — stack-agnostic |
| `rules/excluded-paths.md` | Directories that must never be touched by any agent |
| `rules/spec-workflow.md` | How to find, implement, and close out a spec |
| `rules/faq-standards.md` | When and how to capture a recurring point of confusion as an FAQ entry |
| **Unity / C#** | |
| `rules/coding-standards.md` | C# naming, XML docs, formatting, AAA test patterns |
| `rules/unity-standards.md` | General Unity rules, asset safety, samples, test coverage |
| `rules/unity-package-standards.md` | UPM package layout, namespaces, assembly separation, semver |
| `rules/unity-ecs-standards.md` | Unity ECS conventions: ISystem, IJobEntity, singletons, parallelization |
| `rules/unity-ecs-testing-standards.md` | ECS test fixture and dependency-scoping rules |
| `rules/unity-ui-toolkit-standards.md` | UI Toolkit (USS/UXML) styling rules |
| `rules/shader-standards.md` | HLSL and `.shader` comment/documentation conventions |
| **Java / Fabric (Minecraft mods)** | |
| `rules/java-coding-standards.md` | Java naming, Javadoc, formatting, performance, JUnit test patterns |
| `rules/fabric-mod-standards.md` | Gradle/Loom project layout, entrypoints, registries, Mixins, datagen, networking, commands, versioning |
| `rules/minecraft-gui-standards.md` | Custom `Screen`/`ClickableWidget` UI conventions |

---

## Agent Pointers

Each agent config in this project points here instead of maintaining its own copy of rules:

- `CLAUDE.md` — Claude Code's onboarding file; reads `ai-specs/standards/rules/`
- `.roo/rules-code/` — Roo Code wrappers; each file references `ai-specs/standards/rules/`

If you are adding a new agent, add a thin wrapper in its config folder that reads the appropriate files from `ai-specs/standards/rules/`.
