# Unity Standards

These standards apply to all Unity-related code in this package, regardless of which AI agent is implementing.

---

## General Unity Rules

- Never use `GameObject.Find` or `GetComponent` in iterative loops
- Prefer `[SerializeField]` for Inspector visibility of private fields

---

## Asset Safety

### .meta Files

Never create, edit, or delete `.meta` files. Unity manages these automatically. Manual edits corrupt GUIDs and break asset references.

### Moving Files

Do not move files in the `Assets/` or `Packages/` folders without explicit approval from the project owner. When a move is approved:

1. Confirm the exact source and destination paths with the project owner before acting
2. The corresponding `.meta` file **must** be moved alongside the source file to preserve Unity GUIDs
3. If the `.meta` file cannot be guaranteed to move correctly, do not perform the operation

### Scene Files

Do not edit `.unity` scene files without explicit approval from the project owner.

### GUID Protection

Do not manually define or alter GUIDs in any file.

### Asset Lifecycle

Assume the Unity Editor handles metadata generation and asset database refreshes. Do not attempt to trigger these manually.

---

## Unity Version Reference

Before implementing any Unity API, verify the correct usage for the installed version. Package APIs change between major versions and training data may be stale.

- Check `Packages/manifest.json` for current package versions
- Consult the corresponding Unity documentation for those exact versions
- Do not assume API signatures or availability from prior knowledge

---

## Unity ECS Conventions

- All ECS components must be `public struct` implementing `IComponentData`
- Systems must extend `SystemBase` or implement `ISystem`
- Every component must have a corresponding Authoring class in its own separate file
- Baker classes must **not** contain XML doc comments inside object initializer blocks — they are valid only on the component's struct fields

### Directory Structure

```
Runtime/Scripts/
  Components/     ← IComponentData structs
  Authoring/      ← MonoBehaviour + Baker pairs (one file per component)
  Systems/        ← SystemBase implementations
```

### System Implementation — Always Use IJobEntity

**Never use `Entities.ForEach`.** It is deprecated, does not support all component types (e.g. `LocalToWorld` cannot be passed as a lambda parameter), and cannot be Burst-compiled reliably.

Instead, define a `[BurstCompile] partial struct MyJob : IJobEntity` at the **namespace level** (not nested inside the system class — source generators do not support nested `IJobEntity`). Schedule it from `SystemBase.OnUpdate`:

```csharp
[BurstCompile]
public partial struct MyJob : IJobEntity
{
    [ReadOnly] public ComponentLookup<MyComponent> MyLookup;

    public void Execute(ref MyStateComponent state, in LocalToWorld ltw)
    {
        // job body
    }
}

public partial class MySystem : SystemBase
{
    protected override void OnUpdate()
    {
        new MyJob { MyLookup = GetComponentLookup<MyComponent>(isReadOnly: true) }
            .ScheduleParallel();
    }
}
```

### Parallelization

Before implementing any ECS system, explicitly ask: **can this work be parallelized?**

In most cases it can. The decision tree:

1. **Does the job read/write only per-entity component data with no shared state?** → Use `IJobEntity`, schedule with `.ScheduleParallel()`.
2. **Does it need to write to a shared collection (e.g., a `NativeList`)?** → Use `IJobEntity` with a `[NativeDisableParallelForRestriction]` container, or split into a parallel gather + single-threaded reduction.
3. **Does it require structural changes (add/remove components, instantiate, destroy)?** → Use an `EntityCommandBuffer` captured from `SystemAPI.GetSingleton<EndSimulationEntityCommandBufferSystem.Singleton>()`, schedule in parallel, then play back on the main thread.
4. **Is the work genuinely single-threaded by design (e.g., singleton writes, ordered output)?** → Use `ISystem.OnUpdate` on the main thread and document why parallelization was ruled out.

**Scheduling guidance:**

| Situation | Schedule call |
|-----------|---------------|
| Writes to per-entity data only (independent entities) | `.ScheduleParallel()` |
| Writes to shared/singleton state (e.g. a `NativeReference`) | `.Schedule()` |
| Must read job results immediately on the main thread the same frame | `.Run()` |
| Fewer than ~10 entities doing trivial work | `SystemAPI.Query<>` loop on main thread |

Default to `.ScheduleParallel()`. Dropping to `.Schedule()` or `.Run()` requires a written justification comment at the call site.

### Assembly References for ECS

`LocalToWorld` and all transform components live in the `Unity.Transforms` assembly, which is **separate** from `Unity.Entities`. Always include both in `.asmdef` files that use transform data:

