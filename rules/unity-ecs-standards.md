# Unity ECS Standards

These standards apply to all Unity ECS code in this package. For general Unity rules and asset safety, see `unity-standards.md`. For the full package layout and assembly separation, see `unity-package-standards.md`.

---

## Directory Structure

```
Runtime/Scripts/
  Components/     ← IComponentData structs
  Systems/        ← ISystem implementations
  Jobs/           ← IJobEntity / IJob structs
Authoring/Scripts/ ← MonoBehaviour + Baker pairs (one file per component; separate asmdef — see unity-package-standards.md)
```

---

## ECS Component Rules

- All ECS components must be `public struct` implementing `IComponentData`
- Every component must have a corresponding Authoring class in its own separate file
- Baker classes must **not** contain XML doc comments inside object initializer blocks — they are valid only on the component's struct fields

---

## XML Documentation

Builds on the base rules in `coding-standards.md`. This section covers documentation conventions specific to ECS.

### Burst Compilation Status

Do not mention Burst compilation in `<summary>`. `<summary>` describes behavior; Burst status is a compilation detail, not part of what the member does, and it duplicates the `[BurstCompile]` attribute that already declares it in code.

For any method, job, or system eligible for Burst compilation (`IJobEntity.Execute`, `ISystem.OnCreate`/`OnUpdate`/`OnDestroy`, or any other `[BurstCompile]`-attributed member), state its status as the **last line of `<remarks>`**, in this exact form:

| Status | Line |
|--------|------|
| Compiled | `Burst: compiled.` |
| Not compiled | `Burst: not compiled — <reason>.` |

A one-line trailing note keeps it out of the summary, keeps it next to the "why" (`<remarks>`), and keeps it grep-able (`Burst:`) across the codebase.

```csharp
/// <summary>
/// Computes photosynthetic efficiency using a Gaussian response curve.
/// </summary>
/// <remarks>
/// Models the plant's diminishing return as light deviates from its optimum.
///
/// Burst: compiled.
/// </remarks>
[BurstCompile]
public static float ComputeEfficiency(float sunlightHours, float idealHours, float stabilityRange) { ... }
```

```csharp
/// <summary>
/// Syncs the entity's transform onto the bridged ParticleSystem GameObject.
/// </summary>
/// <remarks>
/// Model 2 bridge: ParticleSystem is managed and cannot bake onto an entity.
///
/// Burst: not compiled — touches a managed UnityEngine.Object reference.
/// </remarks>
public void Sync() { ... }
```

---

## Visual Representation — Entity-Native First

An entity that needs to be seen has two possible representations for its visuals. Choosing between them is an architectural decision, not a stylistic one.

**Model 1 — Entity-native (the default).** The visual renders directly from the entity via Entities Graphics (`com.unity.entities.graphics`). Author the GameObject in a SubScene with its `MeshRenderer` + `MeshFilter` alongside its authoring component; baking produces a single entity carrying both its simulation data and its rendering. When the entity moves, the render follows for free — both read the same `LocalToWorld`. One entity, one source of truth, zero synchronization code.

**Model 2 — GameObject bridge (the exception).** A separate managed GameObject stands in for the visual, and a MonoBehaviour or managed system copies the entity's state onto it every frame. This duplicates the object across two representations and pays a per-frame sync cost.

**Rule: use Model 1 whenever the visual can be expressed as an entity. Reach for Model 2 only when the visual is a managed Unity type that cannot yet live on an entity** — `Light`, `ParticleSystem`, `AudioSource`, `WindZone`, `Camera`, and similar `UnityEngine.Object`-derived components with no Burst-compatible ECS equivalent. These are genuine, temporary gaps in DOTS (Unity has attempted native audio, for example, and may close others over time) — not a license to default to GameObjects because they are familiar. The ideal system uses Model 2 nowhere.

When Model 2 is genuinely unavoidable:

- **Call it out explicitly.** Name and document the bridge so it reads as a deliberate exception, e.g. a `RainParticleBridge` class with a `// Model 2 bridge: ParticleSystem is managed and cannot bake onto an entity` comment. A reviewer should never have to guess whether a GameObject-coupled path was intentional.
- **Isolate the bridge.** Keep the managed sync in one small dedicated class. Do not let `UnityEngine.Object` references leak into simulation systems, jobs, or components.
- **Bridge outward, never inward.** ECS stays the source of truth; the GameObject is a downstream view. The bridge reads entity state and writes the GameObject — never the reverse. A GameObject transform must not feed back into simulation.

### Bootstrap MonoBehaviours live in the main scene

A MonoBehaviour that reads from or writes to the ECS world — a bootstrap, a UI driver, a debug HUD, a Model 2 bridge — is neither simulation data nor an entity-native visual. It is a bridge to the non-ECS world and must live in the **main scene, never in a SubScene**. SubScene GameObjects are baked into entities at load time and the original MonoBehaviour is discarded; its `Awake`/`Start` never run. Only authored data — entities and their entity-native (Model 1) visuals — belongs in a SubScene.

