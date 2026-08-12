# Unity Package Standards

These standards apply to all OTH Unity Packages (UPM) that are stored in GitHub repos and consumed through the CI/CD pipeline. For general Unity rules see `unity-standards.md`; for ECS code conventions see `unity-ecs-standards.md`.

---

## Canonical Package Layout

Every package follows this structure. The layout satisfies both Unity's UPM conventions (which the Package Manager and CI/CD depend on) and ECS separation of concerns.

A **single-feature package** (the common case) looks like this:

```
com.othstudios.<featurename>/
├── package.json
├── CHANGELOG.md
├── README.md
├── LICENSE.md
├── Runtime/
│   ├── OnTheHill.<FeatureName>.Runtime.asmdef
│   └── Scripts/
│       ├── Components/          ← IComponentData structs (public API surface)
│       │   └── Buffers/         ← IBufferElementData, if any
│       ├── Systems/
│       │   ├── <FeatureName>SystemGroup.cs
│       │   ├── Simulation/
│       │   └── Presentation/
│       ├── Jobs/                ← IJobEntity / IJob structs
│       ├── Aspects/
│       └── Utilities/
├── Authoring/
│   ├── OnTheHill.<FeatureName>.Authoring.asmdef
│   └── Scripts/                 ← MonoBehaviour + Baker pairs
├── Editor/
│   ├── OnTheHill.<FeatureName>.Editor.asmdef
│   └── Scripts/
├── Tests/
│   ├── EditMode/
│   │   └── OnTheHill.<FeatureName>.Tests.EditMode.asmdef
│   └── PlayMode/
│       └── OnTheHill.<FeatureName>.Tests.PlayMode.asmdef
├── Samples/                     ← CI renames to Samples~/ on publish (see unity-standards.md)
│   └── <FeatureName>/
└── Documentation/                ← CI renames to Documentation~/ on publish (see unity-standards.md)
    └── index.md
```

A **multi-sub-feature package** (see "Sub-Feature Folders" below) nests a `<SubFeature>/` layer under `Runtime/Scripts/` and `Authoring/Scripts/`, with the type folders inside it instead of at the top level:

```
com.othstudios.ecs.nature.plants/
├── Runtime/
│   ├── OnTheHill.ECS.Nature.Plants.Runtime.asmdef
│   └── Scripts/
│       ├── Components/          ← components shared by 2+ sub-features (public API surface)
│       ├── Push/                ← sub-feature folder
│       │   ├── Components/      ← components used only by Push
│       │   ├── Systems/
│       │   │   └── PushSystemGroup.cs
│       │   ├── Jobs/
│       │   └── Utilities/
│       └── Growth/               ← another sub-feature folder, same shape
│           ├── Components/
│           ├── Systems/
│           └── Jobs/
├── Authoring/
│   ├── OnTheHill.ECS.Nature.Plants.Authoring.asmdef
│   └── Scripts/
│       ├── Push/
│       └── Growth/
└── ...(Editor/, Tests/, Samples/, Documentation/ unchanged)
```

**Naming conventions** — one root token per layer, no alternatives:

| Layer | Pattern | Example |
|-------|---------|---------|
| Package ID / repo name | `com.othstudios.<featurename>` | `com.othstudios.ecs.utilities` |
| Assembly/asmdef | `OnTheHill.<FeatureName>.<Suffix>` | `OnTheHill.ECS.Utilities.Runtime` |
| Namespace | `OnTheHill.<FeatureName>[.<SubFeature>][.<Role>]` | `OnTheHill.ECS.Nature.Plants.Push.Systems` |

Asmdef suffixes are `Runtime`, `Authoring`, `Editor`, `Tests.EditMode`, or `Tests.PlayMode`.

`OnTheHill` is the single root for all code identifiers (asmdefs and namespaces). Package IDs and repo names retain the legacy `com.othstudios.*` root — renaming them would break consumer manifests and CI/CD git URLs, so they are deliberately grandfathered. Do not use `OTHStudios` or `OnTheHillStudios` in new code; when touching a legacy file, migrate its identifiers to `OnTheHill` opportunistically. Encountering legacy roots in not-yet-touched packages is expected.