```json
"references": [
  "Unity.Entities",
  "Unity.Entities.Hybrid",
  "Unity.Transforms",
  "Unity.Burst",
  "Unity.Collections",
  "Unity.Mathematics"
]
```

---

## UI Toolkit (USS) Styling

When styling UI Toolkit elements, **never override Unity's built-in USS class names in code or in your own USS files**. Doing so silently clobbers Unity's defaults for every element of that type.

Instead:

1. **Create a new USS class** with a package-scoped name (e.g., `.oth-my-button`).
2. **Apply it to the element** via `element.AddToClassList("oth-my-button")` in C#, or via the `class` attribute in UXML.
3. Let the cascade do the work — your class overrides only what it declares, and Unity's defaults remain intact for everything else.

```uss
/* Correct — scoped class that layers on top of Unity defaults */
.oth-primary-button {
    background-color: #2A6496;
    color: white;
}

/* WRONG — overrides Unity's built-in style for ALL buttons */
.unity-button {
    background-color: #2A6496;
}
```

```csharp
// Correct
button.AddToClassList("oth-primary-button");

// WRONG — inline style overrides applied in code bypass the USS pipeline
button.style.backgroundColor = new Color(0.16f, 0.39f, 0.59f);
```

Apply inline `style.*` properties only for values that are genuinely dynamic at runtime (e.g., a width driven by a live data value). All static appearance must live in USS.

### OTH Brand Colors

**Before writing any USS that includes color values, fetch the authoritative palette:**

```
https://raw.githubusercontent.com/OnTheHill-Studios/brand-assets/master/Color%20Pallette/OnTheHill%20Color%20Pallette.colors
```

The file is public and contains Unity's `ColorPresetLibrary` format (linear 0–1 floats). Parse the `m_Color` entries and convert to hex before use. The current palette for quick reference — but always verify against the live file, as it is the single source of truth:

| Swatch | Hex | Role (approximate) |
|--------|-----|--------------------|
| Gold | `#BAA565` | Primary accent |
| Sage | `#7C8E7A` | Secondary accent |
| Light Gray | `#E9E9E9` | Background / surface |
| Near Black | `#232323` | Text / dark surface |
| Dark Brown | `#513C2C` | Warm neutral |
| Deep Red | `#7F1510` | Alert / emphasis |
| Slate Blue | `#465572` | Cool neutral |

Only use colors from this palette in OTH USS files. Do not introduce arbitrary color values.

---

## Samples (Unity Packages)

When a new feature is added to a Unity Package, create a sample that demonstrates it.

### Folder Name: `Samples/` vs `Samples~/`

The samples folder has two names depending on context:

| Context | Folder name | Why |
|---------|-------------|-----|
| Local development (package lives in `MyProject/Packages/`) | `Samples/` | Unity ignores tilde-prefixed folders when the package is on disk locally, so the folder must be visible for the editor to compile and iterate on it |
| Distributed package (via Package Manager) | `Samples~/` | The tilde hides the folder from Unity's compiler until the user explicitly imports a sample |

**The `package.json` entry always references `Samples~/`** — that is the path Unity Package Manager expects. CI/CD handles renaming `Samples/` → `Samples~/` at build time before publishing. Never commit `Samples~/` to the repository; always commit `Samples/`.

### Structure

```
Samples/                    ← committed name (CI renames to Samples~/ on publish)
  <FeatureName>/
    README.md               ← walkthrough for setting up the sample scene manually
    <Scene>.uxml            ← UI layout (if UI is involved)
    <Scene>.uss             ← styles for the sample UI
    <Scripts>/              ← any MonoBehaviours or helper scripts for the sample
```

### What a Sample Must Include

- **README.md** — step-by-step instructions a developer follows to construct the sample scene from scratch in the Unity Editor. It should explain what they are building, why each step matters, and what they should observe when it runs correctly.
- **UXML** (if applicable) — the UI layout for the sample, using only scoped USS classes (see USS rules above).
- **USS** (if applicable) — sample-specific styles, prefixed with the package namespace (e.g., `oth-sample-`).

### Scope

Write exactly one sample per logical feature introduced by a spec. Do not bundle unrelated features into a single sample. Samples are documentation — clarity over completeness.

---

## Testing

Tests must use the Unity Test Framework. See `coding-standards.md` for naming convention and AAA pattern.

### Required Coverage Per System

For every new ECS System, write exactly:

- **1 Happy Path test** — normal operation with ideal inputs
- **2 Boundary/Limit tests** — test zero and maximum bounds
- **1 Negative/Toxicity test** — invalid or extreme input that must not crash or produce `NaN`
