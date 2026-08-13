# UI Toolkit Standards

These standards apply to all Unity UI Toolkit (USS/UXML) development in this package. For the OTH brand color palette, see the `OTH Brand Colors` section in `unity-standards.md`.

---

## Construction Method

Any persistent or player-facing UI must be authored **declaratively**: UXML defines structure, USS defines style, and C# is limited to behavior and data binding (event handling, populating dynamic content, wiring bindings, runtime state changes). This is the default construction method for all UI Toolkit work in OTH packages.

- **Do not** build `VisualElement` trees imperatively in C# (`new VisualElement()`, `new Label()`, chained `.Add()` calls, etc.) to construct static layout. If a layout can be expressed in UXML, it belongs in UXML.
- **Do not** use legacy `OnGUI`/IMGUI for anything player-facing. `OnGUI` is not a supported UI path for shipped or player-visible screens.

### Exceptions

A narrow, explicitly-scoped exception may use `OnGUI` or code-only `VisualElement` construction — but only when the case is genuinely temporary or non-player-facing, and only when the exception is stated outright rather than left to be inferred. Examples of the kind of case this covers:

- A temporary editor-only debug overlay (never shipped, never seen by players).
- An inert bake-and-inspect sample checkpoint that a later spec is already known to replace with real UI Toolkit chrome.

If you take this exception, **say so explicitly** — in the spec that authorizes the sample/tool, and in a doc comment on the code itself (e.g. `// Exception: OnGUI is used here deliberately as a temporary bake-and-inspect checkpoint; spec 004 replaces this with UI Toolkit chrome.`). An `OnGUI` or code-built `VisualElement` block with no such statement is not an approved exception — it's a standards violation, regardless of the author's intent.

Silence is never a carve-out. A spec or PR that uses `OnGUI`/imperative construction without calling out why is expected to be flagged in review and fixed, not read as an implicit exception.

---

## USS Styling

When styling UI Toolkit elements, **never override Unity's built-in USS class names in code or in your own USS files**. Doing so silently clobbers Unity's defaults for every element of that type.

Instead:

1. **Create a new USS class** with a package-scoped name (e.g., `.oth-my-button`).
2. **Apply it to the element** via `element.AddToClassList("oth-my-button")` in C#, or via the `class` attribute in UXML.
3. Let the cascade do the work — your class overrides only what it declares, and Unity's defaults remain intact for everything else.

```uss
/* Correct — scoped class that layers on top of Unity defaults */
.oth-primary-button {
    background-color: #2A6496;
    color: white;
}

/* WRONG — overrides Unity's built-in style for ALL buttons */
.unity-button {
    background-color: #2A6496;
}
```

```csharp
// Correct
button.AddToClassList("oth-primary-button");

// WRONG — inline style overrides applied in code bypass the USS pipeline
button.style.backgroundColor = new Color(0.16f, 0.39f, 0.59f);
```

Apply inline `style.*` properties only for values that are genuinely dynamic at runtime (e.g., a width driven by a live data value). All static appearance must live in USS.

### Overriding Unity's Internal Element Classes

Some controls (e.g., `Slider`) render child elements with Unity's own class names (`.unity-base-slider__dragger`, `.unity-base-slider__tracker`). These **can** be overridden, but only scoped under a custom parent class so the override is contained:

```uss
/* Correct — scoped under the custom parent class; only affects .oth-slider elements */
.oth-slider .unity-base-slider__dragger {
    position: absolute;
    top: 50%;
    margin-top: -8px;
    width: 16px;
    height: 16px;
    border-radius: 50%;
}

/* WRONG — overrides the dragger globally on every Slider in every UI document */
.unity-base-slider__dragger {
    border-radius: 50%;
}
```

Apply the custom parent class in UXML:
```xml
<ui:Slider class="oth-slider" ... />
```

---

## Tooltips

Unity's built-in `tooltip` property on `VisualElement` (set via the `tooltip` UXML attribute or `element.tooltip = "..."` in C#) only renders through the Editor's own tooltip system. **It does nothing in Play Mode or in a standalone Player build.** The recurring mistake is populating `tooltip` on every element and assuming the UI will show it — at runtime nothing appears, because Unity ships no runtime tooltip renderer.

