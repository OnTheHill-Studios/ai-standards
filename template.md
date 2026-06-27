# Spec [NNN] — [Title]

**Status:** `Draft`
**Spec Author:** [AI name, e.g. Claude via Cowork]
**Date Authored:** [YYYY-MM-DD]
**Implementing AI:** [AI name, e.g. Roo Code]
**Depends On:** [spec numbers, or "None"]

---

## Context

> What already exists that this spec builds on. Reference exact file paths relative to the package root. The implementing AI should read these files before writing any code.

- **Reads from:** (list components/files this system reads)
- **Writes to:** (list components/files this system modifies)
- **Existing stubs:** (list any existing placeholder files to be replaced)

---

## Objective

> One or two sentences. What does this unit of work produce and why does it exist?

---

## Data Contract

### Inputs

| Component | Fields Used | Access |
|-----------|-------------|--------|
| `ExampleComponent` | `FieldA`, `FieldB` | Read-only |

### Outputs

| Component | Fields Modified | Notes |
|-----------|----------------|-------|
| `ExampleComponent` | `FieldC` | Clamped to [0, 1] |

### New Types Required

List any new structs, enums, or components that must be created before this spec can be implemented.

---

## Algorithm

> Describe the logic precisely. Use LaTeX for all formulas (required per `.roo/rules-code/01-general.md`).

### Step 1 — [Name]

[Description]

$$\text{formula} = \frac{a}{b}$$

### Step 2 — [Name]

[Description]

### Constants

| Constant | Value | Unit | Rationale |
|----------|-------|------|-----------|
| `EXAMPLE_CONSTANT` | `10.0f` | units/second | [why this value] |

---

## Implementation Requirements

Files the implementing AI must create or modify. All paths relative to the package root.

### Create

- `Runtime/Scripts/Systems/ExampleSystem.cs`
  - Namespace: `[PackageNamespace].Systems`
  - Extends: `SystemBase`
  - Update group: `[UpdateInGroup(typeof(SimulationSystemGroup))]`
  - All public members must have XML doc comments (see `.roo/rules-code/01-general.md`)
  - Allman brace style, 4-space indentation

- `Tests/EditMode/ExampleSystemTests.cs`
  - Namespace: `[PackageNamespace].Tests`
  - See test requirements below

### Modify

- [path] — describe what changes

---

## Test Requirements

Per `.roo/rules-code/03-unity.md`: for every new ECS system, write exactly **1 happy path**, **2 boundary/limit**, and **1 negative/toxicity** test. Use the naming convention `MethodName_StateUnderTest_ExpectedBehavior`.

### Happy Path

- **`OnUpdate_[condition]_[expected]`** — [describe the normal-operation scenario]

### Boundary / Limit Tests

- **`OnUpdate_[zero-condition]_[expected]`** — [test the zero/minimum bound]
- **`OnUpdate_[max-condition]_[expected]`** — [test the maximum bound]

### Negative / Toxicity Test

- **`OnUpdate_[invalid-condition]_[expected]`** — [test bad/extreme input that should not crash or produce NaN]

---

## Acceptance Criteria

The spec is complete when all of the following are true:

- [ ] [Concrete, binary criterion 1]
- [ ] [Concrete, binary criterion 2]
- [ ] All 4 required tests pass
- [ ] No XML doc comment violations (all public members documented)
- [ ] No `snake_case` identifiers

---

## Post-Implementation Notes

> **This section is filled in by the implementing AI after the work is done.**

**Date Implemented:** [YYYY-MM-DD]
**Implementing AI:** [AI name + model]

### What Was Built

[Brief description of what was created]

### Deviations from Spec

[List any places where the implementation differed from the spec and why. "None" if exact.]

### Issues Encountered

[Anything that blocked or surprised the implementing AI]

### Suggested Follow-Up Specs

[Any new work discovered during implementation that should become a future spec]
