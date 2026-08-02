# Java Coding Standards

These standards apply to all Java code in Fabric mod projects, regardless of which AI agent is implementing. They are the Java counterpart to `coding-standards.md` (C#) — mirroring its conventions wherever Java allows, and adapting where the language or the Minecraft/Fabric runtime forces a difference. All implementing agents must follow these rules.

---

## Naming Conventions

| Identifier | Convention | Example |
|------------|-----------|---------|
| Classes, Interfaces, Enums, Records | `PascalCase` | `public class PlantGrowthComponent` |
| Methods, local variables, method parameters | `camelCase` | `float deltaTime` |
| Private / protected fields | `_camelCase` | `private float _internalTimer;` |
| Public fields (rare — prefer accessors, see below) | `PascalCase` | `public static final Item MAGIC_WAND` *(constant — see Constants row)* |
| Constants (`static final`), enum constants | `SCREAMING_SNAKE_CASE` | `static final float MAX_ENERGY = 100.0f;` |
| Packages | all-lowercase, no underscores, no camelCase | `com.onthehillstudios.<modid>.block` |
| Type parameters (generics) | single uppercase letter, or `PascalCase` for a descriptive name | `T`, `TState` |
| **snake_case for any identifier other than a package name** | **PROHIBITED** | Never use for a class, method, field, or local variable |

This mirrors the C# standard's shape (`PascalCase` for types/methods, `_camelCase` for private fields, `SCREAMING_SNAKE_CASE` for constants) rather than defaulting to the more common plain-`camelCase`-private-field Java convention, so an engineer moving between an OTH Unity package and an OTH Fabric mod sees the same field-naming signal in both. Package names are the one mandatory exception — the JVM and Maven Central convention (all-lowercase, no underscores) is not a style choice, it is required for correct classloading and case-insensitive-filesystem safety.

### Public Fields — Prefer Accessors

Unlike the Unity C# standard (where `[SerializeField]` public/serialized fields are idiomatic and Inspector-driven), plain Java has no editor/reflection-driven field exposure to design for. Default to `private` fields with explicit getters (and setters only if mutation is genuinely needed), not public fields. The `PascalCase` public-field row above exists only for the narrow case of a `public static final` constant that is conventionally accessed as a field (e.g. a registered `Item`/`Block` instance held on a registry-holder class) — not for exposing general mutable state.

### Acronyms and Abbreviations

**Acronyms are prohibited** in identifier names, for the same reason as the C# standard: they require the reader to already know what they stand for. Write the full word.

```java
// Bad — acronym
int HP;
BlockPos NPC;
int DMG;

// Good — full words
int healthPoints;
BlockPos nonPlayerCharacterPosition;
int damage;
```

**Abbreviations are strongly discouraged** but tolerated when the full name would be unreasonably long and the abbreviation is unambiguous in context. Document the full meaning in the Javadoc `@param`/summary when an abbreviation is used.

```java
// Tolerated only when the full name is excessive and meaning is clear from context
float vel;   // tolerable if documented
Vec3d dir;   // tolerable if documented

// Always preferred
float velocity;
Vec3d direction;
```

When in doubt, spell it out.

---

## Javadoc

Every **public member** — classes, interfaces, methods, and fields (including public constants) — must have a Javadoc (`/** ... */`) comment. This is the direct counterpart of the C# `///` XML doc requirement.

### Fields

Must have a summary describing what is represented, including the unit of measurement where applicable.

```java
/**
 * Normalized moisture level of the soil. Range: 0 (bone dry) to 1 (saturated).
 */
public float moistureLevel;
```

Do not write trivial summaries that restate the field name (e.g., "The moisture level" for `moistureLevel`).

### Methods

| Tag | Requirement |
|-----|-------------|
| Summary (first sentence, no tag) | High-level description of what the method does (required) |
| `@param` | One entry per parameter (required) |
| `@return` | Required for any non-`void` method |
| `@throws` | One entry per checked or documented unchecked exception the caller should anticipate |
| `@implNote` | The "why," including any mathematical formulas — Java's standard tag for implementation-specific rationale, filling the role `<remarks>` plays in the C# standard |

Java has no Doxygen/JavaFX-style LaTeX rendering built into Javadoc. Where the C# standard requires LaTeX in `<remarks>`, write the formula in plain-text/ASCII math inside `@implNote` instead (e.g. `eta = e^(-(h - mu)^2 / (2 * sigma^2))`), and name the variables in the surrounding prose so the formula is unambiguous without rendering.

```java
/**
 * Computes photosynthetic efficiency using a Gaussian response curve.
 *
 * @param sunlightHours Actual hours of sunlight available today.
 * @param idealHours The plant's ideal daily sunlight exposure in hours.
 * @param stabilityRange The plant's tolerance range around the ideal, in hours.
 * @return Efficiency value in the range [0, 1].
 * @implNote Models the plant's diminishing return as light deviates from its optimum:
 *     eta = e^(-(h - mu)^2 / (2 * sigma^2))
 *     where h is sunlightHours, mu is idealHours, and sigma is stabilityRange.
 */
public static float computeEfficiency(float sunlightHours, float idealHours, float stabilityRange) { ... }
```

**Prohibited:** Do not use `//` line comments for public-facing documentation. Use `/** */` Javadoc only.

**Prohibited:** Do not reference "AI Specs," the spec pipeline, spec file names/IDs, or any other artifact of the authoring workflow (see `spec-workflow.md`) inside Javadoc. Javadoc describes what the member does for a reader of the code — it is not a place to note which spec introduced it, that it was AI-generated, or how the pipeline works. If provenance needs to be recorded, it belongs in the spec's `## Post-Implementation Notes`, not in code.

```java
// Bad — references the internal spec pipeline
/**
 * Normalized moisture level of the soil, added per AI Spec 0042.
 */
public float moistureLevel;

// Good — describes the member itself
/**
 * Normalized moisture level of the soil. Range: 0 (bone dry) to 1 (saturated).
 */
public float moistureLevel;
```

This file covers only general-purpose Javadoc conventions. Before writing documentation comments, also check `fabric-mod-standards.md` and `minecraft-gui-standards.md` for domain-specific documentation guidance.

---

## Formatting

- **Braces:** Allman style — opening brace on a new line. (Note: this deliberately diverges from the more common Java/Google-style convention of same-line braces, to match the studio's existing C# formatting standard.)
- **Indentation:** 4 spaces (no tabs)

```java
public void tick()
{
    if (condition)
    {
        doWork();
    }
}
```

---

## Performance

Prefer cheaper equivalent operations whenever the full-precision result is not required. These apply in any hot path — `tick()` methods, `render()` methods, event handlers that fire per-tick, or anything running once per entity/block per world tick.

### Avoid Square Root for Distance Comparisons

`Vec3d.distanceTo()` / `BlockPos` distance helpers call `Math.sqrt` internally. When you only need to compare against a threshold, use the squared variant and square the threshold instead.

```java
// Bad — computes sqrt unnecessarily
if (pos.getSquaredDistance(target) < radius * radius) { ... } // (already correct — contrast with below)

if (pos.distanceTo(target) < radius) { ... } // Bad — sqrt every call

// Good — no sqrt
if (pos.getSquaredDistance(target) < radius * radius) { ... }
```

### Avoid Allocation in Hot Paths

The JVM's garbage collector is forgiving compared to a hard real-time budget, but Minecraft's tick loop has a fixed 50ms budget shared across every mod, and allocation pressure shows up directly as GC pauses/stutter. In any method that runs every tick, every frame, or once per entity in a loop:

- Prefer a mutable, reused instance (`BlockPos.Mutable`, a cached `Vec3d`-like accumulator) over allocating a new immutable value each call, when the API offers a mutable variant.
- Do not build a new `List`/`Map`/`ArrayList` inside a per-tick method when a reusable, cleared-and-refilled collection field would do.
- Avoid autoboxing (`Integer`, `Double`, `Long`) in hot loops — use primitive arrays/loops, or a primitive-specialized collection library already in the project's dependencies, rather than `List<Integer>`.
- Avoid the Stream API (`IntStream`, `.stream().map(...)`, boxed lambdas) inside per-tick or per-entity hot paths — each stage typically allocates. Use a plain indexed loop instead. Streams are fine in one-time setup code (mod init, datagen, config parsing).

```java
// Bad — allocates a new BlockPos every iteration of a per-tick scan
for (int x = -range; x <= range; x++)
{
    for (int z = -range; z <= range; z++)
    {
        BlockPos scanPos = origin.add(x, 0, z); // new allocation per cell
        // ...
    }
}

// Good — one mutable cursor reused across the scan
BlockPos.Mutable cursor = new BlockPos.Mutable();
for (int x = -range; x <= range; x++)
{
    for (int z = -range; z <= range; z++)
    {
        cursor.set(origin.getX() + x, origin.getY(), origin.getZ() + z);
        // ...
    }
}
```

### Replace Division with Reciprocal Multiplication

Same rationale as the C# standard: division is more expensive than multiplication. When dividing by the same value more than once, or inside a loop, compute the reciprocal once.

```java
// Bad
float a = x / divisor;
float b = y / divisor;

// Good
float inv = 1f / divisor;
float a = x * inv;
float b = y * inv;
```

### Use `x * x` Instead of `Math.pow(x, 2)`

`Math.pow` is a general-purpose function with real overhead for the common case of squaring.

```java
// Bad
double sq = Math.pow(value, 2);

// Good
double sq = value * value;
```

### Cache Registry and Identifier Lookups

`Registry.get(Identifier)` and constructing a new `Identifier` are cheap individually but add up when called every tick or every frame across many entities/blocks. Resolve a registry entry once (e.g., in a static field, or during mod init) and reuse the resolved reference — never re-look-up the same fixed identifier inside a hot loop.

```java
// Bad — resolves the same registry entry every tick
public void tick()
{
    Item wand = Registries.ITEM.get(Identifier.of("onthehillstudios", "magic_wand"));
    // ...
}

// Good — resolved once, reused
private static final Item MAGIC_WAND = Registries.ITEM.get(Identifier.of("onthehillstudios", "magic_wand"));

public void tick()
{
    // use MAGIC_WAND directly
}
```

### Bitwise Tricks for Powers of Two

Same rule as the C# standard, same rationale.

| Operation | Arithmetic | Bitwise equivalent |
|-----------|------------|--------------------|
| Divide by 2ⁿ | `x / (1 << n)` | `x >> n` |
| Modulo by 2ⁿ | `x % (1 << n)` | `x & ((1 << n) - 1)` |
| Multiply by 2ⁿ | `x * (1 << n)` | `x << n` |
| Check even | `x % 2 == 0` | `(x & 1) == 0` |

### String Concatenation in Loops

Java `String` is immutable; repeated `+` concatenation inside a loop allocates a new `String` (and often an intermediate `StringBuilder`) every iteration. Use an explicit `StringBuilder` for anything built across more than a couple of iterations.

```java
// Bad — reallocates on every iteration
String result = "";
for (String part : parts)
{
    result += part;
}

// Good
StringBuilder result = new StringBuilder();
for (String part : parts)
{
    result.append(part);
}
```

---

## Unit Tests

### Framework

Use **JUnit 5** (`org.junit.jupiter`). Tests live under `src/test/java/`, mirroring the package of the class under test.

Most Minecraft/Fabric classes cannot be constructed outside a running game instance (they depend on a live `MinecraftServer`/`ClientWorld`/registry state). Structure production code so the testable logic — pure calculations, data transformations, algorithms — lives in plain classes/static methods with no Minecraft object dependencies, and is called from the thin Minecraft-facing layer (`Block`, `Item`, `Entity`, mixin, event callback). Test the plain logic directly; do not attempt to stand up a fake `World` to test a formula.

### Pattern

Strictly follow **AAA** (Arrange / Act / Assert). Use inline comments to label each section.

```java
@Test
void computeGain_idealSunlight_maxEfficiencyEnergyGain()
{
    // Arrange
    PlantComponent plant = new PlantComponent(8f, 2f);
    float sunlightToday = 8f;

    // Act
    float result = PhotosynthesisCalculator.computeGain(plant, sunlightToday, 1.0f);

    // Assert
    assertEquals(40f, result, 0.001f);
}
```

### Naming Convention

`methodName_stateUnderTest_expectedBehavior` — same shape as the C# `MethodName_StateUnderTest_ExpectedBehavior` convention, in `camelCase` per standard Java test-method casing.

- **methodName** — exact name of the function or logic block being tested
- **stateUnderTest** — the condition or inputs (e.g., `zeroSunlight`, `maxNitrogen`, `senescenceStage`)
- **expectedBehavior** — what the assertion verifies (e.g., `noEnergyGained`, `clampsToZero`, `throwsIllegalArgument`)

### Quality Bar

- Tests must be **isolated** — use fresh instances or mock data; no shared mutable static state between tests
- Tests must cover **edge cases** — always test the zero and max bounds of any bounded/curved calculation
- Float/double comparisons must use a delta: `assertEquals(expected, actual, 0.001f)` (JUnit 5) — never assert exact equality on a floating-point result
- Use Mockito (`org.mockito`) only to mock genuine collaborators (e.g., a config provider), not to fake out Minecraft engine internals — if a test needs to mock half of `net.minecraft.*` to run, the logic under test should be extracted into a plain class instead (see Framework above)