Setting the `tooltip` attribute is necessary but not sufficient. Every UI Toolkit document that surfaces tooltips to the player must also include a **Tooltip Renderer**: one component, owned by the UI root, that listens for pointer events across the whole hierarchy and is actually responsible for drawing and positioning the tooltip.

### When to Use Tooltips

Tooltips are not a blanket "add to every element" pattern. A tooltip is required for:

- **Anything interactable** — buttons, toggles, sliders, dropdowns, list rows, or any other element that responds to input. The tooltip should describe what the interaction does.
- **Anywhere header text renders** — section headers, titles, and similar labeling text should carry a tooltip if the header itself doesn't fully convey its meaning.
- **Art and artistic photos** — concept art, illustrations, character portraits, or any artistic image rendered in the UI must have a tooltip that includes the author/artist of the piece, the name of the piece, and/or what the image depicts (include whichever of these are available/applicable; at minimum, state what the image depicts).
- **Abbreviated measurements** — any UI text that uses an abbreviated unit or measurement (e.g., `hp`, `dmg`, `ms`, `kg`, `atk spd`) must have a tooltip that spells out the fully defined word or string being abbreviated (e.g., `hp` → "Health Points").

Tooltips are **not** required for backgrounds or backdrops (non-interactive decorative imagery filling panel space, screen backgrounds, etc.) — these are exempt even though they are images.

### Requirements

- One Tooltip Renderer per `UIDocument` root — do not add per-element or per-screen listeners.
- Register `PointerEnterEvent` / `PointerLeaveEvent` with `TrickleDown.TrickleDown` on the root `VisualElement`, so any descendant with a non-empty `tooltip` string is covered without per-element wiring.
- Keep using the `tooltip` attribute/property as the content source — just don't rely on it to render anything.
- Show after a short delay (~400–600ms) rather than instantly, and hide immediately on pointer-leave or click.
- Position the tooltip near the pointer/element and clamp it inside the panel bounds so it never clips off-screen.
- The rendered tooltip element must use a scoped USS class (e.g. `.oth-tooltip`), per the USS Styling rules above — never an inline-only style block.

### Minimal shape

```csharp
// One instance per UIDocument root, e.g. attached alongside the root UIDocument.
public class OthTooltipRenderer : MonoBehaviour
{
    [SerializeField] private UIDocument _document;
    private VisualElement _tooltip;

    private void OnEnable()
    {
        var root = _document.rootVisualElement;
        _tooltip = new Label { name = "oth-tooltip" };
        _tooltip.AddToClassList("oth-tooltip");
        _tooltip.style.display = DisplayStyle.None;
        root.Add(_tooltip);

        root.RegisterCallback<PointerEnterEvent>(OnPointerEnter, TrickleDown.TrickleDown);
        root.RegisterCallback<PointerLeaveEvent>(OnPointerLeave, TrickleDown.TrickleDown);
    }

    // OnPointerEnter: walk e.target as a VisualElement, read its .tooltip, schedule show.
    // OnPointerLeave: cancel any scheduled show, hide _tooltip.
}
```

Shipping a feature with tooltip text authored but no renderer wired up is treated as an incomplete implementation, not a polish item.

---

## Sliders

Unity's default `Slider` appearance (the raw `.unity-base-slider__tracker` / `.unity-base-slider__dragger` look with no overrides) is an editor-inspector style, not a player-facing one. **It must never ship as-is.** Every `Slider` that reaches a player must be styled with the OTH default slider style below, applied via a scoped parent class per the Overriding Unity's Internal Element Classes rules above.

This default is a floor, not a ceiling — screens are free to further customize color, size, orientation, or add fill/value labels on top of it. What's not allowed is skipping the override entirely and leaving a `Slider` in its unstyled Unity default state.

### OTH default slider style

```uss
/* Base OTH slider — apply the "oth-slider" class to every player-facing Slider. */
.oth-slider {
    height: 32px;
}

.oth-slider .unity-base-slider__tracker {
    height: 6px;
    border-radius: 3px;
    background-color: #3A3A3A;
    border-width: 0;
}

.oth-slider .unity-base-slider__dragger {
    width: 18px;
    height: 18px;
    border-radius: 50%;
    background-color: #2A6496;
    border-width: 0;
    top: 50%;
    margin-top: -9px;
}

.oth-slider .unity-base-slider__dragger:hover {
    background-color: #3878B4;
}

.oth-slider .unity-base-slider__dragger:active {
    background-color: #1E4C74;
}
```

