# C# Coding Standards

These standards apply to all C# in this package, regardless of which AI agent is implementing. All implementing agents must follow these rules.

---

## Naming Conventions

| Identifier | Convention | Example |
|------------|-----------|---------|
| Classes, Structs, Methods, Properties, Public Fields | `PascalCase` | `public float EnergyStore;` |
| Private / protected fields | `_camelCase` | `private float _internalTimer;` |
| Constants, Enum members | `SCREAMING_SNAKE_CASE` | `const float MAX_ENERGY = 100.0f;` |
| Method parameters, local variables | `camelCase` | `float deltaTime` |
| **snake_case** | **PROHIBITED** | Never use for any C# identifier |

### Acronyms and Abbreviations

**Acronyms are prohibited** in identifier names. They require the reader to have contextual knowledge that is not present in the identifier itself — forcing them to read XML comments or surrounding code to understand what the variable means. Write the full word.

```csharp
// Bad — acronym
float HP;
float3 NPC;
int DMG;

// Good — full words
float HitPoints;
float3 NonPlayerCharacter;
int Damage;
```

**Abbreviations are strongly discouraged** but tolerated when the full name would be unreasonably long and the abbreviation is unambiguous in context. When an abbreviation is used, document the full meaning in the `<summary>` XML comment.

```csharp
// Tolerated only when the full name is excessive and meaning is clear from context
float Vel;   // tolerable if documented
float3 Dir;  // tolerable if documented

// Always preferred
float Velocity;
float3 Direction;
```

When in doubt, spell it out.

---

## XML Documentation

Every **public member** — classes, structs, methods, properties, and fields — must have a triple-slash `///` XML doc comment.

### Fields and Properties

Must have a `<summary>` that describes what is being represented. Include the unit of measurement where applicable.

```csharp
/// <summary>
/// Normalized moisture level of the soil. Range: 0 (bone dry) to 1 (saturated).
/// </summary>
public float MoistureLevel;
```

Do not write trivial summaries that restate the variable name (e.g., "The moisture level" for `MoistureLevel`).

### Methods

| Tag | Requirement |
|-----|-------------|
| `<summary>` | High-level description of what the method does (required) |
| `<param>` | One entry per parameter (required) |
| `<remarks>` | The "why" and any mathematical formulas in LaTeX (required for all simulation logic) |
| `<example>` | Usage snippet (required for non-obvious utility methods) |

```csharp
/// <summary>
/// Computes photosynthetic efficiency using a Gaussian response curve.
/// </summary>
/// <param name="sunlightHours">Actual hours of sunlight available today.</param>
/// <param name="idealHours">The plant's ideal daily sunlight exposure in hours.</param>
/// <param name="stabilityRange">The plant's tolerance range around the ideal, in hours.</param>
/// <returns>Efficiency value in the range [0, 1].</returns>
/// <remarks>
/// Models the plant's diminishing return as light deviates from its optimum:
/// $$\eta = e^{-\frac{(h - \mu)^2}{2\sigma^2}}$$
/// where $h$ is actual hours, $\mu$ is ideal hours, and $\sigma$ is the stability range.
/// </remarks>
public static float ComputeEfficiency(float sunlightHours, float idealHours, float stabilityRange) { ... }
```

**Prohibited:** Do not use `//` double-slash comments for public-facing documentation. Use `///` only.

**Prohibited:** Do not reference "AI Specs," the spec pipeline, spec file names/IDs, or any other artifact of the authoring workflow (see `spec-workflow.md`) inside XML doc comments. `<summary>`, `<remarks>`, and every other tag describe what the member does for a reader of the code — they are not a place to note which spec introduced it, that it was AI-generated, or how the pipeline works. If provenance needs to be recorded, it belongs in the spec's `## Post-Implementation Notes`, not in code.

```csharp
// Bad — references the internal spec pipeline
/// <summary>
/// Normalized moisture level of the soil, added per AI Spec 0042.
/// </summary>
public float MoistureLevel;

// Good — describes the member itself
/// <summary>
/// Normalized moisture level of the soil. Range: 0 (bone dry) to 1 (saturated).
/// </summary>
public float MoistureLevel;
```

This file covers only general-purpose XML doc conventions. Before writing documentation comments, also check any other currently relevant standards/rules files for more nuanced XML documentation guidance specific to that domain.

---

## Formatting

- **Braces:** Allman style — opening brace on a new line
- **Indentation:** 4 spaces (no tabs)

```csharp
public void OnUpdate()
{
    if (condition)
    {
        DoWork();
    }
}
```

---

## Performance — Math Optimizations

Prefer cheaper equivalent operations whenever the full-precision result is not required. These apply in any hot path — ECS jobs, Burst-compiled code, or tight loops.

