# Agent Handoff Protocol

This document defines how a new implementing AI takes over from a prior one. Follow it any time you switch agents, upgrade a model, or restart a stalled session.

The project-specific agent log is in `ai-specs/HANDOFF.md` in the project repo.

---

## Why This Exists

AI agents do not share memory between sessions or tools. A fresh agent joining this project has no context about decisions made, problems encountered, or work-in-progress state. The handoff protocol ensures the incoming agent can reconstruct that context entirely from the repository — no chat logs, no human explanation required.

---

## Step 1 — Incoming Agent: Establish Project Context

Read these files **in order** before touching anything:

1. **`package.json`** — package identity, version, Unity requirement
2. **`CLAUDE.md`** — project overview and architecture notes
3. **`ai-specs/standards/README.md`** — the development pipeline
4. **`ai-specs/index.md`** — full spec manifest with statuses
5. **`ai-specs/HANDOFF.md`** — agent log for this project (prior agent notes)

This takes less than five minutes and gives you the full project model.

---

## Step 2 — Incoming Agent: Audit Existing Code

For every spec marked `Implemented` in `index.md`, verify the output files actually exist:

```
for each spec with status "Implemented":
  - confirm all files listed in the spec's output column exist on disk
  - scan Post-Implementation Notes for "Deviations from Spec" and "Suggested Follow-Up Specs"
  - note any deviations — they affect downstream specs
```

If a spec is marked `Implemented` but output files are missing, set its status back to `Ready` and treat it as unimplemented.

---

## Step 3 — Incoming Agent: Identify Current Work

From `index.md`:

- Find specs with status `In Progress` — these were started by the prior agent. Read their spec files. Check if any output files were partially created. Decide whether to continue or restart from `Ready`.
- Find the earliest spec with status `Ready` — this is your first task.

---

## Step 4 — Incoming Agent: Review Prior Agent's Notes

For every `Implemented` spec, read the `## Post-Implementation Notes` section. Pay attention to:

- **Deviations from Spec** — if a prior agent changed an algorithm, the downstream specs may need adjustment
- **Suggested Follow-Up Specs** — these may have been queued as future work that affects your current spec
- **Issues Encountered** — known pitfalls in the codebase

---

## Step 5 — Outgoing Agent: Before Handing Off

If you are the agent being replaced (or wrapping a session), do the following before stopping:

1. **Commit all completed work** — every file you created or modified
2. **Fill in Post-Implementation Notes** on any spec you finished
3. **Update `index.md`** — set any completed specs to `Implemented`, any paused specs back to `Ready`
4. **If mid-spec**, document the partial state in the spec's Post-Implementation Notes:
   ```
   ### Partial Implementation (Session Ended)
   Files created so far: [list]
   Files not yet created: [list]
   Next action: [describe exactly what to do next]
   ```
5. **Add a row to `ai-specs/HANDOFF.md`** in the project repo recording what you did
6. **Do not leave a spec in `In Progress` status** unless the notes describe exactly where it stopped

---

## Handoff Checklist

Use this before switching agents:

**Outgoing agent:**
- [ ] All finished specs have status `Implemented` in `index.md`
- [ ] All finished specs have `## Post-Implementation Notes` filled in
- [ ] Any in-progress spec has partial notes with a clear "Next action"
- [ ] All changes committed to git
- [ ] No spec left in `In Progress` without documentation of its partial state
- [ ] Row added to `ai-specs/HANDOFF.md` agent log

**Incoming agent:**
- [ ] Read Steps 1–5 above before writing any code
- [ ] Audited all `Implemented` specs for missing files
- [ ] Identified current task (first `Ready` spec)
- [ ] Read all files listed in that spec's `## Context` section
- [ ] Read `.roo/rules-code/01-general.md` and `.roo/rules-code/03-unity.md`
