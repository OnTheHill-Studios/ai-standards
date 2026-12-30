# Unity ECS Testing Standards

These standards apply to every OnTheHill Unity ECS package with systems under test (e.g. `com.othstudios.ecs.durability`, `com.othstudios.ecs.nature.plants`). They govern how EditMode/PlayMode tests set up their ECS `World` and `ComponentSystemGroup`, via the shared `com.othstudios.ecs.testing` package, and the extra coverage required for systems that split work across several jobs. For general Unity test coverage requirements (how many tests, naming convention), see `unity-standards.md` and `coding-standards.md`. For package layout and assembly separation, see `unity-package-standards.md`.

`com.othstudios.ecs.testing` provides `EcsTestsFixture` and `EcsSystemGroupTestFixture<TGroup>`, modeled directly on Unity's own internal `Unity.Entities.Tests.ECSTestsFixture` pattern (a clean `World` created in `[SetUp]` and torn down in `[TearDown]`).

---

## Dependency: Tests-Only, Never Runtime/Authoring

Every package with ECS systems under test must add a `package.json` dependency on `com.othstudios.ecs.testing`. That dependency is referenced **only** from the package's `Tests/*.asmdef` files — `Tests/EditMode/OnTheHill.<FeatureName>.Tests.EditMode.asmdef` and/or `Tests/PlayMode/OnTheHill.<FeatureName>.Tests.PlayMode.asmdef` — and **never** from the `Runtime` or `Authoring` asmdef.

```json
// package.json
{
  "dependencies": {
    "com.othstudios.ecs.testing": "1.0.0"
  }
}
```

```json
// Tests/EditMode/OnTheHill.<FeatureName>.Tests.EditMode.asmdef
{
  "name": "OnTheHill.<FeatureName>.Tests.EditMode",
  "references": [
    "OnTheHill.<FeatureName>.Runtime",
    "OnTheHill.ECS.Testing",
    "Unity.Entities",
    "Unity.Entities.Tests"
  ]
}
```

This keeps the dependency invisible to Runtime-only consumers of the package:

- Unity excludes test assemblies from player builds regardless of what they reference, so a Runtime-only consumer never pulls `com.othstudios.ecs.testing` into a build just because the package that defines the tests depends on it.
- `com.othstudios.ecs.testing`'s own asmdef sets `"autoReferenced": false`, so nothing in a consuming project implicitly references it either — a project has to explicitly add it to a `Tests.*.asmdef`'s `references` array to use it.

A `Runtime` or `Authoring` asmdef referencing `com.othstudios.ecs.testing` is always wrong. There is no scenario where simulation or authoring code needs a test-fixture type.

---

## Fixture Inheritance Is Required

All EditMode/PlayMode tests exercising ECS systems must inherit from `EcsSystemGroupTestFixture<TGroup>` — directly, or via a package-specific subclass (see "Package-Specific Fixture Subclasses" below) — instead of hand-rolling `World`/`ComponentSystemGroup` setup in each test file's own `[SetUp]`.

```csharp
namespace OnTheHill.ECS.Locomotion.Tests
{
    public class SteeringSystemTests : EcsSystemGroupTestFixture<LocomotionSystemGroup>
    {
        [Test]
        public void OnUpdate_TargetInRange_MovesTowardTarget()
        {
            // World and LocomotionSystemGroup are already set up by the fixture.
        }
    }
}
```

Do not write a per-file `[SetUp]` that calls `new World(...)` and manually constructs a `ComponentSystemGroup`. That is exactly the pattern this rule replaces (see "Follow-Up: Migrate Existing Tests" below).

---

## `TGroup` Must Match the System-Under-Test's `[UpdateInGroup]` Exactly

The `TGroup` type argument passed to `EcsSystemGroupTestFixture<TGroup>` must be exactly the type named in the system(s)-under-test's own `[UpdateInGroup(typeof(...))]` attribute — never a generic stand-in like `SimulationSystemGroup`, unless a system genuinely declares that group.