### package.json `displayName`

Every package's `displayName` is prefixed with `OTH ` (three letters, one space, no colon). If the package is primarily ECS-based (its runtime logic is built on ECS components/systems, not just a MonoBehaviour wrapper that happens to touch ECS), insert an additional `(ECS) ` tag immediately after the `OTH ` prefix:

```json
{
  "name": "com.othstudios.ecs.locomotion",
  "displayName": "OTH (ECS) Locomotion"
}
```

```json
{
  "name": "com.othstudios.editortools",
  "displayName": "OTH Editor Tools"
}
```

Pattern: `OTH [(ECS) ]<Feature Name>` — the feature name in Title Case with spaces (`OTH (ECS) Utilities`, not `OTH ECS Utilities`, `OTH EcsUtilities`, or `OTH ecs.utilities`). Omit the `(ECS)` tag entirely for packages that aren't primarily ECS-based — don't repeat "ECS" in the feature name itself once the tag is present.

Rationale:

- The Package Manager window lists packages by `displayName`. A shared `OTH ` prefix sorts all OTH packages together and makes ours immediately distinguishable from Unity and third-party packages.
- Typing `OTH` in the Package Manager search bar filters the list to our packages.
- The prefix is deliberately short: the list column is narrow and truncates long names, so `OnTheHill ` would push the distinguishing feature name out of view.
- The `(ECS)` tag lets someone scanning the Package Manager list (or filtering search results) immediately tell which packages are ECS-based versus plain MonoBehaviour/Editor packages, without opening each one's details pane.
- This does **not** conflict with the `OnTheHill` code-identifier rule above. `displayName` is UI text, not a code identifier — asmdefs and namespaces still use `OnTheHill`, and `OTH` (and `(ECS)`) in a displayName is correct, not legacy. It also visually matches the `com.othstudios.*` package ID shown alongside it in the Package Manager details pane.

When touching a legacy package whose `displayName` lacks the `OTH ` prefix or, for an ECS-based package, the `(ECS)` tag, add it opportunistically (a `displayName` change is a patch bump — it is not a code identifier and breaks nothing).

### Sub-Feature Folders

If a single package grows to contain multiple sub-features, switch to feature folders (`Runtime/Scripts/Pathfinding/`, `Runtime/Scripts/Steering/`) with the type folders nested inside, and mirror the split in the namespace (see "Namespaces" below — `OnTheHill.<FeatureName>.Pathfinding.Systems`, `OnTheHill.<FeatureName>.Steering.Systems`). Never accumulate dozens of unrelated systems in one flat `Systems/` folder.

This only kicks in once a package actually has multiple distinct sub-features. A package with one cohesive feature keeps the flat, single-feature layout above — don't invent a sub-feature segment just to have one.

---

## License

Every OTH Unity package defaults to a **proprietary** license — not MIT, Apache, or any other open-source license — unless a specific package has been explicitly approved for open release. Every package ships a `LICENSE.md` at its root (see the Canonical Package Layout above) containing:

```
Copyright (c) [Year] OnTheHill Studios. All rights reserved.

Confidential and Proprietary.

Unauthorized copying of this file, via any medium, is strictly prohibited.
The source code contained herein is the proprietary property of OnTheHill Studios
and is intended solely for internal use by authorized employees and contractors.
```

Fill in `[Year]` with the year the package (or its current copyright-covered revision) was published; the company name is always `OnTheHill Studios`.

In `package.json`, set `"license": "SEE LICENSE IN LICENSE.md"` — the standard npm/UPM convention for pointing at a non-SPDX custom license file, rather than an SPDX identifier like `"MIT"`.

The package `README.md`'s `## License` section should read: "Proprietary — see [LICENSE.md](LICENSE.md). Confidential and proprietary to OnTheHill Studios; not for redistribution." Never leave it as "To be determined."

---

## Assembly Separation

Four assemblies per package, with one-way dependency direction:

| Assembly | Contains | May reference |
|----------|----------|---------------|
| `OnTheHill.<FeatureName>.Runtime` | `IComponentData`, `ISystem`, jobs, aspects — no MonoBehaviours | Unity.Entities, Burst, Collections, Mathematics, Transforms |
| `OnTheHill.<FeatureName>.Authoring` | MonoBehaviour + Baker pairs | Runtime assembly (one-way) |
| `OnTheHill.<FeatureName>.Editor` | Inspectors, editor tooling | Runtime + Authoring; Editor-only platform |
| `OnTheHill.<FeatureName>.Tests.*` | Unit tests | Runtime (+ Authoring if needed) |

**The Authoring assembly is separate from Runtime — this is mandatory.** The Runtime assembly must contain no MonoBehaviours and no avoidable `UnityEngine.Object` references. This keeps bakers out of hot-path code, keeps dependency direction clean, and lets server/headless builds exclude authoring entirely.

---

## Namespaces

Namespace root matches the assembly name minus the suffix: assembly `OnTheHill.ECS.Utilities.Runtime` → namespace root `OnTheHill.ECS.Utilities`.

**Default (single-feature) shape** — the vast majority of packages:

| Types | Namespace |
|-------|-----------|
| `IComponentData`, `IBufferElementData`, aspects (public data contract) | `OnTheHill.<FeatureName>` (package root) |
| Systems, system groups | `OnTheHill.<FeatureName>.Systems` |
| Jobs | `OnTheHill.<FeatureName>.Jobs` |
| Utilities | `OnTheHill.<FeatureName>.Utilities` |
| Authoring MonoBehaviours + Bakers | `OnTheHill.<FeatureName>.Authoring` |
| Editor tooling | `OnTheHill.<FeatureName>.Editor` |
| Tests | `OnTheHill.<FeatureName>.Tests` |

**Multi-sub-feature shape** — once a package has split into Sub-Feature Folders (see above), every non-shared type gets a `<SubFeature>` segment inserted between the package root and its role suffix:

| Types | Namespace |
|-------|-----------|
| Components used by only **one** sub-feature | `OnTheHill.<FeatureName>.<SubFeature>` |
| Components used by **two or more** sub-features (shared) | `OnTheHill.<FeatureName>` (package root — there is no deeper shared home available under the one-segment cap) |
| Systems, system groups | `OnTheHill.<FeatureName>.<SubFeature>.Systems` |
| Jobs | `OnTheHill.<FeatureName>.<SubFeature>.Jobs` |
| Utilities | `OnTheHill.<FeatureName>.<SubFeature>.Utilities` |
| Authoring MonoBehaviours + Bakers | `OnTheHill.<FeatureName>.<SubFeature>.Authoring` |
| Editor tooling | `OnTheHill.<FeatureName>.<SubFeature>.Editor` |
| Tests | `OnTheHill.<FeatureName>.<SubFeature>.Tests` |

Rules:

- **Components live at the narrowest namespace that covers every consumer that needs them** — the owning sub-feature if only one sub-feature uses the component, or the package root if two or more do. Components are the public API; whichever `using` a consumer needs, that one statement gives them the entire relevant data contract without exposing systems or jobs.
- **Maximum two sub-namespace levels below the package root: an optional `<SubFeature>` segment, then the mandatory role suffix.** A single-feature package has just the role suffix, exactly as before. Folders may still nest deeper than namespaces do: `Runtime/Scripts/Push/Systems/Simulation/FooSystem.cs` is still namespace `OnTheHill.<FeatureName>.Push.Systems`, never `.Push.Systems.Simulation`. If a sub-feature needs further breakdown beyond that, it should become its own package rather than a third namespace level — deeper nesting adds using-statement churn with no collision benefit.
- **Introduce the `<SubFeature>` segment only when the package genuinely has multiple sub-features** (see Sub-Feature Folders above). Don't add it pre-emptively to a package that only has one.
- **Renaming a namespace on a public component is a breaking change** (same semver rule as renaming the component itself — baked subscene type hashes change). Gate behind a major version bump. This includes moving a component between a sub-feature namespace and the shared package root when its usage changes from one sub-feature to two-or-more (or back).