---

## ISystem vs SystemBase — Performance Default

Always implement systems as `ISystem` unless there is an explicit reason not to.

**Why ISystem is more performant than SystemBase:**
- `ISystem` is a `struct` — it lives on the stack with no heap allocation and no GC pressure. `SystemBase` is a managed `class` with virtual dispatch and GC overhead.
- `OnCreate`, `OnUpdate`, and `OnDestroy` on `ISystem` can each be marked `[BurstCompile]`, so the scheduling code itself (singleton reads, job construction, dependency chaining) runs on a Burst-compiled path. On `SystemBase`, `OnUpdate` always runs as managed C# even when the jobs inside it are Burst-compiled.

**When SystemBase is the right choice** (document why at the call site):
- The system must hold managed objects (`List<T>`, event delegates, `MonoBehaviour` references).
- The system calls managed Unity APIs that are not Burst-compatible.

**API differences from SystemBase:**

| SystemBase | ISystem |
|------------|---------|
| `this.Dependency` | `state.Dependency` |
| `GetComponentLookup<T>()` | `state.GetComponentLookup<T>()` |
| `RequireForUpdate<T>()` | `state.RequireForUpdate<T>()` |
| `World.Unmanaged` | `state.WorldUnmanaged` |
| `EntityManager` | `state.EntityManager` |

```csharp
[BurstCompile]
[UpdateInGroup(typeof(SimulationSystemGroup))]
public partial struct MySystem : ISystem
{
    [BurstCompile]
    public void OnCreate(ref SystemState state)
    {
        state.RequireForUpdate<MyConfig>();
    }

    [BurstCompile]
    public void OnUpdate(ref SystemState state)
    {
        state.Dependency = new MyJob
        {
            Config = SystemAPI.GetSingleton<MyConfig>()
        }.ScheduleParallel(state.Dependency);
    }
}
```

---

## System Implementation — Always Use IJobEntity

**Never use `Entities.ForEach`.** It is deprecated, does not support all component types (e.g. `LocalToWorld` cannot be passed as a lambda parameter), and cannot be Burst-compiled reliably.

Instead, define a `[BurstCompile] partial struct MyJob : IJobEntity` at the **namespace level** (not nested inside the system struct — source generators do not support nested `IJobEntity`). Schedule it from `ISystem.OnUpdate`:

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

[BurstCompile]
public partial struct MySystem : ISystem
{
    private ComponentLookup<MyComponent> _myLookup;

    [BurstCompile]
    public void OnCreate(ref SystemState state)
    {
        _myLookup = state.GetComponentLookup<MyComponent>(isReadOnly: true);
    }

    [BurstCompile]
    public void OnUpdate(ref SystemState state)
    {
        _myLookup.Update(ref state);
        state.Dependency = new MyJob
        {
            MyLookup = _myLookup
        }.ScheduleParallel(state.Dependency);
    }
}
```

### ComponentLookup Caching Rule

**Never call `state.GetComponentLookup<T>()` inside `OnUpdate`.** This reconstructs the lookup's type-index header every frame. Instead:

1. Declare the lookup as a **field** on the system struct.
2. Call `state.GetComponentLookup<T>()` once in `OnCreate` to initialize it.
3. Call `_myLookup.Update(ref state)` at the top of `OnUpdate` to refresh its chunk pointers (chunks can move between frames).

`ISystem` fields persist between `OnUpdate` calls because the world stores the struct by value — this is what makes caching possible, and why `ISystem` is preferred over `SystemBase` for performance-critical systems.

---

## ECS Singleton Pattern

A singleton is an ordinary entity that holds exactly one instance of a component. Use `SystemAPI.GetSingleton<T>()` and `SystemAPI.GetSingletonRW<T>()` to read and write them — these are Burst-compatible and source-generated. Never use `EntityManager.GetComponentData<T>()` to access singletons from inside a system update.

**Requiring a singleton before the system runs:**
```csharp
public void OnCreate(ref SystemState state)
{
    state.RequireForUpdate<MyConfig>();
}
```

**Reading (copy — appropriate for small blittable structs):**
```csharp
var config = SystemAPI.GetSingleton<MyConfig>();
```

**Reading without copy / writing in-place:**
```csharp
SystemAPI.GetSingletonRW<MyConfig>().ValueRW.Value += delta;
```

**Creating a singleton entity** (in a baker, a bootstrapping MonoBehaviour, or a one-shot `OnCreate`):
```csharp
var entity = state.EntityManager.CreateEntity();
state.EntityManager.AddComponentData(entity, new MyConfig { Value = 1f });
```

---

## Parallelization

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

---

## Assembly References for ECS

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
