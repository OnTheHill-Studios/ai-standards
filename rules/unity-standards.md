# Unity Standards

These standards apply to all Unity-related code in this package, regardless of which AI agent is implementing.

For ECS-specific conventions, see `unity-ecs-standards.md`. For UI Toolkit styling rules, see `unity-ui-toolkit-standards.md`. For UPM package layout, assemblies, and versioning, see `unity-package-standards.md`.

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

## Material Naming

All Unity materials follow prefix-based naming, broad-to-specific, PascalCase tokens separated by underscores. No spaces or special characters.

### Pattern

```
M_<Category>_<Descriptor>[_<Variant>][_<NN>]
```

Examples:

```
M_Env_Rock_Mossy_01
M_Prop_Crate_Wood
M_Char_Enemy_Goblin_Skin
M_UI_Panel_Glass
```

### Rules

- **Prefix:** `M_` for materials. `MI_` for material variants/instances in a shader-variant workflow.
- **Category:** broad group first (`Env`, `Prop`, `Char`, `UI`, `FX`) so `M_Env_` finds all environment materials and the Project window sorts logically.
- **Variant suffixes:** `_Transparent`, `_Emissive`, `_LOD1` etc. for functional variants.
- **Numbering:** zero-padded (`_01`, `_02`) so variations sort correctly.
- **Texture pairing:** material names must match their textures — `M_BrickWall` pairs with `T_BrickWall_Albedo`, `T_BrickWall_Normal`, etc.

When touching a legacy material that doesn't follow this convention, propose the compliant name and ask the project owner for approval to rename. Do not rename without that approval (renames risk breaking references — see Asset Safety above).

---

## Unity Version Reference

Before implementing any Unity API, verify the correct usage for the installed version. Package APIs change between major versions and training data may be stale.

- Check `Packages/manifest.json` for current package versions
- Consult the corresponding Unity documentation for those exact versions
- Do not assume API signatures or availability from prior knowledge

---

## OTH Brand Colors

See `brand-standards.md` for the full palette and JSON source URL. Use hex values from `palette.json` directly in USS files and wherever brand colors are needed.

For the Unity Editor color picker, a `.colors` preset file is also available in the same repo:
```
https://raw.githubusercontent.com/OnTheHill-Studios/brand-assets/master/Color%20Pallette/OnTheHill%20Color%20Pallette.colors
```

---

## Samples & Documentation (Unity Packages)

When a new feature is added to a Unity Package, create a sample that demonstrates it.

### Folder Name: `Samples/` vs `Samples~/`

The samples folder has two names depending on context:

| Context | Folder name | Why |
|---------|-------------|-----|
| Local development (package lives in `MyProject/Packages/`) | `Samples/` | Unity ignores tilde-prefixed folders when the package is on disk locally, so the folder must be visible for the editor to iterate on it |
| Distributed package (via Package Manager) | `Samples~/` | The tilde hides the folder from Unity's compiler until the user explicitly imports a sample |

**The `package.json` entry always references `Samples/` (no tilde) while developing.** Per Unity's UPM CLI recommendation, the tilde is a publish-time concern only — CI/CD handles renaming both the folder (`Samples/` → `Samples~/`) and the corresponding path inside `package.json` at build time before publishing. Never commit `Samples~/` to the repository, and never commit a `package.json` whose `samples` entry already contains the tilde; always commit `Samples/` and the tilde-free path.

### Folder Name: `Documentation/` vs `Documentation~/`

**Same convention, same reason.** `Documentation/` is not just a naming choice — it follows the identical tilde rule as `Samples/`, for the identical reason:

| Context | Folder name | Why |
|---------|-------------|-----|
| Local development (package lives in `MyProject/Packages/`) | `Documentation/` | Tilde-prefixed folders are invisible on disk locally, so the folder must be visible for the editor and authors to edit it |
| Distributed package (via Package Manager) | `Documentation~/` | The tilde hides the folder from Unity's compiler and keeps it out of the consumer's asset database, while Package Manager's "View documentation" button still finds `Documentation~/index.md` by convention |

**Always commit `Documentation/` (no tilde); never commit `Documentation~/`.** CI/CD renames `Documentation/` → `Documentation~/` at build time before publishing, the same step that renames `Samples/` → `Samples~/`. Unlike samples, there is no `package.json` entry to update — Package Manager finds `Documentation~/index.md` by convention alone. Do not commit a folder already named `Documentation~/`; it will be treated as already-published and the CI rename step will not run against it.

### Samples Need Their Own `.asmdef`

A visible `Samples/` folder is necessary but **not sufficient** for its scripts to compile. Unity only compiles loose scripts (scripts not covered by an asmdef) under `Assets/`. Anywhere under `Packages/`, every script must belong to an assembly definition — scripts in a `Samples/` folder without one are silently skipped by the compiler (the editor logs this quietly rather than erroring).

Every sample containing scripts must therefore have its own asmdef at the sample root:

- Name it `OnTheHill.<FeatureName>.Samples.<SampleName>` (e.g., `OnTheHill.AtmosphereZone.Samples.AtmosphereVisuals`).
- Reference the package's `Runtime` (and `Authoring`, if needed) asmdefs.
- Do not add it to the package's public API surface — samples reference the package, never the reverse.

Script-free samples (scenes, prefabs, UXML/USS only) do not need an asmdef.

### Structure

```
Samples/                    ← committed name (CI renames to Samples~/ on publish)
  <FeatureName>/
    README.md               ← walkthrough for setting up the sample scene manually
    OnTheHill.<Package>.Samples.<FeatureName>.asmdef  ← required if the sample has scripts
    <Scene>.uxml            ← UI layout (if UI is involved)
    <Scene>.uss             ← styles for the sample UI
    <Scripts>/              ← any MonoBehaviours or helper scripts for the sample
```

### What a Sample Must Include

- **README.md** — step-by-step instructions a developer follows to construct the sample scene from scratch in the Unity Editor. It should explain what they are building, why each step matters, and what they should observe when it runs correctly.
- **UXML** (if applicable) — the UI layout for the sample, using only scoped USS classes (see `unity-ui-toolkit-standards.md`).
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