```xml
<!-- Correct — every player-facing slider carries the oth-slider base class,
     optionally alongside additional screen-specific classes for further customization. -->
<ui:Slider class="oth-slider" low-value="0" high-value="100" value="50" />

<!-- WRONG — unstyled Unity default slider shipped as-is -->
<ui:Slider low-value="0" high-value="100" value="50" />
```

A `Slider` with no `oth-slider` (or further-customized descendant) class applied is treated the same as a missing Tooltip Renderer: an incomplete implementation, not a polish item to pick up later.

---

## Color Fields

Any player-facing setting where a color is configured — a hex text field, RGB/HSV sliders, a color picker — must render a live preview swatch alongside it. UI Toolkit's `ColorField` control lives in `UnityEditor.UIElements` and is Editor-only; it is not available at runtime, so player-facing settings UI needs an explicitly authored swatch element rather than assuming a built-in picker already supplies one.

- Use a small `VisualElement` (e.g. `class="oth-color-swatch"`, a fixed-size box with `border-radius` for a circular chip) whose `style.backgroundColor` is bound to the current value.
- Update the swatch on every change event (`RegisterValueChangedCallback`), not only when the player confirms or closes the screen — the player is picking a color and needs to see the result as they adjust it, the same immediacy the Sliders section above requires for value feedback.
- A swatch is the default; tinting a label's own text color is an acceptable substitute only when no separate swatch element fits the row (e.g. a dense settings list).

```csharp
// Bad — three sliders for R/G/B with no visual feedback of the resulting color.
root.Q<Slider>("red-slider").RegisterValueChangedCallback(OnColorChanged);
root.Q<Slider>("green-slider").RegisterValueChangedCallback(OnColorChanged);
root.Q<Slider>("blue-slider").RegisterValueChangedCallback(OnColorChanged);

// Good — every change repaints a bound swatch, not just the underlying value.
VisualElement swatch = root.Q<VisualElement>("color-swatch");

void OnColorChanged(ChangeEvent<float> evt)
{
    var color = new Color(redSlider.value, greenSlider.value, blueSlider.value);
    swatch.style.backgroundColor = color;
    ApplyColorSetting(color);
}
```

---

## Font Size Standards

Small font sizes are a recurring problem: text that looks fine at design time is unreadable at typical play distance, even with the game window maximized. These minimums apply to all runtime UI Toolkit text (`Label`, `Button`, `TextField`, etc.), measured at a **1080p reference resolution**.

These minimums are scoped to UI Toolkit text elements by design — they assume the USS-driven sizing and scaling model described under Scaling below. UI built under an approved Construction Method exception (e.g. an `OnGUI` debug overlay) is not held to these minimums, since `OnGUI` has no equivalent USS-backed scaling story. That exemption is not a quality pass, though: exception UI is by definition non-shipping or non-player-facing (per the Construction Method section above), and going unmeasured against these minimums is not license to treat it as production-facing or player-visible.

### Minimum sizes by role

| UI Role | Minimum (1080p) | Recommended (1080p) |
|---|---|---|
| Body text, menu items, list rows | 18px | 20–22px |
| Buttons / interactive labels | 18px | 20px |
| Tooltips | 18px | 18–20px |
| Dialog, confirmation, error text | 20px | 22px |
| HUD primary readouts (health, ammo, timers) | 22px | 26px |
| Section headers / titles | 26px | 32px |
| Captions / secondary metadata (timestamps, hints) | 16px | 18px |

**16px is the absolute floor.** No runtime-facing text may go below it, regardless of role. If a design calls for smaller, enlarge the container instead of shrinking the text.

These figures follow Microsoft's Xbox Accessibility Guidelines (XAG 101), which set 18px as the PC/VR minimum body-text size at 1080p (36px at 4K) and 26px as the console minimum, plus the Game Accessibility Guidelines' recommendation to treat 28px as the target for 10-foot/TV-viewed UI. OTH packages are primarily desktop/PC-targeted, so 18px is the working floor here; any screen intended for couch/TV play should use the console figures instead.

