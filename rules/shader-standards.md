# HLSL & .shader Standards

These standards apply to all HLSL (`.hlsl`, `.cginc`, `.compute`) and Unity `.shader` files in this package, regardless of which AI agent is implementing. For general Unity rules see `unity-standards.md`; for C# conventions see `coding-standards.md`.

---

## Comment & Documentation Conventions

### There Is No Standard Doc-Comment Tool for HLSL

Unlike C# (`///` XML comments, parsed by Visual Studio/Rider into IntelliSense tooltips) or Python (docstrings, parsed by IDEs and Sphinx), **HLSL and Unity `.shader` files have no consistent, widely-adopted doc-comment standard**. There is no equivalent of Doxygen-for-HLSL that ships with the tooling most of the industry uses:

- The HLSL compiler (FXC/DXC) discards all comments during preprocessing — nothing about them is retained, parsed, or exposed anywhere.
- Editor tooling (Visual Studio Shader Tools, the VS Code HLSL extension, Rider's shader support) provides syntax highlighting and basic member completion, but does **not** parse comments into hover documentation the way C# XML comments do.
- Doxygen *can* be configured with a custom filter to treat HLSL like C, but this is not commonly set up in game studios and nothing in this project relies on it.

**This means writing descriptor comments in HLSL/.shader code is a matter of discipline, not tooling enforcement.** No IDE will complain if a function is undocumented, and no hover tooltip will reward you for documenting it. Despite that lack of tooling support, **we still write descriptor comments for every non-trivial function, cbuffer, struct, and pass** — the payoff is a human reading the file later (including an AI agent picking up the work mid-stream), not an IntelliSense popup. Treat the comment as the documentation, because in HLSL, the comment *is* the entire documentation system.

### File Header

Every `.hlsl` and `.shader` file starts with a block comment describing its purpose, at a glance:

```hlsl
// ============================================================================
// FoliageWind.hlsl
// Vertex displacement for wind-driven foliage sway. Consumed by
// Shader/Foliage/S_Foliage_Wind.shader (Forward + Depth passes).
// ============================================================================
```

### Function Header Comments

Use a Doxygen-style block above every function, even though no tool parses it. Consistency here matters more than the specific tags — pick this shape and stick to it:

```hlsl
/**
 * Computes wind-driven vertex displacement using a per-instance phase offset
 * so that adjacent foliage instances don't sway in lockstep.
 *
 * @param positionOS   Object-space vertex position.
 * @param windStrength Wind intensity in the range [0, 1].
 * @param phaseOffset  Per-instance phase, in radians, to desynchronize sway.
 * @return Object-space position with wind displacement applied.
 */
float3 ApplyWindDisplacement(float3 positionOS, float windStrength, float phaseOffset)
{
    ...
}
```

### cbuffer / Constant Buffer Fields

Every field in a `cbuffer` (or `ConstantBuffer<T>`) gets an inline comment describing what it represents, its unit, and its expected range — this data crosses the CPU/GPU boundary and is often the least self-explanatory part of a shader.

```hlsl
cbuffer FoliageWind : register(b1)
{
    float _WindStrength;   // Wind intensity, 0 (still) to 1 (max sway).
    float _WindFrequency;  // Oscillations per second.
    float3 _WindDirection; // World-space direction, expected normalized.
};
```

### Struct Fields & Semantics

Comment non-obvious semantics and any packing tricks — these are a common source of confusion since HLSL semantics (`TEXCOORD0`, `SV_POSITION`) don't self-document what's actually stored there.

```hlsl
struct Varyings
{
    float4 positionCS : SV_POSITION;
    float3 normalWS   : TEXCOORD0;
    float4 tangentWS  : TEXCOORD1; // xyz = tangent, w = bitangent sign
    float2 uv         : TEXCOORD2;
};
```

### Section Dividers

For files with multiple passes or logical sections, use a consistent divider comment to make the structure scannable:

```hlsl
// ---------------------------------------------------------------------------
// Vertex Shader
// ---------------------------------------------------------------------------
```

### Comment the "Why," Not Just the "What"

This matters more in shader code than almost anywhere else in the codebase. Shader math is frequently non-obvious even when each line is individually simple — an approximation, a magic constant, a branch avoided for GPU occupancy reasons, or an ordering dependency between passes. Document the reasoning:

```hlsl
// Using a 2-term Fresnel approximation instead of the full Schlick term —
// visually indistinguishable at our LOD distances and saves 2 ALU ops
// per-pixel on this pass, which runs on the full screen.
float fresnel = pow(1.0 - saturate(dot(N, V)), 2.0);
```

---

## Performance: Comments and Variable Names Have No Runtime Cost

**Comments and descriptive variable names do not affect shader performance in any way.** This is worth stating explicitly because shader code is conventionally terse and acronym-heavy, and it's a reasonable but incorrect assumption that this exists for performance reasons.

### Why This Is Safe

Comments are stripped during preprocessing, before compilation even begins. Variable and identifier names exist only during parsing and compilation — once FXC/DXC (or Unity's shader compiler) produces bytecode/GPU ISA, there is no trace of source-level names or comments left. The compiled output for:

```hlsl
float3 N = normalize(input.normalWS);
```

and

```hlsl
float3 SurfaceNormalDirectionWorldSpace = normalize(input.normalWS);
```

is byte-for-byte identical. The same is true regardless of how many comment lines surround either statement. There is no shader file size limit, no runtime parsing step, and no register or instruction cost tied to naming or commenting — this is true of essentially all compiled languages, not something unique to HLSL.

The one caveat: debug symbol data (used by tools like PIX or RenderDoc to show source-mapped variable names) can embed identifier names, but this is opt-in debug-build tooling, is stripped from release shader builds, and has no effect on execution — only on debug tooling's inspector view.

### Then Why Is Shader Code So Acronym-Heavy?

The convention (`N`, `L`, `V`, `H`, `R`, `T`, `B` for normal/light/view/half/reflection/tangent/bitangent, `NoL` for `dot(N, L)`, etc.) exists for reasons unrelated to performance:

- **It mirrors the math.** Lighting equations are published and taught using single-letter vector notation (this is the notation in the original Cook-Torrance, Schlick, and GGX papers). Using `N·L` in code that implements `N·L` from a paper keeps the code visually traceable back to the source math — a long, descriptive name would obscure the correspondence between the formula and the implementation.
- **Dense vector math is more readable terse.** An expression like `dot(N, L) * dot(N, V) / (dot(N, H) * dot(V, H))` is scannable at a glance; substituting full words makes multi-term formulas wrap across lines and actually harder to parse visually, not easier.
- **Cross-engine/cross-paper convention.** HLSL, GLSL, Cg, and Metal shading language snippets are routinely ported between engines and copied from academic papers and blog posts. The terse letter convention is a shared "dialect" across all of these, so recognizable naming aids porting and cross-referencing far more than engine-specific descriptive names would.

None of this is a performance justification — it's a legibility and domain-notation convention specific to the math-heavy parts of shader code. It does **not** extend to naming everything else in a shader file: cbuffer fields, function names, struct fields, and non-math locals should still follow descriptive naming per the `coding-standards.md` guidance where it doesn't conflict with an established math notation (e.g., prefer `_WindStrength` over `_WS`, but `N`/`L`/`V` are fine inside a lighting function that is directly implementing a referenced formula).

When in doubt, comment the terse math variables once at their declaration (`float3 N = normalize(...); // surface normal`) so a reader unfamiliar with the convention isn't blocked.
