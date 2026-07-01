# Unity Package Standards

These standards apply to all OTH Unity Packages (UPM) that are stored in GitHub repos and consumed through the CI/CD pipeline. For general Unity rules see `unity-standards.md`; for ECS code conventions see `unity-ecs-standards.md`.

---

## Canonical Package Layout

Every package follows this structure. The layout satisfies both Unity's UPM conventions (which the Package Manager and CI/CD depend on) and ECS separation of concerns.

```
com.othstudios.<featurename>/
├── package.json
├── CHANGELOG.md
├── README.md
├── LICENSE.md
├── Runtime/
│   ├── OnTheHillStudios.<FeatureName>.Runtime.asmdef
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
│   ├── OnTheHillStudios.<FeatureName>.Authoring.asmdef
│   └── Scripts/                 ← MonoBehaviour + Baker pairs
├── Editor/
│   ├── OnTheHillStudios.<FeatureName>.Editor.asmdef
│   └── Scripts/
├── Tests/
│   ├── EditMode/
│   │   └── OnTheHillStudios.<FeatureName>.Tests.EditMode.asmdef
│   └── PlayMode/
│       └── OnTheHillStudios.<FeatureName>.Tests.PlayMode.asmdef
├── Samples/                     ← CI renames to Samples~/ on publish (see unity-standards.md)
│   └── <FeatureName>/
└── Documentation~/
    └── index.md
```

**Naming conventions** (established across all existing OTH packages — do not introduce alternatives):

- Package ID: `com.othstudios.<featurename>` (e.g. `com.othstudios.ecs.utilities`)
- Assembly/asmdef: `OnTheHillStudios.<FeatureName>.<Suffix>` where suffix is `Runtime`, `Authoring`, `Editor`, `Tests.EditMode`, or `Tests.PlayMode` (e.g. `OnTheHillStudios.ECS.Utilities.Runtime`)

If a single package grows to contain multiple sub-features, switch to feature folders (`Runtime/Scripts/Pathfinding/`, `Runtime/Scripts/Steering/`) with the type folders nested inside. Never accumulate dozens of unrelated systems in one flat `Systems/` folder.

---

## Assembly Separation

Four assemblies per package, with one-way dependency direction:

| Assembly | Contains | May reference |
|----------|----------|---------------|
| `OnTheHillStudios.<FeatureName>.Runtime` | `IComponentData`, `ISystem`, jobs, aspects — no MonoBehaviours | Unity.Entities, Burst, Collections, Mathematics, Transforms |
| `OnTheHillStudios.<FeatureName>.Authoring` | MonoBehaviour + Baker pairs | Runtime assembly (one-way) |
| `OnTheHillStudios.<FeatureName>.Editor` | Inspectors, editor tooling | Runtime + Authoring; Editor-only platform |
| `OnTheHillStudios.<FeatureName>.Tests.*` | Unit tests | Runtime (+ Authoring if needed) |

**The Authoring assembly is separate from Runtime — this is mandatory.** The Runtime assembly must contain no MonoBehaviours and no avoidable `UnityEngine.Object` references. This keeps bakers out of hot-path code, keeps dependency direction clean, and lets server/headless builds exclude authoring entirely.

---

## System Group Per Package

Every package defines exactly one top-level `SystemGroup` (`Runtime/Scripts/Systems/<FeatureName>SystemGroup.cs`). All systems in the package declare `[UpdateInGroup(typeof(<FeatureName>SystemGroup))]` (directly or via nested groups).

Consumers then order the entire package relative to their code with a single attribute, and cross-package ordering in CI/CD-assembled projects is declared in one place (package B's group updates after package A's group).

---

## Component File Granularity

- One file per component, or per tightly related cluster
- Tag (empty) components may share a single `TagComponents.cs`
- Components are the public API contract of the package — churn in a shared components file forces recompiles and merge conflicts across everything that touches it

---

## Tests in Consuming Projects

- Consuming projects must list the package under `"testables"` in their `Packages/manifest.json` or the package's tests will not run. Document this in the package README — CI setups forget it constantly.
- Add `[assembly: InternalsVisibleTo("OnTheHillStudios.<FeatureName>.Tests.EditMode")]` (and PlayMode as needed) in an `AssemblyInfo.cs` in Runtime so internal systems can be tested without widening the public API.
- Base ECS runtime tests on the `ECSTestsFixture` pattern (clean `World` per test) so systems are tested in isolation without a full subscene bake.

---

## Samples and Documentation

- Follow the `Samples/` → `Samples~/` commit/publish convention in `unity-standards.md`. The `package.json` `samples` entry always references `Samples~/`.
- Put demo subscenes and example authoring setups in `Samples/`, never in `Runtime/` — demo content in a compiled folder breaks consumer builds.
- `Documentation~/index.md` holds package docs; the tilde keeps it out of consumer compilation.

---

## Dependency Pinning (CI/CD)

- Pin `package.json` dependencies to the **minimum compatible versions** of `com.unity.entities`, `com.unity.burst`, `com.unity.collections`, and `com.unity.mathematics` — never "latest".
- The pipeline must validate that the package compiles against those minimums. It is easy to accidentally use a newer Entities API and break downstream projects that resolve the older version.

---

## Semver Rules

The `Components/` folder is the semver surface area of the package:

| Change | Version bump |
|--------|-------------|
| Rename/remove/restructure a public `IComponentData`, buffer, or aspect | **Major** — breaks consumers with baked subscenes |
| Add a new component, system, or optional field | Minor |
| Internal fixes, no public API change | Patch |

Every published version gets a `CHANGELOG.md` entry.