### Scaling

- Author every font size in USS (or a shared USS custom property) — never as a hardcoded `style.fontSize` literal in C#, per the USS Styling rules above. This is what makes a future global text-scale setting possible without touching every screen.
- Text must be able to scale up to 200% of its minimum without breaking layout (no clipped or overlapping text). Prefer flexible containers over fixed-height text fields so scaled text can grow.
- Verify readability at actual play distance and at 1080p, not just in the Editor's Game view, which usually renders larger than a player's real screen.

---

## Performance

These practices come from Unity's own Unite 2024 guidance ("Getting the Best Performance with UI Toolkit," Nicholas Bomeo) plus cross-checked, current Unity 6.x documentation. They apply to `UIDocument` and, as of Unity 6.5+, `PanelRenderer` alike — both consume the same **Panel Settings** asset, so the settings below carry over regardless of which component a package uses. `PanelRenderer` (Component > UI Toolkit > Panel Renderer) is Unity's newer, `Renderer`-based replacement for `UIDocument`; new work should default to it, but nothing below is UIDocument-specific.

### Vertex budget

UI Toolkit batches elements that fit into the same pre-allocated vertex buffer. A panel's vertex buffer is sized automatically by default (`Vertex Budget = 0` on the Panel Settings asset), which can silently split one UI into multiple draw calls once it grows past the default allocation.

- If the UI Toolkit Debugger / Frame Debugger shows more draw calls than expected for a single screen, check whether the vertex buffer is being exceeded before assuming it's a texture or masking problem.
- Raise **Vertex Budget** on the Panel Settings asset just enough to fit the screen's geometry into one buffer — don't set it arbitrarily high; an oversized buffer wastes memory that's reserved whether or not the panel is using it.

### Dynamic atlasing

UI Toolkit's uber shader supports up to **8 textures per batch**. A screen cycling through more than 8 unique, non-atlased textures will break batches every 9th texture, even if none of the images are large.

