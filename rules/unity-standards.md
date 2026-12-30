# Unity Standards

These standards apply to all Unity-related code in this package, regardless of which AI agent is implementing.

For ECS-specific conventions, see `unity-ecs-standards.md`. For UI Toolkit styling rules, see `unity-ui-toolkit-standards.md`. For UPM package layout, assemblies, and versioning, see `unity-package-standards.md`.

---

## General Unity Rules

- Never use `GameObject.Find` or `GetComponent` in iterative loops
- Prefer `[SerializeField]` for Inspector visibility of private fields

---

## AddComponentMenu Placement

**Every `MonoBehaviour` — regardless of package, feature, or whether it's ECS-related — must carry an `[AddComponentMenu]` attribute.** Without one, Unity falls back to listing the component under **Scripts/<AssemblyName>/...**, which buries it behind the compiled assembly name instead of the package's actual namespace, making it very hard to find in the **Add Component** menu. This applies to plain gameplay scripts, UI behaviours, editor-facing components, ECS Authoring components — every `MonoBehaviour`, full stop.

### Pathing

The menu path mirrors the type's namespace, one segment per namespace level, using Unity's menu separator `/` (not `>`) — but **drop trailing segments that only name the type's role** (`.Authoring`, `.Bootstrap`, etc.) rather than a real organizational level. If the namespace has no such role segment, use it as-is.

Because the path mirrors the namespace directly, no extra convention is needed to keep ECS components grouped separately — ECS code already lives under an `OnTheHill.ECS.*` namespace root (see `unity-ecs-standards.md`), so mirroring that namespace naturally nests every ECS Authoring component under an `OnTheHill/ECS/...` menu path, distinct from plain gameplay `MonoBehaviour`s under `OnTheHill/<Feature>/...`. Do not hand-craft an `ECS/` prefix outside of what the namespace already produces, and do not add one for non-ECS components.

| Namespace | AddComponentMenu path |
|-----------|----------------------|
| `OnTheHill.ECS.Nature.Plants.Authoring` | `OnTheHill/ECS/Nature/Plants` |
| `OnTheHill.ECS.Locomotion.Authoring` | `OnTheHill/ECS/Locomotion` |
| `OnTheHill.ECS.Nature.Plants.Push.Authoring` (multi-sub-feature package, `Push` sub-feature — see `unity-package-standards.md`) | `OnTheHill/ECS/Nature/Plants/Push` |
| `OnTheHill.Interaction.Doors` (plain gameplay `MonoBehaviour`, no role segment) | `OnTheHill/Interaction/Doors` |
| `OnTheHill.UI.HUD.Bootstrap` | `OnTheHill/UI/HUD` |

```csharp
namespace OnTheHill.ECS.Nature.Plants.Authoring
{
    [AddComponentMenu("OnTheHill/ECS/Nature/Plants/Plant Growth")]
    public class PlantGrowthAuthoring : MonoBehaviour
    {
        ...
    }
}

namespace OnTheHill.Interaction.Doors
{
    [AddComponentMenu("OnTheHill/Interaction/Doors/Sliding Door")]
    public class SlidingDoor : MonoBehaviour
    {
        ...
    }
}
```

The final path segment is the menu item's display name, not the class name — write it as a spaced, human-readable label (`Plant Growth`, not `PlantGrowthAuthoring`; `Sliding Door`, not `SlidingDoor`) since the folder path already establishes context and Unity's own convention (`Mesh Renderer`, `Audio Source`) is spaced Title Case, not PascalCase.

**Do not add a further subpath for the type's role** (`Authoring`, `Systems`, `Jobs`, `MonoBehaviour`, `Bootstrap`, etc.). This only makes sense as disambiguation if more than one role could ever appear as a sibling in the same menu — but non-`MonoBehaviour` types (ECS `Systems`, `Jobs`, plain classes) structurally cannot carry `[AddComponentMenu]` or appear in **Add Component** at all. There is nothing in that menu to disambiguate from.

---

## Custom Inspectors

**Do not create a new custom inspector or property drawer unless explicitly asked for one.** The default Unity Inspector (reflection-based, driven by `[SerializeField]`) is the default approach for every `MonoBehaviour` and `ScriptableObject`. This section is not license to add `[CustomEditor]` classes proactively — it's about keeping an *already-existing* one in sync so it doesn't silently go stale.

**Before editing a `MonoBehaviour` or `ScriptableObject`, check whether it *already* has an associated custom inspector** — a class marked `[CustomEditor(typeof(YourType))]` (or `[CustomPropertyDrawer]` for a serialized field's type). Custom inspectors typically look up serialized fields by name (`serializedObject.FindProperty("fieldName")`) or draw fields explicitly rather than relying on Unity's default reflection-based layout. Adding, renaming, removing, or retyping a `[SerializeField]`/public field on the target class does **not** automatically appear in the Inspector UI if a custom inspector exists — the change is silently invisible (or the inspector throws/logs a null `SerializedProperty` error) until the inspector code is updated to match.

### What This Means in Practice

- Before changing serialized fields on a type, search the codebase for `[CustomEditor(typeof(<TypeName>))]` targeting that type (including base classes, since `[CustomEditor(typeof(Base), true)]` applies to subclasses too).
- If a custom inspector exists, update it in the same change:
  - New field → add the corresponding `FindProperty` lookup and `EditorGUILayout`/`PropertyField` call (or explain in the PR/spec notes if it's intentionally omitted from the custom UI).
  - Renamed field → update the string passed to `FindProperty` to match; a stale name silently returns `null` and either throws or drops the field from the drawn UI.
  - Removed field → remove the corresponding lookup/draw call; a dangling `FindProperty` reference is dead code at best and a `NullReferenceException` at worst.
- The same applies to `[CustomPropertyDrawer]` implementations when the drawer targets a `struct`/class used as a serialized field type elsewhere.
- If a type's custom inspector calls `DrawDefaultInspector()` (or `base.OnInspectorGUI()`) instead of drawing fields individually, new fields do appear automatically — check which pattern the inspector uses before assuming an update is needed.

Treat this as part of the same unit of work as the field change, not a follow-up: a spec or PR that adds fields to an authoring component without touching its custom inspector is incomplete if that inspector exists.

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

ECS systems that schedule more than one job over split queries need one further test — see `unity-ecs-testing-standards.md`.
