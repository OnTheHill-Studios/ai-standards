# UI Toolkit Standards

These standards apply to all Unity UI Toolkit (USS/UXML) development in this package. For the OTH brand color palette, see the `OTH Brand Colors` section in `unity-standards.md`.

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
