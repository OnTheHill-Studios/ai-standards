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
- Every Authoring `MonoBehaviour` must carry an `[AddComponentMenu]` attribute, following the general placement and pathing rules in `unity-standards.md` (these apply to every `MonoBehaviour`, not just ECS Authoring components).

### AddComponentMenu Pathing

No ECS-specific override is needed here: the general rule mirrors the namespace and drops the trailing `.Authoring` segment, and since ECS code lives under the `OnTheHill.ECS.*` namespace root, that mirroring already nests every ECS Authoring component under `OnTheHill/ECS/...` in the menu — see `unity-standards.md` for the full pathing rules and examples.

```csharp
namespace OnTheHill.ECS.Nature.Plants.Authoring
{
    [AddComponentMenu("OnTheHill/ECS/Nature/Plants/Plant Growth")]
    public class PlantGrowthAuthoring : MonoBehaviour
    {
        ...
    }
}
```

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

This caching rule is for genuine cross-entity/relationship lookups (e.g. a claimant reading a linked target's data) — see [Optional Components — Split Jobs by Query, Not by Lookup](#optional-components--split-jobs-by-query-not-by-lookup) for why a `ComponentLookup` should not be used as a substitute for query-based filtering when the "other entity" is the one already being iterated.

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

### Optional Components — Split Jobs by Query, Not by Lookup

When a job's behavior branches on whether an entity carries an optional component, **split the work into multiple `IJobEntity` structs — one per combination** — each with a precise `[WithAll(typeof(T))]`/`[WithNone(typeof(T))]`-scoped query, and read/write the optional component as a normal `in`/`ref` `Execute` parameter. Do not use `ComponentLookup<T>.TryGetComponent` inside `Execute` to detect optional-component presence as a substitute for query filtering.

**Why:**
- Query filtering (`[WithAll]`/`[WithNone]`) excludes whole non-matching chunks with zero per-entity cost. A `ComponentLookup` lookup inside `Execute` pays a random-access chunk/archetype resolution cost for every entity the outer query matches, including ones that obviously don't have the component.
- Direct `in`/`ref` `Execute` parameters read straight from the chunk's contiguous array (Burst/SIMD-friendly); `ComponentLookup` lookups defeat that sequential access pattern.
- If the optional component ever needs to be written, a `ComponentLookup` field must be `[ReadOnly]` in a job scheduled with `.ScheduleParallel()` — writing to it (even only ever to the entity currently being iterated) throws `InvalidOperationException` at runtime (`... is not declared [ReadOnly] in an IJobParallelFor job. The container does not support parallel writing.`), because Unity cannot statically prove the write always targets the entity currently being iterated. Splitting by query sidesteps this entirely, since the write becomes an ordinary per-entity `ref` write on a job whose query already guarantees the component's presence.
- The extra job-dispatch overhead (N `Schedule()` calls instead of 1) is a small fixed cost per frame, dwarfed by the per-entity savings at any nontrivial entity count.

**Bad — single job, `ComponentLookup.TryGetComponent` branching:**
```csharp
[BurstCompile]
public partial struct HealthRegenJob : IJobEntity
{
    public ComponentLookup<RegenBoostComponent> RegenBoostLookup; // must be [ReadOnly] to parallelize — but this job writes it
    public float DeltaTime;

    public void Execute(Entity entity, ref HealthComponent health)
    {
        if (RegenBoostLookup.TryGetComponent(entity, out var boost))
        {
            health.Value += boost.Rate * DeltaTime;
            boost.RemainingTime -= DeltaTime;
            RegenBoostLookup[entity] = boost; // throws at runtime under .ScheduleParallel()
        }
        else
        {
            health.Value += health.BaseRegenRate * DeltaTime;
        }
    }
}
```

**Good — two jobs, `[WithAll]`/`[WithNone]`-scoped queries, direct `Execute` parameters:**
```csharp
[BurstCompile]
[WithNone(typeof(RegenBoostComponent))]
public partial struct HealthRegenJob : IJobEntity
{
    public float DeltaTime;

    public void Execute(ref HealthComponent health)
    {
        health.Value += health.BaseRegenRate * DeltaTime;
    }
}

[BurstCompile]
[WithAll(typeof(RegenBoostComponent))]
public partial struct HealthRegenBoostedJob : IJobEntity
{
    public float DeltaTime;

    public void Execute(ref HealthComponent health, ref RegenBoostComponent boost)
    {
        health.Value += boost.Rate * DeltaTime;
        boost.RemainingTime -= DeltaTime;
    }
}
```

**Chain the split jobs when they share a component type that at least one of them writes** — pass each job's handle to the next:

```csharp
// Both jobs write HealthComponent, so they must be chained even though their queries never overlap.
JobHandle regenHandle = new HealthRegenJob { DeltaTime = deltaTime }.ScheduleParallel(state.Dependency);
JobHandle boostedHandle = new HealthRegenBoostedJob { DeltaTime = deltaTime }.ScheduleParallel(regenHandle);
state.Dependency = boostedHandle;
```

- **Mutually exclusive queries do not exempt the jobs.** They make the order irrelevant to the result, but the job safety system tracks access per component type, not per entity or chunk, so it still requires the chain. Scheduling both jobs from the same input `JobHandle` throws `InvalidOperationException` (`The previously scheduled job X writes to the ComponentTypeHandle<T> ...`) when the second job is scheduled.
- **`JobHandle.CombineDependencies` does not replace the chain.** It only makes later work wait for both jobs; the exception is thrown earlier, when the second job is scheduled.
- **Each job still runs in parallel across its own chunks.** Only overlap between the jobs is lost.
- **Independent scheduling is the exception.** Jobs may be scheduled from the same input `JobHandle` and combined with `JobHandle.CombineDependencies` only when every component type they share is read-only in all of them, and they share no `EntityCommandBuffer` or raw `NativeContainer` writer (see [Pattern 2](#pattern-2--chaining-separately-scheduled-jobs-that-share-a-written-nativecontainer-or-component-type)).

The exception only appears when both queries match entities in the same tick, and only in the Editor or in builds with safety checks enabled. See `unity-ecs-testing-standards.md` for the test every such system needs.

Default to `.ScheduleParallel()`. Dropping to `.Schedule()` or `.Run()` requires a written justification comment at the call site.

---

## Shared Writers and Deferred Job Completion

When more than one scheduled job touches a writer, component type, or dependency shared across jobs, three mechanically distinct bugs show up, and they are easy to conflate because they present the same way: code that works in the common case and only breaks (or silently regresses) once scheduling timing or entity counts line up a particular way. Treat them as three separate rules, not one — the fix for one does not fix another, and a single system can need more than one of them at once.

**Why these are easy to miss in review:**
- Pattern 1 and Pattern 2 are usually silent unless a query actually matches entities on both sides in the same tick, so a reviewer scanning the diff in isolation sees correct-looking code.
- Pattern 3 never throws at all — it's a pure performance regression, not a correctness bug, so it won't show up as a test failure either.
- All three surface around the same visual cue: a `.Complete()` immediately following a schedule call, or more than one `.AsParallelWriter()` / `.ScheduleParallel()` touching the same container or component type in one system. When you see that shape, stop and ask which of these three patterns apply before assuming the existing code is fine.

### Pattern 1 — Reusing a Single `EntityCommandBuffer.ParallelWriter` Per Tick

`EntityCommandBuffer.AsParallelWriter()` claims/checks the ECB's own safety handle **on every call**. Calling it a second time in the same tick while an earlier-vended writer's job is still in flight throws at runtime. Jobs that share an ECB need **both** of these fixes:

1. **Acquire the writer once.** Call `.AsParallelWriter()` exactly **once** per tick, store the result in a local, and pass that same value to every job that needs it. A second call while an earlier job is still in flight throws, even if the jobs would be chained.
2. **Chain every job that uses that writer.** Scheduling two of them from the same input `JobHandle` throws, even if they share no component types. This is the same rule as [Pattern 2](#pattern-2--chaining-separately-scheduled-jobs-that-share-a-written-nativecontainer-or-component-type).

**Bad — `AsParallelWriter()` called once per job; throws if `FooInstantJob`'s job is still running when `FooGradualJob`'s call happens, even though the jobs are chained:**
```csharp
JobHandle instantHandle = new FooInstantJob { Ecb = ecb.AsParallelWriter() }.ScheduleParallel(state.Dependency);
JobHandle gradualHandle = new FooGradualJob { Ecb = ecb.AsParallelWriter() }.ScheduleParallel(instantHandle);
```

**Good — acquire the writer once, reuse the same value, and chain the jobs that use it:**
```csharp
var ecbWriter = ecb.AsParallelWriter();
JobHandle instantHandle = new FooInstantJob { Ecb = ecbWriter }.ScheduleParallel(state.Dependency);
JobHandle gradualHandle = new FooGradualJob { Ecb = ecbWriter }.ScheduleParallel(instantHandle);
```

### Pattern 2 — Chaining Separately-Scheduled Jobs That Share a Written `NativeContainer` or Component Type

This is the general chaining rule. It covers `EntityCommandBuffer` writers, raw `NativeContainer` writers, and component types alike; reusing a single writer (Pattern 1) is an extra requirement for ECBs, not an alternative to chaining. A `NativeParallelHashMap`/`NativeParallelMultiHashMap`'s `ParallelWriter` supports concurrent writes from worker threads within one `Schedule` call, but the job safety system still requires separately scheduled jobs that write the same container to be chained — scheduling two unrelated jobs off the same input `JobHandle` (even if each calls `.AsParallelWriter()` on its own) throws `InvalidOperationException`: `"previously scheduled job X writes to ... you must include it as a dependency of the newly scheduled job."` The fix here is to chain the schedule calls themselves.

**The same rule and fix apply to component types accessed through `IJobEntity` or `IJobChunk`.** If two jobs share a component type and at least one of them writes it, chain them, even when their queries can never match the same entity. See [Optional Components — Split Jobs by Query, Not by Lookup](#optional-components--split-jobs-by-query-not-by-lookup) for the full rule, a component example, and when independent scheduling is allowed. The examples below show the raw-container case.

**Bad — both scheduled from the same `state.Dependency`, no relation to each other:**
```csharp
JobHandle a = new FooJob { Map = map.AsParallelWriter() }.ScheduleParallel(state.Dependency);
JobHandle b = new BarJob { Map = map.AsParallelWriter() }.ScheduleParallel(state.Dependency);
```

**Good — `b` depends on `a`. Each job still gets its own `AsParallelWriter()` call; query mutual-exclusivity (if applicable) makes the actual write order irrelevant, so this is safe:**
```csharp
JobHandle a = new FooJob { Map = map.AsParallelWriter() }.ScheduleParallel(state.Dependency);
JobHandle b = new BarJob { Map = map.AsParallelWriter() }.ScheduleParallel(a);
```

**Pattern 1's fix and Pattern 2's fix are not interchangeable.** Reusing one writer does nothing for the missing-dependency failure, and chaining schedule calls does nothing for the repeated-`AsParallelWriter()` failure. Which fixes apply depends on what the jobs share: every shared writer or written component type needs the chain, and a shared ECB needs the single writer acquisition **as well**. Raw `NativeContainer` writers do not need the single acquisition — each chained job can call `.AsParallelWriter()` itself, as in the example above.

### Pattern 3 — Deferring `JobHandle` Completion for Cross-System Raw-Container Pipelines

This pattern is unrelated to writer acquisition entirely — it's about when a produced `JobHandle` gets completed. Raw `NativeContainer`s stored on singleton `IComponentData` and shared as scratch state across multiple systems/phases (e.g. a Demand → Allocate → Apply pipeline) sit outside Unity's automatic per-`ComponentType` job-dependency tracking (`ComponentDependencyManager`), because jobs access the container directly rather than through `ComponentTypeHandle`/`ComponentLookup`/`EntityQuery`.

A first-pass fix is to call `state.Dependency.Complete()` at the end of the producing system's `OnUpdate`, immediately after scheduling. This works, but forces a hard main-thread stall the instant the jobs are scheduled, discarding the parallelism the jobs were scheduled for and serializing every system that runs afterward in the same group update.

**The correct fix:** give the singleton component holding the raw container a `public JobHandle WriteHandle` field tracking "the most recent job known to read or write this container." Downstream systems combine that stored handle into their own job's input dependency (`JobHandle.CombineDependencies(state.Dependency, theMap.WriteHandle)`) instead of relying on a prior `.Complete()`, and write their own produced handle back into that field before returning — including read-only jobs, so a later clear correctly waits on reads too. The only legitimate `.Complete()` calls on that handle are immediately before the container is next cleared/reused (typically at the top of the producing system's next `OnUpdate`, by which point a full tick's worth of other systems has run, so the wait is nearly always a no-op), and in `OnDestroy` before disposing the container.

**Bad — hard stall the instant jobs are scheduled; every later system in this update blocks behind it:**
```csharp
public void OnUpdate(ref SystemState state)
{
    var map = SystemAPI.GetSingletonRW<FooMapComponent>();
    map.ValueRW.Map.Clear();
    state.Dependency = new FooWriteJob { Map = map.ValueRW.Map.AsParallelWriter() }.ScheduleParallel(state.Dependency);
    state.Dependency.Complete(); // <-- forces the stall right here
}
```

**Good — `FooMapComponent.WriteHandle` is a `JobHandle` field. Complete happens lazily, right before the next reuse, not right after scheduling:**
```csharp
public void OnUpdate(ref SystemState state)
{
    var map = SystemAPI.GetSingletonRW<FooMapComponent>();
    map.ValueRW.WriteHandle.Complete(); // completes *last* tick's handle — nearly always already done
    map.ValueRW.Map.Clear();
    JobHandle produced = new FooWriteJob { Map = map.ValueRW.Map.AsParallelWriter() }.ScheduleParallel(state.Dependency);
    map.ValueRW.WriteHandle = produced;
    state.Dependency = produced;
}
```

A downstream system reading the same map combines `WriteHandle` instead of relying on a prior `.Complete()`:
```csharp
public void OnUpdate(ref SystemState state)
{
    var fooMap = SystemAPI.GetSingletonRW<FooMapComponent>();
    JobHandle inputDeps = JobHandle.CombineDependencies(state.Dependency, fooMap.ValueRW.WriteHandle);
    JobHandle produced = new BarReadJob { Map = fooMap.ValueRW.Map }.ScheduleParallel(inputDeps);
    fooMap.ValueRW.WriteHandle = produced; // this system read it too — mark it, so the next clear waits on this read
    state.Dependency = produced;
}
```

This rule scopes specifically to raw containers outside automatic dependency tracking. Ordinary `IComponentData` field access through the normal query mechanism does not need this pattern — the ECS world already handles that dependency chaining **between systems**, through `state.Dependency`. It does not chain jobs that one system schedules with explicit handles in the same `OnUpdate`; those follow [Pattern 2](#pattern-2--chaining-separately-scheduled-jobs-that-share-a-written-nativecontainer-or-component-type).

### Retroactive Audit Guidance

If you encounter an existing `.Complete()` call, a repeated `.AsParallelWriter()` call, or multiple jobs sharing one container's writer or a written component type while working in a package — even on an unrelated task — pause and check which of these three patterns apply. Flag it or fix it rather than silently leaving a known-suboptimal or fragile pattern in place.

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
