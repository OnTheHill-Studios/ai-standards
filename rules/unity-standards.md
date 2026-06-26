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

---

## Testing

Tests must use the Unity Test Framework. See `coding-standards.md` for naming convention and AAA pattern.

### Required Coverage Per System

For every new ECS System, write exactly:

- **1 Happy Path test** — normal operation with ideal inputs
- **2 Boundary/Limit tests** — test zero and maximum bounds
- **1 Negative/Toxicity test** — invalid or extreme input that must not crash or produce `NaN`