- For runtime-assembled UI where the exact texture combination can't be predicted ahead of time (inventories, procedurally populated lists, etc.), enable **dynamic atlasing** on the Panel Settings asset rather than hand-authoring Sprite Atlases. It atlases non-atlased images automatically as elements are created/destroyed.
- Configure **minimum/maximum atlas size** and the size filter (exclude oversized textures that shouldn't be atlased) on Panel Settings.
- Use the **Dynamic Atlas Viewer** in the UI Toolkit Debugger to inspect fill/fragmentation. If a long-running panel's atlas fragments badly, `RuntimePanelUtils.ResetDynamicAtlas()` clears and refits it.
- Static Sprite Atlases are still the right tool for UI whose texture set is known ahead of time; dynamic atlasing is for the "can't predict the combination" case.

### Masking

- **Rectangular masks** are free from a batching standpoint — no stencil buffer, no batch break, unlimited nesting. Prefer these whenever the mask shape can be a rectangle.
- **Rounded-corner / SVG-graphics masks** require the stencil buffer and break the batch per masking container. Nesting is capped at **7 levels**; anything past that silently falls back to rectangular masking.
- If a UI has multiple levels of stencil-based masking, apply the **Mask Container** usage hint to the outermost masking element to collapse the root + first nested level into shared batching setup instead of breaking per level.
- Don't apply Mask Container reflexively — on a rectangular mask, or on masking that's already shallow, it forces an unnecessary batch break of its own. Verify with the Frame Debugger that it's actually reducing draw calls before keeping it.

### Usage hints (animation & transforms)

UI Toolkit exposes four usage hints (`VisualElement.usageHints`, or `usage-hints` in UXML) that move work from CPU/vertex-buffer patching onto the GPU. Most UI Toolkit performance work in practice is "use the correct hint," not deep re-architecture:

| Hint | Use when | Effect |
|---|---|---|
| `DynamicTransform` | An element's position/rotation/scale changes frequently (e.g., animated UI) | Applies transform offsets in the shader instead of patching the vertex buffer — cheaper on CPU, slightly more on GPU |
| `GroupTransform` | A *container* moves and has children using `DynamicTransform` | Breaks the batch once per move to set a new reference frame, instead of updating every child's dynamic-transform data individually |
| `DynamicColor` | An element's tint/color changes frequently | Applies tinting in the shader instead of patching vertex color data |
| `MaskContainer` | A stencil-masked container has nested masked children | See Masking above |

Additional animation guidance:

- Prefer the `transform` styling properties (`translate`, `scale`, `rotate`) over changing `position`/`size` directly — `transform` offsets the already-computed layout position and doesn't trigger layout recalculation, unlike changing relative position/size.
- Prefer **inline styles** over adding/removing USS classes for frequently-animated properties on elements with large child hierarchies. Class changes force re-evaluation of whether the new class affects every descendant (CSS cascade semantics); inline style changes generally don't.
- USS transitions will auto-apply `DynamicTransform` for you if it's missing, but that costs one extra frame the first time it fires. Set the hint explicitly up front on animated elements to avoid the hitch.

### Runtime data binding (Unity 6+)

Runtime data binding uses reflection by default to walk a bound data source's properties. For anything binding frequently or in bulk, avoid the reflection cost and gate updates explicitly:

- Mark bindable data classes with `[GeneratePropertyBag]` (and the properties themselves with `[CreateProperty]`) so the companion object is source-generated instead of built via reflection. The containing assembly must also be marked for source generation to run.
- Implement `IDataSourceViewHashProvider.GetViewHashCode()` so the binding system can detect whether a source actually changed, rather than assuming it did. A cheap monotonically-incrementing version number is fine — you don't need to hash the object's real contents. This also lets you batch multiple field changes into a single UI refresh by controlling exactly when the version bumps.
- Implement `INotifyBindablePropertyChanged` and raise its `propertyChanged` event so only the bindings for the properties that actually changed get updated, not every binding on the object.
- Watch the **Update Runtime Bindings** Profiler marker to confirm these are paying off on a given screen.

### Activation / deactivation cost

Hiding and showing elements is not a single interchangeable operation — `opacity`, `visibility`, `display: none`, and removing the element from the hierarchy have meaningfully different costs, and picking the wrong one for the use case is an easy, common mistake:

| Method | Cost while hidden | Cost to toggle | Best for |
|---|---|---|---|
| `opacity` / off-screen position | High — layout, styling, and bindings keep updating; geometry is still sent to the GPU | Low | Frequent, brief toggles (e.g., a blink) |
| `visibility` | High — same as above, minus GPU submission | Low | Frequent, brief toggles |
| `style.display = DisplayStyle.None` | Low — stops rendering and layout participation | Medium | Elements hidden for moderate stretches |
| `RemoveFromHierarchy()` | Lowest — no bindings, no layout, no memory held for the element | Highest | Elements hidden for long stretches (e.g., a closed options window) |

Rule of thumb: cheap-to-toggle methods (`opacity`/`visibility`) suit things that flip state often and briefly; hierarchy removal suits things shown rarely and hidden most of the time. `display: none` sits in between.

### Overdraw

UI Toolkit content is always transparent, even a plain filled rectangle, and its uber shader makes overdraw more GPU-expensive than a typical simple shader would be. Apply the standard mitigations: hide (per the activation/deactivation table above) any UI fully covered by another opaque panel rather than leaving it rendering underneath, and check actual overdraw with a native GPU profiler/frame debugger rather than eyeballing it — it isn't visible just by looking at the running game.

### Memory management

USS stylesheets hold **hard references** to every texture/sprite they use — loading a stylesheet loads its referenced assets, whether or not anything on screen uses them yet. To control UI memory footprint, load/unload stylesheets via Addressables/Asset Bundles, or split a large UI into multiple `UIDocument`/`PanelRenderer` instances so unused screens can be unloaded independently.

### Debugging what's invalidating your UI

`PanelSettings.SetPanelChangeReceiver()` lets you subscribe a listener that fires on every UI change; logging from it and reading the resulting stack trace in the Console will point at the exact script/line that triggered a given style/layout/binding update — useful for tracking down an unexpected invalidation without guessing.

---