```csharp
[BurstCompile]
[UpdateInGroup(typeof(LocomotionSystemGroup))]
public partial struct SteeringSystem : ISystem { ... }
```

```csharp
// Correct: TGroup matches SteeringSystem's own [UpdateInGroup]
public class SteeringSystemTests : EcsSystemGroupTestFixture<LocomotionSystemGroup> { ... }
```

```csharp
// Wrong: SteeringSystem never declares SimulationSystemGroup
public class SteeringSystemTests : EcsSystemGroupTestFixture<SimulationSystemGroup> { ... }
```

**Why this is a hard rule and not a style preference:** `ComponentSystemGroup.ComputeSystemOrdering` only honors a system's `OrderFirst`/`OrderLast` flags when the group instance performing the sort matches the type named in that system's own `[UpdateInGroup]` attribute. Using the wrong group type in a test does not error or warn — it silently produces undefined system ordering, so a test can pass while validating nothing about the real ordering behavior the system depends on in production.

This is the same class of misconfiguration Unity does warn about for `[UpdateBefore]`/`[UpdateAfter]` cross-references that aren't in the same group instance, via `ComponentSystemSorter.WarnAboutAnySystemAttributeBadness`. There is no equivalent warning for `OrderFirst`/`OrderLast` mismatches — the tooling will not catch it for you, which is why this has to be a written rule.

---

## Package-Specific Fixture Subclasses

Each package should provide its own thin fixture subclass layered on top of the shared generic base for package-specific conveniences — e.g. that package's own `EntityCommandBufferSystem` wiring, or common entity-creation helpers used across its test files.

```csharp
namespace OnTheHill.ECS.Nature.Plants.Tests
{
    public class NaturePlantsTestFixture : EcsSystemGroupTestFixture<NaturePlantsSystemGroup>
    {
        protected Entity CreateTestPlant(float growthRate)
        {
            var entity = EntityManager.CreateEntity();
            EntityManager.AddComponentData(entity, new PlantGrowthRate { Value = growthRate });
            return entity;
        }
    }
}
```

These package-specific helpers belong in the consuming package's own `Tests/` folder — never in `com.othstudios.ecs.testing`. Keep the shared testing package generic and package-agnostic; it should only ever know about `Unity.Entities` types, never about any OTH package's components or systems.

---

## Split-Query Systems Need a Test Where Every Query Matches

Any system that schedules more than one job over split queries (see "Optional Components — Split Jobs by Query, Not by Lookup" in `unity-ecs-standards.md`) must have at least one test in which **every** query matches at least one entity in the same tick. This is in addition to the per-system coverage required by `unity-standards.md`.

```csharp
[Test]
public void OnUpdate_BoostedAndUnboostedEntitiesInSameTick_RegeneratesBoth()
{
    // Arrange: one entity per query, so both jobs have work in the same tick.
    Entity unboosted = EntityManager.CreateEntity();
    EntityManager.AddComponentData(unboosted, new HealthComponent { Value = 10f, BaseRegenRate = 1f });

    Entity boosted = EntityManager.CreateEntity();
    EntityManager.AddComponentData(boosted, new HealthComponent { Value = 10f, BaseRegenRate = 1f });
    EntityManager.AddComponentData(boosted, new RegenBoostComponent { Rate = 5f, RemainingTime = 10f });

    // Act: update the system group once. Assert: both entities regenerated at their own rate.
}
```

**Why:** split jobs that share a written component type, an `EntityCommandBuffer` writer, or a raw `NativeContainer` writer must be chained, and a missing chain only throws when both queries match entities in the same tick. Tests that use one kind of entity at a time cannot catch this bug, however many of them there are.

---

## Follow-Up: Migrate Existing Tests

Not required to happen automatically as part of adopting this rule, but flagged as a followup: every existing test file in every OnTheHill ECS package that currently hand-constructs a `ComponentSystemGroup` should be migrated to the `EcsSystemGroupTestFixture<TGroup>` pattern. The old hand-rolled pattern is exactly what caused the ordering bug motivating this rule, so any test still using it is a candidate for a future spec.
