# Spec Workflow

How to find, implement, and close out a spec. This applies to all implementing agents.

---

## Before Writing Any Code

1. Read `ai-specs/standards/README.md` to understand the pipeline
2. Open `ai-specs/index.md` — find the earliest spec with status `Ready`
3. Read that spec file in full (every section)
4. Read all files listed in the spec's `## Context > Reads from` section
5. Read `ai-specs/rules/coding-standards.md` and `ai-specs/rules/unity-standards.md`

If joining mid-project or after an agent switch, follow `ai-specs/standards/HANDOFF.md` (protocol) and `ai-specs/HANDOFF.md` (agent log) first.

---

## During Implementation

- Create only the files listed in the spec's `## Implementation Requirements` section
- Match namespaces exactly as specified
- If a spec says to modify an existing file, read it fully before editing
- Do not implement features not described in the spec — record missing work in `Suggested Follow-Up Specs` instead

---

## After Implementation

1. Fill in `## Post-Implementation Notes` in the spec file:
   - Date implemented
   - Implementing AI name and model
   - What was built (brief paragraph)
   - Deviations from the spec and the reason for each (or "None")
   - Issues encountered
   - Suggested follow-up specs (especially for any proxy fields or noted simplifications)
2. Update `ai-specs/index.md` — change the spec's status from `Ready` → `Implemented`
3. Do not alter any other section of the spec file

---

## Definition of Done

A spec is `Implemented` when:

- All files listed in `## Implementation Requirements` exist on disk
- All items in `## Acceptance Criteria` are checked off
- All required tests pass (run them if the environment supports it; note if they could not be run)
- `## Post-Implementation Notes` is filled in
- `ai-specs/index.md` status is updated
