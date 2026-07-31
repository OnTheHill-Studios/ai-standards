# FAQ Standards

When a conversation — human-to-agent or agent-to-agent — surfaces a genuine point of confusion, that clarification is durable knowledge and should be captured as an FAQ entry rather than left to be re-derived (or re-asked) next time. This file defines when to capture one, where it lives, and how it's written. Applies to all agents, regardless of which project or which AI is involved.

---

## When to Capture an FAQ Entry

Capture an entry when a question meets **both** of these:

- **It was a genuine point of confusion** — the answer wasn't obvious from the existing docs, or the existing docs said something a reasonable reader would misread.
- **It will recur** — someone else (human or agent) is likely to hit the same question later, not just a one-off detail specific to the moment.

Do not capture:

- Questions answered by simply pointing to an existing rule/spec/doc — fix or clarify that source instead of duplicating it in the FAQ.
- One-off implementation details that only matter to the task at hand.

When in doubt, capture it — a redundant entry costs little; a missing one costs everyone who hits the same wall later.

---

## Where FAQ Entries Live

FAQ entries go wherever the project in question already stores its documentation — do not invent a new location.

| Project type | Location |
|---|---|
| Unity package | `Documentation/FAQ.md`, alongside `Documentation/index.md`. Follows the same `Documentation/` → `Documentation~/` tilde-on-publish convention as the rest of the folder (see `unity-package-standards.md`) — commit it tilde-free. |
| Any other project with a `docs/` or `Documentation/` folder | `docs/FAQ.md` or `Documentation/FAQ.md`, matching whichever the project already uses. |
| Project with no dedicated docs folder | An `## FAQ` section at the bottom of the project's root `README.md`. |

If a project has no documentation location at all yet, that's a signal to raise it rather than silently deciding where docs should live.

---

## Format

Each entry is a Q/A pair:

```markdown
### Q: <the question, in the words it was actually asked or confused as>

<A concise, direct answer. 1-3 sentences.>
```

- **Question** — write it the way it was actually asked or misunderstood, not a leading or idealized version. Future readers are searching for their own confusion, not the "correct" framing of it.
- **Answer** — concise and direct. No hedging, no marketing language, no restating the question. If the real answer is "it depends," say what it depends on and stop there.
- **Don't duplicate canonical docs.** If a full rule already exists elsewhere (a rules file, a spec, code comments), the answer should point to it rather than re-explain it — e.g. "See `coding-standards.md` — acronyms are prohibited in identifiers." The linked doc is the source of truth; the FAQ entry exists to close the specific confusion, not to fork the rule.
- **Group by topic** once the file has enough entries that a flat list is hard to scan — add `##` topic headers above clusters of related `### Q:` entries.
- **Append, don't reorder or rewrite** existing entries when adding a new one — treat prior entries as settled record. If an existing entry has gone stale or wrong, correct that entry in place rather than adding a contradicting one below it.

### Example

```markdown
### Q: Why does `ComputeEfficiency` return 0 when sunlightHours equals idealHours exactly?

It doesn't — this was a test using `Is.EqualTo` without `.Within(...)` on a float
comparison, so it failed on floating-point rounding, not on the actual logic.
See `coding-standards.md` — float comparisons must use
`Assert.That(actual, Is.EqualTo(expected).Within(0.001f))`.
```

---

## Who Adds Entries

Any agent — spec-writing or implementing — that notices a recurring point of confusion during a conversation should add the entry as part of that unit of work, not defer it to a follow-up. If the project uses the spec pipeline (see `spec-workflow.md`), an FAQ addition is not itself spec-worthy — just add it directly to the relevant `Documentation/FAQ.md` or `README.md` section.
