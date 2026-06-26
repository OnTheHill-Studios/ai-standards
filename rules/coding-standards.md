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