**Why components at the root (or sub-feature root), but machinery in role sub-namespaces:** the namespace is designed around the consumer. Components are the package's public identity — a single `using` statement hands a consumer the entire relevant data contract and nothing else. Systems/jobs/utilities behind a role segment keeps that root clean and makes coupling to internals a visible opt-in: a `using OnTheHill.<FeatureName>.<SubFeature>.Systems;` in consumer code is a reviewable signal that they depend on implementation, not just data.

### Worked Example — Single-Feature Package

Package `com.othstudios.ecs.locomotion`:

| File | Namespace |
|------|-----------|
| `Runtime/Scripts/Components/MoveSpeed.cs` | `OnTheHill.ECS.Locomotion` |
| `Runtime/Scripts/Components/Buffers/WaypointBuffer.cs` | `OnTheHill.ECS.Locomotion` (folder depth does not add segments) |
| `Runtime/Scripts/Systems/LocomotionSystemGroup.cs` | `OnTheHill.ECS.Locomotion.Systems` |
| `Runtime/Scripts/Systems/Simulation/SteeringSystem.cs` | `OnTheHill.ECS.Locomotion.Systems` (flattened) |
| `Runtime/Scripts/Jobs/SteeringJob.cs` | `OnTheHill.ECS.Locomotion.Jobs` |
| `Authoring/Scripts/MoveSpeedAuthoring.cs` | `OnTheHill.ECS.Locomotion.Authoring` |
| `Tests/EditMode/SteeringSystemTests.cs` | `OnTheHill.ECS.Locomotion.Tests` |

### Worked Example — Multi-Sub-Feature Package

Package `com.othstudios.ecs.nature.plants`, split into `Push` and `Growth` sub-features:

| File | Namespace |
|------|-----------|
| `Runtime/Scripts/Components/PlantId.cs` (used by both Push and Growth) | `OnTheHill.ECS.Nature.Plants` (shared — package root) |
| `Runtime/Scripts/Push/Components/PushForce.cs` (used only by Push) | `OnTheHill.ECS.Nature.Plants.Push` |
| `Runtime/Scripts/Push/Systems/PushSystemGroup.cs` | `OnTheHill.ECS.Nature.Plants.Push.Systems` |
| `Runtime/Scripts/Push/Jobs/ApplyPushJob.cs` | `OnTheHill.ECS.Nature.Plants.Push.Jobs` |
| `Authoring/Scripts/Push/PushForceAuthoring.cs` | `OnTheHill.ECS.Nature.Plants.Push.Authoring` |
| `Runtime/Scripts/Growth/Systems/GrowthSystemGroup.cs` | `OnTheHill.ECS.Nature.Plants.Growth.Systems` |
| `Runtime/Scripts/Growth/Jobs/GrowStemJob.cs` | `OnTheHill.ECS.Nature.Plants.Growth.Jobs` |
| `Tests/EditMode/ApplyPushJobTests.cs` | `OnTheHill.ECS.Nature.Plants.Push.Tests` |

If `PushForce` later becomes needed by `Growth` too, it moves from `OnTheHill.ECS.Nature.Plants.Push` to the shared package root `OnTheHill.ECS.Nature.Plants` — a major-version change per the renaming rule above, since it changes the component's baked type identity from a consumer's perspective.

### System Groups

Every package defines exactly one top-level `SystemGroup` (`Runtime/Scripts/Systems/<FeatureName>SystemGroup.cs` for a single-feature package). In a multi-sub-feature package, each sub-feature additionally defines its own `<SubFeature>SystemGroup` (`Runtime/Scripts/<SubFeature>/Systems/<SubFeature>SystemGroup.cs`), nested inside the package's top-level group via `[UpdateInGroup(typeof(<FeatureName>SystemGroup))]`; individual systems then update in their sub-feature's group, not the package's top-level group directly.

Consumers then order the entire package relative to their code with a single attribute, and cross-package ordering in CI/CD-assembled projects is declared in one place (package B's group updates after package A's group).

---

