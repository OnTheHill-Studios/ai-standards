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