### Avoid Square Root for Comparisons

`math.distance()` and `math.length()` both call `sqrt` internally. When you only need to compare the result against a threshold, use the squared variants and square the threshold instead.

```csharp
// Bad — computes sqrt unnecessarily
if (math.distance(a, b) < radius) { ... }

// Good — no sqrt
if (math.distancesq(a, b) < radius * radius) { ... }

// Same rule applies to length
if (math.lengthsq(v) < minSpeed * minSpeed) { ... }
```

### Replace Division with Reciprocal Multiplication

Division is significantly more expensive than multiplication. When dividing by the same value more than once, or when dividing inside a loop, compute the reciprocal once and multiply.

```csharp
// Bad
float a = x / divisor;
float b = y / divisor;

// Good
float inv = math.rcp(divisor); // or 1f / divisor
float a = x * inv;
float b = y * inv;
```

### Use `x * x` Instead of `math.pow(x, 2)`

`math.pow` is a general-purpose function with significant overhead for the common case of squaring. Prefer explicit multiplication.

```csharp
// Bad
float sq = math.pow(value, 2f);

// Good
float sq = value * value;
```

### Use `math.mad()` for Multiply-Add

`math.mad(a, b, c)` computes `a * b + c`. On hardware that supports FMA (fused multiply-add — which is effectively all modern targets), this executes as a single instruction with one rounding step instead of two, giving both a throughput and precision benefit.

```csharp
// position += velocity * deltaTime
float3 newPos = math.mad(velocity, deltaTime, position);
```

Most useful in tight numerical loops — physics integration, interpolation, accumulated sums.

### Branchless Selection with `math.select()`

Branches in Burst-compiled jobs inhibit SIMD vectorization. Replace simple conditional assignments with `math.select()`, which compiles to a conditional move instruction (no branch, no pipeline stall).

```csharp
// math.select(falseValue, trueValue, condition)
// Note: argument order is the reverse of a ternary — false comes first.

// Bad — branch in hot path
float result = condition ? a : b;

// Good — branchless
float result = math.select(b, a, condition);
```

`math.select` also works on `float3`, `bool3`, etc., selecting per-component — particularly useful when processing multiple entities in a single job.

### Avoid Redundant Normalization

`math.normalize()` includes a `sqrt` and a division. Cache the normalized form if it is reused, and skip normalization entirely when you already know the vector is unit-length.

```csharp
// Bad — normalizes twice
float3 dir1 = math.normalize(v);
float3 dir2 = math.normalize(v);

// Good — normalize once
float3 dir = math.normalize(v);
```

### Bitwise Tricks for Powers of Two

For integer power-of-two operations, bitwise equivalents are faster than arithmetic operators and are Burst-friendly.

| Operation | Arithmetic | Bitwise equivalent |
|-----------|------------|--------------------|
| Divide by 2ⁿ | `x / (1 << n)` | `x >> n` |
| Modulo by 2ⁿ | `x % (1 << n)` | `x & ((1 << n) - 1)` |
| Multiply by 2ⁿ | `x * (1 << n)` | `x << n` |
| Check even | `x % 2 == 0` | `(x & 1) == 0` |

---

## Unit Tests

### Framework

Use the Unity Test Framework (Unity Test Runner). Tests live in `Tests/EditMode/` or `Tests/PlayMode/` under the appropriate `.asmdef`.

### Pattern

Strictly follow **AAA** (Arrange / Act / Assert). Use inline comments to label each section.

```csharp
[Test]
public void OnUpdate_IdealSunlight_MaxEfficiencyEnergyGain()
{
    // Arrange
    var plant = new PlantComponent { SunIdeal = 8f, SunStability = 2f };
    var state = new PlantStateComponent { EnergyStore = 0f };

    // Act
    float result = PhotosynthesisSystem.ComputeGain(plant, 8f, 1.0f);

    // Assert
    Assert.That(result, Is.EqualTo(40f).Within(0.001f));
}
```

### Naming Convention

`MethodName_StateUnderTest_ExpectedBehavior`

- **MethodName** — exact name of the function or logic block being tested
- **StateUnderTest** — the condition or inputs (e.g., `ZeroSunlight`, `MaxNitrogen`, `SenescenceStage`)
- **ExpectedBehavior** — what the assertion verifies (e.g., `NoEnergyGained`, `ClampsToZero`, `EntityDestroyed`)

### Quality Bar

- Tests must be **isolated** — use fresh struct instances or mock data; no shared global state
- Tests must cover **edge cases** — always test the zero and max bounds of any Gaussian curve
- Float comparisons must use `Assert.That(actual, Is.EqualTo(expected).Within(0.001f))`
