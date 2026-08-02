# Minecraft GUI / Screen Standards

These standards apply to all custom `Screen` and `ClickableWidget` UI in Fabric mod projects. This is the Minecraft/Fabric counterpart to `unity-ui-toolkit-standards.md`. Vanilla Minecraft has no declarative UI markup language (no UXML/USS equivalent) — all UI is constructed in Java code — so several rules below adapt the *intent* of the Unity UI Toolkit standard (separation of layout from logic, mandatory accessibility, minimum readable text, careful performance handling) to a code-only UI model rather than porting its declarative construction rule directly.

For the OTH brand color palette, see `brand-standards.md`. For general Java conventions (naming, Javadoc, formatting), see `java-coding-standards.md`.

---

## Construction Method

Minecraft's `Screen`/`ClickableWidget` API is inherently imperative — there is no declarative layout format to prefer the way UI Toolkit prefers UXML/USS. The equivalent discipline here is **separating layout/positioning from rendering and from game logic**, so a screen stays readable and its pieces are independently testable/changeable:

- **Layout** — where widgets are positioned and sized. Use Minecraft's layout widgets (`GridWidget`, `DirectionalLayoutWidget`) to compute positions rather than hand-computing every widget's pixel `x`/`y` inline in `init()`. Hand-placed pixel coordinates are acceptable only for a screen with two or three fixed elements where a layout widget would be pure overhead — anything with a repeating or reflowable structure (a list, a grid of slots, a form) must use a layout widget.
- **Rendering** — what gets drawn each frame (`render()` / a widget's own `renderWidget()`). Keep this to drawing calls; it should not contain business logic (state transitions, validation, network calls).
- **Logic** — state changes, validation, and network calls triggered by widget callbacks (button `onPress`, text field `setChangedListener`, etc.). Keep this in named methods on the `Screen`, not inlined as sprawling anonymous lambdas at the call site once a callback body exceeds a couple of lines.

### Custom Widgets

A custom interactive element extends `ClickableWidget` (or the more specific base it composes, e.g. `PressableWidget`, `TextFieldWidget`) rather than being hand-assembled from raw `DrawContext` calls scattered inside the owning `Screen`'s `render()`. This keeps the widget reusable across screens and keeps `Screen.render()` from growing into an unmanageable single method as UI complexity increases — the same motivation as UI Toolkit's rule against building `VisualElement` trees imperatively inline.

---

## Texture & Identifier Naming

GUI textures follow Minecraft's own asset convention (see the Identifier-path exception in `fabric-mod-standards.md`):

```
assets/<modid>/textures/gui/<screen_name>.png
assets/<modid>/textures/gui/widgets/<widget_name>.png
```

- `snake_case`, matching Minecraft's asset-path convention — this is the same deliberate exception to the Java `PascalCase`/`camelCase` identifier rules that registry paths get, because these are asset paths, not Java identifiers.
- Resolve each texture's `Identifier` once (a `static final Identifier` constant on the `Screen`/widget class), never inline `Identifier.of(...)` inside `render()` — see the Performance section in `java-coding-standards.md` on caching identifier lookups out of hot paths; `render()` runs every frame and is exactly such a path.

---

## Text & Localization

**Never hardcode a literal UI string.** Every piece of player-facing text — button labels, titles, tooltips, narration — must go through `Text.translatable(String, Object...)` with a lang key defined in `assets/<modid>/lang/en_us.json`, never `Text.literal(...)` for anything the player is meant to read as mod content. `Text.literal` is reserved for genuinely non-localizable content (a player's own chosen name, raw debug output).

Lang keys follow Minecraft's own convention: `<category>.<modid>.<name>`, e.g. `gui.onthehillstudios.magic_forge.title`, `gui.onthehillstudios.magic_forge.smelt_button`.

```java
// Bad — hardcoded literal string, not localizable
this.addDrawableChild(ButtonWidget.builder(Text.literal("Smelt"), this::onSmelt).build());

// Good — translatable, keyed
this.addDrawableChild(ButtonWidget.builder(
    Text.translatable("gui.onthehillstudios.magic_forge.smelt_button"),
    this::onSmelt
).build());
```

---

## Tooltips & Narration

Unlike Unity UI Toolkit (which ships no runtime tooltip renderer at all, requiring a hand-built one — see `unity-ui-toolkit-standards.md`), Minecraft's `ClickableWidget` has **built-in** tooltip rendering (`setTooltip(Tooltip.of(...))`) and a built-in narrator/accessibility system. The rule here is not "build a renderer," it's "actually wire up the built-in one" — the same recurring-mistake shape as the Unity rule, just with the opposite missing piece.

### When Tooltips Are Required

- **Anything interactable** without immediately self-evident behavior from its label alone — icon-only buttons, sliders, toggles.
- **Abbreviated or symbolic UI text** — same rule as the Unity standard: any abbreviated unit/measurement shown in the UI must have a tooltip spelling out the full meaning.
- Tooltips are **not required** for a clearly-labeled text button whose translatable label already states its full action, or for purely decorative background elements.

### Narration Is Not Optional

Every custom `Screen` must override `appendClickableNarrations` (or otherwise ensure its widgets participate in the default narration builder) so the built-in narrator announces the screen's title and each widget's purpose — this is Minecraft's accessibility feature and is on by default for many players, not an opt-in add-on. A screen that adds custom widgets without narration support is an incomplete implementation, exactly as the Unity standard treats a tooltip-authored-but-unrendered screen as incomplete, not a polish item.

```java
@Override
protected void addScreenNarrations(NarrationMessageBuilder builder)
{
    builder.put(NarrationPart.TITLE, this.title);
    // Widgets added via addDrawableChild already narrate themselves if given
    // a translatable Text via their constructor/builder — verify custom
    // ClickableWidget subclasses implement appendNarrations() rather than
    // silently inheriting a no-op default.
}
```

---

## Scaling & Readability

Minecraft's GUI scale (`Options.guiScale`, Auto/1x–4x, and beyond on high-DPI displays) is entirely player-controlled and changes the effective pixel density the UI renders at — there is no single "reference resolution" the way Unity UI Toolkit's 1080p reference makes sense for. The equivalent discipline:

- Design and test every custom screen at **GUI Scale: Auto** (the default most players use) *and* at the smallest scale the layout is expected to still support, not just whichever scale happens to be convenient during development.
- Never author literal pixel font scaling below Minecraft's default (`textRenderer.getWidth`/default font is already Minecraft's floor) — do not shrink text below the vanilla default font size to fit more content; widen the screen or restructure the layout instead, mirroring the Unity rule "enlarge the container instead of shrinking the text."
- Verify long translated strings (other locales run longer than English) do not clip or overlap at any supported GUI scale — hardcode-testing only against the English string is a common way this rule gets missed.

---

## Performance

- **Cache everything resolvable once** — `Identifier`s (see Texture & Identifier Naming above), `Text.translatable` results if reused unchanged across frames, and any computed layout that doesn't change between frames. Do not reconstruct these inside `render()`.
- **Batch draw calls** through `DrawContext` the way it's designed to be used (its own internal buffer batching) rather than issuing many single-quad draws where one multi-region draw would do.
- **Avoid unnecessary `MatrixStack` push/pop pairs** — each pair has real cost at scale; only push a new transform when the drawn content actually needs a different transform than its parent already established.
- **Do not allocate inside `render()` or a widget's `renderWidget()`** — same rule and rationale as the general Java hot-path performance guidance in `java-coding-standards.md`; a screen's `render()` runs every client frame, not every tick, so allocation pressure here is even more frequent than a per-tick hot path.