## Component File Granularity

- One file per component, or per tightly related cluster
- Tag (empty) components may share a single `TagComponents.cs`
- Components are the public API contract of the package — churn in a shared components file forces recompiles and merge conflicts across everything that touches it

---

## Tests in Consuming Projects

- Consuming projects must list the package under `"testables"` in their `Packages/manifest.json` or the package's tests will not run. Document this in the package README — CI setups forget it constantly.
- Add `[assembly: InternalsVisibleTo("OnTheHill.<FeatureName>.Tests.EditMode")]` (and PlayMode as needed) in an `AssemblyInfo.cs` in Runtime so internal systems can be tested without widening the public API.
- Base ECS runtime tests on the shared `com.othstudios.ecs.testing` package's `EcsSystemGroupTestFixture<TGroup>` (clean `World` per test, modeled on Unity's own internal `ECSTestsFixture` pattern) so systems are tested in isolation without a full subscene bake — see `unity-ecs-testing-standards.md` for the dependency, inheritance, and `TGroup`-matching rules.

---

## Samples and Documentation

- Follow the `Samples/` → `Samples~/` commit/publish convention in `unity-standards.md`. The `package.json` `samples` entry stays tilde-free (`Samples/`) while developing — CI/CD adds the tilde to both the folder and the `package.json` path at publish time.
- Any sample containing scripts needs its own `OnTheHill.<FeatureName>.Samples.<SampleName>` asmdef — under `Packages/`, scripts outside an asmdef are silently skipped by the compiler (see `unity-standards.md`).
- Put demo subscenes and example authoring setups in `Samples/`, never in `Runtime/` — demo content in a compiled folder breaks consumer builds.
- **`Documentation/` follows the identical `Samples/` → `Samples~/` convention** (see `unity-standards.md`): commit `Documentation/` (no tilde), and CI/CD renames it to `Documentation~/` on publish. Never commit a folder already named `Documentation~/`. The tilde is what keeps the published folder out of consumer compilation and out of the local Asset Database while the package is being developed.

### Documenting Example Entities

`Documentation/index.md` (published as `Documentation~/index.md`) is the single place that documents what a typical entity in this package should look like — which components it carries and why, at a conceptual level (component name + one line on its purpose). Do not enumerate authored values or walk through setup step-by-step there; that duplicates the sample and will drift from it.

`Samples/<FeatureName>/` is the concrete, executable, always-current example. The documentation must explicitly defer to it — e.g. "See `Samples/<FeatureName>/` for a working example. If this document and the sample disagree, the sample is correct." — so the two never need to be kept in sync by hand.

Do not create a second README in `Runtime/Scripts/`, `Authoring/Scripts/`, or a sample folder to describe "the" example entity. Package Manager surfaces the published `Documentation~/index.md` directly via "View documentation" — a second copy elsewhere fragments the single source of truth and won't be found the same way. A sample's own README, if it has one, may explain what that specific sample demonstrates, but is not a substitute for the package-level conceptual doc in `Documentation/`.

`EntityArchetype` declarations do not satisfy this need and are not a substitute for it: an archetype documents component *types* only, not rationale or values, and most authored entities (Baker-produced, via SubScene) never construct one at all.

---

## Dependency Pinning (CI/CD)

- Pin `package.json` dependencies to the **minimum compatible versions** of `com.unity.entities`, `com.unity.burst`, `com.unity.collections`, and `com.unity.mathematics` — never "latest".
- The pipeline must validate that the package compiles against those minimums. It is easy to accidentally use a newer Entities API and break downstream projects that resolve the older version.

---

## Semver Rules

Every `Components/` folder in the package — the package-root one and, in a multi-sub-feature package, each `<SubFeature>/Components/` folder — is semver surface area:

| Change | Version bump |
|--------|-------------|
| Rename/remove/restructure a public `IComponentData`, buffer, or aspect | **Major** — breaks consumers with baked subscenes |
| Add a new component, system, or optional field | Minor |
| Internal fixes, no public API change | Patch |

Every published version gets a `CHANGELOG.md` entry.
